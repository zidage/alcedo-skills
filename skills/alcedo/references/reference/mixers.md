# Mixer commands

Use `nodes.graph` to find the Mixer, its ordered `inputs` and the producer of each port.
The last Layer input is the foreground. Parallel inputs have equal priority.
Reordering changes the list of ports. Reconnecting changes the producer on one port.
Read the graph again after each change. Follow the [write and recovery rules](nodes.md#recover-a-write).
Replace sample IDs with the current IDs before each call.

## `mixers.add_input`

<!-- BEGIN GENERATED: mixers.add_input -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Append a clean Grade at the split, or use an existing producer_id.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |
| `producer_id` | string | no |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `node_id` | string | no |  |
<!-- END GENERATED: mixers.add_input -->

Omit producer_id for a clean Grade. An invalid producer or a cycle fails.

```bash
alcedo-cli --json call mixers.add_input '{"node_id":"mix.a"}'
```

## `mixers.reconnect`

<!-- BEGIN GENERATED: mixers.reconnect -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Replace one port's producer. Preserve other readers.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |
| `port_id` | string | yes |  |  |
| `producer_id` | string | yes |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `node_id` | string | no |  |
<!-- END GENERATED: mixers.reconnect -->

An obsolete port or a connection that creates a cycle fails.

```bash
alcedo-cli --json call mixers.reconnect '{"node_id":"mix.a","port_id":"port.b","producer_id":"grade.c"}'
```

## `mixers.remove_input`

<!-- BEGIN GENERATED: mixers.remove_input -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Remove one named input. Keep at least two.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |
| `port_id` | string | yes |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `node_id` | string | no |  |
<!-- END GENERATED: mixers.remove_input -->

A Mixer needs at least two inputs after removal.

```bash
alcedo-cli --json call mixers.remove_input '{"node_id":"mix.a","port_id":"port.c"}'
```

## `mixers.reorder`

<!-- BEGIN GENERATED: mixers.reorder -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Supply every port ID once in saved order.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |
| `order` | array of string | yes |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `node_id` | string | no |  |
<!-- END GENERATED: mixers.reorder -->

Give each existing port once. Missing or repeated IDs fail.

```bash
alcedo-cli --json call mixers.reorder '{"node_id":"mix.a","order":["port.b","port.a"]}'
```

## `mixers.convert`

<!-- BEGIN GENERATED: mixers.convert -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Change Mixer kind without changing bindings.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `kind` | `parallel` \| `layer` | yes |  |  |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `node_id` | string | no |  |
<!-- END GENERATED: mixers.convert -->

Use parallel or layer. A Grade ID fails.

```bash
alcedo-cli --json call mixers.convert '{"node_id":"mix.a","kind":"layer"}'
```

## `mixers.set_mode`

<!-- BEGIN GENERATED: mixers.set_mode -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Set the Layer blend mode.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `mode` | `normal` \| `color` \| `luminosity` \| `multiply` \| `add` \| `screen` \| `soft_light` \| `difference` | yes |  |  |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `node_id` | string | no |  |
<!-- END GENERATED: mixers.set_mode -->

A Parallel Mixer has no Layer mode.

```bash
alcedo-cli --json call mixers.set_mode '{"node_id":"mix.a","mode":"screen"}'
```

## `mixers.remove`

<!-- BEGIN GENERATED: mixers.remove -->
Changes state: yes. In a GUI session it needs agent control (`control.acquire`).

Bypass each surviving consumer with an explicit edge. Additional Mixer IDs are removed together.

**Parameters**

| Name | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `additional_mixers` | array of string | no |  |  |
| `bypass` | array of object | yes |  |  |
| `bypass[].from_node` | string | yes |  |  |
| `bypass[].from_port` | string | yes |  |  |
| `bypass[].to_node` | string | yes |  |  |
| `bypass[].to_port` | string | yes |  |  |
| `node_id` | string | yes |  |  |
| `note` | string | no |  |  |

**Result**

| Field | Type | Always | Notes |
| --- | --- | --- | --- |
| `head_commit` | string or null | yes |  |
| `node_id` | string | no |  |
<!-- END GENERATED: mixers.remove -->

Every surviving reader needs a bypass. Missing bindings fail.

```bash
alcedo-cli --json call mixers.remove '{"node_id":"mix.a","bypass":[{"from_node":"grade.a","from_port":"image","to_node":"drt","to_port":"image"}]}'
```
