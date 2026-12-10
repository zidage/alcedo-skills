# Project commands

A project is one packed file (`.alcd`). A session has at most one project open. The headless
host opens or creates its project at start; these commands switch it.

## `project.create`

<!-- BEGIN GENERATED: project.create -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Creates a packed project named 'name' in 'folder' and enters it. A loaded project closes first and is saved. The response arrives when the new project is loaded.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `folder` | string | yes |  | An existing folder. |
| `name` | string | yes |  | The project name. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `entered` | boolean | yes |  |
| `name` | string | yes |  |
| `path` | string | yes |  |
| `photo_count` | integer | yes |  |
<!-- END GENERATED: project.create -->

**Errors**

- `-32602` `/folder`: the folder does not exist.
- `-32602` `/name`: `the project name is empty`.
- `-32005`: another project switch is queued.

**Example**

```bash
alcedo-cli --json call project.create '{"folder":"D:/Photos/newproject","name":"second"}'
```

```json
{"entered":true,"name":"second","path":"D:/Photos/newproject/second.alcd","photo_count":0}
```

## `project.open`

<!-- BEGIN GENERATED: project.open -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Opens the packed project at 'path' and enters it. A loaded project closes first and is saved. The response arrives when the project is loaded.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `path` | string | yes |  | The .alcd project file. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `entered` | boolean | yes |  |
| `name` | string | yes |  |
| `path` | string | yes |  |
| `photo_count` | integer | yes |  |
<!-- END GENERATED: project.open -->

**Errors**

- `-32602` `/path`: the project file does not exist.
- `-32007`: the project cannot be loaded; `data.reason` tells why.

**Example**

```bash
alcedo-cli --json call project.open '{"path":"D:/Photos/demo.alcd"}'
```

```json
{"entered":true,"name":"demo","path":"D:/Photos/demo.alcd","photo_count":3}
```

## `project.save`

<!-- BEGIN GENERATED: project.save -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Saves and packs the loaded project. Like File > Save Project, it first closes the editor image with its changes.

**Parameters**

No parameters other than `timeout_ms`.

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `path` | string | yes |  |
<!-- END GENERATED: project.save -->

`project.save` closes the open editor image. Call `editor.open` again to go on editing.

**Errors**

- `-32001`: `No project is loaded.`
- `-32007`: the save failed.

**Example**

```bash
alcedo-cli --json call project.save
```

```json
{"path":"D:/Photos/demo.alcd"}
```

## `project.close`

<!-- BEGIN GENERATED: project.close -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Closes the editor image and the loaded project. With persist (the default), both are saved first; without it, the changes since the last save are discarded. The response arrives when no project is loaded.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `persist` | boolean | no | `true` | Save the editor image and the project first. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `closed` | boolean | yes |  |
<!-- END GENERATED: project.close -->

**Errors**

- `-32007`: the editor cannot close its image, for example after a failed editor save.

**Example**

```bash
alcedo-cli --json call project.close
```

```json
{"closed":true}
```

## Project Maintenance

