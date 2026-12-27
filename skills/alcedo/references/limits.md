# Known limits

Behavior to know about in AltRaw 0.3.3 (protocol version 1), and the open work.

## Installation

- **The 0.3.2 packages do not contain `alcedo-cli`.** The packages of 0.3.3 and later have it
  beside the AltRaw program. With 0.3.2, ask the user to update AltRaw, or build
  `alcedo-cli` from source (target `alcedo-cli`) and give `--host-binary` to `session start`
  (see [Installation](installation.md#where-the-programs-are)).
- **`alcedo-cli` is not on `PATH`.** The installers do not change `PATH`. Call `alcedo-cli` by
  its full path (see [Installation](installation.md#find-alcedo-cli)).
- **No switch in the settings page** for the GUI session. Change `automation/serverEnabled` in the
  settings store (see [Installation](installation.md#the-gui-session-setting)).

## Library

- **Import takes RAW files only.** JPEG, PNG, TIFF, and other files count as `unsupported`.
- **`library.thumbnail` shows committed edits, through a cache.** A thumbnail made just after an
  edit can show the earlier edits. Use `render.preview` for the open photo.
- **One Paste at a time.** `adjustments.paste` fails with `-32005` while another Paste or an
  editor save runs.
- **Paste replaces the look, it does not add to it.** The new Version starts at the photo as
  imported, so the earlier edits of the photo are not in it (they stay in the earlier Version).
  A photo where the package changes nothing fails with a message in the task `result`.
- **Packages last for the session.** `adjustments.copy` keeps a package until the session ends.

## Editor

- **One photo at a time.** `editor.open` saves and replaces the open photo. `project.save` and
  `editor.close` also close the editor image.
- **A failed editor save blocks the editor.** After a failed save the editor state is
  `RetainedImageFailure`: edits fail with `-32002`, and `editor.close` and `project.close` fail
  with `-32007` ("Resolve the failed editor save before closing the editor"). No command recovers
  from it; in a headless session, stop the session process (`session stop`, or end the process)
  and start again. The project keeps the edits of the last successful save.
- **`editor.batch_set` is not atomic.** When a change fails, the changes before it stay (see
  [editor.batch_set](reference/editor.md#editorbatch_set)).
- **Local adjustments depend on the build.** Check `session.describe` for [mask commands](reference/masks.md). Brush strokes require Brush support. AI masks can receive field edits but cannot be created by these commands.
- **Rotation shrinks the crop.** The editor keeps the rotated crop inside the image, so after a
  rotation the crop rectangle is smaller than you sent. Read the returned value.

## Render and export

- **One image job at a time.** `render.preview` answers `-32005` while the editor renders another
  image job, for example an open comparison in the GUI. Try again after it ends.
- **One export at a time.** A second `export.run` answers `-32005` until the first export ends.
- **AI Denoise at full size only.** The model runs in the editor, `render.preview`, and the
  export. `library.thumbnail`, `library.thumbnails`, and contact sheets show the photo without
  it. The first render of a photo with AI Denoise takes longer (the model runs; on macOS a new
  photo size also prepares the model for the Neural Engine).
- **AI Denoise devices.** Windows needs a Direct3D 12 GPU, macOS the Neural Engine of Apple
  silicon. A device that is too slow gets `device_too_slow` until AltRaw restarts.

## GUI session

- **The user can stop the agent at any time.** Every command that changes state can fail with
  `-32004`. An agent must stop and wait until the user tells it to continue; it must not call
  `control.acquire` or retry on its own.
- **`session stop` on the `gui` session closes the application.**
- **No test runs random command sequences** against a session yet
  ([#330](https://github.com/zidage/AltRaw/issues/330)).

## Protocol

- **No MCP server.** Agents call `alcedo-cli` from a shell.
- **Local only.** The socket accepts connections from the same OS user on the same computer.
- **Ids are 32-bit.** An element id or folder id is an integer from 0 to 4294967295 (photos start
  at 1). A larger id is a `-32602` error whose `data.pointer` names the id, such as
  `/element_ids/0`.
