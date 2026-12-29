**Macro Deck 3.1.2 or later is now required.**

You can now reorder segments without losing the selected option and use a display value to select an array item in an action.

## Segmented controls

- **Value changed** now includes `segmentId` and `previousSegmentId`, even in existing layouts. `value` and `previousValue` still report zero-based indices.
- To store the selection by ID, set **Selection format** to `id` in the block editor or add `valueMode="id"` in XML. Index mode remains the default.
- Each choice uses its XML `id` unless you set **Segment ID**. Different controls can reuse names like `off` and `auto`. The editor flags duplicates within a control and offers a choice menu for read-only selections.

```xml
<segmented id="fan" key="fanMode" valueMode="id" interactive="true">
  <text id="fanOff" segmentId="off">Off</text>
  <text id="fanAuto" segmentId="auto">Auto</text>
</segmented>
```

Selecting **Auto** stores `"auto"` in `fanMode`. The event reports `segmentId="auto"` and `value=1`. When switching to ID mode, update your initial JSON and actions to use the same IDs.

## Array indices in actions

- Enter `arr[idx]` or `playlist[idx].title` in **Source target**. Each time the action runs, it reads `idx` from the same source as the array. With `{"arr":["1","2","3"],"idx":2}`, `arr[idx]` returns `"3"`. Index `0` selects the first item and `-1` selects the last.
- **Write display value to variable** and **Copy display value** both support these targets. When copying an array item, enter a **Destination data name** such as `selectedTitle`.
- **Set display value**, **Insert array item**, and **Remove display value** also support named indices. In **Insert before index**, enter `idx` directly.
- If the index changes while **Remove display value** is writing to a variable, the action skips deletion to avoid removing the wrong item.

## Rendering and editor improvements

- Updated the Macro Deck SDK, UI libraries, and CLI to 3.1.2.
- Macro Deck now renders supported inline SVGs at the default 512 px size. Custom Button still handles custom sizes, average color analysis, and SVGs that Macro Deck cannot render.
- Fixed a rendering failure in nested layouts with translucent stacks or repeated rows. Scroll containers now preserve background transparency.
- Custom Button skips unnecessary resource removal requests for installed icons.
- In **Event order**, **Move up** and **Move down** are disabled when the selected event cannot move in that direction.
