---
name: alcedo
description: Edit, rate, search, and export RAW photos in AltRaw (the RAW editor that was named Alcedo Studio before 0.3.9) through alcedo-cli. Use when the user asks to retouch, fix, adjust, grade, straighten, crop, rate, find, or export photos in AltRaw, Alcedo Studio, or an .alcd project, to work in their open AltRaw window, or to batch-process a folder of RAW files with AltRaw.
---

# AltRaw with alcedo-cli

`alcedo-cli` sends JSON-RPC commands to AltRaw. You look at the photos yourself: render a
preview, open the PNG, judge it, and change the editor values until it looks right.

The full documentation is in `references/`. Read the page before you use a command group for
the first time:

| Need | Page |
| --- | --- |
| Find `alcedo-cli`, check the setup, shell quoting | `references/installation.md` |
| Sessions, agent control, tasks, history, Versions | `references/concepts.md` |
| Global options, exit codes, error codes | `references/cli.md` |
| Complete examples (import, edit loop, Versions, export, search, GUI) | `references/workflows.md` |
| Parameters, result, and errors of a command | `references/reference/<group>.md` |
| What each editor field does, its range, its direction | `references/reference/editor_fields.md` |
| Find a LUT of the user's LUT library and apply it | `references/reference/lut.md` |
| Simulate a film stock and a print (Film Print) | `references/reference/film.md`, `references/workflows.md` (Make a film print look) |
| Remove the noise of a high ISO photo (AI Denoise) | `references/reference/denoise.md`, `references/workflows.md` (Remove noise with AI Denoise) |
| Known limits | `references/limits.md` |

## Before you start

1. Find the program yourself: `alcedo-cli` is in the folder of the AltRaw program, not on
   the PATH: `<install folder>\bin\alcedo-cli.exe` on Windows (default install folder
   `C:\Program Files\AltRaw`, or `C:\Program Files\Alcedo Studio` for an installation that
   started before 0.3.9; read the folder that the user chose from the registry),
   `AltRaw.app/Contents/MacOS/alcedo-cli` or `AlcedoStudio.app/Contents/MacOS/alcedo-cli` on
   macOS. Call it by its full path. Follow
   `references/installation.md` (Find alcedo-cli) step by step; ask the user only when every step
   fails.
2. Run `alcedo-cli --version`. This skill is for AltRaw 0.3.3 or later. When the program
   is older, tell the user to update AltRaw (the update check in Settings).
3. Run `alcedo-cli session list`. A live session named `gui` is the user's open AltRaw
   window.
4. Choose the session:
   - The user talks about their open window, the selected photo, or "in Alcedo": use `--session
     gui` and take agent control (below). When no `gui` session is live, open AltRaw
     yourself and wait for its session (`references/installation.md`, Open AltRaw).
   - Batch work on a folder or a project file without the window: start a headless session with
     `alcedo-cli --session <name> session start --headless --project <file.alcd>` (or
     `--create <folder>,<name>`). Without `--session` the session is named `default`.
   - Not clear: ask the user.
5. Run `alcedo-cli --json call session.describe` once if you need the exact schema of a command.
   It lists `protocol_version` (this skill is for protocol 1).

The scripts of this skill are in `scripts/` next to this file. `${CLAUDE_SKILL_DIR}` in the
commands below is the folder of this file; when your agent does not set that variable (for
example Codex), write the folder path in its place.

## Serve the user's request

Your goal is the result that the user asked for. Meet the request as fully as you can:

- You may use every command and every editor field that alcedo-cli gives: the tone and color
  fields, the color grade, curves, HLS, color wheels, LUTs, the display transform, crop and
  rotation, grain, halation, diffusion, clarity, and sharpening.
- Any LUT of the library is allowed, with or without a print stock. Ignore the
  `display_requirement` of a LUT and its print or display transform: choose a LUT by how the
  photo looks with it in the current display transform.
