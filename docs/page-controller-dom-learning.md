# Page Controller DOM Learning Notes

This document is a source-reading guide for `packages/page-controller/src/dom/index.ts` and its related DOM extraction pipeline. It is intended to help contributors understand how Page Agent turns a live page into a text representation that an LLM can reason about.

## Scope

This note focuses on:

- `packages/page-controller/src/dom/index.ts`
- `packages/page-controller/src/dom/dom_tree/index.js`
- `packages/page-controller/src/dom/dom_tree/type.ts`
- `packages/page-controller/src/dom/getPageInfo.ts`
- the way `PageController` consumes these outputs in `packages/page-controller/src/PageController.ts`

---

## 1. Why this layer exists

`page-controller` is the DOM-facing foundation of the project. Its job is not to call an LLM, but to answer a simpler question:

> Given a real browser page, what should the agent know, and what can it act on?

To do that, this layer has to:

1. walk the current DOM,
2. detect interactive elements,
3. assign stable action indexes such as `[0]`, `[1]`, `[2]`,
4. keep references from those indexes back to real DOM elements,
5. serialize the result into a compact text format for the LLM.

This is the basis for the rest of the system. `core` does not click CSS selectors directly; it consumes the text snapshot and then asks `PageController` to act on element indexes.

---

## 2. The big picture data flow

The main pipeline is:

```text
Live DOM
  ↓
dom_tree/index.js
  ↓
FlatDomTree
  ↓
dom/index.ts
  ├─ flatTreeToString()   → simplified HTML-like text for the LLM
  ├─ getSelectorMap()     → Map<highlightIndex, DOM node>
  └─ getElementTextMap()  → Map<highlightIndex, text line>
```

At the `PageController` level:

```text
PageController.updateTree()
  ├─ getFlatTree(...)
  ├─ flatTreeToString(...)
  ├─ getSelectorMap(...)
  └─ getElementTextMap(...)
```

Relevant entry points:

- DOM extraction entry: `packages/page-controller/src/dom/index.ts:38`
- text serialization: `packages/page-controller/src/dom/index.ts:174`
- selector map creation: `packages/page-controller/src/dom/index.ts:451`
- PageController integration: `packages/page-controller/src/PageController.ts:173`

---

## 3. Core types: flat tree first, text later

The DOM is first represented as a flat structure, not a nested recursive tree.

Definition:

- `FlatDomTree`: `packages/page-controller/src/dom/dom_tree/type.ts:4`
- interactive node shape: `packages/page-controller/src/dom/dom_tree/type.ts:35`

Important fields:

```ts
export interface FlatDomTree {
  rootId: string
  map: Record<string, DomNode>
}
```

Interactive elements carry these fields:

```ts
export interface InteractiveElementDomNode {
  isInteractive: true
  highlightIndex: number
  ref: HTMLElement
}
```

This design matters because:

- the extractor can build and store nodes efficiently,
- each node can be looked up by id,
- interactive nodes keep a direct DOM reference for later actions,
- the tree can later be rebuilt into a recursive structure only when needed for serialization.

---

## 4. `DomConfig`: what can be tuned

`DomConfig` is defined in `packages/page-controller/src/dom/index.ts:24`.

```ts
export interface DomConfig {
  viewportExpansion?: number
  interactiveBlacklist?: (Element | (() => Element))[]
  interactiveWhitelist?: (Element | (() => Element))[]
  includeAttributes?: string[]
  highlightOpacity?: number
  highlightLabelOpacity?: number
}
```

What each field does:

- `viewportExpansion`
  - controls how much of the page is considered when deciding whether something is “in viewport”
  - `-1` means full page
  - `0` means current viewport only
  - positive values expand the viewport rectangle outward
- `interactiveBlacklist`
  - explicitly excludes elements from being treated as interactive
- `interactiveWhitelist`
  - explicitly forces elements to be treated as interactive
- `includeAttributes`
  - adds extra attributes to preserve in the text serialization
