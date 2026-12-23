Utility classes provide small, explicit adjustments to an element's appearance or layout. They are defined in the final Playground.css cascade layer, so their normal declarations can override the corresponding styles from the Foundation, Components and Layout layers.

Use a semantic HTML element or a suitable component and layout first, then add utilities where they solve a particular problem. Unlike a full utility-first framework, Playground.css deliberately provides a limited set of classes.

## Combining utilities

``` html
<section class="pg-panel pg-stack pg-gap-3">
  <h2>Output</h2>
  <p class="pg-muted">Ready to process your input.</p>
  <div class="pg-actions pg-justify-end">
    <button type="button">Run</button>
  </div>
</section>
```

The panel provides the surface, the stack arranges the children, the gap utility changes the spacing, and the final two utilities adjust text and action alignment.

The order of class names inside the HTML attribute does not determine which style wins. CSS layer order, selector specificity and declaration order determine the result. Avoid combining contradictory utilities such as `pg-text-start` and `pg-text-end` on the same element.

## Flex utilities

Class | Effect
----- | ------
`pg-flex` | Sets `display: flex`.
`pg-flex-row` | Arranges flex items in the inline direction.
`pg-flex-col` | Arranges flex items in the block direction.
`pg-wrap` | Allows flex items to wrap to additional lines.
`pg-nowrap` | Disables flex wrapping.
`pg-flex-1` | Sets `flex: 1 1 0%` and `min-inline-size: 0` on a flex item.
`pg-grow` | Allows a flex item to grow into available space.
`pg-shrink-0` | Prevents a flex item from shrinking.

Direction and wrapping utilities apply to an existing flex container. The three sizing utilities apply to its children.

``` html
<div class="pg-flex pg-align-center pg-gap-2">
  <input class="pg-flex-1" type="search" aria-label="Filter results">
  <button type="button" class="pg-shrink-0">Search</button>
</div>
```

The input is allowed to grow or shrink with the available space, while the button retains its size. At very narrow widths consider using a wrapping layout or changing the direction of the group.

Use `pg-inline`, `pg-toolbar` or `pg-actions` instead when their existing gap and wrapping behavior already suit your needs.

## Grid utilities

### Column counts

Apply these to a container that already uses a grid layout.

Class | Effect
----- | ------
`pg-cols-1` | One equal-width column.
`pg-cols-2` | Two equal-width columns.
`pg-cols-3` | Three equal-width columns.
`pg-cols-4` | Four equal-width columns.
`pg-cols-5` | Five equal-width columns.
`pg-cols-6` | Six equal-width columns.

Each count uses `repeat(n, minmax(0, 1fr))`. The columns therefore share available space while remaining able to shrink. These utilities do not themselves set `display: grid` and do not implement responsive breakpoints.

### Column spans

Apply these classes to a direct child of a grid container.

Class | Effect
----- | ------
`pg-col-span-1` | Occupies one column.
`pg-col-span-2` | Occupies two columns.
`pg-col-span-3` | Occupies three columns.
`pg-col-span-4` | Occupies four columns.
`pg-col-span-5` | Occupies five columns.
`pg-col-span-6` | Occupies six columns.
`pg-col-span-full` | Occupies all explicit columns from grid line 1 to -1.

``` html
<div class="pg-grid pg-cols-3">
  <div class="pg-panel pg-col-span-2">Main content</div>
  <div class="pg-panel">Aside</div>
  <div class="pg-panel pg-col-span-full">Additional information</div>
</div>
```

Avoid requesting a span that exceeds the number of columns. The browser may create implicit tracks, which can undermine the intended responsive layout. A full-span utility is usually safer when the number of tracks changes automatically.

## Alignment utilities

### Align items

Class | CSS value of align-items
----- | ------------------------
`pg-align-start` | `flex-start`
`pg-align-center` | `center`
`pg-align-end` | `flex-end`
`pg-align-stretch` | `stretch`

### Align an individual item

Apply these utilities to a direct child of a flex or grid layout. They override that item's default alignment without changing the container.

Class | CSS value of align-self
----- | -----------------------
`pg-self-start` | `flex-start`
`pg-self-center` | `center`
`pg-self-end` | `flex-end`
`pg-self-stretch` | `stretch`

``` html
<div class="pg-stack pg-gap-2">
  <span class="pg-badge pg-self-start">Start</span>
  <span class="pg-badge pg-self-center">Center</span>
  <span class="pg-badge pg-self-end">End</span>
  <div class="pg-surface-muted pg-p-2 pg-self-stretch">Stretch</div>
</div>
```

### Justify content

Class | CSS value of justify-content
----- | ----------------------------
`pg-justify-start` | `flex-start`
`pg-justify-center` | `center`
`pg-justify-end` | `flex-end`
`pg-justify-between` | `space-between`
`pg-justify-around` | `space-around`
`pg-justify-evenly` | `space-evenly`

On a horizontal flex container, justification controls the horizontal distribution and alignment controls the vertical alignment in the usual writing mode. On a vertical flex container, those roles change. Grid alignment uses the grid's axes and available track space.

