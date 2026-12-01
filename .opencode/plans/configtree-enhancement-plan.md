# Configtree Enhancement Plan — Buildroot/Kconfig-style configuration

## Goal

Make `configtree` capable of serving as a Buildroot-style package/config menu system by adding input fields, dependency resolution, and range-constrained numeric inputs — while preserving backward compatibility so existing users see zero breakage.

## Current state

configtree today:
- Supports tree hierarchy with expand/collapse (depth-based pipe-delimited nodes)
- Supports checkboxes (`[x]`/`[ ]`) and radio buttons (`(*)`/`( )`)
- Has a filter (`ENABLE_FILTER=true`) with ancestor propagation
- Outputs `VAR_NAME=true/false` pairs by traversing the tree
- Cascading disable: unchecking a parent disables children via `is_disabled` scan
- Good performance for 20-200 items, O(n) tree cache rebuild with O(n²) ancestor propagation

Limitations:
- **No input fields** — no string, int, or hex entry
- **No "depends on" resolution** — no auto-enable of parent dependencies
- **No reverse-dependency check** — no warning when unchecking would break other items
- **No range validation** — no min/max constraints on numeric inputs
- **Output is boolean-only** — no string or numeric values in output

## Extended node data format

New 7-field pipe-delimited format (backward-compatible — old 4-field format still works):

```
depth|id|label|has_kids|type|constraints|depends_on
```

| Field | Position | Description | Example |
|---|---|---|---|
| `depth` | 0 | Nesting level (0=root) | `0`, `1`, `2` |
| `id` | 1 | Unique identifier (used in output var names) | `network`, `max_users` |
| `label` | 2 | Display text (may contain `[x]`, `(*)`, etc.) | `[x] Networking`, `Max Users` |
| `has_kids` | 3 | `true` if expandable/collapsible, `false` if leaf | `true`, `false` |
| `type` | 4 | **(NEW)** Field type: empty, `string`, `int`, or `hex` | `string`, `int`, `hex` |
| `constraints` | 5 | **(NEW)** For `int`/`hex`: `min:max` or `:` for unbound. For `string`/empty: unused. | `1024:65535`, `:` |
| `depends_on` | 6 | **(NEW)** Comma-separated list of dependency IDs | `network,dhcp`, `ssl` |

### Determining the widget type to render

| If type field is... | And label contains... | Render as |
|---|---|---|
| Empty (or field absent) | `[x]` or `[ ]` | Checkbox (current behavior) |
| Empty (or field absent) | `(*)` or `( )` | Radio button (current behavior) |
| Empty (or field absent) | Neither | Plain tree node / section header (current behavior) |
| `string` | Any | Editable string input field |
| `int` | Any | Editable integer input with range validation |
| `hex` | Any | Editable hex input with range validation |

### How existing data is unaffected

Existing nodes use the 4-field format: `depth|id|label|has_kids`. Parser reads fields by position:
- If field count == 4 → `type=""`, `constraints=""`, `depends_on=""` → **identical behavior to today**
- If field count >= 5 → new fields are parsed and new features activate

The existing code extracts `has_kids` via `${rest##*|}` (last pipe-delimited value). As long as `has_kids` remains the 4th field, appending extra fields after it does not change existing parsing. Old code paths that never look at field 5+ simply ignore them.

## Feature 1: Input fields (string/int/hex)

### Visual rendering

Input nodes display their current value after a colon separator, similar to the `form` widget:

```
    Server name: my-server
    Max users: 42
    Listen port: 8080
```

When focused (cursor on the item), the value portion becomes editable. When unfocused, it displays statically.

### Editing interaction

When the cursor is on an input node:

1. **Space / Enter** → Enter inline edit mode
   - The tree display swaps the value area to an input-style editor (reusing `_render_cursor_display` / `cursor_prefix` / `cursor_suffix` from `_input_core`)
   - The existing filter bar area or the tree row itself shows a `> ` prompt with the current value pre-filled
   - Letters/numbers type into the field
   - Arrow keys move cursor within the value
   - Backspace/Delete work normally
   - **Enter** → Commit value, validate (if numeric), exit edit mode
   - **Escape** → Cancel edit, restore previous value

2. **Other keys** (arrows up/down) → Navigate away, committing the current value if dirty

### Validation on commit

```
string:   No validation — any text accepted
int:      Must be all digits AND within min..max if constraints set
hex:      Must match [0-9a-fA-F]+ AND within min..max if constraints set
```

Validation failure shows a modal `msgbox "Invalid value"` and returns to edit mode.

### Output format for input nodes

```
string → VAR_NAME="value"
int    → VAR_NAME=42      (no quotes)
hex    → VAR_NAME=0xff    (no quotes)
bool   → VAR_NAME=true    (existing behavior, unchanged)
```

## Feature 2: "Depends on" — automatic dependency resolution

### Data model

Each node carries an optional `depends_on=id1,id2,...` field listing IDs that must be enabled for this node to function:

```
1|ssl|[x] Enable SSL|true|string||network,crypto
```

