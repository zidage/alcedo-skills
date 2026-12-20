# Library commands

## `library.import`

<!-- BEGIN GENERATED: library.import -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Imports the files 'paths', or the supported files of 'folder' (with its subfolders when 'recursive', the default), into the folder 'folder_id' of the open project, or into the current folder without it. Returns a task id for tasks.wait as soon as the import starts. A mounted target folder answers -32002 (rejected) with data.error 'mounted_folder_structure_is_read_only': a mounted folder takes its files from its disk directory. A 'folder_id' that no folder has answers -32002 with data.error 'unknown_folder'.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `folder` | string | no |  | A folder to import. |
| `folder_id` | integer | no |  | 0 to 4294967295. The library folder of the photos, from library.folders; the current folder by default. |
| `paths` | array of string | no |  | at least 1 item(s). Files to import. |
| `recursive` | boolean | no | `true` | Include the subfolders of 'folder'. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `task_id` | string | yes |  |
<!-- END GENERATED: library.import -->

Give `folder` or `paths`. Wait for the task before you list the photos: `tasks.wait` with the
`task_id`, or with `idle: true`. `folder_id` (from `library.folders` or
`library.folder.create`) imports into that folder; without it the photos go into the current
folder, which is the root folder in a headless session.

**Errors**

- `-32602`: `give exactly one of paths and folder`.
- `-32602` `/folder` or `/paths/<n>`: the folder or file does not exist.
- `-32002` with `data.error` `unknown_folder`: no folder of the project has the `folder_id`.
- `-32002` with `data.error` `mounted_folder_structure_is_read_only`: the target folder is a
  mounted folder.
- `-32001`: `No project is open.`
- `-32005`: `An import is already running.` Wait with `tasks.wait`, then try again.

**Example**

```bash
alcedo-cli --json call library.import '{"folder":"D:/Photos/2026-trip"}'
alcedo-cli --json call tasks.wait '{"task_id":"import-1"}'
```

```json
{"task_id":"import-1"}
{"counts":{"completed":1,"excluded":0,"failed":0,"total":1,"unsupported":0},"kind":"import","message":"Import complete: 1 imported, 0 not selected, 0 unsupported, 0 failed","progress":100,"state":"succeeded","task_id":"import-1"}
```

## `library.folders`

<!-- BEGIN GENERATED: library.folders -->
Changes state: no.

Returns the folder tree of the open project as a list, parents before children. The root folder is first.

**Parameters**

No parameters other than `timeout_ms`.

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `folders` | array | yes |  |
<!-- END GENERATED: library.folders -->

**Errors**

- `-32001`: no project is loaded.

**Example**

```bash
alcedo-cli --json call library.folders
```

```json
{"folders":[{"depth":0,"folder_id":0,"name":"","parent_id":0,"path":"/"}]}
```

## `library.folder.create`

