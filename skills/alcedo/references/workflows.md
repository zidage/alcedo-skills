# Workflows

These examples were run on the release build with three sample RAW files. The outputs are real;
long outputs are shortened with `...`. The paths are examples: use your own folders. In
PowerShell and cmd, quote the JSON as [Installation](installation.md#shell-quoting) shows.

## Start a headless session

```bash
alcedo-cli --session trip session start --headless --create D:/Photos,trip
```

```text
session 'trip' started (process 42892, project D:/Photos/trip.alcd)
```

`--session trip` names the session; without it the session is named `default`.
`--create D:/Photos,trip` creates the project `D:/Photos/trip.alcd`; `--project <path>` opens an
existing one. With one live session, every command goes to it. With more, give `--session` or
set `ALCEDO_SESSION`.

## Import a folder and rate photos

Import runs as a task. Wait for it before you list the photos.

```bash
alcedo-cli call library.import '{"folder":"D:/Photos/2026-trip"}'
alcedo-cli call tasks.wait '{"task_id":"import-1"}'
```

```json
{"counts":{"completed":3,"excluded":0,"failed":0,"total":3,"unsupported":0},"kind":"import","message":"Import complete: 3 imported, 0 not selected, 0 unsupported, 0 failed","progress":100,"state":"succeeded","task_id":"import-1"}
```

Import takes RAW files only; other files count as `unsupported`. Add `"recursive":true` for the
subfolders.

```bash
alcedo-cli call library.list '{"sort":"capture_time"}'
```

```json
{"items":[{"color_labels":[],"delete_mark":false,"element_id":1,"file_name":"DSC0027.ARW","image_id":1,"rating":0},{"color_labels":[],"delete_mark":false,"element_id":2,"file_name":"DSC00800.ARW","image_id":2,"rating":0},{"color_labels":[],"delete_mark":false,"element_id":3,"file_name":"DSC06683.dng","image_id":3,"rating":0}],"offset":0,"total":3}
```

Use the `element_id` in the other commands. To rate photos:

```bash
alcedo-cli call library.rate '{"element_ids":[1,3],"rating":4}'
alcedo-cli call tasks.wait '{"idle":true}'
alcedo-cli call library.list '{"sort":"rating","descending":true,"limit":2}'
```

```json
{"rated_count":2,"rating":4,"task_id":"bgtask-1"}
{"items":[{"color_labels":[],"delete_mark":false,"element_id":1,"file_name":"DSC0027.ARW","image_id":1,"rating":4},{"color_labels":[],"delete_mark":false,"element_id":3,"file_name":"DSC06683.dng","image_id":3,"rating":4}],"offset":0,"total":3}
```

## Follow a disk folder (mounted folder)

`library.mount` makes a collection that follows a disk directory: its subdirectories become
collections, and its supported files become photos. AltRaw never writes to the directory.
The command answers after the first scan; give a large directory a larger `timeout_ms`.

```bash
alcedo-cli call library.mount '{"path":"D:/Photos/2026 Japan","timeout_ms":600000}'
alcedo-cli call library.list '{"folder_id":42}'
```

The application scans the directory again when it changes. To have the result now, call
`library.sync`. A renamed or moved file keeps its photo and its edits; a deleted file makes its
photo missing (`missing` in the scan, `missing_count` in `library.mounts`). `library.unmount`
keeps the photos as ordinary photos.

```bash
alcedo-cli call library.sync '{"mount_id":1}'
alcedo-cli call library.mounts
```

After a change on the disk, `library.mounts.wait_idle` answers when the automatic scans have
ended. When the directory moved, `library.mount.locate` binds the mount to the new location.
`library.mount.locate_photo` gives one missing photo its file again, and
`library.mount.remove_missing` removes the missing photos of a mount from the project. For the
photos that are not in a mounted folder, see
[`project.maintenance.scan`](reference/project.md#projectmaintenancescan).

```bash
alcedo-cli call library.mounts.wait_idle '{"timeout_ms":600000}'
alcedo-cli call library.mount.locate '{"mount_id":1,"path":"E:/Photos/2026 Japan"}'
alcedo-cli call library.mounts '{"with_ids":true}'
alcedo-cli call library.mount.remove_missing '{"mount_id":1}'
```


## Cull many photos with contact sheets

To look at a whole set of photos (cull, pick the best of similar frames, find the sharp ones),
the script
[`contact_sheet.py`](https://github.com/zidage/alcedo-skills/blob/main/skills/alcedo/scripts/contact_sheet.py)
of the alcedo skill draws contact sheets. It needs Python 3.9 with Pillow. It sends all its
commands through one `alcedo-cli batch` process: `library.info` for the labels and
`library.thumbnails` for the pictures, so 600 photos take one script call.

```bash
python contact_sheet.py --session trip --out-dir D:/Temp/trip-sheets
```

```json
{"index": "D:\\Temp\\trip-sheets\\contact_sheet.json", "sheets": ["D:\\Temp\\trip-sheets\\contact_sheet_001.jpg", "D:\\Temp\\trip-sheets\\contact_sheet_002.jpg"], "photo_count": 41, "thumbnail_failures": 0}
```

Each cell shows the sequence number in a large badge, then `#<seq>  id <element_id>` and the
rating, the file name, the capture time, the camera, the lens, and the focal length, aperture,
shutter, and ISO. A value that the metadata does not have is left blank. The index
`contact_sheet.json` maps each sequence number to its sheet, row, column, and cell box, and to the
`element_id` and `file_path` of the photo. Use the element ids with `library.rate` and the other
commands:

```bash
alcedo-cli call library.rate '{"element_ids":[12,15,40],"rating":4}'
```

### Mark picks and rejects

Use color labels for the groups that the user names and the Delete mark for rejects. Read the
names of the codes first: the user may have renamed `red` to "Client picks".

```bash
alcedo-cli call library.color_labels
alcedo-cli call library.color_label '{"element_ids":[12,15,40],"code":"red","on":true}'
alcedo-cli call library.delete_mark '{"element_ids":[13,14],"on":true}'
alcedo-cli call tasks.wait '{"idle":true}'
alcedo-cli call library.list '{"deleted":true}'
alcedo-cli call library.list '{"color_label":"red"}'
```

The Delete mark changes nothing on disk and keeps the photos in the project; the user reviews
them in the Library under By Custom Label > Deleted. `library.delete` removes photos from the
project only when the user asks for that step.

The source is every photo of the root folder unless you give `--ids`, `--ids-file`,
`--selection`, `--search <text>`, or `--folder <id or path>`. The photos are in capture time
order (`--sort`, `--descending`). The grid is 6 by 5 cells of 320 pixels (`--columns`, `--rows`,
`--cell`). `--detail center` (or `--detail x,y`) adds a crop at about the full image resolution
beside each thumbnail for a sharpness check; it opens every photo in the editor and takes much
longer than the thumbnails.

## Edit a photo: preview, look, adjust

The editor edits one photo at a time. Each change is a commit in the history of the active
Version, and the editor saves it.

1. Open the photo and read the values that you want to change:

   ```bash
   alcedo-cli call editor.open '{"element_id":1}'
   alcedo-cli call editor.get '{"fields":["exposure","color_temp","crop_rotate"]}'
   ```

   ```json
   {"element_id":1,"head_commit":null,"image_id":1,"state":"Interactive","values":{"color_temp":{"kelvin":5121.59033203125,"mode":"as_shot","tint":14.783473014831543},"crop_rotate":{"angle_degrees":0,"aspect_height":1,"aspect_preset":"free","aspect_width":1,"height":1,"width":1,"x":0,"y":0},"exposure":1.5}}
   ```

   A photo without edits has the default look: exposure +1.5 and saturation 15.

2. Render a preview. It is the display-referred image that the user sees.

   ```bash
   alcedo-cli call render.preview '{"out_dir":"D:/Photos/previews","compare":"none","long_edge":1024,"file_stem":"step0"}'
   ```

   ```json
   {"current":{"height":1024,"path":"D:/Photos/previews/step0_current.png","width":682}}
   ```

3. Look at the preview and decide what to change: for example the brightness, the white
   balance, or a tilted horizon. An agent with image input opens the PNG file and looks at it.
   [Editor fields](reference/editor_fields.md) tells what each field does, for example which
   direction of `kelvin` makes the image warmer and which sign of `angle_degrees` turns it
   clockwise.

4. Change the values. `editor.batch_set` makes one commit per change; `note` marks them in the
   history.

   ```bash
   alcedo-cli call editor.batch_set '{"changes":[{"field":"exposure","value":1.7},{"field":"color_temp","value":{"kelvin":5400}}],"note":"agent: exposure and white balance"}'
   ```

   ```json
   {"applied":2,"head_commit":"7060ad9cfd466e5caa51a66f8c0750af","values":{"color_temp":{"kelvin":5400,"mode":"custom","tint":14.783473014831543},"exposure":1.7000000476837158}}
   ```

   A write with `kelvin` or `tint` sets the `color_temp` mode to `custom`.

5. Render a new preview, look again, and repeat until the photo looks right. Small steps are
   easier to judge than one large jump.

To compare with the photo as imported, render with `"compare":"root"`: it also writes
`<file_stem>_root.png`. To look at a detail, give `region` (`x`, `y`, `w`, `h` in 0 to 1 of the
cropped image).

### Measure a preview (optional)

When you want numbers, for example to compare the brightness of a series, the script
[`analyze_preview.py`](https://github.com/zidage/alcedo-skills/blob/main/skills/alcedo/scripts/analyze_preview.py)
of the alcedo skill measures a preview. It needs Python 3.9 with numpy and Pillow. It reports the
L* percentiles and clipping, the color of the most neutral pixels, and the tilt of the strongest
straight lines (counterclockwise positive: add it to `angle_degrees` to level the photo):

```bash
python analyze_preview.py D:/Photos/previews/step0_current.png
```

```text
Tone:
  L* p1/p5/p50/p95/p99: 12.7 / 20.0 / 47.3 / 94.9 / 95.6  (key: normal)
  clipped highlights 0.00%, clipped shadows 0.00%
  suggested exposure change +0.18 EV
Color:
  nearly grey pixels: a* -0.72, b* -2.44 -> cast: neutral (reliability high)
  mean chroma 24.6, very saturated 1.16%
Tilt:
  -4.0 degrees from vertical lines (counterclockwise positive), confidence 0.4 (55870 edge pixels)
  horizontal lines +0.4 (prominence 1.39), vertical lines -4.0 (prominence 2.09)
  To level the photo, add the tilt to crop_rotate.angle_degrees.
```

The numbers describe the image; they do not say whether it looks good. A dark night photo or a
warm sunset can be right as it is.


## History, undo, and redo

```bash
alcedo-cli call editor.history
```

```json
{"can_redo":false,"can_undo":true,"commits":[{"author":"agent","commit_hash":"7060ad9cfd466e5caa51a66f8c0750af","field":"color_temp","note":"agent: exposure and white balance","operation_kind":"set_parameter","parent_hash":"44d3248d83b60e187fe9373d59f9e186","position":"current"},{"author":"agent","commit_hash":"44d3248d83b60e187fe9373d59f9e186","field":"exposure","note":"agent: exposure and white balance","operation_kind":"set_parameter","parent_hash":null,"position":"applied"}],"head_commit":"7060ad9cfd466e5caa51a66f8c0750af","version_id":"3fdfa0facee012d4f8f233b6a9bea1f0"}
```

The newest commit is first. `editor.undo` moves the head back one commit; `editor.redo` moves it
forward:

```bash
alcedo-cli call editor.undo
alcedo-cli call editor.redo
```

```json
{"can_redo":true,"can_undo":true,"head_commit":"44d3248d83b60e187fe9373d59f9e186"}
{"can_redo":false,"can_undo":true,"head_commit":"7060ad9cfd466e5caa51a66f8c0750af"}
```

A new edit after an undo removes the commits after the head.

## Try alternatives with Versions

A photo has one or more Versions; each has its own history. Edit the active Version for normal
work. Use Versions to keep alternatives.

- `versions.branch` copies the edits up to a commit (default: the head) into a new Version:

  ```bash
  alcedo-cli call versions.branch '{"name":"Exposure only","from_commit":"44d3248d83b60e187fe9373d59f9e186"}'
  ```

  ```json
  {"head_commit":"44d3248d83b60e187fe9373d59f9e186","name":"Exposure only","version_id":"370bfb1620bfbcc0b57417f0cdaee650"}
  ```

- `versions.create` starts a new Version at the photo as imported, with no edits:

  ```bash
  alcedo-cli call versions.create '{"name":"Warm"}'
  ```

  ```json
  {"head_commit":null,"name":"Warm","version_id":"2384b25e60ee5642099b6773b67c256f"}
  ```

- `versions.list` lists them; `versions.checkout` makes one active (the id is a string):

  ```bash
  alcedo-cli call versions.checkout '{"version_id":"3fdfa0facee012d4f8f233b6a9bea1f0"}'
  ```

  ```json
  {"head_commit":"7060ad9cfd466e5caa51a66f8c0750af","name":"Default","version_id":"3fdfa0facee012d4f8f233b6a9bea1f0"}
  ```

## Compare with a Color Grade hidden

Hide a Color Grade to see the photo without it, then show it again. Each change is one history
commit, and the Color Grade keeps its parameters and Masks.

```bash
alcedo-cli call nodes.list
alcedo-cli call nodes.set_visibility '{"node_id":"grade.primary","visible":false}'
alcedo-cli call render.preview '{"out_dir":"D:/Photos/previews","file_stem":"without_grade"}'
alcedo-cli call nodes.set_visibility '{"node_id":"grade.primary","visible":true}'
```

```json
{"color_grades":[{"backbone_index":0,"deletion_protected":false,"detached":false,"hidden":false,"mask_count":0,"name":"Color Grade 1","node_id":"grade.primary"}]}
{"backbone_index":0,"deletion_protected":false,"detached":false,"hidden":true,"mask_count":0,"name":"Color Grade 1","node_id":"grade.primary"}
```

`nodes.list` also lists the detached Color Grades (`"detached":true`) after the Color Grades on
the image path.

## Export

Close the editor first, so that the last edits are committed, then export. Export runs as a
task.

```bash
alcedo-cli call editor.close
alcedo-cli call export.run '{"element_ids":[1,2,3],"out_dir":"D:/Photos/export","format":"JPEG","quality":90,"long_edge":2048}'
alcedo-cli call tasks.wait '{"idle":true}'
alcedo-cli call export.status
```

```json
{"queued":3,"skipped":0,"task_id":"export-1"}
{"idle":true}
{"counts":{"completed":3,"failed":0,"skipped":0,"succeeded":3,"total":3},"error_summary":"","in_flight":false,"items":[{"element_id":1,"image_id":1,"state":"succeeded"},...],"message":"Export complete. Written 3/3 image(s), failed 0.","queue":[],"task_id":"export-1"}
```

The files are `D:/Photos/export/DSC0027.jpg` and so on. A 16-bit TIFF with ZIP compression, in
a subfolder, with a file name pattern:

```bash
alcedo-cli call export.run '{"element_ids":[1],"out_dir":"D:/Photos/export","subfolder":"tiff","format":"TIFF","bit_depth":16,"tiff_compression":"ZIP","file_name_pattern":"{source}-16bit"}'
```

This writes `D:/Photos/export/tiff/DSC0027-16bit.tif`. `export.options` lists the formats and
their bit depths, and the [export reference](reference/export.md) every option.

## Search

```bash
alcedo-cli call search.query '{"text":"sony","limit":5}'
```

```json
{"has_more":false,"limit":5,"matches":[{"camera_model":"ILCE-7M3","capture_date":"2022-09-18","element_id":1,"file_name":"DSC0027.ARW","image_id":1,"lens":"FE 28mm F2","rating":4},...],"offset":0,"route":"traditional","total":3}
```

The search looks at the file name, the camera, the lens, and the other metadata, and at the AI
descriptions when the project has them.

## Apply a LUT

Find the LUT in the LUT library, then give its `editor_value` to `editor.set`:

```bash
alcedo-cli --json call lut.list '{"query":"vision3 250d","category":"film_simulation"}'
alcedo-cli --json call editor.set '{"field":"lut","value":<editor_value of the LUT>,"note":"agent: film look"}'
```

Any LUT is allowed, also one with a print stock. `display_requirement` names the output transform
that the LUT was made for (for example ACES 2.0 SDR 100 nits); it is information, not a rule.
Render a preview after the write and judge the look as you see it. To remove the LUT, set `lut`
to `{}`. Do not search the disk for `.cube` files or read `lut-inventory.json`:
`lut.list` gives the references that stay valid when the library moves or a package is updated.

## Make a film print look

Use Film Print when the user names a film stock that `film.list` has, or asks for a print look
(a paper print, a cinema print, a slide, a lab scan). It simulates the film from its spectral
data in the display transform. For a named LUT package, or a stock that `film.list` does not
have, use a LUT ([Apply a LUT](#apply-a-lut)).

1. Find the film and the print material:

   ```bash
   alcedo-cli --json call film.list '{"list":"negative","query":"portra 400"}'
   alcedo-cli --json call film.list '{"list":"print","query":"2383"}'
   ```

   A colour reversal film (`"list":"reversal"`, for example Velvia 50) has no print material.
   Print material `negative_scan` scans the negative in place of a print.

2. Select them in one `odt` write with `"method": "film_print"` and the two `editor_value`
   properties:

   ```bash
   alcedo-cli --json call editor.set '{"field":"odt","value":{"method":"film_print","negative":"kodak_portra_400","print_material":"kodak_2383"},"note":"agent: Portra 400 on Vision 2383"}'
   ```

   The write also turns on `film_grain` at 100 when it was 0: the result lists `odt` and
   `film_grain` in `values`, and the history has two commits.

3. Read the values back and look at the result:

   ```bash
   alcedo-cli --json call editor.get '{"fields":["odt","film_grain","film_format"]}'
   alcedo-cli --json call render.preview '{"out_dir":"<tmp dir>","compare":"none","long_edge":1024,"file_stem":"p<element_id>-film"}'
   ```

   Open the PNG and judge the look. Fit `exposure` and the tone fields to the film: a film print
   has its own tone curve, so the photo often needs a different exposure than with ALDRT.

4. Finish the look when the preview asks for it:
   - `film_format`: `{"film_format":"16mm"}` for coarser grain and more halation, `70mm` for a
     cleaner image.
   - `film_grain`: 0 to 200; 100 is the grain of the datasheet.
   - `odt` `halation` (0 to 8, 1 is standard) for the red glow around bright lights, and
     `light_spread` for the sharpness.
   - `odt` `scene_light` for the cast of a light, for example `tungsten` on a daylight film.
   - For Negative Scan: the scan settings (`auto`, `scan_exposure_stops`, `scan_contrast`,
     `cyan`, `magenta`, `yellow`, `black`) and the scanner (`scanner_red_nm`,
     `scanner_green_nm`, `scanner_blue_nm`, `scanner_width_nm`, `scanner_light`).

   Write these with `editor.set` on `odt` (the photo has method Film Print now, so a partial value
   is enough) or with one `editor.batch_set`. Render a new preview after each change.

To go back to the default display transform, write `{"method":"aldrt"}` to `odt`; it sets
`film_grain` to 0. `adjustments.items` names the selection in the Display Transform item, for
example `Film Print, Kodak Portra 400, Kodak Vision 2383`.

## Apply one look to many photos

Tune one photo, then copy its adjustments and paste them onto the other photos with one call.
Each photo gets one new Version with one commit, not one commit per field.

1. Tune the source photo with the edit loop (`editor.open`, `editor.set`, `render.preview`).

2. List what can be copied, and choose the nodes or items that make the look:

   ```bash
   alcedo-cli --json call adjustments.items '{"element_id":1}'
   ```

   For a Mixer graph, check `support.whole_graph_paste` and follow the
   [whole-graph example](reference/adjustments.md#adjustmentscopy). It includes crop and
   white balance. The item selection below requires `support.serial_items`.
   The Color Grade node (`grade.primary`) holds the tone and color adjustments. The Develop
   node holds `crop_rotate` and `color_temp`, which usually suit only the source photo.

3. Copy:

   ```bash
   alcedo-cli --json call adjustments.copy '{"element_id":1,"items":[{"node_id":"grade.primary"}]}'
   ```

   The result has `package_id` (for example `package-1`) and the copied items.

4. Paste onto the set and wait for the background task:

   ```bash
   alcedo-cli --json call adjustments.paste '{"package_id":"package-1","element_ids":[2],"note":"agent: look of photo 1"}'
   alcedo-cli --json call tasks.wait '{"task_id":"bgtask-2"}'
   ```

   ```json
   {"kind":"adjustmentPaste","message":"Adjustments pasted.","progress":-1,"result":{"applied_count":1,"applied_ids":[2],"failure_count":0,"failures":[]},"state":"succeeded","task_id":"bgtask-2","title":"Pasting adjustments"}
   ```

   `task_id` comes from the paste result. `result.failures` names each photo that failed and why. In the GUI session, a paste without
   `element_ids` uses the photos selected in the library.

5. Render previews of a few pasted photos and fix the photos that need their own exposure or
   white balance with the edit loop.

## Remove noise with AI Denoise

Use AI Denoise when the user asks for noise reduction, or on your own only for a high ISO photo
whose noise clearly hurts the picture (`SKILL.md`, "AI Denoise: only for real noise").

1. Read the ISO and check that AI Denoise can run:

   ```bash
   alcedo-cli --json call library.info '{"element_ids":[12]}'
   alcedo-cli --json call editor.open '{"element_id":12}'
   alcedo-cli --json call denoise.status
   ```

   `available` true, `model.installed` true, and `photo.sensor` `bayer` are needed.

2. Look at a detail at about full resolution, for example the shadows of the lower left
   quarter of a 6000 x 4000 photo (1500 x 1000 pixels):

   ```bash
   alcedo-cli --json call render.preview '{"out_dir":"D:/tmp/previews","compare":"none","long_edge":1500,"file_stem":"p12-noise-before","region":{"x":0,"y":0.5,"w":0.25,"h":0.25}}'
   ```

3. When the noise clearly hurts the picture, turn AI Denoise on and look at the same region:

   ```bash
   alcedo-cli --json call denoise.set '{"enabled":true,"note":"agent: AI Denoise, ISO 6400 shadow noise"}'
   alcedo-cli --json call render.preview '{"out_dir":"D:/tmp/previews","compare":"none","long_edge":1500,"file_stem":"p12-noise-after","region":{"x":0,"y":0.5,"w":0.25,"h":0.25}}'
   ```

   Keep it when the detail looks cleaner and natural; otherwise `editor.undo`.

4. When `denoise.set` answers `-32007` with `data.ai_denoise_error`, turn it off and tell the
   user the `kind`:

   ```bash
   alcedo-cli --json call denoise.set '{"enabled":false,"note":"agent: AI Denoise failed, device_too_slow"}'
   ```

5. For other high ISO photos of the same scene with the same noise, copy the `raw_decode` item
   and paste it onto them (see "Apply one look to many photos"):

   ```bash
   alcedo-cli --json call adjustments.copy '{"element_id":12,"items":[{"node_id":"develop","item":"raw_decode"}]}'
   alcedo-cli --json call adjustments.paste '{"package_id":"package-1","element_ids":[13,14],"note":"agent: AI Denoise, ISO 6400"}'
   alcedo-cli --json call tasks.wait '{"task_id":"bgtask-2"}'
   ```

## Apply a preset

When the user names one of their presets, apply it in place of a copy:

1. Find its id:

   ```bash
   alcedo-cli --json call presets.list '{}'
   ```

2. Apply it onto the set and wait for the background task:

   ```bash
   alcedo-cli --json call presets.apply '{"preset_id":"Evening.alcpreset","element_ids":[2,3],"note":"agent: Evening preset"}'
   alcedo-cli --json call tasks.wait '{"task_id":"bgtask-4"}'
   ```

   Each photo gets one new Version named after the preset. `file` in place of `preset_id`
   applies a `.alcpreset` file from anywhere one time.

3. Render previews of a few photos and fix the photos that need their own exposure or white
   balance with the edit loop.

When the user asks for a preset of a look, save the Version with `presets.save`
(`references/reference/presets.md`).

## Retouch every photo

Do the edit loop for each photo of `library.list`. A Bash example that opens each photo and
writes a preview; the agent then looks at each preview and sets the values:

```bash
for id in $(alcedo-cli --json call library.list | python -c "import sys,json; print(' '.join(str(i['element_id']) for i in json.load(sys.stdin)['items']))"); do
  alcedo-cli call editor.open "{\"element_id\":$id}"
  alcedo-cli call render.preview "{\"out_dir\":\"D:/Photos/previews\",\"compare\":\"none\",\"long_edge\":1024,\"file_stem\":\"photo-$id\"}"
done
alcedo-cli call editor.close
```

`library.list` returns 100 photos by default (`limit`, at most 1000); use `offset` for the next
page. `editor.open` of the next photo saves the photo that is open.

## Stop the session

```bash
alcedo-cli call tasks.wait '{"idle":true}'
alcedo-cli session stop
```

```text
session 'trip' stopped
```

`session stop` saves the project before the process exits.

## Edit in the AltRaw window

The AltRaw window serves the session `gui` (see
[The GUI session setting](installation.md#the-gui-session-setting)). The user and the agent take turns:

1. The agent takes control. The window shows an **Agent** task:

   ```bash
   alcedo-cli --session gui call control.acquire '{"holder_name":"claude-code"}'
   ```

   ```json
   {"held":true,"holder_name":"claude-code","revoked_by_user":false}
   ```

2. The agent edits the photo that the user selected (`library.selection.get`) with the same
   commands as above. The user sees each change in the window.

3. The user can click **Stop** at any time. The next agent command fails with `-32004`: stop,
   tell the user, and end your turn. Nothing in the window gives control back. When the user
   tells you to continue, call `control.acquire` again and go on.

4. The agent gives control back when it is done:

   ```bash
   alcedo-cli --session gui call control.release
   ```

Do not call `session stop` on the `gui` session: it closes the application.

## Light a face on one Grade

Use a photo with the full uncropped frame and no rotation or flip for this example.
Run the commands in Bash with `jq`. Set `CLI` to the executable and `SESSION` to the open session.
In a GUI session, acquire control first. Choose a new output folder in a writable location.

```bash
set -euo pipefail
call() { "$CLI" --session "$SESSION" --json call "$@"; }
out=$(mktemp -d)
preview=$(jq -nc --arg dir "$out" '{out_dir:$dir,long_edge:1200,compare:"none",file_stem:"portrait"}')
call render.preview "$preview" | jq .current
```

Open the returned PNG at its actual size. Suppose it is 800 by 1200 pixels.
The face center is at (360, 420). Divide by the width and height to get (0.45, 0.35).
For radii of 96 and 128 pixels, divide both by 800 to get 0.12 and 0.16.
Use the measured values for your photo. Exclude any viewer borders.
For a region on an unrotated, uncropped photo, map normalized preview coordinates (u, v)
to (region.x + u × region.w, region.y + v × region.h). For a transformed view, first reverse
the crop, rotation and flips into the uncropped reference. Stop if the mapping is uncertain.

Find the input edge of the display transform. Insert a clean serial Grade so the mask affects only the new exposure.

```bash
graph=$(call nodes.graph)
edge=$(jq -ce '. as $g | .nodes[] | select(.type=="alcedo.node.drt") | .node_id as $id |
  $g.edges[] | select(.to_node==$id and .to_port=="image")' <<<"$graph")
grade=$(call nodes.insert "$(jq -nc --argjson edge "$edge" '{action:"serial",edge:$edge}')" | jq -er .node_id)
mask=$(call masks.add "$(jq -nc --arg g "$grade" '{node_id:$g,kind:"radial",geometry:{
  center:{x:0.45,y:0.35},radius_x:0.12,radius_y:0.16,rotation:0,inner_feather:0.02,outer_feather:0.03}}')" | jq -er .mask_id)
call render.preview "$(jq -c --arg g "$grade" --arg m "$mask" '.file_stem="face" |
  .mask={node_id:$g,mask_id:$m,mode:"overlay"}' <<<"$preview")" | jq .current
```

Open the overlay. Check that the red area covers the face and fades before the background.
If needed, correct the complete geometry with `masks.update` and inspect a new overlay.
Read the current exposure. Increase it by 0.4 EV only if the face needs more light.

```bash
read_grade=$(jq -nc --arg g "$grade" '{node_id:$g,fields:["exposure"]}')
ev=$(call editor.get "$read_grade" | jq -er .values.exposure)
call editor.set "$(jq -nc --arg g "$grade" --argjson ev "$ev" '{node_id:$g,field:"exposure",value:($ev+0.4),note:"Light the face"}')"
call editor.get "$read_grade"
call masks.list "$(jq -nc --arg g "$grade" '{node_id:$g}')"
call render.preview "$(jq -c '.file_stem="result"' <<<"$preview")" | jq .current
```

Compare the result with the first PNG. Check the face and an unmasked area.
If a reply is lost, [check the saved change](reference/nodes.md#recover-a-write) before continuing.

## Adjust a lower slope on a parallel branch

Start with a fresh, open photo and one global Grade before DRT. Use an uncropped, unrotated image.
Set `CLI` and `SESSION` as in the portrait example. Use Bash and `jq`. Acquire control for a GUI session.

Insert a serial Grade first so both branches receive the global adjustments.
[Compare the two graphs](reference/nodes.md#nodesinsert). Read the new edge before the second insertion.

```bash
set -euo pipefail
call() { "$CLI" --session "$SESSION" --json call "$@"; }
display_edge() {
  call nodes.graph | jq -ce '. as $g | .nodes[] | select(.type=="alcedo.node.drt") | .node_id as $id |
    $g.edges[] | select(.to_node==$id and .to_port=="image")'
}
edge=$(display_edge)
serial=$(call nodes.insert "$(jq -nc --argjson e "$edge" '{action:"serial",edge:$e}')" | jq -er .node_id)
edge=$(display_edge)
jq -e --arg id "$serial" '.from_node==$id' <<<"$edge"
grade=$(call nodes.insert "$(jq -nc --argjson e "$edge" '{action:"parallel",edge:$e}')" | jq -er .node_id)
call nodes.graph | jq .edges
```

Start at the lower point for full coverage. The upper point has zero coverage.
Use the same Grade and mask IDs for both previews.

```bash
out=$(mktemp -d)
mask=$(call masks.add "$(jq -nc --arg g "$grade" '{node_id:$g,kind:"linear_gradient",
  geometry:{start:{x:0.5,y:0.735},end:{x:0.5,y:0.460}}}')" | jq -er .mask_id)
for mode in mask overlay; do
  call render.preview "$(jq -nc --arg dir "$out" --arg g "$grade" --arg m "$mask" --arg mode "$mode" '
    {out_dir:$dir,file_stem:$mode,long_edge:1200,compare:"none",mask:{node_id:$g,mask_id:$m,mode:$mode}}')" | jq .current
done
```

Check for white below the ramp and black above it. The red overlay must cover the lower slope.
Use one history entry for Exposure and Shadows on this branch.

```bash
call editor.batch_set "$(jq -nc --arg g "$grade" '{node_id:$g,grouped:true,
  changes:[{field:"exposure",value:0.5},{field:"shadows",value:20}],note:"Light the lower slope"}')"
call editor.get "$(jq -nc --arg g "$grade" '{node_id:$g,fields:["exposure","shadows"]}')"
call editor.history | jq .head_commit
```