- `highlightOpacity`, `highlightLabelOpacity`
  - affect the debugging/overlay visuals used during extraction

Viewport resolution is centralized in `packages/page-controller/src/dom/index.ts:20`.

---

## 5. What “viewport” means in this codebase

The page info helper defines viewport size from the browser window:

- `packages/page-controller/src/dom/getPageInfo.ts:2`
- `packages/page-controller/src/dom/getPageInfo.ts:3`

```ts
const viewport_width = window.innerWidth
const viewport_height = window.innerHeight
```

So the base viewport rectangle is:

- left: `0`
- top: `0`
- right: `window.innerWidth`
- bottom: `window.innerHeight`

The geometric “in viewport” check is implemented in `packages/page-controller/src/dom/dom_tree/index.js:1074`.

For an element rect to count as inside the expanded viewport, it must intersect:

```text
left   = -viewportExpansion
top    = -viewportExpansion
right  = window.innerWidth + viewportExpansion
bottom = window.innerHeight + viewportExpansion
```

Special case:

- if `viewportExpansion === -1`, the code treats the full page as in scope and bypasses the viewport clipping logic.

---

## 6. `getFlatTree(config)`: from DOM to `FlatDomTree`

Main entry:

- `packages/page-controller/src/dom/index.ts:38`

This function does three things.

### 6.1 Normalize blacklist and whitelist

Code:

- blacklist handling: `packages/page-controller/src/dom/index.ts:41`
- whitelist handling: `packages/page-controller/src/dom/index.ts:50`

Both lists accept either:

- a direct `Element`, or
- a function returning an `Element`

That allows delayed lookup for dynamic DOM nodes.

### 6.2 Call the real extractor

The actual DOM walk happens here:

- `packages/page-controller/src/dom/index.ts:59`

```ts
const elements = domTree({ ... }) as FlatDomTree
```

The imported `domTree` implementation comes from:

- `packages/page-controller/src/dom/dom_tree/index.js:23`

That file is the heavy-lifting extractor adapted from browser-use.

### 6.3 Mark newly appeared interactive elements

Code:

- cache definition: `packages/page-controller/src/dom/index.ts:36`
- marking logic: `packages/page-controller/src/dom/index.ts:78`

A `WeakMap<HTMLElement, string>` is used to remember which interactive element references have been seen before.

If an interactive element’s `ref` is not yet in the cache, it is marked:

```ts
node.isNew = true
```

That later changes the rendered index from `[3]` to `*[3]`.

This is a lightweight heuristic for “newly appeared interactive elements”, such as menu items shown after clicking a button.

---

## 7. Visibility, topness, interactivity: three separate filters

One of the most important ideas in this layer is that these are not the same thing:

1. `isVisible`
2. `isTopElement`
3. `isInteractive`

All three are set during DOM tree construction in `dom_tree/index.js`:

- `packages/page-controller/src/dom/dom_tree/index.js:1594`

```js
nodeData.isVisible = isElementVisible(node)
if (nodeData.isVisible) {
  nodeData.isTopElement = isTopElement(node)
  ...
  if (nodeData.isTopElement || isMenuContainer) {
    nodeData.isInteractive = isInteractiveElement(node)
    ...
  }
}
```

This means:

- invisible things are ignored early,
- top-element checks prevent choosing nodes hidden behind overlays,
- interactivity checks decide whether the node should get a clickable index.

### 7.1 `isElementVisible`

Defined at:

- `packages/page-controller/src/dom/dom_tree/index.js:676`

It checks:

- `offsetWidth > 0`
- `offsetHeight > 0`
- computed `visibility !== 'hidden'`
- computed `display !== 'none'`

This is a basic geometry/CSS visibility filter.

### 7.2 `isTopElement`

Defined at:

- `packages/page-controller/src/dom/dom_tree/index.js:962`

This is not a simple CSS rule check. It asks the browser who is actually on top at sampled points.

Algorithm:

