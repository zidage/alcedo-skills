# Mask commands

Use the Grade ID from [nodes.graph](nodes.md#nodesgraph) for every command.
Get mask IDs from `masks.add` or `masks.list`. Follow the [write and recovery rules](nodes.md#recover-a-write).

Coordinates start at the top left of the uncropped reference image. Divide x by width and y by height.
Divide each radius, feather distance and Brush diameter by the shorter side.
A radial mask uses radians. A linear gradient uses two distinct endpoints.
See the [portrait example](../workflows.md#light-a-face-on-one-grade).

For a Brush, send paint and erase strokes in application order. The diameter must cover at least
one reference pixel. Feather cannot exceed half the diameter. One command makes one edit.
A build without Brush support refuses the strokes. To change a stored AI mask, use common fields
such as opacity. The command does not run inference or replace assets.

```bash
alcedo-cli --json call masks.add '{"node_id":"grade.a","kind":"brush","strokes":[{"mode":"paint","points":[{"x":0.3,"y":0.4},{"x":0.6,"y":0.4}],"size":0.08,"feather":0.02,"flow":1},{"mode":"erase","points":[{"x":0.5,"y":0.4}],"size":0.04,"feather":0.01,"flow":1}]}'
```

## `masks.list`

<!-- BEGIN GENERATED: masks.list -->
Changes state: no.

Read stored masks, operand order and postfix expression. Null means implicit Add.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `node_id` | string | yes |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `expression` | array or null | yes |  |
| `head_commit` | string or null | yes |  |
| `masks` | array of object | yes |  |
| `masks[].color_range` | object or null | yes |  |
| `masks[].deletion_protected` | boolean | yes |  |
| `masks[].enabled` | boolean | yes |  |
| `masks[].geometry` | object | yes |  |
| `masks[].geometry.analysis_height` | number | no |  |
| `masks[].geometry.analysis_width` | number | no |  |
| `masks[].geometry.center` | object | no |  |
| `masks[].geometry.center.x` | number | yes |  |
| `masks[].geometry.center.y` | number | yes |  |
| `masks[].geometry.end` | object | no |  |
| `masks[].geometry.end.x` | number | yes |  |
| `masks[].geometry.end.y` | number | yes |  |
| `masks[].geometry.feather_px` | number | no |  |
| `masks[].geometry.inner_feather` | number | no |  |
| `masks[].geometry.outer_feather` | number | no |  |
| `masks[].geometry.radius_x` | number | no |  |
| `masks[].geometry.radius_y` | number | no |  |
| `masks[].geometry.reference_bounds` | object | no |  |
| `masks[].geometry.reference_bounds.h` | number | yes |  |
| `masks[].geometry.reference_bounds.w` | number | yes |  |
| `masks[].geometry.reference_bounds.x` | number | yes |  |
| `masks[].geometry.reference_bounds.y` | number | yes |  |
| `masks[].geometry.rotation` | number | no |  |
| `masks[].geometry.start` | object | no |  |
| `masks[].geometry.start.x` | number | yes |  |
| `masks[].geometry.start.y` | number | yes |  |
| `masks[].geometry.translation_px` | object | no |  |
| `masks[].geometry.translation_px.x` | number | yes |  |
| `masks[].geometry.translation_px.y` | number | yes |  |
| `masks[].invert` | boolean | yes |  |
| `masks[].kind` | string | yes |  |
| `masks[].luminance_range` | object or null | yes |  |
| `masks[].mask_id` | string | yes |  |
| `masks[].name` | string | yes |  |
| `masks[].opacity` | number | yes | 0 to 1. |
| `masks[].range_mode` | `include` \| `exclude_hue` \| `exclude_luminance` \| `exclude_each` \| `exclude_overlap` | yes |  |
| `node_id` | string | yes |  |
| `operand_order` | array of string | yes |  |
<!-- END GENERATED: masks.list -->

A Mixer cannot own masks. Read masks in storage order and operand_order in evaluation order. The postfix expression preserves explicit groups. A null expression means implicit Add.

```bash
alcedo-cli --json call masks.list '{"node_id":"grade.a"}'
```

## `masks.add`

<!-- BEGIN GENERATED: masks.add -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Use uncropped top-left coordinates in 0..1. Radial geometry requires center, radius_x, radius_y, rotation in radians, inner_feather and outer_feather. Linear Gradient requires start and end. Brush uses ordered strokes. Radii, feather and Brush diameter use the short side.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `geometry` | object | no |  |  |
| `geometry.center` | object | no |  |  |
| `geometry.center.x` | number | yes |  | 0 to 1. |
| `geometry.center.y` | number | yes |  | 0 to 1. |
| `geometry.end` | object | no |  |  |
| `geometry.end.x` | number | yes |  | 0 to 1. |
| `geometry.end.y` | number | yes |  | 0 to 1. |
| `geometry.inner_feather` | number | no |  | 0 to 1. |
| `geometry.outer_feather` | number | no |  | 0 to 1. |
| `geometry.radius_x` | number | no |  | 0 to 1. |
| `geometry.radius_y` | number | no |  | 0 to 1. |
| `geometry.rotation` | number | no |  |  |
| `geometry.start` | object | no |  |  |
| `geometry.start.x` | number | yes |  | 0 to 1. |
| `geometry.start.y` | number | yes |  | 0 to 1. |
| `kind` | `radial` \| `linear_gradient` \| `brush` | yes |  |  |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |
| `strokes` | array of object | no |  | at least 1 item(s). |
| `strokes[].feather` | number | yes |  | 0 to 1. |
| `strokes[].flow` | number | yes |  | 0 to 1. |
| `strokes[].mode` | `paint` \| `erase` | yes |  |  |
| `strokes[].points` | array of object | yes |  | at least 1 item(s). |
| `strokes[].points[].x` | number | yes |  | 0 to 1. |
| `strokes[].points[].y` | number | yes |  | 0 to 1. |
| `strokes[].size` | number | yes |  | 0 to 1. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `mask_id` | string | yes |  |
| `node_id` | string | yes |  |
<!-- END GENERATED: masks.add -->

Supply the complete geometry for the chosen kind. Coincident endpoints or coordinates outside 0 to 1 fail.

```bash
alcedo-cli --json call masks.add '{"node_id":"grade.a","kind":"linear_gradient","geometry":{"start":{"x":0.5,"y":0.2},"end":{"x":0.5,"y":0.6}}}'
```

## `masks.update`

<!-- BEGIN GENERATED: masks.update -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Change fields or complete geometry in masks.add units. Null resets a range. Submit Brush strokes separately.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `color_range` | object or null | no |  |  |
| `deletion_protected` | boolean | no |  |  |
| `enabled` | boolean | no |  |  |
| `geometry` | object | no |  |  |
| `geometry.center` | object | no |  |  |
| `geometry.center.x` | number | yes |  | 0 to 1. |
| `geometry.center.y` | number | yes |  | 0 to 1. |
| `geometry.end` | object | no |  |  |
| `geometry.end.x` | number | yes |  | 0 to 1. |
| `geometry.end.y` | number | yes |  | 0 to 1. |
| `geometry.inner_feather` | number | no |  | 0 to 1. |
| `geometry.outer_feather` | number | no |  | 0 to 1. |
| `geometry.radius_x` | number | no |  | 0 to 1. |
| `geometry.radius_y` | number | no |  | 0 to 1. |
| `geometry.rotation` | number | no |  |  |
| `geometry.start` | object | no |  |  |
| `geometry.start.x` | number | yes |  | 0 to 1. |
| `geometry.start.y` | number | yes |  | 0 to 1. |
| `invert` | boolean | no |  |  |
| `luminance_range` | object or null | no |  |  |
| `mask_id` | string | yes |  |  |
| `name` | string | no |  |  |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |
| `opacity` | number | no |  | 0 to 1. |
| `range_mode` | `include` \| `exclude_hue` \| `exclude_luminance` \| `exclude_each` \| `exclude_overlap` | no |  |  |
| `strokes` | array of object | no |  | at least 1 item(s). |
| `strokes[].feather` | number | yes |  | 0 to 1. |
| `strokes[].flow` | number | yes |  | 0 to 1. |
| `strokes[].mode` | `paint` \| `erase` | yes |  |  |
| `strokes[].points` | array of object | yes |  | at least 1 item(s). |
| `strokes[].points[].x` | number | yes |  | 0 to 1. |
| `strokes[].points[].y` | number | yes |  | 0 to 1. |
| `strokes[].size` | number | yes |  | 0 to 1. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `mask_id` | string | yes |  |
| `node_id` | string | yes |  |
<!-- END GENERATED: masks.update -->

A foreign mask ID fails. Use null to clear a range and its exclusion. Send strokes separately from fields.

```bash
alcedo-cli --json call masks.update '{"node_id":"grade.a","mask_id":"mask.b","name":"Skin","opacity":0.7,"luminance_range":null}'
```

## `masks.set_operation`

<!-- BEGIN GENERATED: masks.set_operation -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Set the incoming operation or toggle Complement on the operand. Source inversion stays unchanged.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `mask_id` | string | yes |  |  |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |
| `operation` | `add` \| `intersect` \| `subtract` \| `xor` \| `complement` | yes |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `mask_id` | string | yes |  |
| `node_id` | string | yes |  |
<!-- END GENERATED: masks.set_operation -->

Subtract requires a preceding operand. Complement toggles the operand independently of source inversion.

```bash
alcedo-cli --json call masks.set_operation '{"node_id":"grade.a","mask_id":"mask.b","operation":"subtract"}'
```

## `masks.move`

<!-- BEGIN GENERATED: masks.move -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Move to a zero-based operand index within the group.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `index` | integer | yes |  | at least 0. |
| `mask_id` | string | yes |  |  |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `mask_id` | string | yes |  |
| `node_id` | string | yes |  |
<!-- END GENERATED: masks.move -->

The index starts at zero. A move across a group boundary fails.

```bash
alcedo-cli --json call masks.move '{"node_id":"grade.a","mask_id":"mask.b","index":1}'
```

## `masks.remove`

<!-- BEGIN GENERATED: masks.remove -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Remove one unprotected mask.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `mask_id` | string | yes |  |  |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `mask_id` | string | yes |  |
| `node_id` | string | yes |  |
<!-- END GENERATED: masks.remove -->

A protected mask or a mask from another Grade cannot be removed.

```bash
alcedo-cli --json call masks.remove '{"node_id":"grade.a","mask_id":"mask.b"}'
```