``` html
<div class="pg-actions pg-justify-center">
  <button type="button" class="pg-secondary">Previous</button>
  <button type="button">Next</button>
</div>
```

The alignment utilities do not make an element a flex or grid container. Adding only `pg-justify-center` to an ordinary footer does not reliably center paragraph content. Use `pg-text-center` for centering text.

## Sizing and overflow

Class | Effect
----- | ------
`pg-w-full` | Sets the inline size to 100%.
`pg-h-full` | Sets the block size to 100%.
`pg-min-w-0` | Allows the element's minimum inline size to shrink to zero.
`pg-overflow-auto` | Enables scrolling when content exceeds the element's box.
`pg-overflow-hidden` | Clips overflow without user-operated scrollbars.
`pg-scroll-stable` | Requests stable scrollbar gutters.

Percentage height needs an appropriate containing block with a definite size; `pg-h-full` does not independently create such a height. The min-width utility is helpful when a long value or preformatted text would otherwise stretch a grid or flex item.

Use overflow clipping cautiously because it can conceal content or focus indicators. The dedicated `pg-scroll` layout is convenient for large tables and results because it additionally constrains the inline size.

Scrollbar gutters have an effect on classic scrollbars in supporting browsers; they do not enable scrolling by themselves or necessarily affect overlay scrollbars.

## Container query utilities

Class | Effect
----- | ------
`pg-query-container` | Creates a named query container `pg` with inline-size containment.
`pg-stack-narrow` | Sets flex direction to column and item alignment to stretch when the enclosing named container is narrower than `24rem`.

``` html
<div class="pg-query-container">
  <div class="pg-toolbar pg-stack-narrow">
    <span>Ready</span>
    <button type="button">Continue</button>
  </div>
</div>
```

The outer element receives its width from the surrounding layout. The inner toolbar responds to the actual space available inside that element, which may be narrower than the viewport.

A container query cannot use an element as its own size-query container. Keep the responsive element inside the query container. Inline-size containment can also change intrinsic sizing, so use it on containers whose width is determined by their parent instead of expecting their contents to determine the width.

The stylesheet does not set flex display through `pg-stack-narrow`; combine it with a flex layout. In a browser without container query support, the existing toolbar continues to wrap.

You can also write your own query using the named container:

``` css
@container pg (inline-size >= 30rem) {
  .result-summary {
    display: grid;
    grid-template-columns: 2fr 1fr;
  }
}
```

See [Browser Compatibility](Browser-Compatibility) for progressive enhancement.

## Typography utilities

Class | Effect
----- | ------
`pg-text-start` | Aligns text to the inline start.
`pg-text-center` | Centers text.
`pg-text-end` | Aligns text to the inline end.
`pg-text-pretty` | Requests improved prose wrapping using `text-wrap: pretty`.
`pg-text-pre` | Preserves whitespace and prevents soft line wrapping.
`pg-text-pre-wrap` | Preserves whitespace and permits wrapping, including long unbroken values.
`pg-text-sm` | Sets font size to `0.875rem`.
`pg-text-base` | Sets font size to `1rem`.
`pg-text-lg` | Sets font size to `1.125rem`.
`pg-bold` | Sets font weight to 650.
`pg-mono` | Changes only the font family to the monospace token.
`pg-muted` | Changes only the foreground color to the muted token.
`pg-text-success` | Uses the theme-aware success foreground.
`pg-text-error` | Uses the theme-aware error foreground.
`pg-text-warning` | Uses the theme-aware warning foreground.
`pg-text-info` | Uses the theme-aware information foreground.

``` html
<div class="pg-stack pg-gap-1">
  <p class="pg-bold">Encoding</p>
  <p class="pg-mono">UTF-8</p>
  <p class="pg-muted pg-text-sm">Unicode encoding</p>
</div>
```

Prefer semantic elements when the meaning matters: use headings for document structure, `strong` for importance, and `code` for source code. Typography utilities change presentation, not semantics.

The muted and monospace utilities are independent of text size. Combine them with `pg-text-sm`, `pg-text-base` or `pg-text-lg` when a different size is needed. Use descriptive words with the status colors; do not convey success, error, warning or information by color alone.

### Whitespace and wrapping

``` html
<pre class="pg-text-pre" tabindex="0" role="group"
     aria-label="Unwrapped XML"><code>&lt;library&gt;
  &lt;book id="2" lang="en"&gt;Modern Web Tools&lt;/book&gt;
&lt;/library&gt;</code></pre>

<pre class="pg-text-pre-wrap"><code>&lt;library&gt;
  &lt;book id="2" lang="en"&gt;Modern Web Tools&lt;/book&gt;
&lt;/library&gt;</code></pre>
```