Project Maintenance finds the photos of a project whose source file is missing or that the
project has two times, and removes the photos that you select. It does the work of the Project
Maintenance window. It reads only the photos that are not in a mounted folder; for a mounted
folder, use [`library.mount.remove_missing`](library.md#librarymountremove_missing).

The sequence is: `project.maintenance.scan`, then read all pages with
`project.maintenance.findings`, then `project.maintenance.remove_selected` with the ids that
have `removable: true`. A removal never deletes a file on the disk.

The three commands return the same object:

- `state`: `ready` (no scan), `review` (a scan is complete), `complete` (a removal is complete),
  or, during the work or after a failure, `scanning`, `canceled`, `preparing`, `applying`,
  `reopening`, `restoring`, `failed`, `conflict`, `recovery`.
- `message`: the status text of the window, for example `2 findings. Select entries to remove.`
- `findings`: one page of at most 100 findings, and `matching_count`, the number of findings
  that agree with the filter and the search.
- `removed_count`, `retained_count`, and `backup_path`: the result of the last removal;
  `retained_count` is the number of photos that the project has after it.

Each finding has these fields:

| Field | Meaning |
| --- | --- |
| `entryId` | The element id of the photo. An image without a photo in the library has 0. |
| `sourcePath` | The source file. |
| `rating` | The rating of the photo. |
| `editingWork` | The number of commits and Versions as text, for example `0 commits; 1 Versions`. |
| `findingKind` | The kind of the finding; see the table below. |
| `reason` | The reason, and one more line for each thing that protects the photo, for example `Rated entry`. |
| `retainedId` | For kind 0, the element id of the photo that stays; `null` for the other kinds. |
| `removable` | `true` when `project.maintenance.remove_selected` accepts the id. |
| `selected` | The check box of the Project Maintenance window. |

| `findingKind` | Meaning | Can be `removable` |
| --- | --- | --- |
| 0 | Duplicate: two or more photos have the same source file, and the file is the same as at the import. | yes, but not the photo of `retainedId` |
| 1 | Missing source: the file does not exist on a volume that is available. | yes |
| 2 | Source problem: the file cannot be read. | no |
| 3 | Project problem: the references or the history of the photo need a check. | no |
| 4 | The source file changed after the import. | no |
| 5 | The history of the source file cannot be verified, or another photo of the same file needs a check. | no |

A photo with work on it is protected, for example a photo with a rating, a color label, a delete
mark, a stored edit, or a second Version: it is not `removable`, and `reason` tells why. The photo that the editor has open is
protected also; call `editor.close` before the scan.

## `project.maintenance.scan`

<!-- BEGIN GENERATED: project.maintenance.scan -->
Changes state: no.

Scans ordinary photos in the loaded project. Returns the first bounded findings page after completion.

**Parameters**

No parameters other than `timeout_ms`.

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `backup_path` | string | yes |  |
| `findings` | array of object | yes | at most 100 items. |
| `findings[].editingWork` | string | yes |  |
| `findings[].entryId` | integer | yes |  |
| `findings[].findingKind` | integer | yes |  |
| `findings[].rating` | integer | yes |  |
| `findings[].reason` | string | yes |  |
| `findings[].removable` | boolean | yes |  |
| `findings[].retainedId` | integer or null | yes |  |
| `findings[].selected` | boolean | yes |  |
| `findings[].sourcePath` | string | yes |  |
| `matching_count` | integer | yes |  |
| `message` | string | yes |  |
| `page` | integer | yes |  |
| `removed_count` | integer | yes |  |
| `retained_count` | integer | yes |  |
| `state` | string | yes |  |
<!-- END GENERATED: project.maintenance.scan -->

The scan is a background task of the kind `maintenanceScan`, and the command waits for it. A new
scan discards the findings of the scan before it. A change of the project (open, close, or a
completed removal) discards them also.

**Errors**

- `-32001`: no project is open.
- `-32005`: `Maintenance scan cannot start now.` A scan or a removal is in work.
- `-32007`: the scan failed or was canceled; the message tells why.

**Example**

```bash
alcedo-cli --json call project.maintenance.scan
```

```json
{"backup_path":"","findings":[{"editingWork":"0 commits; 1 Versions","entryId":2,"findingKind":1,"rating":0,"reason":"Source file does not exist on an available volume","removable":true,"retainedId":null,"selected":false,"sourcePath":"D:/Photos/shoot/IMG_0002.jpg"},{"editingWork":"0 commits; 1 Versions","entryId":3,"findingKind":1,"rating":4,"reason":"Source file does not exist on an available volume\nRated entry","removable":false,"retainedId":null,"selected":false,"sourcePath":"D:/Photos/shoot/IMG_0003.tif"}],"matching_count":2,"message":"2 findings. Select entries to remove.","page":0,"removed_count":0,"retained_count":0,"state":"review"}
```

Without findings, `message` is `No duplicate or invalid entries found`.

## `project.maintenance.findings`

<!-- BEGIN GENERATED: project.maintenance.findings -->
Changes state: no.

Reads a bounded review page. Filters never change the explicit selected IDs.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `filter` | integer | no |  | -1 to 5. |
| `page` | integer | no |  | at least 0. |
| `search` | string | no |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `backup_path` | string | yes |  |
| `findings` | array of object | yes | at most 100 items. |
| `findings[].editingWork` | string | yes |  |
| `findings[].entryId` | integer | yes |  |
| `findings[].findingKind` | integer | yes |  |
| `findings[].rating` | integer | yes |  |
| `findings[].reason` | string | yes |  |
| `findings[].removable` | boolean | yes |  |
| `findings[].retainedId` | integer or null | yes |  |
| `findings[].selected` | boolean | yes |  |
| `findings[].sourcePath` | string | yes |  |
| `matching_count` | integer | yes |  |
| `message` | string | yes |  |
| `page` | integer | yes |  |
| `removed_count` | integer | yes |  |
| `retained_count` | integer | yes |  |
| `state` | string | yes |  |
<!-- END GENERATED: project.maintenance.findings -->

`page` starts at 0, and a page has at most 100 findings: read the pages until you have
`matching_count` findings. `filter` is a `findingKind` (0 to 5); -1, the default, gives all
kinds. `search` keeps the findings whose source path, reason, or element id contains the text;
letter case is ignored in the path and the reason. Before a scan, the command returns no
findings and the state `ready`.

**Errors**

- `-32602` `/page`: `Maintenance findings page does not exist.`
- `-32602` `/filter`: the value is not -1 to 5.
- `-32005`: `Maintenance is running.` A scan or a removal is in work.

**Example**

```bash
alcedo-cli --json call project.maintenance.findings '{"filter":1,"search":"IMG_0002"}'
```

```json
{"backup_path":"","findings":[{"editingWork":"0 commits; 1 Versions","entryId":2,"findingKind":1,"rating":0,"reason":"Source file does not exist on an available volume","removable":true,"retainedId":null,"selected":false,"sourcePath":"D:/Photos/shoot/IMG_0002.jpg"}],"matching_count":1,"message":"2 findings. Select entries to remove.","page":0,"removed_count":0,"retained_count":0,"state":"review"}
```

## `project.maintenance.remove_selected`

<!-- BEGIN GENERATED: project.maintenance.remove_selected -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Removes only explicit reviewed pristine entry IDs after verified backup. Preserves sources and protected work. Completes after package reopening or reports the recovery error.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `backup_directory` | string | no |  |  |
| `element_ids` | array of integer | yes |  | at least 1 item(s); each item at least 1. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `backup_path` | string | yes |  |
| `findings` | array of object | yes | at most 100 items. |
| `findings[].editingWork` | string | yes |  |
| `findings[].entryId` | integer | yes |  |
| `findings[].findingKind` | integer | yes |  |
| `findings[].rating` | integer | yes |  |
| `findings[].reason` | string | yes |  |
| `findings[].removable` | boolean | yes |  |
| `findings[].retainedId` | integer or null | yes |  |
| `findings[].selected` | boolean | yes |  |
| `findings[].sourcePath` | string | yes |  |
| `matching_count` | integer | yes |  |
| `message` | string | yes |  |
| `page` | integer | yes |  |
| `removed_count` | integer | yes |  |
| `retained_count` | integer | yes |  |
| `state` | string | yes |  |
<!-- END GENERATED: project.maintenance.remove_selected -->

`element_ids` are `entryId` values of the last scan that have `removable: true`. The command
removes these photos from the project; the source files stay on the disk. It does these steps
and answers after the last one:

1. It waits for the other background tasks, stops the mount scans, and saves and closes the
   editor image.
2. It saves the project and writes a copy of the project file,
   `<name>.backup-before-maintenance-<date>-<n>.alcd`, into `backup_directory`. Without
   `backup_directory`, the copy is beside the project file. `backup_path` of the result is its
   path.
3. It examines each photo again (the source file must still be missing, or the duplicate must
   still be the same file), removes the photos, and opens the project again.

When a step fails after the project file changed, the command puts the copy back, opens it, and
answers `-32007`. The findings are discarded after a removal: scan again before the next one.

**Errors**

- `-32001`: no project is open.
- `-32002`: `Selected entry is repeated, protected, or absent from the scan`: an id is two times
  in the list, is not `removable`, or is not a finding of the last scan. Nothing is removed.
- `-32002`: `A completed scan and explicit IDs are required`: no scan is complete for this
  project.
- `-32007`: the removal failed; the message tells why and whether the copy was put back. When the
  project file changed on the disk during the work, the message says to call `project.close`
  with `persist` false and then `project.open`.

**Example**

```bash
alcedo-cli --json call project.maintenance.remove_selected '{"element_ids":[2],"backup_directory":"D:/Photos/backup"}'
```

```json
{"backup_path":"D:/Photos/backup\\demo.backup-before-maintenance-2026-12-10-1.alcd","findings":[],"matching_count":0,"message":"Removed 1 project entries. Retained 2 entries.","page":0,"removed_count":1,"retained_count":2,"state":"complete"}
```