When `depends_on` is empty or absent → no dependency behavior (existing behavior)

### Auto-enable on toggle ON

When the user presses Space to check an item:

1. Parse the item's `depends_on` field
2. For each dependency ID, find the corresponding tree node
3. If that node is a checkbox and currently unchecked (`[ ]`), auto-check it (`[x]`)
4. **Recurse** into that dependency's own `depends_on` chain (depth-limited to e.g. 20)
5. **Circular dependency detection**: maintain a `visited` set during recursion; if a node appears twice, break the recursion and issue a modal warning
6. The `_update_tree_cache` redraw shows the newly-checked items

### Reverse-dependency check on toggle OFF

When the user presses Space to uncheck an item:

1. Scan all nodes for `depends_on` references pointing to this item's ID
2. If any nodes reference this item, show a confirmation modal:
   `modal "yesno 'Warning' 'Disabling X will also break: Y, Z. Continue?'"`
3. If confirmed → uncheck this item AND uncheck all nodes that depend on it (recursive, depth-limited with circular check)
4. If cancelled → toggle is rejected, item stays checked

### Reverse-dep scan optimization

Scanning all N nodes for reverse deps on every un-toggle is O(N). For large configs (>500 items), pre-compute a reverse-dependency map:

```bash
# One-time pre-computation after node data is loaded
i=0; while [ "$i" -lt "$count" ]; do
    eval "node=\"\$node_$i\""
    # parse depends_on, for each dep_id:
    #   eval "rev_dep_${dep_id}=\"\${rev_dep_${dep_id}}${i},\""
    i=$((i+1))
done
```

Then on un-toggle: `eval "rdeps=\"\$rev_dep_$id\""` → instant O(1) lookup.

### Cascading disable of children (existing behavior, preserved)

When a checkbox is unchecked, all child nodes remain visually present but are rendered with `is_disabled=true` (dimmed foreground). This behavior is unchanged.

## Performance: Tree cache optimization

### Current bottleneck

`_update_tree_cache` iterates all N nodes on every toggle. For 500+ items, this causes visible redraw delay. The ancestor-propagation scan in the filter path is O(n²).

### Mitigations

1. **Pre-compute parent links** — during initial node parse, store each node's parent index:
   `eval "parent_$i=$parent_idx"`
   This replaces the backward scan in `_update_tree_cache` (lines 3372-3383) with O(1) lookup.

2. **Skip full cache rebuild on simple toggles** — when only a checkbox state changes (not expand/collapse or filter), only re-render the visible rows instead of rebuilding the entire formatted lists.

3. **MAX_FILTER_ITEMS guard** already exists at 5000 — keep this.

4. **Filter-mode batch ancestor propagation** — the backward scan (lines 3333-3351) is already bounds-checked with `MAX_FILTER_ITEMS`. This can be optimized by storing ancestor depth for the forward pass.

## Implementation order

| Step | Feature | Difficulty | Lines | Test impact |
|---|---|---|---|---|
| 1 | Parse new node format fields (type, constraints, depends_on) | Easy | ~15 | None — new fields silently ignored by existing code |
| 2 | Add string input editing to the Space/Enter handler | Medium | ~50 | New — needs configtree_input test |
| 3 | Add int/hex input with range validation | Medium | ~30 | New — needs configtree_int_range test |
| 4 | Extend `configtree()` output parser for string/int/hex values | Easy | ~15 | None — existing bool path unaffected |
| 5 | Add "depends on" auto-enable on toggle ON | Medium | ~50 | New — needs configtree_depends test |
| 6 | Add reverse-dep check on toggle OFF | Medium | ~40 | New — needs configtree_revdep test |
| 7 | Pre-compute parent links for cache optimization | Easy | ~15 | None — internal refactor |
| 8 | Update demo to showcase all new features | Easy | ~30 | Demo wrapper extended, existing tests unchanged |

Total: **~245 lines added** across all features.

## Backward compatibility guarantee

Every feature is gated by the presence of the corresponding pipe-delimited field:

- Old 4-field data → type="" → no input editing, no depends_on → **identical behavior**
- Empty `depends_on` field → no dependency resolution → **identical behavior**
- No `constraints` field → no range validation → **identical behavior**
- The existing `demo_configtree()` at terminal-menus-demo.sh:303-328 uses 4-field data → **unchanged behavior**
- All existing 190 tests → **no expected failures**

## Remaining gaps (post-implementation)

Post-enhancement, these Kconfig features still have no direct equivalent:

| Gap | Workaround |
|---|---|
| **Tristate (y/m/n)** | Radio group: `( ) Built-in / (*) Module / ( ) Disabled` |
| **Complex dep expressions** (`FOO && BAR \|\| BAZ`) | AND-only via comma-separated depends_on; OR unsupported |
| **`choice`/`endchoice` blocks** | Radio groups at same depth already behave like choices |
| **Per-node help text** | `?` key could show a help popup if help data is stored (future) |
| **`source` directive** | Caller can concatenate node data before calling configtree |
| **Conditional defaults** | Caller can pre-set node values based on conditions |