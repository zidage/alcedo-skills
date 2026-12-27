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
| `masks[].color_range` | object or null | yes | Minimum counterclockwise width in degrees is 1. Hue can wrap through zero. Null clears the range. |
| `masks[].color_range.hue_end` | number | yes | at most 360; greater than 0. OkLCh hue in degrees. |
| `masks[].color_range.hue_start` | number | yes | at least 0; less than 360. OkLCh hue in degrees. |
| `masks[].color_range.min_chroma` | number | no | 0.015 to 0.2. OkLCh chroma. |
| `masks[].color_range.softness` | number | yes | at most 90; greater than 0. Transition in degrees. |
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
| `masks[].geometry.rotation` | number | no | Radians. |
| `masks[].geometry.start` | object | no |  |
| `masks[].geometry.start.x` | number | yes |  |
| `masks[].geometry.start.y` | number | yes |  |
| `masks[].geometry.translation_px` | object | no |  |
| `masks[].geometry.translation_px.x` | number | yes |  |
| `masks[].geometry.translation_px.y` | number | yes |  |
| `masks[].invert` | boolean | yes |  |
| `masks[].kind` | string | yes |  |
| `masks[].luminance_range` | object or null | yes | High minus low must be at least 0.01 OkLab L. Null clears the range. |
| `masks[].luminance_range.high` | number | yes | 0 to 1. OkLab L. |
| `masks[].luminance_range.low` | number | yes | 0 to 1. OkLab L. |
| `masks[].luminance_range.softness` | number | yes | at most 0.5; greater than 0. Transition in OkLab L. |
| `masks[].mask_id` | string | yes |  |
| `masks[].name` | string | yes |  |
| `masks[].opacity` | number | yes | 0 to 1. Fraction of mask coverage. |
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

Use uncropped top-left coordinates in 0..1. Radial geometry requires center, radius_x, radius_y, rotation in radians, inner_feather and outer_feather. Linear Gradient requires distinct points. Coverage defaults to 1 at start and 0 at end. Reversing the points swaps the covered side. Invert complements coverage. Brush uses ordered strokes. Radii, feather and Brush diameter use the short side.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `geometry` | object | no |  |  |
| `geometry.center` | object | no |  |  |
| `geometry.center.x` | number | yes |  | 0 to 1. Fraction of reference width from the left. |
| `geometry.center.y` | number | yes |  | 0 to 1. Fraction of reference height from the top. |
| `geometry.end` | object | no |  |  |
| `geometry.end.x` | number | yes |  | 0 to 1. Fraction of reference width from the left. |
| `geometry.end.y` | number | yes |  | 0 to 1. Fraction of reference height from the top. |
| `geometry.inner_feather` | number | no |  | 0 to 1. Fraction of the short side. |
| `geometry.outer_feather` | number | no |  | 0 to 1. Fraction of the short side. |
| `geometry.radius_x` | number | no |  | at most 1; greater than 0. Fraction of the short side. |
| `geometry.radius_y` | number | no |  | at most 1; greater than 0. Fraction of the short side. |
| `geometry.rotation` | number | no |  | Radians. |
| `geometry.start` | object | no |  |  |
| `geometry.start.x` | number | yes |  | 0 to 1. Fraction of reference width from the left. |
| `geometry.start.y` | number | yes |  | 0 to 1. Fraction of reference height from the top. |
| `kind` | `radial` \| `linear_gradient` \| `brush` | yes |  |  |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |
| `strokes` | array of object | no |  | at least 1 item(s). |
| `strokes[].feather` | number | yes |  | 0 to 0.5. Fraction of the short side. At most half the diameter. |
| `strokes[].flow` | number | yes |  | 0 to 1. Fraction of stroke strength. |
| `strokes[].mode` | `paint` \| `erase` | yes |  |  |
| `strokes[].points` | array of object | yes |  | at least 1 item(s). |
| `strokes[].points[].x` | number | yes |  | 0 to 1. Fraction of reference width from the left. |
| `strokes[].points[].y` | number | yes |  | 0 to 1. Fraction of reference height from the top. |
| `strokes[].size` | number | yes |  | at most 1; greater than 0. Diameter as a fraction of the short side. At least one reference pixel. |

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

The top left is (0, 0). The y coordinate increases downwards. By default, coverage is full
at and beyond the start and zero at and beyond the end. It decreases along the ramp.
Reverse the points to cover the opposite side. Moving points keeps custom start and end values.
Set `invert` to true to replace coverage with one minus coverage. For custom values, this can
give a different result from reversing the points.