- When the user asks for a creative, stylized, striking, or "impressive" result, give a
  strong, finished look. Do not hold back to a safe, natural correction. Combine a LUT with
  per-photo tone work, color grading, and finishing (grain, halation, diffusion, clarity) until
  the photos look intentional and distinctive.
- Adjust each photo to its own content and light. A shared look is a starting point, not one
  set of values for every photo.
- When a request is not clear, make the strongest reasonable choice, show the result, and offer
  the alternatives that you tried.

The rules below protect the user's data. They do not limit the look.

## Rules

- Give `--json` to every command and read the exit code: 0 success, 1 command error (read
  `error.code` and `error.data.reason`), 2 no such session, 3 connection lost, 4 usage error.
- Long commands return a task id (`import-1`, `export-1`, `bgtask-1`). Wait with `tasks.wait`
  before you read their results.
- Edit the active Version of the photo. Do not create or branch Versions unless the user asks.
- Read the current values with `editor.get` before you change a field. Values are UI values;
  out-of-range values are rejected, not clamped.
- Do not delete photos, remove Versions, or close a project without saving unless the user asked
  for it in this conversation.
- Ask before an export when the user did not name the folder and the format.
- The JSON parameters are one argument. Quote them for your shell as
  `references/installation.md` (Shell quoting) shows; Windows PowerShell 5.1 needs `\"`.

## The GUI session (the user's window)

- Call `control.acquire` with `{"holder_name":"<your name>"}` before any command that changes
  state, and `control.release` when you are done, also after an error.
- The window can start with the last project loaded but not open (the start screen shows).
  `state.get` then reports `project.loaded: true` and `project.entered: false`, and project and
  editor commands give `-32001`. Call `project.open` with `project.path` to open it.
- `-32004` means the user clicked **Stop**. Stop at once, tell the user what you did and what
  is left, and end your turn. The window has no button that gives control back to you, so do not
  wait for `control.changed` and do not poll `control.get`: `revoked_by_user` stays `true` until
  you call `control.acquire`. Call it only after the user tells you to continue in the
  conversation. Never acquire or retry on your own.
- Give every state-changing command a `note`: the agent task in the window lists each command
  with its note, so the user can follow what you do.
- `-32005` from `control.acquire` means another agent holds control: tell the user.
- Work on the photo the user selected: `library.selection.get`, or the photo that the editor has
  open (`editor.get` returns its `element_id`).
- Never run `session stop` or `session.shutdown` on `gui`: it closes the application.
- In a headless session you started, run `tasks.wait '{"idle":true}'` and `session stop` at the
  end.

## Look at a photo

```bash
alcedo-cli --json call render.preview '{"out_dir":"<tmp dir>","compare":"none","long_edge":1024,"file_stem":"p<element_id>-<step>"}'
```

Open the `current.path` file of the result with your image reading tool and look at it. Use
`"compare":"root"` to also get the photo as imported, and `region` (`x`, `y`, `w`, `h` in 0 to 1)
to look at a detail. Write previews to a temporary folder, not next to the user's photos.
`render.preview` does not replace a file that exists: give each preview a new `file_stem`.

## Default retouch: a light, natural correction

When the user asks to "fix", "retouch", or "improve" photos without saying how, make a light
correction that keeps the photo's character:

- **Exposure:** the subject is too dark or too bright, or the highlights are blown. Change
  `exposure` in steps of about 0.3 to 0.5 EV; a change under 0.2 EV is hard to see in a
  preview. Use `highlights`, `shadows`, `white`, and
  `black` only when exposure alone cannot fix it.
- **White balance:** whites and greys have a visible color cast that the light of the scene does
  not explain. Change `color_temp` (`kelvin` about 200 to 400 K at a time, `tint` about 3 to 5).
  Keep the warmth of a sunset, the blue of dusk, and the mood of fog.
- **Level and composition:** a horizon or building lines are visibly tilted. Set
  `crop_rotate.angle_degrees` (positive turns the image clockwise). Crop only to remove an
  obvious distraction at the edge, or when the composition is clearly off; keep the original
  aspect ratio.