1. get the element rects,
2. make sure at least one rect intersects the current viewport region,
3. choose sample points,
4. call `document.elementFromPoint(x, y)`,
5. if the top hit is the element itself or a descendant path leading to it, treat it as top.

Sample point logic:

- `packages/page-controller/src/dom/dom_tree/index.js:1041`

Hit-testing logic:

- `packages/page-controller/src/dom/dom_tree/index.js:1052`

This is important because an element may be visible in layout terms but still be covered by:

- modal masks,
- sticky headers,
- dropdown overlays,
- popovers,
- higher z-index layers.

### 7.3 Does style affect `isTopElement`?

Yes, but indirectly.

The function does not manually reason about `z-index`, `position`, or `pointer-events` one by one. Instead, it relies on the browser’s final hit-testing result via `elementFromPoint`.

So style influences `isTopElement` through rendered behavior:

- `z-index` changes stacking order,
- `position` affects where overlap happens,
- `transform` changes geometry,
- `pointer-events: none` can let hits pass through an overlay,
- `display: none` and `visibility: hidden` affect visibility before the top check.

The key idea is:

> `isTopElement` is based on browser hit-testing, not on manual CSS inference.

---

## 8. How interactive elements are detected

Main function:

- `packages/page-controller/src/dom/dom_tree/index.js:695`

The detection logic is intentionally heuristic-heavy.

### 8.1 Explicit blacklist / whitelist

Very first check:

- blacklist: `packages/page-controller/src/dom/dom_tree/index.js:703`
- whitelist: `packages/page-controller/src/dom/dom_tree/index.js:706`

These override normal detection.

### 8.2 Cursor-based heuristic

The code comments explicitly say the project tried different approaches and found that cursor style works well in practice:

- `packages/page-controller/src/dom/dom_tree/index.js:691`

Interactive cursor values include things like:

- `pointer`
- `text`
- `grab`
- `zoom-in`
- various resize cursors

See:

- `packages/page-controller/src/dom/dom_tree/index.js:715`

If the computed cursor is in the interactive set, the element is treated as interactive immediately.

### 8.3 Native interactive tags

Recognized tags include:

- `a`, `button`, `input`, `select`, `textarea`
- `details`, `summary`, `label`, `option`, `optgroup`, `fieldset`, `legend`

See:

- `packages/page-controller/src/dom/dom_tree/index.js:782`

But they are still filtered out if they are disabled, readonly, inert, or use clearly non-interactive cursors.

Relevant code:

- disable attributes: `packages/page-controller/src/dom/dom_tree/index.js:797`
- element properties: `packages/page-controller/src/dom/dom_tree/index.js:829`

### 8.4 ARIA roles and editable content

The extractor also treats these as interactive:

- `contenteditable`
- ARIA roles such as `button`, `menuitem`, `checkbox`, `tab`, `combobox`, `textbox`, `listbox`, `option`, `scrollbar`

See:

- contenteditable: `packages/page-controller/src/dom/dom_tree/index.js:850`
- ARIA roles: `packages/page-controller/src/dom/dom_tree/index.js:867`

### 8.5 Dropdown and framework-specific heuristics

There is an extra branch to capture UI-library dropdown controls:

- `packages/page-controller/src/dom/dom_tree/index.js:855`

This checks for patterns such as:

- `.button`
- `.dropdown-toggle`
- `data-index`
- `data-toggle="dropdown"`
- `aria-haspopup="true"`

### 8.6 Event listener fallback

The extractor also tries to detect mouse listeners where possible:

- `packages/page-controller/src/dom/dom_tree/index.js:897`

This is a fallback signal for interactivity when tag/role/cursor are not sufficient.

---

## 9. Why menu containers are treated specially

There is a special case around ARIA menu containers:

- `packages/page-controller/src/dom/dom_tree/index.js:1599`

```js
const isMenuContainer = role === 'menu' || role === 'menubar' || role === 'listbox'
if (nodeData.isTopElement || isMenuContainer) {
  nodeData.isInteractive = isInteractiveElement(node)
}
```