For a lower slope, start at (0.5, 0.735) and end at (0.5, 0.460).
[Inspect both previews](../workflows.md#adjust-a-lower-slope-on-a-parallel-branch) before changing Exposure.

## `masks.update`

<!-- BEGIN GENERATED: masks.update -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Change fields or complete geometry in masks.add units. Null resets a range. Submit Brush strokes separately. Moving gradient endpoints keeps custom coverage values.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `color_range` | object or null | no |  | Minimum counterclockwise width in degrees is 1. Hue can wrap through zero. Null clears the range. |
| `color_range.hue_end` | number | yes |  | at most 360; greater than 0. OkLCh hue in degrees. |
| `color_range.hue_start` | number | yes |  | at least 0; less than 360. OkLCh hue in degrees. |
| `color_range.min_chroma` | number | no |  | 0.015 to 0.2. OkLCh chroma. |
| `color_range.softness` | number | yes |  | at most 90; greater than 0. Transition in degrees. |
| `deletion_protected` | boolean | no |  |  |
| `enabled` | boolean | no |  |  |
| `geometry` | object | no |  |  |
| `geometry.center` | object | no |  |  |
| `geometry.center.x` | number | yes |  | 0 to 1. Fraction of reference width from the left. |
| `geometry.center.y` | number | yes |  | 0 to 1. Fraction of reference height from the top. |
| `geometry.end` | object | no |  |  |
| `geometry.end.x` | number | yes |  | 0 to 1. Fraction of reference width from the left. |
| `geometry.end.y` | number | yes |  | 0 to 1. Fraction of reference height from the top. |
| `geometry.inner_feather` | number | no |  | 0 to 1. Fraction of the short side. |
| `geometry.outer_feather` | number | no |  | 0 to 1. Fraction of the short side. |
| `geometry.radius_x` | number | no |  | at most 1; greater than 0. Fraction of the short side. |
| `geometry.radius_y` | number | no |  | at most 1; greater than 0. Fraction of the short side. |
| `geometry.rotation` | number | no |  | Radians. |
| `geometry.start` | object | no |  |  |
| `geometry.start.x` | number | yes |  | 0 to 1. Fraction of reference width from the left. |
| `geometry.start.y` | number | yes |  | 0 to 1. Fraction of reference height from the top. |
| `invert` | boolean | no |  |  |
| `luminance_range` | object or null | no |  | High minus low must be at least 0.01 OkLab L. Null clears the range. |
| `luminance_range.high` | number | yes |  | 0 to 1. OkLab L. |
| `luminance_range.low` | number | yes |  | 0 to 1. OkLab L. |
| `luminance_range.softness` | number | yes |  | at most 0.5; greater than 0. Transition in OkLab L. |
| `mask_id` | string | yes |  |  |
| `name` | string | no |  |  |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |
| `opacity` | number | no |  | 0 to 1. Fraction of mask coverage. |
| `range_mode` | `include` \| `exclude_hue` \| `exclude_luminance` \| `exclude_each` \| `exclude_overlap` | no |  |  |
| `strokes` | array of object | no |  | at least 1 item(s). |
| `strokes[].feather` | number | yes |  | 0 to 0.5. Fraction of the short side. At most half the diameter. |
| `strokes[].flow` | number | yes |  | 0 to 1. Fraction of stroke strength. |
| `strokes[].mode` | `paint` \| `erase` | yes |  |  |
| `strokes[].points` | array of object | yes |  | at least 1 item(s). |
| `strokes[].points[].x` | number | yes |  | 0 to 1. Fraction of reference width from the left. |
| `strokes[].points[].y` | number | yes |  | 0 to 1. Fraction of reference height from the top. |
| `strokes[].size` | number | yes |  | at most 1; greater than 0. Diameter as a fraction of the short side. At least one reference pixel. |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `mask_id` | string | yes |  |
| `node_id` | string | yes |  |
<!-- END GENERATED: masks.update -->

A range can be null. Its required fields apply only when you supply an object.
Check `session.describe` before a write. For example, `color_range.min_chroma` accepts 0.015
through 0.2, including both endpoints. A value of 0.008 returns `-32602` with
`data.pointer` set to `/color_range/min_chroma`. The mask and history head stay unchanged.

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