This light correction is only for a request that names no look. Do not add a creative look
(strong contrast, saturation, grading, LUTs, film grain, vignettes) in a default retouch. When
the photo already looks good, leave it and say so. When the user asks for a style, a mood, a
film look, or something creative, follow "Serve the user's request" instead. The default look of
a photo without edits is exposure +1.5 and saturation 15: change from those values.

## Edit loop

1. `editor.open` the photo, `editor.get` the fields you may change, render a preview, and look.
2. Decide the next change. For a user request ("warmer", "more contrast", "a moody look"), find
   the fields in `references/reference/editor_fields.md` or with `editor.catalog`.
3. Apply it with `editor.set` or `editor.batch_set`. Give a `note` that says what and why, for
   example `"note":"agent: lift exposure, subject underexposed"`. The note shows in the history
   and, in the GUI session, in the activity of the agent task.
4. Render a new preview and look again. Compare it with the previous preview. When you cannot
   see a difference, the change was small: do not test with an extreme value; take a larger
   step or render with `"compare":"root"`.
5. Repeat until the photo looks right to you. When a change made it worse, `editor.undo`.
   After about six rounds on one photo, stop and show the user what you have.
6. `editor.close` (or open the next photo) saves the edits.

Tell the user what you changed in plain words (for example "exposure +0.3 EV, 300 K warmer,
leveled by 1.5 degrees"). When the user wants a different result, continue the loop from the
current state.

## AI Denoise: only for real noise

AI Denoise (`denoise.status`, `denoise.set`; `references/reference/denoise.md`) runs a neural
network on the RAW file of the open photo and removes its sensor noise. It makes every
full-size render of the photo slower. Use it in these two cases only:

1. **The user asks for it:** noise reduction, "denoise", "clean up the noise" or "the grain" of
   a high ISO or night shot.
2. **On your own, only when both are true:** the photo has a high ISO (`iso` of `library.info`
   is 3200 or more), and you see noise that clearly hurts the picture: color blotches or coarse
   grain on the subject, on skin, in the sky, or in shadows that matter. Look at a detail at
   about full resolution before you decide: `render.preview` with a `region` of the subject or
   the shadows and a `long_edge` near the pixel size of that region. Tell the user that you
   turned it on and why.

Do not turn it on in a default retouch, a creative look, or for a whole set "to be safe". Do not
turn it on for a photo at a lower ISO, or when the noise shows only at a zoom that the user will
not see. Film grain of a look (`film_grain`) is a choice of the look, not noise.

Before you turn it on, read `denoise.status`:

- `available` false, or `photo.sensor` `xtrans` or `other`: AI Denoise cannot run for this
  photo. When the user asked for it, tell them why.
- `model.installed` false: when the user asked for it, tell them to download the AI Denoise
  model on Settings > AI Models. Do not install it yourself. Without a request, skip it.

Turn it on with `denoise.set` `{"enabled":true,"note":"agent: AI Denoise, ISO 6400 shadow
noise"}`, then render the same region again and compare. Keep it only when the photo looks
better. A failed run answers `-32007` with `data.ai_denoise_error` (`kind`: `device_too_slow`,
`run_failed`, `model_not_installed`, `sensor_not_supported`) and keeps the switch on: turn it off
at once with `{"enabled":false}` and tell the user the reason. Never leave a photo with AI Denoise
on and an error.

For several photos, turn it on in one photo that meets the rule above, then copy its
`raw_decode` item (`adjustments.copy` with `{"node_id":"develop","item":"raw_decode"}`) and paste
it onto the other photos that meet the rule, not onto the whole set. Thumbnails and contact
sheets do not show AI Denoise; judge it on `render.preview`.

When `export.status` lists a photo with the state `ai_denoise`, its model run failed. Open the
photo, read `photo.error` of `denoise.status`, and tell the user. Turn AI Denoise off and export
again when you turned it on yourself, or when the user agrees.

## Film Print or a LUT

A film look has two tools. Choose by the request:

- **Film Print** (`film.list`, then `editor.set` on `odt`): the request names a film stock that
  `film.list` lists (for example Portra 400, Vision3 500T, Velvia 50, Ektar 100), or asks for a
  print look: a paper print, a cinema print, a slide on a light table, or a lab scan of a
  negative. Film Print simulates the film and the print from their spectral data in the display
  transform. Follow `references/workflows.md` (Make a film print look).
- **A film simulation LUT** (`lut.list`): the request names a LUT or a LUT package, or a stock
  that `film.list` does not list.
- A request for "a film look" with no stock: try Film Print with one or two stocks that suit
  the photo and a LUT, compare the previews, and keep the one that looks best.

Select a film print with `{"method":"film_print","negative":"<id>","print_material":"<id>"}`
from the `editor_value` of `film.list`. The write turns on `film_grain` at 100 when it is 0.
Change the grain, the `film_format`, and `halation` after you look at the preview. Do not apply
a LUT of the same stock on top of Film Print: the film is simulated twice. `film.list` needs
AltRaw 0.3.4 or later.

## Tone curve presets

A newly imported RAW photo has the Cl. Digit tone curve (`cl_digital`, one S curve on the
display transform) with contrast 0. For a different overall tone, list the presets with
`curve.presets` and give the `editor_value` of one to `editor.set` on `curve`: the contrast
shapes for more or less mid-tone contrast, `cl_digital` to return to the default look, `linear`
for the plain display transform. Film Print resets a Cl. Digit curve to Linear by itself.

## LUTs

When the user asks for a LUT, list the LUT library with `lut.list` (`query`,
`category` `film_simulation`, `package`). Give the `editor_value` of the LUT to `editor.set` on
`lut` as is, and add `strength` (0 to 1) for a weaker look. To change only the strength of the
current LUT, write the `lut` value from `editor.get` back with a new `strength`. Do not search
the disk for `.cube` files or read `lut-inventory.json`.

Every LUT is allowed: negative-only LUTs and LUTs with a print stock (`print_option`). Ignore
`display_requirement`; judge each LUT by how the photo looks in the current display transform.
Print LUTs usually give denser skies and more finished color than negative-only LUTs. To choose a
look, apply several candidates to a few different photos of the set, render each with a
different `file_stem`, and compare them side by side. Then fit exposure, highlights, and shadows
to each photo under the chosen LUT.

## All photos

When the user asks to process every photo (of a project, a folder, or a selection):

1. List them with `library.list` (pages of 100; use `offset`) or `library.selection.get`.
2. For one look on many photos, do not write the same fields on each photo with
   `editor.batch_set`. Tune one representative photo, then `adjustments.items`,
   `adjustments.copy` of the nodes you changed (usually the Color Grade; leave out `crop_rotate`
   and `color_temp` unless they suit every photo), and one `adjustments.paste` onto the set.
   `tasks.wait` the `task_id` and read `result` for the failed photos. Each photo gets one
   Version and one commit. See `references/reference/adjustments.md`.
   When the user names a preset or asks for one of their presets, use it in place of a copy:
   `presets.list`, then one `presets.apply` with its `preset_id` onto the set. Save a preset
   (`presets.save`) only when the user asks for one. See `references/reference/presets.md`.
3. Then do the edit loop on the photos that need their own correction. Photos of the same
   scene usually need similar changes: start from the values of the previous photo, then check
   the preview.
4. Report a short list: photo, what changed, and the photos you left unchanged or could not fix.
5. Export only when the user asked for it (`export.run`, then `tasks.wait`, then
   `export.status`).

## Contact sheets: cull and compare many photos

When the user asks you to cull, pick, compare, or rate a set of photos, or to find the sharp or
the best frames, look at them on contact sheets instead of calling `library.thumbnail` once per
photo:

```bash
python "${CLAUDE_SKILL_DIR}/scripts/contact_sheet.py" --session <name> --out-dir <tmp dir> [source] [options]
```

It needs Python 3.9+ with Pillow. Give the full path of `alcedo-cli` that you found with
`--cli <path>`; without it, the script looks on the PATH and then in the AltRaw install
folder. It sends all commands through one `alcedo-cli batch` process, so 600 photos are one
call. Write the sheets to a temporary folder, not next to the user's photos.

- Source: every photo of the root folder by default, or `--ids 12,40,41`, `--ids-file <file>`,
  `--selection` (GUI), `--search <text>`, `--folder <folder_id or path>`.
- Order: `--sort capture_time` (default), `file_name`, `rating`, `element_id`, `camera_model`,
  `lens`, or `input`; add `--descending`.
- Grid: `--columns 6 --rows 5` photos per sheet, `--cell 320` pixels per thumbnail.
- Sharpness: `--detail center` (or `--detail 0.3,0.4`, x and y from 0 to 1) adds a crop at about
  the full image resolution beside each thumbnail. It opens every photo in the editor and is
  much slower; in the GUI session hold control first. Make detail sheets for the candidates
  only, for example the similar frames you must choose between, not for the whole set.

The script prints `{"index": ..., "sheets": [...], "photo_count": ..., "thumbnail_failures": ...}`.
Open each sheet with your image reading tool. Each cell has a large sequence number and the label
`#<seq>  id <element_id>`, the rating, the file name, the capture time, the camera, the lens, and
focal length, aperture, shutter, and ISO; a blank line means the metadata has no value. The
index JSON lists `photos` in sequence order with `seq`, `sheet`, `row`, `column`, `element_id`,
`file_path`, and the metadata. Name photos to the user by file name, and act on them by
`element_id` (for example `library.rate`). Rate or delete only what the user asked for.

Mark the result of a cull with the marks the user sees in the Library:

- Rating (`library.rate`) for quality.
- Color labels (`library.color_label`) for groups that the user names, for example "client
  picks" or "print". Read `library.color_labels` first: it maps the names that the user gave the
  codes to the code keys (`red` ... `gray`). A photo can have several codes.
- The Delete mark (`library.delete_mark`) for rejects. Review them with `library.list` and
  `deleted: true`. The Delete mark never deletes files or photos; `library.delete` is a
  separate step that you run only when the user asks for it explicitly. It deletes no file
  unless you give `mounted_files` `trash`, which moves the files of mounted photos to the
  trash of the operating system: give it only when the user asks you to delete the files.

Each mark command returns a `task_id`; call `tasks.wait` before you read the marks back.

## Measurements (only on request)

Do not measure photos by default; judge them by looking. When the user asks for numbers (for
example the brightness or the color cast of a series), run:

```bash
python "${CLAUDE_SKILL_DIR}/scripts/analyze_preview.py" <preview.png> [--json]
```

It needs Python 3.9+ with numpy and Pillow. It reports L* percentiles and clipping, the color of
the most neutral pixels with a reliability, and the tilt of the strongest straight lines
(counterclockwise positive; add it to `angle_degrees` to level). The numbers describe the image,
not whether it looks good.

## Errors you will meet

| Code | Meaning | What to do |
| --- | --- | --- |
| -32602 | A parameter is wrong; `data.pointer` names it | Fix the value (see the reference page). |
| -32001 | Not ready: no project or no photo open | Open the project or the photo first. A loaded project that is not entered gives `data.path`: call `project.open` with it. |
| -32002 | Rejected now, for example `Adjustments require an interactive image` | Read `state` from `editor.get`; open the photo or wait for loading. |
| -32003 | GUI: no agent control | `control.acquire`. |
| -32004 | GUI: the user stopped the agent | Stop and wait until the user tells you to continue. |
| -32005 | Busy (an import, export, or render runs) | `tasks.wait`, then try again. |
| -32007 | Failed | Read `data.reason`; after a failed editor save, see `references/limits.md`. With `data.ai_denoise_error`, the AI Denoise run of the photo failed: see "AI Denoise: only for real noise". |