Both modes preserve indentation and line breaks. The unwrapped form relies on a scrollable container for lines wider than the available width; the wrapped form can break long tokens. For bounded code panes, see [Form Controls](Form-Controls#bounded-code-editor-and-output).

## Borders and surfaces

Class | Effect
----- | ------
`pg-border` | Adds a 1px solid border using the border token.
`pg-border-0` | Removes the border.
`pg-rounded` | Applies the normal radius token.
`pg-rounded-0` | Removes the corner radius.
`pg-surface` | Paints the normal surface background.
`pg-surface-muted` | Paints the muted surface background.
`pg-checkerboard` | Paints a theme-aware checkerboard for transparent media; the pattern is removed in forced-colors mode.

``` html
<div class="pg-surface-muted pg-border pg-rounded pg-p-3">
  <p class="pg-m-0">Custom result surface.</p>
</div>
```

These classes only apply their named visual treatment. They do not automatically add the full appearance of `pg-panel`, including its padding and shadow. Use `pg-checkerboard` with `pg-preview-media` when inspecting transparency, and override `--pg-checkerboard-size` to change the pattern size. See [Components](Components#media-preview).

## Spacing

Playground.css provides a shared spacing scale to avoid using arbitrary pixel values throughout a page.

Suffix | Default value | Approximate size at a 16px root font
------ | ------------- | ------------------------------------
0 | `0` | 0px
1 | `0.25rem` | 4px
2 | `0.5rem` | 8px
3 | `0.75rem` | 12px
4 | `1rem` | 16px
5 | `1.5rem` | 24px
6 | `2rem` | 32px

These values come from the custom properties `--pg-space-0` through `--pg-space-6`. The pixel equivalents are approximate because the root font size may differ.

### Padding

Padding is the space inside an element's border. Replace `n` with a number from 0 to 6.

Pattern | CSS property
------- | ------------
`pg-p-n` | `padding`
`pg-px-n` | `padding-inline`
`pg-py-n` | `padding-block`
`pg-ps-n` | `padding-inline-start`
`pg-pe-n` | `padding-inline-end`
`pg-pt-n` | `padding-block-start`
`pg-pb-n` | `padding-block-end`

``` html
<div class="pg-border pg-px-4 pg-py-2">
  Horizontally spacious and vertically compact.
</div>
```

### Margin

Margin is the space outside an element's border. Replace `n` with a number from 0 to 6.

Pattern | CSS property
------- | ------------
`pg-m-n` | `margin`
`pg-mx-n` | `margin-inline`
`pg-my-n` | `margin-block`
`pg-ms-n` | `margin-inline-start`
`pg-me-n` | `margin-inline-end`
`pg-mt-n` | `margin-block-start`
`pg-mb-n` | `margin-block-end`

Every margin family also accepts the suffix `auto`: `pg-m-auto`, `pg-mx-auto`, `pg-my-auto`, `pg-ms-auto`, `pg-me-auto`, `pg-mt-auto` and `pg-mb-auto`. Their effect depends on the layout and the available space.

``` html
<div class="pg-inline">
  <span class="pg-muted">3 results</span>
  <button type="button" class="pg-ms-auto">Export</button>
</div>
```

The automatic start margin can push the button toward the inline end when space is available. Padding and gap do not have an auto variant, and the spacing scale has no negative values.

### Gap

Gap defines the space between items in a flex or grid container, rather than around each individual item.

``` html
<div class="pg-stack pg-gap-2">
  <p>First line</p>
  <p>Second line</p>
</div>
```

Use `pg-gap-0`, `pg-gap-1`, `pg-gap-2`, `pg-gap-3`, `pg-gap-4`, `pg-gap-5` or `pg-gap-6` to override the layout's default spacing. There is no class named just `pg-gap`; `--pg-gap` is a custom property used by layouts.

### Logical edges

The x and y suffixes refer to the inline and block axes, respectively. The s and e suffixes refer to inline start and end, while t and b refer to block start and end. For English text these normally correspond to horizontal, vertical, left, right, top and bottom; for right-to-left text the inline edges reverse.

Class declarations are arranged from broad edge groups to individual edges, with automatic margin variants after numeric variants. Prefer a single utility per affected edge. For example, `pg-p-4 pg-pt-2` means padding on every edge with a different value at block start; the order of the class attribute is not what gives this result.

## Visibility

Class | Effect
----- | ------
`pg-hidden` | Removes the element from layout using `display: none !important`.
`pg-visually-hidden` | Clips an element visually while generally preserving it for assistive technologies.

``` html
<label class="pg-visually-hidden" for="filter">Filter results</label>
<input id="filter" type="search" placeholder="Filter results">
```

A visually hidden label is still a real label. Prefer visible labels where space permits. Do not use the visual hiding class on interactive elements that can receive focus without revealing a visible focus target.

For content that should be unavailable to everyone, use the native `hidden` attribute or `pg-hidden`. Neither is an appropriate mechanism for content that should be visible while keyboard focus is inside it.

The stylesheet guards native hidden states and closed native overlays. Do not attempt to open a closed dialog or inactive popover with a display utility; use the corresponding HTML behavior. See [Accessibility](Accessibility).

## Further reading

See [Layout](Layout) for recommended utility and layout combinations, or [Themes and Customization](Themes-and-Customization) for adjustment at the design-token level.