<!-- BEGIN GENERATED: library.folder.create -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Creates a folder named 'name' in the folder 'parent_id' (0 is the root) and returns it as library.folders lists it. The name is trimmed; the result holds the stored name. A refusal answers -32002 (rejected) with data.error: 'invalid_folder_name' (empty after the trim, '.', '..', or a name with '/', '\', or a control character), 'folder_name_taken' (a sibling folder has the name), 'unknown_folder' (no folder has the id), 'root_folder_cannot_change', 'move_into_own_subtree', or 'mounted_folder_structure_is_read_only'. An import or export that runs answers -32005 (busy).

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `name` | string | yes |  |  |
| `parent_id` | integer | yes |  | 0 to 4294967295. A folder id from library.folders. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `folder_id` | integer | yes |  |
| `name` | string | yes |  |
| `parent_id` | integer | yes |  |
| `path` | string | yes |  |
<!-- END GENERATED: library.folder.create -->

A folder is a collection of the library tree. It is not a directory on the disk. The name is
trimmed. Two child folders of one parent have different names; the same name under another
parent is accepted. A name is compared as it is: names that differ only in case or in Unicode
normalization are different names.

**Folder errors**

The four folder commands answer with these errors:

| Code | `data.error` | Cause |
| --- | --- | --- |
| `-32002` | `invalid_folder_name` | The trimmed name is empty, `.`, or `..`, or it holds `/`, `\`, or a control character (U+0000 to U+001F, U+007F). |
| `-32002` | `folder_name_taken` | A child folder of the parent (or of the new parent of a move) has the name. |
| `-32002` | `unknown_folder` | No folder of the project has the id, for example a deleted folder or a photo id. |
| `-32002` | `root_folder_cannot_change` | A rename, move, or delete of the root folder (`folder_id` 0). |
| `-32002` | `move_into_own_subtree` | The new parent of a move is the folder itself or one of its descendants. |
| `-32002` | `mounted_folder_structure_is_read_only` | The folder, the parent, or the new parent is a mounted folder. Its tree follows its disk directory. |
| `-32602` | | An id is not an integer from 0 to 4294967295; `data.pointer` names the parameter. |
| `-32005` | | An import or an export runs. Wait for it (`tasks.wait {"idle": true}`), then send the command again. |
| `-32001` | | No project is open, or the project loads. |

A refused command changes nothing.

**Example**

```bash
alcedo-cli --json call library.folder.create '{"parent_id":0,"name":"Trip"}'
alcedo-cli --json call library.folder.create '{"parent_id":42,"name":" Day 1 "}'
```

```json
{"folder_id":42,"parent_id":0,"name":"Trip","path":"/Trip"}
{"folder_id":43,"parent_id":42,"name":"Day 1","path":"/Trip/Day 1"}
```

## `library.folder.rename`

<!-- BEGIN GENERATED: library.folder.rename -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Renames the folder 'folder_id' to 'name' and returns it. The folder keeps its id, its child folders, and its photos. The name is trimmed; a rename to the current name changes nothing. A refusal answers -32002 (rejected) with data.error: 'invalid_folder_name' (empty after the trim, '.', '..', or a name with '/', '\', or a control character), 'folder_name_taken' (a sibling folder has the name), 'unknown_folder' (no folder has the id), 'root_folder_cannot_change', 'move_into_own_subtree', or 'mounted_folder_structure_is_read_only'. An import or export that runs answers -32005 (busy).

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `folder_id` | integer | yes |  | 0 to 4294967295. A folder id from library.folders. |
| `name` | string | yes |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `folder_id` | integer | yes |  |
| `name` | string | yes |  |
| `parent_id` | integer | yes |  |
| `path` | string | yes |  |
<!-- END GENERATED: library.folder.rename -->

The folder keeps its id, its child folders, and its photos. The name rules and the errors are
the ones of `library.folder.create`.

**Example**

```bash
alcedo-cli --json call library.folder.rename '{"folder_id":43,"name":"Day One"}'
```

```json
{"folder_id":43,"parent_id":42,"name":"Day One","path":"/Trip/Day One"}
```

## `library.folder.move`

<!-- BEGIN GENERATED: library.folder.move -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Moves the folder 'folder_id' into the folder 'parent_id' (0 is the root) and returns it. The folder keeps its id, its name, its child folders, and its photos. A move to the current parent changes nothing. A refusal answers -32002 (rejected) with data.error: 'invalid_folder_name' (empty after the trim, '.', '..', or a name with '/', '\', or a control character), 'folder_name_taken' (a sibling folder has the name), 'unknown_folder' (no folder has the id), 'root_folder_cannot_change', 'move_into_own_subtree', or 'mounted_folder_structure_is_read_only'. An import or export that runs answers -32005 (busy).

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `folder_id` | integer | yes |  | 0 to 4294967295. A folder id from library.folders. |
| `parent_id` | integer | yes |  | 0 to 4294967295. The new parent folder. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `folder_id` | integer | yes |  |
| `name` | string | yes |  |
| `parent_id` | integer | yes |  |
| `path` | string | yes |  |
<!-- END GENERATED: library.folder.move -->

`parent_id` 0 moves the folder to the top level. The folder keeps its id, its name, its child
folders, and its photos. The errors are the ones of `library.folder.create`.

**Example**

```bash
alcedo-cli --json call library.folder.move '{"folder_id":43,"parent_id":0}'
```

```json
{"folder_id":43,"parent_id":0,"name":"Day One","path":"/Day One"}
```

## `library.folder.delete`

<!-- BEGIN GENERATED: library.folder.delete -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Deletes the folder 'folder_id' and its child folders. The photos stay in the project. A refusal answers -32002 (rejected) with data.error: 'invalid_folder_name' (empty after the trim, '.', '..', or a name with '/', '\', or a control character), 'folder_name_taken' (a sibling folder has the name), 'unknown_folder' (no folder has the id), 'root_folder_cannot_change', 'move_into_own_subtree', or 'mounted_folder_structure_is_read_only'. An import or export that runs answers -32005 (busy).

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `folder_id` | integer | yes |  | 0 to 4294967295. A folder id from library.folders. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `deleted` | boolean | yes |  |
| `folder_id` | integer | yes |  |
<!-- END GENERATED: library.folder.delete -->

The command deletes the folder and its child folders. The photos stay in the project and in the
other folders that hold them. The errors are the ones of `library.folder.create`.

**Example**

```bash
alcedo-cli --json call library.folder.delete '{"folder_id":42}'
```

```json
{"folder_id":42,"deleted":true}
```

## `library.link`

<!-- BEGIN GENERATED: library.link -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Adds the photos 'element_ids' to the folder 'folder_id', as the Add to menu does. A photo can be in several folders; it stays in the others. 'linked_ids' lists the added photos, 'already_linked_ids' the photos that the folder already held, and 'failed_ids' the photos that the link could not add. A refusal answers -32002 (rejected) with data.error 'unknown_folder', 'root_folder_cannot_change' (every photo is in the root), or 'mounted_folder_structure_is_read_only'. An unknown photo id answers -32602 with data.unknown_ids.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `element_ids` | array of integer | yes |  | at least 1 item(s); each item at least 1. |
| `folder_id` | integer | yes |  | 0 to 4294967295. A folder id from library.folders. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `already_linked_ids` | array | yes |  |
| `failed_ids` | array | yes |  |
| `linked_ids` | array | yes |  |
<!-- END GENERATED: library.link -->

`library.link` adds photos of the project to a folder, as the Add to menu of the Library does.
A photo can be in several folders. To remove a photo from one folder, use `library.delete` with
`scope` `album` and the `folder_id` of the folder.

| Field | Photos |
| --- | --- |
| `linked_ids` | Added to the folder. |
| `already_linked_ids` | The folder already held them; nothing changed for them. |
| `failed_ids` | Not added for another reason. |

**Errors**

- `-32602` `/element_ids`: unknown photo ids; `data.unknown_ids` lists them. Nothing changes.
- `-32002` with `data.error`:
  - `unknown_folder`: no folder of the project has the id.
  - `root_folder_cannot_change`: `folder_id` is 0. Every photo of the project is in the root
    folder.
  - `mounted_folder_structure_is_read_only`: the folder is a mounted folder.
- `-32007`: no photo was added, for example after a storage failure.

**Example**

```bash
alcedo-cli --json call library.link '{"element_ids":[3,8],"folder_id":42}'
```

Photo 3 was already in the folder:

```json
{"linked_ids":[8],"already_linked_ids":[3],"failed_ids":[]}
```

## `library.list`

<!-- BEGIN GENERATED: library.list -->
Changes state: no.

Returns one page of the photos of a folder (the root folder by default) in the order of 'sort', then by element id. 'color_label' keeps the photos with that code and 'deleted' the photos with (true) or without (false) the Delete mark. 'camera', 'lens', 'capture_date', 'rating', 'import_date', and 'label' keep the photos of that library.stats bucket. Together the parameters keep the photos that match all of them. 'total' is the photo count of the folder that matches.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `camera` | string | no |  | Only photos of this library.stats camera bucket; '(unknown)' is the bucket without a camera model. |
| `capture_date` | string | no |  | Only photos of this library.stats capture_date bucket (YYYY-MM-DD); the empty text is the bucket without a capture date. |
| `color_label` | `red` \| `orange` \| `yellow` \| `green` \| `blue` \| `purple` \| `gray` | no |  | Only photos with this code. |
| `deleted` | boolean | no |  | Only photos with (true) or without (false) the Delete mark. |
| `descending` | boolean | no | `false` |  |
| `folder_id` | integer | no |  | 0 to 4294967295. A folder id from library.folders. |
| `import_date` | string | no |  | Only photos of this library.stats import_date bucket (YYYY-MM-DD in 'time_zone'); the empty text is the bucket without an import time. Needs 'time_zone'. |
| `label` | string | no |  | Only photos of this library.stats label bucket: a semantic label key of the active model. |
| `lens` | string | no |  | Only photos of this library.stats lens bucket; '(unknown)' is the bucket without a lens. |
| `limit` | integer | no | `100` | 1 to 1000. |
| `offset` | integer | no | `0` | at least 0. |
| `rating` | string | no |  | Only photos of this library.stats rating bucket; a text that is not a number is the bucket without a rating. |
| `sort` | `none` \| `capture_time` \| `import_time` \| `camera_model` \| `lens` \| `rating` \| `labels` \| `edit_time` | no | `"none"` |  |
| `time_zone` | string | no |  | The IANA time zone of the import days: 'import_date' and the import_date buckets of library.stats need it. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `items` | array of object | yes |  |
| `items[].color_labels` | array of `red` \| `orange` \| `yellow` \| `green` \| `blue` \| `purple` \| `gray` | yes | The color label codes of the photo in code order. |
| `items[].delete_mark` | boolean | yes | The Delete mark. The mark changes nothing on disk. |
| `items[].element_id` | integer | yes |  |
| `items[].file_name` | string | yes |  |
| `items[].image_id` | integer | yes |  |
| `items[].rating` | integer | yes |  |
| `offset` | integer | yes |  |
| `total` | integer | yes |  |
<!-- END GENERATED: library.list -->

An unknown `folder_id` gives an empty page. To read all photos, repeat with `offset` until
`offset` + the item count reaches `total`.

Each item carries the marks of the photo: `rating`, `color_labels` (the code keys in code order,
see `library.color_labels`), and `delete_mark`. `color_label` keeps the photos with one code;
`deleted: true` keeps the photos with the Delete mark and `deleted: false` the photos without
it.

`camera`, `lens`, `capture_date`, `rating`, `import_date`, and `label` keep the photos of one
`library.stats` bucket: pass the `label` of the bucket as `library.stats` returns it. The
filter is the one of the Library statistics bar, so a bucket label selects `count` photos.
`import_date` needs `time_zone`, the IANA zone of the import days. All filter parameters
together keep the photos that match each of them. `total` counts the photos that match.

**Errors**

- `-32602` `/color_label`: an unknown code key. Keys are lower case: `red`, `orange`, `yellow`,
  `green`, `blue`, `purple`, `gray`.
- `-32602`: `import_date` without `time_zone`, or an `import_date` that is not a
  `YYYY-MM-DD` day.
- `-32001`: no project is loaded.

**Example**

```bash
alcedo-cli --json call library.list '{"limit":10}'
alcedo-cli --json call library.list '{"deleted":true}'
alcedo-cli --json call library.list '{"camera":"ILCE-7M3","limit":10}'
```

```json
{"items":[{"color_labels":[],"delete_mark":false,"element_id":1,"file_name":"DSC0027.ARW","image_id":1,"rating":0},{"color_labels":["red","blue"],"delete_mark":false,"element_id":2,"file_name":"DSC00800.ARW","image_id":2,"rating":0},{"color_labels":[],"delete_mark":true,"element_id":3,"file_name":"DSC06683.dng","image_id":3,"rating":0}],"offset":0,"total":3}
{"items":[{"color_labels":[],"delete_mark":true,"element_id":3,"file_name":"DSC06683.dng","image_id":3,"rating":0}],"offset":0,"total":1}
{"items":[{"color_labels":[],"delete_mark":false,"element_id":1,"file_name":"DSC0135.ARW","image_id":1,"rating":0}],"offset":0,"total":1}
```

## `library.stats`

<!-- BEGIN GENERATED: library.stats -->
Changes state: no.

Returns the statistics of the photos of a folder (the root folder by default) that the Library statistics bar shows: the photos of each capture_date, camera, lens, label, and rating bucket, of each color label code, and with the Delete mark. With 'time_zone' it also returns the import_date buckets. The filter parameters are the ones of library.list. A bucket label selects its photos in the bucket parameter of library.list and library.stats.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `camera` | string | no |  | Only photos of this library.stats camera bucket; '(unknown)' is the bucket without a camera model. |
| `capture_date` | string | no |  | Only photos of this library.stats capture_date bucket (YYYY-MM-DD); the empty text is the bucket without a capture date. |
| `color_label` | `red` \| `orange` \| `yellow` \| `green` \| `blue` \| `purple` \| `gray` | no |  | Only photos with this code. |
| `deleted` | boolean | no |  | Only photos with (true) or without (false) the Delete mark. |
| `folder_id` | integer | no |  | 0 to 4294967295. A folder id from library.folders. |
| `import_date` | string | no |  | Only photos of this library.stats import_date bucket (YYYY-MM-DD in 'time_zone'); the empty text is the bucket without an import time. Needs 'time_zone'. |
| `label` | string | no |  | Only photos of this library.stats label bucket: a semantic label key of the active model. |
| `lens` | string | no |  | Only photos of this library.stats lens bucket; '(unknown)' is the bucket without a lens. |
| `rating` | string | no |  | Only photos of this library.stats rating bucket; a text that is not a number is the bucket without a rating. |
| `time_zone` | string | no |  | The IANA time zone of the import days: 'import_date' and the import_date buckets of library.stats need it. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `camera` | array of object | yes | Camera models; '(unknown)' is the photos without a camera model. |
| `camera[].count` | integer | yes |  |
| `camera[].label` | string | yes |  |
| `capture_date` | array of object | yes | Capture days (YYYY-MM-DD); the empty label is the photos without a capture date. |
| `capture_date[].count` | integer | yes |  |
| `capture_date[].label` | string | yes |  |
| `color_labels` | array of object | yes | The photos of each color label code, in code order. |
| `color_labels[].code` | `red` \| `orange` \| `yellow` \| `green` \| `blue` \| `purple` \| `gray` | yes |  |
| `color_labels[].count` | integer | yes |  |
| `delete_mark` | integer | yes | The photos with the Delete mark. |
| `import_date` | array of object | no | Import days (YYYY-MM-DD) in 'time_zone'; only with 'time_zone'. |
| `import_date[].count` | integer | yes |  |
| `import_date[].label` | string | yes |  |
| `label` | array of object | yes | Semantic label keys of the active model. |
| `label[].count` | integer | yes |  |
| `label[].label` | string | yes |  |
| `lens` | array of object | yes | Lenses; '(unknown)' is the photos without a lens. |
| `lens[].count` | integer | yes |  |
| `lens[].label` | string | yes |  |
| `rating` | array of object | yes | Ratings. |
| `rating[].count` | integer | yes |  |
| `rating[].label` | string | yes |  |
| `total` | integer | yes | The photos of the folder that match. |
<!-- END GENERATED: library.stats -->

Each dimension lists its buckets in the order of the statistics bar, each with its `label` and
its photo `count`. A `label` selects the photos of its bucket in the parameter of the same name
of `library.list` and `library.stats`. `(unknown)` is the camera or lens bucket of the photos
without that value; the empty `label` is the capture day or import day bucket of the photos
without that value. `label` holds the semantic label keys of the active model of the project.
`color_labels` lists the seven codes in code order. The filter parameters are the ones of
`library.list`; `total` and every bucket count the photos that match them.

**Errors**

- `-32602`: `import_date` without `time_zone`, or an `import_date` that is not a
  `YYYY-MM-DD` day.
- `-32007`: a `time_zone` that the database does not know.
- `-32001`: no project is loaded.

**Example**

```bash
alcedo-cli --json call library.stats '{"time_zone":"America/New_York"}'
```

```json
{"camera":[{"count":1,"label":"ILCE-7M3"}],"capture_date":[{"count":1,"label":"2022-09-18"}],"color_labels":[{"code":"red","count":0},{"code":"orange","count":0},{"code":"yellow","count":0},{"code":"green","count":0},{"code":"blue","count":0},{"code":"purple","count":0},{"code":"gray","count":0}],"delete_mark":0,"import_date":[{"count":1,"label":"2026-10-04"}],"label":[],"lens":[{"count":1,"label":"FE 28mm F2"}],"rating":[{"count":1,"label":"0"}],"total":1}
```

## `library.thumbnail`

<!-- BEGIN GENERATED: library.thumbnail -->
Changes state: no.

Renders the library thumbnail of a photo and writes it as a PNG file whose long edge is 'long_edge'. 'out' must end in .png and must not exist: the command creates a new file and does not replace an existing one.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `element_id` | integer | yes |  | 1 to 4294967295. |
| `long_edge` | integer | no | `512` | 16 to 2048. |
| `out` | string | yes |  | The new PNG file; it must not exist. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `height` | integer | yes |  |
| `path` | string | yes |  |
| `width` | integer | yes |  |
<!-- END GENERATED: library.thumbnail -->

The thumbnail shows the committed edits of the photo. Edits of the open editor image show after
the editor commits them (`editor.close`, `project.save`). The library keeps a thumbnail cache,
so a thumbnail made just after an edit can still show the earlier edits. To see the current
edits of the open photo, use `render.preview`.

**Errors**

- `-32602` `/element_id`: unknown element id.
- `-32602` `/out`: the path does not end in `.png`, or a file, folder, or link has the path. The
  command does not replace it and renders nothing. Give a new path.
- `-32007`: the render or the PNG write failed. The command removes the file that it created.

**Example**

```bash
alcedo-cli --json call library.thumbnail '{"element_id":2,"out":"D:/Photos/thumbs/DSC00800.png","long_edge":256}'
```

```json
{"height":171,"path":"D:/Photos/thumbs/DSC00800.png","width":256}
```

## `library.thumbnails`

<!-- BEGIN GENERATED: library.thumbnails -->
Changes state: no.

Renders the library thumbnails of 'element_ids' and writes each as the PNG file <element_id>.png in 'out_dir', with the long edge 'long_edge'. Answers when every thumbnail is written or has failed: each item has 'path', 'width', and 'height', or 'error'. A file that exists is not replaced; its item has 'error'.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `element_ids` | array of integer | yes |  | 1 to 1000 items; each item at least 1. |
| `long_edge` | integer | no | `512` | 16 to 2048. |
| `out_dir` | string | yes |  | Folder of the PNG files. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `failed_count` | integer | yes |  |
| `items` | array of object | yes |  |
| `items[].element_id` | integer | yes |  |
| `items[].error` | string | no |  |
| `items[].height` | integer | no |  |
| `items[].path` | string | no |  |
| `items[].width` | integer | no |  |
| `written_count` | integer | yes |  |
<!-- END GENERATED: library.thumbnails -->

The thumbnails of many photos in one command, for example for a contact sheet. The files are
named by the element id and show the committed edits, as `library.thumbnail` does. Several
thumbnails render at the same time; the answer comes when the last one is written or has
failed. A photo whose thumbnail fails has `error` in its item and does not fail the command.
Give a `timeout_ms` that fits the number of photos: a thumbnail that is not in the cache needs
a RAW decode.

**Errors**

- `-32602` `/element_ids`: unknown ids (`data.unknown_ids` lists them; nothing is written), or
  more than 1000 ids.
- `-32602` `/out_dir`: the folder cannot be created.
- `-32001`: no project is loaded.
- `-32006`: the thumbnails did not finish within `timeout_ms`. The files written so far stay.

A file `<element_id>.png` that exists in `out_dir` is not replaced: only the item of that photo
has `error`, and the other items continue. Use a new folder, or remove the old files first.

**Example**

```bash
alcedo-cli --json call library.thumbnails '{"element_ids":[2,6],"out_dir":"D:/Photos/thumbs","long_edge":256}'
```

```json
{"failed_count":0,"items":[{"element_id":2,"height":256,"path":"D:/Photos/thumbs/2.png","width":171},{"element_id":6,"height":256,"path":"D:/Photos/thumbs/6.png","width":171}],"written_count":2}
```

## `library.info`

<!-- BEGIN GENERATED: library.info -->
Changes state: no.

Returns the source file, the marks (rating, color_labels, delete_mark), and the capture values of 'element_ids', in that order. The capture values come from the metadata that the import read: capture_time, camera_make, camera_model, lens, focal_mm, aperture, shutter, shutter_seconds, iso, width, and height. A value that the metadata does not have is left out of the item.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `element_ids` | array of integer | yes |  | 1 to 1000 items; each item at least 1. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `items` | array of object | yes |  |
| `items[].aperture` | number | no | The f-number. |
| `items[].camera_make` | string | no |  |
| `items[].camera_model` | string | no |  |
| `items[].capture_time` | string | no | YYYY-MM-DD HH:MM:SS by the camera clock. |
| `items[].color_labels` | array of `red` \| `orange` \| `yellow` \| `green` \| `blue` \| `purple` \| `gray` | yes | The color label codes of the photo in code order. |
| `items[].delete_mark` | boolean | yes | The Delete mark. The mark changes nothing on disk. |
| `items[].element_id` | integer | yes |  |
| `items[].file_name` | string | yes |  |
| `items[].file_path` | string | no | The source file of the photo. |
| `items[].focal_mm` | number | no | The real focal length in mm. |
| `items[].height` | integer | no |  |
| `items[].image_id` | integer | yes |  |
| `items[].iso` | integer | no |  |
| `items[].lens` | string | no |  |
| `items[].metadata_error` | string | no | Why the metadata cannot be read; the item then has only the library columns. |
| `items[].rating` | integer | yes |  |
| `items[].shutter` | string | no | The exposure time, for example 1/250s. |
| `items[].shutter_seconds` | number | no |  |
| `items[].width` | integer | no | The image width in pixels. |
<!-- END GENERATED: library.info -->

The source file and the capture values of photos, for a contact sheet label or to tell similar
photos apart. The values come from the metadata that the import read; a camera or a file that
does not record a value leaves it out of the item. `capture_time` is the camera clock without a
time zone. `width` and `height` are the size of the image as the metadata gives it. The command
gives no focus point: each camera maker records it in its own way.

When the metadata of a photo cannot be read, its item has only the library fields and
`metadata_error`. The library fields are `element_id`, `image_id`, `file_name`, and the marks
`rating`, `color_labels`, and `delete_mark` (see `library.color_label` and
`library.delete_mark`).

**Errors**

- `-32602` `/element_ids`: unknown ids (`data.unknown_ids` lists them), or more than 1000 ids.
- `-32001`: no project is loaded.

**Example**

```bash
alcedo-cli --json call library.info '{"element_ids":[2,6]}'
```

```json
{"items":[{"aperture":2,"camera_make":"Sony","camera_model":"ILCE-7M3","capture_time":"2022-09-18 21:36:18","color_labels":["red"],"delete_mark":false,"element_id":2,"file_name":"DSC0027.ARW","file_path":"D:/Photos/2022-canada/DSC0027.ARW","focal_mm":28,"height":6024,"image_id":2,"iso":80,"lens":"FE 28mm F2","rating":0,"shutter":"1/1000s","shutter_seconds":0.001,"width":4024},{"aperture":6.3,"camera_make":"Sony","camera_model":"Sony ILCE-1","capture_time":"2023-10-22 21:08:01","color_labels":[],"delete_mark":true,"element_id":6,"file_name":"DSC06683.dng","file_path":"D:/Photos/2023-yosemite/DSC06683.dng","focal_mm":50,"height":8672,"image_id":6,"iso":200,"lens":"FE 20-70mm F4 G","rating":0,"shutter":"1/800s","shutter_seconds":0.00125,"width":5784}]}
```

For many photos at once, see the contact sheet script in the skill (`scripts/contact_sheet.py`).

## `library.rate`

<!-- BEGIN GENERATED: library.rate -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Sets the star rating (0 to 5) of 'element_ids'. One photo is rated at once and the result holds 'applied_count'. Several photos use the batch save, and the result holds the 'task_id' of the save task.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `element_ids` | array of integer | yes |  | at least 1 item(s); each item at least 1. |
| `rating` | integer | yes |  | 0 to 5. |

**Result**

The schema lists no fields; see the description and the example.
<!-- END GENERATED: library.rate -->

**Errors**

- `-32602` `/element_ids`: unknown ids; `data.unknown_ids` lists them. Nothing is rated.
- `-32602` `/rating`: the rating is not 0 to 5.

**Example**

```bash
alcedo-cli --json call library.rate '{"element_ids":[3],"rating":2}'
alcedo-cli --json call library.rate '{"element_ids":[1,2],"rating":4}'
```

```json
{"applied_count":1,"rating":2}
{"rated_count":2,"rating":4,"task_id":"bgtask-2"}
```

## `library.color_label`

<!-- BEGIN GENERATED: library.color_label -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Sets ('on': true) or clears ('on': false) one color label code on every photo of 'element_ids'. The other codes of each photo stay. The batch save runs as a task: the result holds its 'task_id' for tasks.wait. A batch while another mark batch saves, or a photo that a running delete holds, is rejected.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `code` | `red` \| `orange` \| `yellow` \| `green` \| `blue` \| `purple` \| `gray` | yes |  | The color label code. |
| `element_ids` | array of integer | yes |  | at least 1 item(s); each item at least 1. |
| `on` | boolean | yes |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `code` | string | yes |  |
| `marked_count` | integer | yes |  |
| `on` | boolean | yes |  |
| `task_id` | string | yes |  |
<!-- END GENERATED: library.color_label -->

A photo can have any number of the seven color label codes. The command adds (`on: true`) or
removes (`on: false`) one code on every photo and keeps the other codes of each photo. The
project stores the codes only; the name of a code (`library.color_labels`) is a setting of
the computer. The Library shows the new codes at once; wait for the `task_id` before you read
them back with `library.list` or `library.info`.

**Errors**

- `-32602` `/code`: an unknown code key. Keys are lower case.
- `-32602` `/element_ids`: unknown ids; `data.unknown_ids` lists them. Nothing changes.
- `-32002`: another mark batch (color label or Delete mark) is still saving, or a running delete
  holds one of the photos. `data.reason` names it, for example `Image marks are still being
  saved.` Wait for the earlier task and try again. Nothing changes.

**Example**

```bash
alcedo-cli --json call library.color_label '{"element_ids":[2,5],"code":"red","on":true}'
alcedo-cli --json call tasks.wait '{"task_id":"bgtask-3"}'
```

```json
{"code":"red","marked_count":2,"on":true,"task_id":"bgtask-3"}
```

## `library.delete_mark`

<!-- BEGIN GENERATED: library.delete_mark -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Sets ('on': true) or clears ('on': false) the Delete mark of every photo of 'element_ids'. The mark changes nothing on disk; library.delete is the separate step that deletes photos. The batch save runs as a task: the result holds its 'task_id' for tasks.wait. A batch while another mark batch saves, or a photo that a running delete holds, is rejected.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `element_ids` | array of integer | yes |  | at least 1 item(s); each item at least 1. |
| `on` | boolean | yes |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `marked_count` | integer | yes |  |
| `on` | boolean | yes |  |
| `task_id` | string | yes |  |
<!-- END GENERATED: library.delete_mark -->

The Delete mark marks photos for a later delete. It changes nothing on disk and keeps the photo
in the project; the Library shows it under a dark cover with a trash icon. `library.delete` is
the separate step that removes photos from the project.

**Errors**

- `-32602` `/element_ids`: unknown ids; `data.unknown_ids` lists them. Nothing changes.
- `-32002`: another mark batch is still saving, or a running delete holds one of the photos.
  Nothing changes.

**Example**

```bash
alcedo-cli --json call library.delete_mark '{"element_ids":[6],"on":true}'
```

```json
{"marked_count":1,"on":true,"task_id":"bgtask-4"}
```

## `library.color_labels`

<!-- BEGIN GENERATED: library.color_labels -->
Changes state: no.

Returns the seven color label codes in code order (red, orange, yellow, green, blue, purple, gray) with their names. The name of a code is a setting of the computer that every project shares; the code key never changes.

**Parameters**

No parameters other than `timeout_ms`.

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `codes` | array of object | yes |  |
| `codes[].code` | `red` \| `orange` \| `yellow` \| `green` \| `blue` \| `purple` \| `gray` | yes |  |
| `codes[].color` | string | yes | The display color as #RRGGBB. |
| `codes[].default_name` | string | yes | The color name in the application language. |
| `codes[].index` | integer | yes | The position of the code, 0 (red) to 6 (gray). |
| `codes[].name` | string | yes | The name that the Library shows: the user name, or the color name. |
| `codes[].renamed` | boolean | yes | True when the code has a user name. |
<!-- END GENERATED: library.color_labels -->

The seven codes in code order: `red`, `orange`, `yellow`, `green`, `blue`, `purple`, `gray`. The
key of a code never changes. `name` is what the Library shows: the user name of the code, or the
color name in the application language when the code has no user name (`renamed: false`). The
names are shared by every project on the computer. Use the names to understand what the user
means by a label, for example "Client picks", and the keys in the other commands.

**Example**

```bash
alcedo-cli --json call library.color_labels
```

```json
{"codes":[{"code":"red","color":"#E5534B","default_name":"Red","index":0,"name":"Client picks","renamed":true},{"code":"orange","color":"#E8863A","default_name":"Orange","index":1,"name":"Orange","renamed":false},{"code":"yellow","color":"#D8B43A","default_name":"Yellow","index":2,"name":"Yellow","renamed":false},{"code":"green","color":"#4FAE6B","default_name":"Green","index":3,"name":"Green","renamed":false},{"code":"blue","color":"#4C8DDB","default_name":"Blue","index":4,"name":"Blue","renamed":false},{"code":"purple","color":"#9B6BD3","default_name":"Purple","index":5,"name":"Purple","renamed":false},{"code":"gray","color":"#8C8C8C","default_name":"Gray","index":6,"name":"Gray","renamed":false}]}
```

## `library.color_label_name.set`

<!-- BEGIN GENERATED: library.color_label_name.set -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Sets the user name of a color label code for every project on the computer. Line breaks and tabs become spaces, other control characters and bidirectional controls are removed, and the name is trimmed and cut to 40 Unicode code points; an empty name gives the code its color name back. Returns the library.color_labels item of the code, whose name is the stored name.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `code` | `red` \| `orange` \| `yellow` \| `green` \| `blue` \| `purple` \| `gray` | yes |  | The color label code. |
| `name` | string | yes |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `code` | `red` \| `orange` \| `yellow` \| `green` \| `blue` \| `purple` \| `gray` | yes |  |
| `color` | string | yes | The display color as #RRGGBB. |
| `default_name` | string | yes | The color name in the application language. |
| `index` | integer | yes | The position of the code, 0 (red) to 6 (gray). |
| `name` | string | yes | The name that the Library shows: the user name, or the color name. |
| `renamed` | boolean | yes | True when the code has a user name. |
<!-- END GENERATED: library.color_label_name.set -->

Renames a code for every project on the computer, like Settings > Library > Color Labels. Rename
a code only when the user asks for it. A name is one line: line breaks and tabs become spaces,
and other control characters are removed. The name is trimmed and cut to 40 Unicode code points,
so a code point outside the Basic Multilingual Plane (most emoji) stays whole at the cut. The `name` of the answer is the stored name. An empty name removes
the user name, so the code shows its color name again.

**Errors**

- `-32602` `/code`: an unknown code key.
- `-32003`, `-32004`: GUI session without agent control.

**Example**

```bash
alcedo-cli --json call library.color_label_name.set '{"code":"red","name":"Client picks"}'
alcedo-cli --json call library.color_label_name.set '{"code":"red","name":""}'
```

```json
{"code":"red","color":"#E5534B","default_name":"Red","index":0,"name":"Client picks","renamed":true}
{"code":"red","color":"#E5534B","default_name":"Red","index":0,"name":"Red","renamed":false}
```

## `library.delete`

<!-- BEGIN GENERATED: library.delete -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Deletes 'element_ids'. With scope 'project' the photos leave the project; this needs the root folder as the current folder. With scope 'album' they leave the album 'folder_id', or the current album without it; a 'folder_id' that no folder has answers -32002 with data.error 'unknown_folder'. A photo that a task holds (a mark, rating, or paste adjustments batch that is saving) and a mounted photo in a delete from the project stay; 'skipped_ids' lists them, and the other photos are deleted. Answers -32002 (rejected) when a task holds every photo or another delete runs. Send it again after tasks.wait. A delete that the mounted folder rules refuse for every photo answers -32002 with data.error 'mounted_folder_structure_is_read_only', 'mounted_photo_is_present', or 'mounted_photo_is_missing'; the Delete mark stays available. Other start failures answer -32007 (failed). 'mounted_files': 'keep' (the default) keeps each mounted photo and its file. 'trash' needs the scope 'project': it moves the file of each mounted photo to the trash of the operating system and removes the photo from the project with its edit history and its Versions; a missing mounted photo leaves the project. The files of the ordinary photos stay. A mounted photo whose file stays is in 'failed_ids', and 'file_failures' gives its reason: 'file_stays' (the volume has no trash, or another application uses the file), 'file_changed' (the file is not the file that the last scan read), 'mount_offline', or 'storage_failure'. When no photo was deleted, the -32007 answer has data.file_failures. The command has no permanent delete. While the current folder is a mounted folder, the scope of a delete with 'trash' is 'project'.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `element_ids` | array of integer | yes |  | at least 1 item(s); each item at least 1. |
| `folder_id` | integer | no |  | 1 to 4294967295. Scope 'album' only: the album, from library.folders; the current album by default. |
| `mounted_files` | `keep` \| `trash` | no |  | What the delete does with the file of a mounted photo; 'keep' by default. 'trash' needs the scope 'project'. |
| `scope` | `project` \| `album` | yes |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `deleted_ids` | array | yes |  |
| `failed_ids` | array | yes |  |
| `file_failures` | array | no |  |
| `skipped_ids` | array | yes |  |
<!-- END GENERATED: library.delete -->

`library.delete` removes the photos from the project or the album. Without `mounted_files`
it deletes no image file on the disk and keeps each mounted photo. With `scope` `album`,
`folder_id` names the album; without it the current album is used. To mark photos for a later
delete that the user reviews first, use `library.delete_mark`.

`mounted_files` `trash` with `scope` `project` also deletes mounted photos: AltRaw moves the
file of each mounted photo to the trash of the operating system (the Recycle Bin on Windows),
then removes the photo from the project with its edit history and its Versions. The user can
restore the file from the trash; the edit history does not come back. Use it only when the user
asks you to delete the files. The command has no permanent delete, and the files of ordinary
photos always stay. While the current folder is a mounted folder, a delete with `trash` uses
the `scope` `project`.

A mounted photo whose file stays is kept, is in `failed_ids`, and has an entry in
`file_failures`:

| `reason` | Meaning |
| --- | --- |
| `file_stays` | The file was not moved to the trash: the volume has no trash, or another application uses the file. |
| `file_changed` | The file on the disk is not the file that the last scan read. Run `library.sync`, then send the command again. |
| `mount_offline` | The mounted folder is not reachable. |
| `storage_failure` | The project could not record the delete. |

**Errors**

- `-32602` `/element_ids`: unknown ids; `data.unknown_ids` lists them. Nothing is deleted.
- `-32602` `/scope`: `scope` is missing.
- `-32602` `/folder_id`: `folder_id` with `scope` `project`, or a `folder_id` of 0.
- `-32002` with `data.error` `unknown_folder`: no folder of the project has the `folder_id`.
- `-32002`: without `folder_id`, the scope does not fit the current folder, for example `The
  current folder gives the delete scope 'project', not 'album'.` Give the `folder_id` of the
  album.
- `-32002`: a task holds every photo of the request, for example `Image marks are being saved.`
  while a `library.color_label`, `library.delete_mark`, or `library.rate` batch of these photos
  saves, while an adjustments paste runs, or while another delete runs. Wait for the task
  (`tasks.wait {"idle": true}`), then send the same command again.
- `-32602` `/mounted_files`: `trash` with `scope` `album`, or a value that is not `keep` or
  `trash`.
- `-32002` with `data.error` `mounted_photo_is_present` or `mounted_photo_is_missing`: every
  photo of a delete from the project is a mounted photo and `mounted_files` is not `trash`. Use
  `library.delete_mark`, or `mounted_files` `trash` when the user asks you to delete the files.
- `-32007` with `data.file_failures`: `mounted_files` is `trash` and no photo was deleted,
  because the file of each mounted photo stays. Each item has `element_id` and `reason`.
- `-32007`: the delete did not start for another reason, such as a running import or export,
  or no photo was deleted. `data.reason` gives the reason.

The command deletes the photos it can and keeps the others:

| Field | Photos |
| --- | --- |
| `deleted_ids` | Deleted. |
| `skipped_ids` | Kept: a mounted photo in a delete from the project without `mounted_files` `trash`, or a photo that a running task holds. Send the held photos again after `tasks.wait`. |
| `failed_ids` | Not deleted for another reason. With `mounted_files` `trash`, a mounted photo whose file stays; `file_failures` gives the reason. |

**Example**

```bash
alcedo-cli --json call library.delete '{"element_ids":[3,8],"scope":"project"}'
alcedo-cli --json call library.delete '{"element_ids":[21],"scope":"project","mounted_files":"trash"}'
```

Photo 8 is a mounted photo, so it stays:

```json
{"deleted_ids":[3],"failed_ids":[],"skipped_ids":[8],"message":"Deleted 1 image(s). 1 mounted photo(s) stay in the library."}
```

## `library.mounts`

<!-- BEGIN GENERATED: library.mounts -->
Changes state: no.

Returns the mounted folders of the open project: the mount id, the folder id of the mount root collection, the disk directory, the volume identity, the last read display name of the volume (empty when it has none), the mount point of the volume when a scan of this session reached it (empty otherwise), the state of the last scan of this session ('not_scanned', 'online', 'offline'), the counts of present and missing photos, the end of the last complete scan (UTC), what the scans of the mount do now ('scan': 'idle', 'queued', 'running', or 'paused' when an import or a delete stopped the scan until it ends), and whether the directory watcher holds the mount ('watched'). With 'with_ids' true each mount also has the element ids of its present and missing photos.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `with_ids` | boolean | no | `false` | Add present_element_ids and missing_element_ids. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `mounts` | array | yes |  |
<!-- END GENERATED: library.mounts -->

A mounted folder is a collection that follows a disk directory. Its tree and its photos come
from the directory; AltRaw never writes to the directory. `state` is the result of the
last scan of this session: `offline` when the directory cannot be reached (for example, an
unplugged drive). A photo whose file the last scan did not find counts in `missing_count`; it
keeps its edits.

`volume_name` is the display name of the volume, as the mount or the last scan that reached the
volume read it; an offline mount keeps it. It is empty for a volume without a name.
`volume_mount_point` is the drive (`D:\`) or the mount path of the volume while the mount is
`online`, and empty otherwise.

`scan` is what the scans of the mount do now:

| Value | Meaning |
| --- | --- |
| `idle` | No scan of the mount runs or waits. |
| `queued` | A scan waits for the scan of another mount, or for the end of an import or a delete. |
| `running` | A scan of the mount runs. |
| `paused` | An import or a delete stopped the scan. It runs again when they end. |

`watched` is true while the directory watcher holds the mount: a change in the directory starts
a scan five seconds after the last change. With `with_ids` true, each mount also has
`present_element_ids` and `missing_element_ids`, in ascending order.

**Example**

```bash
alcedo-cli --json call library.mounts '{"with_ids":true}'
```

```json
{"mounts":[{"mount_id":1,"folder_id":42,"path":"D:/Photos/2026 Japan","volume_identity":"\\\\?\\Volume{0b6c...}\\","volume_name":"Photos SSD","volume_mount_point":"D:\\","state":"online","present_count":2,"missing_count":1,"present_element_ids":[43,45],"missing_element_ids":[44],"scan":"idle","watched":true,"last_scan_at":"2026-11-20T18:02:11Z"}]}
```

## `library.mount`

<!-- BEGIN GENERATED: library.mount -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Mounts the disk directory 'path' as a new collection in the library root, then waits for the first scan, which imports the supported files of the directory and its subdirectories by reference. AltRaw never writes to the directory. Returns the mount id, the folder id of the new collection, and the scan counts. With 'wait' false it answers after the mount is stored, with the task id of the first scan ('task_id') for tasks.wait and tasks.cancel instead of the counts. A large directory needs a larger 'timeout_ms'; after a timeout the scan continues and library.mounts shows its result. A refused mount answers -32002 (rejected) with data.error 'nested_mount' or 'directory_unreachable'.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `path` | string | yes |  |  |
| `wait` | boolean | no | `true` | true waits for the scan; false answers at once with the task id of the scan. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `folder_id` | integer | yes |  |
| `mount_id` | integer | yes |  |
| `scan` | object | no |  |
| `scan.changed` | integer | yes |  |
| `scan.error` | string | no |  |
| `scan.missing` | integer | yes |  |
| `scan.mount_id` | integer | yes |  |
| `scan.moved` | integer | yes |  |
| `scan.new` | integer | yes |  |
| `scan.not_imported` | integer | yes |  |
| `scan.relocated_root` | string | no |  |
| `scan.returned` | integer | yes |  |
| `scan.status` | `complete` \| `offline` \| `canceled` \| `storage_failure` | yes |  |
| `task_id` | string | no |  |
<!-- END GENERATED: library.mount -->

The new collection takes the name of the directory and is a child of the library root: a
collection never holds a mount. The command answers after the first scan, so the photos are in
the library when it returns. Use `folder_id` as the `folder_id` of
`library.list`.

With `wait` false, the command answers when the mount is stored. `task_id` is the task of the
first scan (kind `mountScan`): wait for it with `tasks.wait`, or stop it with `tasks.cancel`.
The photos that the scan stored before a cancel stay; the next scan imports the rest.

**Errors**

- `-32602` `/path`: the path is not a local path.
- `-32002` with `data.error`:
  - `nested_mount`: the directory is inside a mounted directory, or holds one.
  - `directory_unreachable`: the directory does not exist.
- `-32002`: an import is running. Wait for it (`tasks.wait {"idle": true}`), then send the
  command again.
- `-32007`: the mount could not be stored.

**Example**

```bash
alcedo-cli --json call library.mount '{"path":"D:/Photos/2026 Japan","timeout_ms":600000}'
```

```json
{"mount_id":1,"folder_id":42,"scan":{"mount_id":1,"status":"complete","new":842,"moved":0,"changed":0,"missing":0,"returned":0,"not_imported":0}}
```

```bash
alcedo-cli --json call library.mount '{"path":"D:/Photos/2026 Japan","wait":false}'
```

```json
{"mount_id":1,"folder_id":42,"task_id":"bgtask-3"}
```

## `library.sync`

<!-- BEGIN GENERATED: library.sync -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Scans the mounted folder 'mount_id', or each mounted folder without it, and waits for the scans. A scan makes the collection equal to its directory: new files are imported, moved and renamed files keep their photo, and a file that is gone makes its photo missing. Returns the counts of each scan. A scan of an unreachable directory has the status 'offline' and changes nothing. A request during a scan of the same mount waits for the scan after it. With 'wait' false it answers at once with the task id of each requested scan ('tasks': mount_id and task_id) for tasks.wait and tasks.cancel. An unknown mount id answers -32002 (rejected) with data.error 'unknown_mount'.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `mount_id` | integer | no |  | 1 to 4294967295. |
| `wait` | boolean | no | `true` | true waits for the scan; false answers at once with the task id of the scan. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `scans` | array of object | no |  |
| `scans[].changed` | integer | yes |  |
| `scans[].error` | string | no |  |
| `scans[].missing` | integer | yes |  |
| `scans[].mount_id` | integer | yes |  |
| `scans[].moved` | integer | yes |  |
| `scans[].new` | integer | yes |  |
| `scans[].not_imported` | integer | yes |  |
| `scans[].relocated_root` | string | no |  |
| `scans[].returned` | integer | yes |  |
| `scans[].status` | `complete` \| `offline` \| `canceled` \| `storage_failure` | yes |  |
| `tasks` | array | no |  |
<!-- END GENERATED: library.sync -->

The application also scans each mount when the project opens, when it becomes active after a
minute or more in the background, and five seconds after a change in a mounted directory. Use
`library.sync` to have the result now. When the project opens, a mount whose drive has a new
drive letter or mount point is found by its volume identity, and its scan result has
`relocated_root`.

A rename or a move of a file keeps its photo and its edits. A file that is gone makes its photo
missing; the photo returns when the file returns. The missing photos stay in the project until
[`library.mount.remove_missing`](#librarymountremove_missing) or Remove Missing Photos in the
Collections panel removes them.

A request during a scan of the same mount waits for the scan after it, so the result holds the
changes that came during the running scan. With `wait` false, the command answers at once with
`tasks`: the `mount_id` and the `task_id` of each requested scan, for `tasks.wait` and
`tasks.cancel`. A scan that waits has a task in the state `queued`.

**Errors**

- `-32602` `/mount_id`: not a positive integer.
- `-32002` with `data.error` `unknown_mount`: no mount has the id.
- `-32002`: an import is running.

**Example**

```bash
alcedo-cli --json call library.sync '{"mount_id":1}'
```

```json
{"scans":[{"mount_id":1,"status":"complete","new":3,"moved":1,"changed":0,"missing":1,"returned":0,"not_imported":0}]}
```

```bash
alcedo-cli --json call library.sync '{"mount_id":1,"wait":false}'
```

```json
{"tasks":[{"mount_id":1,"task_id":"bgtask-4"}]}
```

## `library.unmount`

<!-- BEGIN GENERATED: library.unmount -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Removes the mounted folder 'mount_id'. Its photos stay in the project as ordinary photos with their edits, marks, and collection links; the mounted collections are removed. Nothing changes on the disk.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `mount_id` | integer | yes |  | 1 to 4294967295. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `mount_id` | integer | yes |  |
| `unmounted` | boolean | yes |  |
<!-- END GENERATED: library.unmount -->

**Errors**

- `-32002` with `data.error` `unknown_mount`: no mount has the id.
- `-32007`: the change could not be stored.

**Example**

```bash
alcedo-cli --json call library.unmount '{"mount_id":1}'
```

```json
{"mount_id":1,"unmounted":true}
```

## `library.mount.locate`

<!-- BEGIN GENERATED: library.mount.locate -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Binds the mounted folder 'mount_id' to the new location 'path' of its root directory (Locate Folder of the Collections panel), then waits for the scan of the new location. Each photo keeps its element; a file that is not at the new location becomes missing, and a new file is imported. Returns the mount id and the scan counts. A refusal answers -32002 (rejected) with data.error 'unknown_mount', 'directory_unreachable', or 'nested_mount' (the directory is, is inside, or holds the directory of another mount).

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `mount_id` | integer | yes |  | 1 to 4294967295. |
| `path` | string | yes |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `mount_id` | integer | yes |  |
| `scan` | object | yes |  |
| `scan.changed` | integer | yes |  |
| `scan.error` | string | no |  |
| `scan.missing` | integer | yes |  |
| `scan.mount_id` | integer | yes |  |
| `scan.moved` | integer | yes |  |
| `scan.new` | integer | yes |  |
| `scan.not_imported` | integer | yes |  |
| `scan.relocated_root` | string | no |  |
| `scan.returned` | integer | yes |  |
| `scan.status` | `complete` \| `offline` \| `canceled` \| `storage_failure` | yes |  |
<!-- END GENERATED: library.mount.locate -->

Use it after the directory of a mount moved, for example to another drive. It is Locate Folder in
the Collections panel. The mount keeps its id, its collection, and each photo with its edits. The
scan of the new location finds each file at the same path below the new root; a file that is
elsewhere becomes missing, and a new file is imported.

**Errors**

- `-32602` `/path`: the path is not a local path.
- `-32002` with `data.error`:
  - `unknown_mount`: no mount has the id.
  - `directory_unreachable`: the directory does not exist.
  - `nested_mount`: the directory is, is inside, or holds the directory of another mount.
- `-32002`: an import is running.
- `-32007`: the change could not be stored.

**Example**

```bash
alcedo-cli --json call library.mount.locate '{"mount_id":1,"path":"E:/Photos/2026 Japan"}'
```

```json
{"mount_id":1,"scan":{"mount_id":1,"status":"complete","new":0,"moved":0,"changed":0,"missing":0,"returned":0,"not_imported":0}}
```

## `library.mount.locate_photo`

<!-- BEGIN GENERATED: library.mount.locate_photo -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Takes the file 'path' as the source of the missing mounted photo 'element_id' (Locate of the image menu). The photo keeps its element, edit history, marks, and collection links, and moves to the collection of the directory of the file. Returns the element id. A refusal answers -32002 (rejected) with data.error 'photo_is_not_missing', 'file_outside_mount' (the file is not below the root directory of the mount of the photo), 'file_is_not_listed' (a scan does not list the file: an unsupported type, a name or a directory that starts with a period, or a link), 'file_has_photo' (another photo of the mount has the file), or 'file_unreadable'.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `element_id` | integer | yes |  | 1 to 4294967295. |
| `path` | string | yes |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `element_id` | integer | yes |  |
| `located` | boolean | yes |  |
<!-- END GENERATED: library.mount.locate_photo -->

It is Locate in the image menu of a missing photo. The file must be below the root directory of
the mount of the photo. The photo keeps its element id, its edit history, its marks, and its
collection links; it takes the name of the file and moves to the collection of the directory of
the file. A directory that the last scan did not see gets its collection.

**Errors**

- `-32602` `/element_id` or `/path`: not an element id, or not a local path.
- `-32002` with `data.error`:
  - `photo_is_not_missing`: the photo is not a missing mounted photo.
  - `file_outside_mount`: the file is not below the root directory of the mount.
  - `file_is_not_listed`: a scan skips the file: a type that AltRaw does not import, a
    name or a directory that starts with a period, or a link on the way.
  - `file_has_photo`: another photo of the mount has the file.
  - `file_unreadable`: the file does not exist or cannot be read.
- `-32002`: an import is running.
- `-32007`: the change could not be stored.

**Example**

```bash
alcedo-cli --json call library.mount.locate_photo '{"element_id":44,"path":"D:/Photos/2026 Japan/Day2/DSC0044.ARW"}'
```

```json
{"element_id":44,"located":true}
```

## `library.mount.move`

<!-- BEGIN GENERATED: library.mount.move -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Moves the files of the mounted photos 'element_ids' to the disk directory of the folder 'folder_id': the root collection of a mounted folder or a collection below it, from library.folders. This command moves files of the user on the disk. A file keeps its name, and it never replaces a file: a taken name leaves the file in its directory. Each moved photo keeps its element, edit history, marks, and collection links. Only a present photo of the mount of the folder moves. Returns 'moved_ids', 'failed' (each photo that stays, with 'element_id' and 'reason': 'name_taken', 'file_changed' (the file is not the file of the last scan; no command ran), 'file_stays' (the move failed), 'other_volume', 'not_in_mount', 'photo_is_missing', 'already_in_folder', or 'locked' (a task changes the photo)), and 'message'. A scan of the mount starts after the move; it removes a mounted collection whose directory holds no supported file. A refusal answers -32002 (rejected) with data.error 'unknown_folder', 'folder_not_mounted', 'folder_not_in_mount', or 'directory_unreachable'.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `element_ids` | array of integer | yes |  | at least 1 item(s); each item at least 1. |
| `folder_id` | integer | yes |  | 1 to 4294967295. A folder id from library.folders. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `failed` | array of object | yes |  |
| `failed[].element_id` | integer | yes |  |
| `failed[].reason` | string | yes |  |
| `message` | string | yes |  |
| `moved_ids` | array | yes |  |
<!-- END GENERATED: library.mount.move -->

It is the drop of a photo drag on a mounted folder in the Library. The command changes the disk:
tell the user before you move files. A move stays in one mount: the mount of `folder_id` is the
mount of the request. `folder_id` is the `folder_id` of [`library.mounts`](#librarymounts) for the
root directory, or a folder below it from [`library.folders`](#libraryfolders). A directory with
no supported image file has no folder.

The answer is a result also when no photo moved. Read `failed`:

| `reason` | Meaning |
| --- | --- |
| `name_taken` | The directory has a file with the name. The command replaces no file. |
| `file_changed` | The file does not have the byte size and the modification time of the last scan. No command ran. Run [`library.sync`](#librarysync), then move again. |
| `file_stays` | The operating system did not move the file: another application uses it, or the directory is read-only. |
| `other_volume` | The directory of the folder is on another volume. |
| `not_in_mount` | The id is not a mounted photo of the mount of the folder. |
| `photo_is_missing` | The file of the photo is missing. |
| `already_in_folder` | The file is in the directory already. |
| `locked` | A running task changes the photo. Send the command again after `tasks.wait`. |

A file with the same base name (a sidecar file, the JPEG of a RAW and JPEG pair) stays in its
directory. After the move, a scan of the mount starts.
[`library.mounts.wait_idle`](#librarymountswait_idle) waits for it. That scan removes a mounted
collection whose directory holds no supported image file, so the `folder_id` of an emptied
folder is gone after it.

**Errors**

- `-32002` with `data.error` `unknown_folder`: no folder has the id.
- `-32002` with `data.error` `folder_not_mounted`: the folder is an ordinary collection.
- `-32002` with `data.error` `folder_not_in_mount`: the last scan removed the folder.
- `-32002` with `data.error` `directory_unreachable`: the mount is offline, or the directory of
  the folder does not exist.
- `-32002`: an import is running.
- `-32007`: the change could not be stored. The moved files stay moved, and the next scan reads
  them.

**Example**

```bash
alcedo-cli --json call library.mount.move '{"element_ids":[44,45],"folder_id":12}'
```

```json
{"moved_ids":[44],"failed":[{"element_id":45,"reason":"name_taken"}],"message":"Moved 1 photo. The file stays: the folder has a file with the same name."}
```

## `library.mount.move_folder`

<!-- BEGIN GENERATED: library.mount.move_folder -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Moves the mounted collection 'folder_id', with its disk directory and each entry in it, below the collection 'parent_folder_id' of the same mounted folder: its root collection or a collection below it, from library.folders. This command moves a directory of the user on the disk. The directory keeps its name. A move never merges two directories and never replaces an entry. The collection, its child collections, and its photos keep their ids, edit histories, marks, and collection links. Returns 'moved', 'folder_id', 'photo_count' (the photos whose path changed; 0 when 'moved' is false), 'message', and, when 'moved' is false, 'reason': 'name_taken' (the destination has a directory or a collection with the name), 'folder_changed' (the path of the collection has no directory now, or a link; no command ran), 'folder_stays' (the move failed: an application has a file of the directory open, or the directory is read-only), 'other_volume', 'photo_locked' (a task uses a photo of the collection; no command ran), 'already_in_folder', or 'into_own_subtree'. A scan of the mounted folder starts after the move. A refusal answers -32002 (rejected) with data.error 'unknown_folder', 'folder_not_mounted', 'folder_not_in_mount' (the root collection of a mounted folder as 'folder_id', or a parent of another mounted folder or of none), or 'directory_unreachable'. library.folder.move does not move a mounted collection.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `folder_id` | integer | yes |  | 1 to 4294967295. A folder id from library.folders. |
| `parent_folder_id` | integer | yes |  | 1 to 4294967295. The new parent folder. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `folder_id` | integer | yes |  |
| `message` | string | yes |  |
| `moved` | boolean | yes |  |
| `photo_count` | integer | yes |  |
| `reason` | string | no |  |
<!-- END GENERATED: library.mount.move_folder -->

It is the drag of a mounted row in the Collections panel. The command changes the disk: tell the
user before you move a directory. A move stays in one mount. `folder_id` is a folder below the
root collection of a mounted folder, from [`library.folders`](#libraryfolders).
`parent_folder_id` is the `folder_id` of [`library.mounts`](#librarymounts) for the root
directory, or another folder of the same mount. A directory with no supported image file has no
folder; it moves as an entry of a moved directory.

The folder, its child folders, and its photos keep their ids after the move, so an id that you
read before the move is correct after it. The `path` of each of these folders in
[`library.folders`](#libraryfolders) changes.

The answer is a result also when the folder stays. Read `moved`, then `reason`:

| `reason` | Meaning |
| --- | --- |
| `name_taken` | The destination has a directory, a file, or a folder with the name. The command joins no directories and replaces no entry. |
| `folder_changed` | The path of the folder has no directory, or it is a link. No command ran. Run [`library.sync`](#librarysync), then read the folders again. |
| `folder_stays` | The operating system did not move the directory: an application has a file of it open (Windows), or the directory is read-only. |
| `other_volume` | The directory of the destination is on another volume. |
| `photo_locked` | A running task uses a photo of the folder. No command ran. Send the command again after `tasks.wait`. |
| `already_in_folder` | `parent_folder_id` is the parent of the folder already. `message` is empty. |
| `into_own_subtree` | `parent_folder_id` is the folder or a folder below it. `message` is empty. |

After the command, a scan of the mount starts.
[`library.mounts.wait_idle`](#librarymountswait_idle) waits for it.
[`library.folder.move`](#libraryfoldermove) moves ordinary collections only; for a mounted
folder it answers `mounted_folder_structure_is_read_only`.

**Errors**

- `-32002` with `data.error` `unknown_folder`: no folder has the id.
- `-32002` with `data.error` `folder_not_mounted`: `folder_id` is an ordinary collection.
- `-32002` with `data.error` `folder_not_in_mount`: `folder_id` is the root collection of a
  mount, or `parent_folder_id` is not a folder of the mount of `folder_id`.
- `-32002` with `data.error` `directory_unreachable`: the directory of the destination does not
  exist.
- `-32002`: the mount is offline, or an import is running.
- `-32007`: the change could not be stored. The directory stays moved, and the next scan reads
  it.

**Example**

```bash
alcedo-cli --json call library.mount.move_folder '{"folder_id":13,"parent_folder_id":14}'
```

```json
{"moved":true,"folder_id":13,"photo_count":212,"message":"Moved the folder \"Day 1\"."}
```

```json
{"moved":false,"reason":"name_taken","folder_id":13,"photo_count":0,"message":"The folder \"Day 1\" stays: the destination has a folder with the same name."}
```

## `library.mount.remove_missing`

<!-- BEGIN GENERATED: library.mount.remove_missing -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Removes each missing photo of the mounted folder 'mount_id' from the project (Remove Missing Photos of the Collections panel): the photo, its collection links, and its edit history. No file is removed from the disk, and a present photo stays. Returns the removed element ids and their image ids (at the same index; 0 for a photo without an image). An unknown mount id answers -32002 (rejected) with data.error 'unknown_mount'.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `mount_id` | integer | yes |  | 1 to 4294967295. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `mount_id` | integer | yes |  |
| `removed_element_ids` | array | yes |  |
| `removed_image_ids` | array | yes |  |
<!-- END GENERATED: library.mount.remove_missing -->

It is Remove Missing Photos in the Collections panel, the only removal of mounted photos from the
project. `removed_image_ids[i]` is the image of `removed_element_ids[i]`. A mount with no missing
photo gives two empty lists.

**Errors**

- `-32002` with `data.error` `unknown_mount`: no mount has the id.
- `-32002`: an import is running.
- `-32007`: the change could not be stored.

**Example**

```bash
alcedo-cli --json call library.mount.remove_missing '{"mount_id":1}'
```

```json
{"mount_id":1,"removed_element_ids":[44],"removed_image_ids":[44]}
```

## `library.mounts.wait_idle`

<!-- BEGIN GENERATED: library.mounts.wait_idle -->
Changes state: no.

Waits until no scan and no mount operation runs or waits, and no watcher delay (5 s after the last change notification of a mount) or volume arrival delay (2 s) runs, then returns idle true. After a disk change it answers when the scans that the directory watcher and the volume events started have ended. A change that the watcher has not reported yet does not count. A scan that an import or a delete stopped counts until it has run again. Answers also without a project.

**Parameters**

No parameters other than `timeout_ms`.

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `idle` | boolean | yes |  |
<!-- END GENERATED: library.mounts.wait_idle -->

Use it after a change on the disk (files copied, moved, or deleted; a drive connected or ejected)
to read the state that the automatic scans make. The directory watcher reports a change after a
short time, so give the watcher that time before the call. A scan that an import or a delete
holds counts until it has run, so the call waits for the import or the delete too.

**Errors**

- `-32006`: a scan still runs or waits after `timeout_ms`. It continues; call the command again.

**Example**

```bash
alcedo-cli --json call library.mounts.wait_idle '{"timeout_ms":600000}'
```

```json
{"idle":true}
```

## `library.volumes.arrived`

<!-- BEGIN GENERATED: library.volumes.arrived -->
Changes state: no.

Returns the volume of the card of the Disk section: the last volume that arrived while the project was open and that holds no mount of the project. 'volume' has the display name (empty when it has none), the mount point, whether its root holds a DCIM directory, and the volume identity (empty when it has none); it is null when there is no card.

**Parameters**

No parameters other than `timeout_ms`.

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `volume` | object or null | yes |  |
<!-- END GENERATED: library.volumes.arrived -->

The card shows when a drive or a memory card arrives while the project is open and no mount of
the project is on it. It closes when the volume goes, when the user closes it, or when the user
imports or mounts from it. `dcim` is true when the root of the volume holds a `DCIM` directory, as
a camera card does. `identity` is the value that `library.mounts` gives as `volume_identity`
after a mount of the volume.

**Example**

```bash
alcedo-cli --json call library.volumes.arrived
```

```json
{"volume":{"name":"EOS_DIGITAL","mount_point":"F:/","dcim":true,"identity":"\\\\?\\Volume{6f1d...}\\"}}
```


## `library.selection.get`

<!-- BEGIN GENERATED: library.selection.get -->
Changes state: no.

Returns the library selection of the GUI. The headless host has no selection.

**Parameters**

No parameters other than `timeout_ms`.

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `items` | array | yes |  |
<!-- END GENERATED: library.selection.get -->

**Errors**

- `-32001`: headless host.

**Example** (GUI session)

```bash
alcedo-cli --session gui --json call library.selection.get
```

```json
{"items":[{"element_id":41,"file_name":"DSC02240.ARW","image_id":41}]}
```

Headless:

```json
{"error":{"code":-32001,"data":{"reason":"The library selection exists only in the GUI."},"message":"The library selection exists only in the GUI."}}
```

## `library.selection.set`

<!-- BEGIN GENERATED: library.selection.set -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Replaces the library selection of the GUI with 'element_ids'. The headless host has no selection.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `element_ids` | array of integer | yes |  | each item at least 1. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `items` | array | yes |  |
<!-- END GENERATED: library.selection.set -->

An empty list clears the selection.

**Errors**

- `-32001`: headless host.
- `-32003`, `-32004`: GUI session without agent control.

**Example** (GUI session, with agent control)

```bash
alcedo-cli --session gui --json call library.selection.set '{"element_ids":[41]}'
```

```json
{"items":[{"element_id":41,"file_name":"DSC02240.ARW","image_id":41}]}
```