This means menu containers can still be checked for interactivity even if they fail the normal top-element rule.

Why this exists:

- floating dropdown/menu structures often have unusual layering,
- the actionable children may live in special popup containers,
- strict top-element filtering can otherwise miss them.

It is essentially a pragmatic exception to preserve menu usability.

---

## 10. `flatTreeToString()`: from structured DOM to LLM-friendly text

Main function:

- `packages/page-controller/src/dom/index.ts:174`

This is the serialization step that makes the DOM understandable to a text-only model.

### 10.1 Rebuild a recursive tree

Although the extractor stores a flat map, `flatTreeToString()` rebuilds a nested `TreeNode` structure for traversal.

Code:

- tree building: `packages/page-controller/src/dom/index.ts:216`
- parent wiring: `packages/page-controller/src/dom/index.ts:260`

This reconstructed tree is only used for serialization.

### 10.2 Default preserved attributes

The serializer keeps a curated list of attributes by default:

- `title`, `type`, `checked`, `name`, `role`, `value`, `placeholder`
- accessibility and state attributes such as `aria-label`, `aria-expanded`, `aria-checked`
- form-linking fields such as `id`, `for`
- popup-related attributes such as `aria-haspopup`, `aria-controls`, `aria-owns`
- `target` for links
- `contenteditable`

Defined at:

- `packages/page-controller/src/dom/index.ts:175`

Additional attributes can be appended through `DomConfig.includeAttributes`.

### 10.3 Glob matching for dynamic attribute sets

Attribute matching supports glob patterns such as `data-*`.

Relevant code:

- glob cache: `packages/page-controller/src/dom/index.ts:94`
- matching: `packages/page-controller/src/dom/index.ts:106`

This allows selective retention of broad attribute families without dumping everything.

### 10.4 Output format

For interactive elements, the serializer emits lines like:

```text
[0]<button >Submit />
[1]<a target=_blank>Docs />
```

If the element is newly appeared:

```text
*[2]<div role=menuitem>Delete />
```

This logic is built here:

- `packages/page-controller/src/dom/index.ts:352`

### 10.5 Why text under clickable descendants is handled carefully

The serializer uses:

- `getAllTextTillNextClickableElement()`: `packages/page-controller/src/dom/index.ts:421`

This collects text from the current node downward, but stops when another clickable element is encountered.

That matters because the agent needs a concise label for an interactive element, without accidentally pulling in the text of nested unrelated controls.

### 10.6 Avoiding duplicated information

Before attributes are rendered, the serializer removes redundant data.

Examples:

- duplicate attribute values are deduplicated,
- `role` is removed if it repeats the tag name,
- `aria-label`, `placeholder`, or `title` are removed when they match the visible text.

This logic lives at:

- `packages/page-controller/src/dom/index.ts:307`
- `packages/page-controller/src/dom/index.ts:329`
- `packages/page-controller/src/dom/index.ts:334`

This is a compression step. The LLM sees less noise and more signal.

### 10.7 Scrollable container metadata

The serializer also emits special metadata for scrollable regions:

- `packages/page-controller/src/dom/index.ts:362`

Example shape in output:

```text
[7]<div data-scrollable="left=0, top=200, bottom=800"> ... />
```

This gives the agent more context about actionable scrolling containers.

### 10.8 How plain text nodes are emitted

Text nodes are emitted only when they are not already represented by a clickable ancestor.

The guard is:

- `packages/page-controller/src/dom/index.ts:274`
- `packages/page-controller/src/dom/index.ts:398`

This avoids output like:

```text
[0]<button >Submit />
Submit
```

That duplication would waste context.

---

## 11. Indexes are the bridge from LLM output back to the DOM

Once the text is generated, `dom/index.ts` builds two important maps.

### 11.1 `getSelectorMap(flatTree)`

Defined at:

- `packages/page-controller/src/dom/index.ts:451`

This creates:

