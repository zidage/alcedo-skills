# Node commands

See [Concepts](../concepts.md#color-grades). Use `nodes.graph` for connections and `nodes.list` for Grade flags.
See also [Mixers](mixers.md) and [Masks](masks.md).

## `nodes.list`

<!-- BEGIN GENERATED: nodes.list -->
Changes state: no.

Returns the Color Grades of the open image with their visibility: first the Color Grades on the image path from Develop to the display transform, in that order, then the detached Color Grades in document order.

**Parameters**

No parameters other than `timeout_ms`.

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `color_grades` | array of object | yes |  |
| `color_grades[].backbone_index` | integer or null | yes | Position among the Color Grades on the image path from Develop to the display transform, from 0 at the Develop side; null for a Color Grade off that path. |
| `color_grades[].deletion_protected` | boolean | yes | True when the Color Grade is locked against deletion. |
| `color_grades[].detached` | boolean | yes | True when the Color Grade has no scene-image edge: it stays in the document outside the render. |
| `color_grades[].hidden` | boolean | yes | True when the Color Grade is hidden: the render skips it, and its parameters and Masks stay in the document. |
| `color_grades[].mask_count` | integer | yes | at least 0. Number of Masks of the Color Grade. |
| `color_grades[].name` | string | yes | Name of the Color Grade, as the editor shows it. |
| `color_grades[].node_id` | string | yes | Id of the Color Grade node. |
<!-- END GENERATED: nodes.list -->

Connected Grades appear before detached Grades. Producers precede readers.
Use `backbone_index` only for list order. Read `nodes.graph` for branches and port order. The detached Color Grades follow in document
order with `backbone_index` null.

**Errors**

- `-32001`: no photo is open.

**Example**

```bash
alcedo-cli --json call nodes.list
```

```json
{"color_grades":[{"backbone_index":0,"deletion_protected":false,"detached":false,"hidden":false,"mask_count":1,"name":"Color Grade 1","node_id":"grade.primary"},{"backbone_index":1,"deletion_protected":false,"detached":false,"hidden":true,"mask_count":0,"name":"Color Grade 2","node_id":"grade.3f9c2a7e-41d6-4b0e-9a55-0c8e2f6b1d47"},{"backbone_index":null,"deletion_protected":false,"detached":true,"hidden":false,"mask_count":2,"name":"Color Grade 3","node_id":"grade.81d04b5c-7a2e-4f19-b3c8-5e6d9f0a2c13"}]}
```

## `nodes.set_visibility`

<!-- BEGIN GENERATED: nodes.set_visibility -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Show or hide one Grade. The same value adds no commit. A frame failure includes the committed head.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |
| `visible` | boolean | yes |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `backbone_index` | integer or null | yes | Position among the Color Grades on the image path from Develop to the display transform, from 0 at the Develop side; null for a Color Grade off that path. |
| `deletion_protected` | boolean | yes | True when the Color Grade is locked against deletion. |
| `detached` | boolean | yes | True when the Color Grade has no scene-image edge: it stays in the document outside the render. |
| `head_commit` | string or null | yes |  |
| `hidden` | boolean | yes | True when the Color Grade is hidden: the render skips it, and its parameters and Masks stay in the document. |
| `mask_count` | integer | yes | at least 0. Number of Masks of the Color Grade. |
| `name` | string | yes | Name of the Color Grade, as the editor shows it. |
| `node_id` | string | yes | Id of the Color Grade node. |
<!-- END GENERATED: nodes.set_visibility -->

The commit appears in `editor.history` and can be undone with `editor.undo`. The parameters and
Masks of a hidden Color Grade stay editable, and they show again when the Color Grade is shown.

**Errors**

- `-32001`: no photo is open.
- `-32602` `/node_id`: the id names no node of the photo, or it names a node other than a Color
  Grade (for example the Develop node).
- `-32002`: the editor refused the change, with the reason in the message.

**Example**

```bash
alcedo-cli --json call nodes.set_visibility '{"node_id":"grade.3f9c2a7e-41d6-4b0e-9a55-0c8e2f6b1d47","visible":false}'
```

```json
{"backbone_index":1,"deletion_protected":false,"detached":false,"hidden":true,"mask_count":0,"name":"Color Grade 2","node_id":"grade.3f9c2a7e-41d6-4b0e-9a55-0c8e2f6b1d47","head_commit":"c278243e9dabb525190b1c8bdb4b494d"}
```

## Grade list and visibility fields

| Name | Meaning |
| --- | --- |
| Color Grade | A node with color adjustments and the Masks of one Mask Group. |
| image path | The path of the image from the Develop node through the Color Grades to the display transform. |
| `node_id` | Id of a Color Grade, as `nodes.list` gives it. |
| `visible` | `true` shows the Color Grade; `false` hides it. |
| `hidden` | The render skips the Color Grade; its parameters and Masks stay in the document. |
| `detached` | The Color Grade has no scene-image edge; it stays in the document outside the render. |
| `backbone_index` | Position of the Color Grade on the image path, from 0 at the Develop side; null for a detached Color Grade. |
| `deletion_protected` | The Color Grade is locked against deletion. |
| `mask_count` | Number of Masks of the Color Grade. |

## Recover a write

Check `session.describe` for these commands before use. Open a photo and acquire control in a GUI
session. Use IDs from the current image and Version. A successful change adds one history entry.
A setter that leaves the value unchanged can keep the same head.

- For `-32602`, inspect `error.data.pointer` and correct the parameter. For `-32002`, read the
  owner reason and check the graph or mask list. A refusal leaves the head unchanged.
- For `-32003`, obtain GUI control. If the user revoked control (`-32004`), stop.
- A frame can fail **after** the write. Check `error.data.head_commit` and `error.data.reason`.
  Never repeat a committed write. Use `editor.undo` only when the change should be reversed.
- If the reply is lost, read `editor.history`, `nodes.graph`, `masks.list` and `editor.get` first.
  Check the image, Version, head, note and affected IDs before another write.
- Use `nodes.duplicate` for an independent Grade on the same photo. To capture an entire
  Mixer graph, check [adjustments.items](adjustments.md#adjustmentsitems) first. Keep the
  existing connections intact if a transfer fails.

The examples below use illustrative IDs. Replace each ID and port with values from this session.

## `nodes.graph`

<!-- BEGIN GENERATED: nodes.graph -->
Changes state: no.

Read the committed image graph. Inputs are in saved order. The last Layer input is foreground.

**Parameters**

No parameters other than `timeout_ms`.

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `edges` | array of object | yes |  |
| `edges[].from_node` | string | yes |  |
| `edges[].from_port` | string | yes |  |
| `edges[].to_node` | string | yes |  |
| `edges[].to_port` | string | yes |  |
| `element_id` | integer | yes |  |
| `head_commit` | string or null | yes |  |
| `image_id` | integer | yes |  |
| `nodes` | array of object | yes |  |
| `nodes[].deletion_protected` | boolean | no |  |
| `nodes[].detached` | boolean | no |  |
| `nodes[].inputs` | array of string | yes |  |
| `nodes[].mix` | number | no | 0 to 1. |
| `nodes[].mode` | `normal` \| `color` \| `luminosity` \| `multiply` \| `add` \| `screen` \| `soft_light` \| `difference` | no |  |
| `nodes[].name` | string | yes |  |
| `nodes[].node_id` | string | yes |  |
| `nodes[].outputs` | array of string | yes |  |
| `nodes[].type` | string | yes |  |
| `nodes[].visible` | boolean | no |  |
| `version_id` | string | yes |  |
<!-- END GENERATED: nodes.graph -->

Open a photo first. Each shared producer appears once in `nodes`. Follow every entry in `edges` to find all its readers.

```bash
alcedo-cli --json call nodes.graph '{}'
```

## `nodes.create`

<!-- BEGIN GENERATED: nodes.create -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Create a clean detached Grade. Use nodes.insert for a connected Grade.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `note` | string | no |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `node_id` | string | no |  |
<!-- END GENERATED: nodes.create -->

A detached Grade has no visible effect until connected. A pending graph draft can block creation.

```bash
alcedo-cli --json call nodes.create '{}'
```

## `nodes.duplicate`

<!-- BEGIN GENERATED: nodes.duplicate -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Duplicate one Grade on this photo with its adjustments and masks. Return the new detached Grade ID. Existing connections stay unchanged.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `node_id` | string | no |  |
<!-- END GENERATED: nodes.duplicate -->

Use the ID of one Color Grade from `nodes.graph`. A connected or detached Grade can be copied.
The new Grade gets the next automatic name and is unlocked. It keeps visibility, Mix, adjustments,
mask order, protection on individual masks and the expression. The masks have new IDs. Read them
with `masks.list` on the returned `node_id`. Brush and AI masks keep their source on this photo.

```bash
alcedo-cli --json call nodes.duplicate '{"node_id":"grade.primary","note":"Try a second sky adjustment"}'
```

The copy starts detached, so the preview stays the same. Connect it with `nodes.rewire` when
ready. One Undo removes the copy immediately after duplication. A missing ID, a Mixer or an
endpoint fails at `/node_id`. Finish an incomplete connection before duplicating a Grade.

## `nodes.insert`

<!-- BEGIN GENERATED: nodes.insert -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Insert on one live edge. Return the last new Grade as node_id. Parallel on Global -> DRT creates (Global, New) -> Parallel -> DRT. Both read the input of Global. To share Global, insert Serial on Global -> DRT, read Serial -> DRT with nodes.graph, then insert Parallel on that edge. Result: Global -> (Serial, New) -> Parallel -> DRT.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `action` | `serial` \| `parallel` \| `layer` | yes |  |  |
| `edge` | object | yes |  |  |
| `edge.from_node` | string | yes |  |  |
| `edge.from_port` | string | yes |  |  |
| `edge.to_node` | string | yes |  |  |
| `edge.to_port` | string | yes |  |  |
| `note` | string | no |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `node_id` | string | no |  |
<!-- END GENERATED: nodes.insert -->

Use the four fields of a live edge. A stale edge fails. The returned ID names the new Grade. Read the graph to find the Mixer.

```bash
alcedo-cli --json call nodes.insert '{"action":"parallel","edge":{"from_node":"grade.primary","from_port":"image","to_node":"drt","to_port":"image"}}'
```

Parallel splits at the **input** of the Grade that supplies the edge. With the original
Global → DRT edge, the new Grade receives the same image as Global.

```text
Input ┬─ Global ─┬─ Parallel → DRT
      └─ New ────┘
```

To apply Global to both branches, first insert a serial Grade on Global → DRT.
Read `nodes.graph` again. Insert Parallel on the new Serial → DRT edge.

```text
Input → Global ┬─ Serial ─┬─ Parallel → DRT
               └─ New ────┘
```

See the [lower slope example](../workflows.md#adjust-a-lower-slope-on-a-parallel-branch).

## `nodes.rewire`

<!-- BEGIN GENERATED: nodes.rewire -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Replace exact bindings in one edit. The final graph must be complete.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `connect` | array of object | yes |  |  |
| `connect[].from_node` | string | yes |  |  |
| `connect[].from_port` | string | yes |  |  |
| `connect[].to_node` | string | yes |  |  |
| `connect[].to_port` | string | yes |  |  |
| `disconnect` | array of object | yes |  |  |
| `disconnect[].from_node` | string | yes |  |  |
| `disconnect[].from_port` | string | yes |  |  |
| `disconnect[].to_node` | string | yes |  |  |
| `disconnect[].to_port` | string | yes |  |  |
| `note` | string | no |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `node_id` | string | no |  |
<!-- END GENERATED: nodes.rewire -->

Supply both lists in one call. A missing input or cycle invalidates the whole edit.

```bash
alcedo-cli --json call nodes.rewire '{"disconnect":[{"from_node":"grade.a","from_port":"image","to_node":"drt","to_port":"image"}],"connect":[{"from_node":"grade.b","from_port":"image","to_node":"drt","to_port":"image"}]}'
```

## `nodes.rename`

<!-- BEGIN GENERATED: nodes.rename -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Rename one Grade.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `name` | string | yes |  |  |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `node_id` | string | no |  |
<!-- END GENERATED: nodes.rename -->

A blank name fails.

```bash
alcedo-cli --json call nodes.rename '{"node_id":"grade.a","name":"Face"}'
```

## `nodes.set_protection`

<!-- BEGIN GENERATED: nodes.set_protection -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Set deletion protection on a Grade.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `deletion_protected` | boolean | yes |  |  |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `node_id` | string | no |  |
<!-- END GENERATED: nodes.set_protection -->

The ID must name a Grade. Protection blocks deletion.

```bash
alcedo-cli --json call nodes.set_protection '{"node_id":"grade.a","deletion_protected":true}'
```

## `nodes.set_mix`

<!-- BEGIN GENERATED: nodes.set_mix -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Set the Grade contribution from 0 to 1.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `mix` | number | yes |  | 0 to 1. |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `node_id` | string | no |  |
<!-- END GENERATED: nodes.set_mix -->

Use a fraction from 0 to 1. A percentage such as 65 fails.

```bash
alcedo-cli --json call nodes.set_mix '{"node_id":"grade.a","mix":0.65}'
```

## `nodes.move`

<!-- BEGIN GENERATED: nodes.move -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Move a Grade to another Grade's position in the same serial segment.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |
| `target_id` | string | yes |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `node_id` | string | no |  |
<!-- END GENERATED: nodes.move -->

Both Grades must belong to the same serial segment. Moving across a Mixer fails.

```bash
alcedo-cli --json call nodes.move '{"node_id":"grade.a","target_id":"grade.b"}'
```

## `nodes.remove`

<!-- BEGIN GENERATED: nodes.remove -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Remove a detached Grade or bridge its two serial neighbors.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `node_id` | string | no |  |
<!-- END GENERATED: nodes.remove -->

Protection or a connection that cannot be bridged prevents deletion.

```bash
alcedo-cli --json call nodes.remove '{"node_id":"grade.a"}'
```