```ts
Map<number, InteractiveElementDomNode>
```

That is how later commands like `clickElement(3)` resolve index `3` back to a real `HTMLElement`.

### 11.2 `getElementTextMap(simplifiedHTML)`

Defined at:

- `packages/page-controller/src/dom/index.ts:465`

This creates:

```ts
Map<number, string>
```

where the string is the text line shown to the model. It is mainly used for status messages and action feedback.

---

## 12. Highlight lifecycle and cleanup

Interactive elements are visually highlighted during extraction. Those overlays must be cleaned up when the page changes.

Cleanup function:

- `packages/page-controller/src/dom/index.ts:483`

The module then registers cleanup on multiple navigation signals:

- `popstate`: `packages/page-controller/src/dom/index.ts:495`
- `hashchange`: `packages/page-controller/src/dom/index.ts:499`
- `beforeunload`: `packages/page-controller/src/dom/index.ts:503`
- Navigation API `navigate`: `packages/page-controller/src/dom/index.ts:510`
- polling fallback: `packages/page-controller/src/dom/index.ts:516`

This matters because highlights are injected DOM artifacts. Without cleanup, they would linger across route changes.

---

## 13. How `PageController` consumes this module

`PageController.updateTree()` is the integration point:

- `packages/page-controller/src/PageController.ts:173`

The method does the following in order:

1. dispatch `beforeUpdate`,
2. disable pointer events on the mask if needed,
3. clean up old highlights,
4. extend the blacklist with `[data-page-agent-not-interactive]`,
5. call `dom.getFlatTree(...)`,
6. call `dom.flatTreeToString(...)`,
7. build `selectorMap`,
8. build `elementTextMap`,
9. mark the tree as indexed,
10. restore mask pointer blocking,
11. dispatch `afterUpdate`.

See:

- DOM refresh call: `packages/page-controller/src/PageController.ts:190`
- string snapshot creation: `packages/page-controller/src/PageController.ts:195`
- selector map creation: `packages/page-controller/src/PageController.ts:198`
- text map creation: `packages/page-controller/src/PageController.ts:201`

This is the operational contract for the rest of the system:

- no index-based action should happen before indexing,
- all actions depend on the latest extracted selector map.

---

## 14. Practical mental model for reading this code

A useful way to read this subsystem is:

### Layer 1: browser truth gathering
`dom_tree/index.js`

This layer asks:

- Is the node visible?
- Is it topmost enough to interact with?
- Is it likely interactive?
- What are its children and attributes?
- Should it get a highlight index?

### Layer 2: agent-facing serialization
`dom/index.ts`

This layer asks:

- How do we compress the extracted DOM into a small but useful text format?
- Which attributes matter to the LLM?
- How do we avoid redundant text?
- How do we preserve an index → element mapping?

### Layer 3: runtime controller integration
`PageController.ts`

This layer asks:

- When do we refresh the tree?
- How do we expose browser state to the agent?
- How do actions later resolve indexes back into concrete DOM nodes?

---

## 15. Source-reading checklist

If you want to keep studying this package, the next files to read are:

1. `packages/page-controller/src/actions.ts`
   - how click/input/scroll are simulated after an index is resolved
2. `packages/page-controller/src/PageController.ts`
   - how indexing and actions are orchestrated
3. `packages/page-controller/src/mask/SimulatorMask.ts`
   - how user interaction is blocked during automation
4. `packages/core/src/tools/index.ts`
   - how these DOM capabilities are exposed as agent tools

---

## 16. Summary

`packages/page-controller/src/dom/index.ts` is the bridge between raw browser DOM and agent reasoning.

Its role is not just “convert DOM to string”. It also:

- coordinates DOM extraction,
- preserves actionability through numeric indexes,
- compresses DOM structure into a text representation,
- filters out noise through visibility/top/interactivity checks,
- keeps enough metadata for later execution and feedback.

In short:

> this module defines what the LLM sees as the page, and how that view stays connected to real DOM operations.
