Playground.css provides a small collection of layouts for standalone web tools. The layouts use native CSS Flexbox and Grid rather than JavaScript or a large breakpoint system.

A layout class usually describes how its **direct children** are arranged. A component class describes the appearance of an element. You can combine the two: for example, a panel can also arrange its contents in a stack.

## Page layout

The outer structure of a typical document requires no layout classes. The Foundation layer makes the body a vertical flex container with a minimum height of the visible viewport. The Layout layer constrains direct body headers, main landmarks and footers to a common width.

``` html
<body>
  <header>
    <h1>My developer tool</h1>
    <p>Inspect and transform text.</p>
  </header>

  <main>
    <section class="pg-panel">
      <h2>Input</h2>
      <p>Enter your data here.</p>
    </section>
  </main>

  <footer>
    <p>My developer tool</p>
  </footer>
</body>
```

By default, the page content has a maximum width of `76rem` and horizontal gutters that adapt to the viewport. The main landmark grows to fill spare vertical space. Consequently, the footer sits near the bottom of short pages and follows the content on long pages; it is not fixed to the screen.

Only direct children of the body receive these page-shell rules. For a similarly constrained wrapper elsewhere, use `pg-container`:

``` html
<div class="pg-container">
  <h2>About this tool</h2>
  <p>Everything runs in your browser.</p>
</div>
```

Avoid adding an extra container to an already constrained main landmark unless you intentionally want additional gutters. See [Themes and Customization](Themes-and-Customization) for page width and spacing tokens.

## Choosing a layout

Class | Purpose
----- | -------
`pg-stack` | Vertical sequence of elements.
`pg-inline` | Horizontal, wrapping sequence of related items.
`pg-toolbar` | Horizontal, wrapping groups distributed across the available width.
`pg-actions` | Horizontal, wrapping actions aligned to the start.
`pg-grid` | Automatically sized columns for collections of items.
`pg-split` | Responsive arrangement for larger sections, commonly input and output.
`pg-master-detail` | Responsive narrow master pane with a wider detail pane.
`pg-stat-grid` | Responsive description-list columns for short statistics or metadata.
`pg-form-grid` | Responsive columns with smaller minimum sizes for fields.
`pg-center` | Grid alignment that centers children in both directions.
`pg-field` | Compact group containing a label, control and supporting text.
`pg-scroll` | Scrollable wrapper for content that might exceed its available space.

Several layouts remove the default vertical margins of direct children so that the layout's gap is responsible for spacing. Dialogs and popovers are excluded so their own top-layer margins and positioning are preserved. A heading inside a nested element still has its ordinary typography and margins unless that element is itself a layout container.

## Flex layouts

[Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout) is useful when arranging elements in one main direction.

### Stack

A stack arranges its children vertically and stretches them across the available width by default. It is suitable for form fields, sections of a page and the contents of a panel.

``` html
<section class="pg-panel pg-stack">
  <h2>Settings</h2>
  <div class="pg-field">
    <label for="name">Name</label>
    <input id="name" name="name">
  </div>
  <div class="pg-field">
    <label for="description">Description</label>
    <textarea id="description" name="description"></textarea>
  </div>
  <div class="pg-actions">
    <button type="button">Save settings</button>
  </div>
</section>
```

The action group prevents the button from stretching across the entire panel. To change the spacing between stack items, add a gap utility such as `pg-gap-2` or set the local `--pg-gap` custom property.

### Inline

An inline layout arranges children next to one another and allows them to wrap to another line when necessary.

``` html
<div class="pg-inline pg-gap-2">
  <span class="pg-badge">JSON</span>
  <span class="pg-badge">UTF-8</span>
  <span class="pg-muted">Ready</span>
</div>
```

The items are vertically centered in the normal horizontal writing mode. Use this pattern for related content such as labels, small status indicators or a compact row of controls.

### Toolbar

A toolbar distributes its direct children across the available width. Frequently, it contains a group at the beginning and another group at the end.

``` html
<div class="pg-toolbar">
  <h2>Documents</h2>
  <div class="pg-actions">
    <button type="button" class="pg-secondary">Refresh</button>
    <button type="button">New document</button>
  </div>
</div>
```

The child action group keeps both buttons together. With three direct children, the toolbar distributes all three; it does not automatically distinguish leading and trailing groups.

The toolbar also wraps when space becomes limited. It is only a visual layout and does not add the ARIA toolbar role or keyboard behavior. Ordinary groups of native buttons work without that role.

### Actions

Use an action group when related buttons should stay visually close together instead of spreading across the available width.

``` html
<div class="pg-actions">
  <button type="submit">Run</button>
  <button type="reset" class="pg-secondary">Reset</button>
</div>
```

The default alignment is at the inline start. Add `pg-justify-end` to align the group to the inline end, or `pg-justify-center` to center it. The buttons in this example belong inside a form to perform their native actions.

## Grid layouts

[CSS Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout) is useful when multiple rows and columns should share a consistent structure. Playground.css provides intrinsic grids that respond to the width of their own container.

### Responsive card grid

``` html
<div class="pg-grid">
  <article class="pg-panel">
    <h2>JSON formatter</h2>
    <p>Format structured text.</p>
  </article>
  <article class="pg-panel">
    <h2>Color converter</h2>
    <p>Convert color values.</p>
  </article>
  <article class="pg-panel">
    <h2>Text inspector</h2>
    <p>Inspect character data.</p>
  </article>
</div>
```

The preferred minimum column width is `19rem`. As the container becomes wider, more columns fit; as it becomes narrower, columns move onto additional rows. On a screen narrower than the preferred minimum, a column can still shrink to the available width.

Internally this behavior is based on the following CSS:

``` css
grid-template-columns: repeat(
  auto-fit,
  minmax(min(100%, var(--pg-grid-min)), 1fr)
);
```

`auto-fit` determines how many columns fit, `minmax()` defines their minimum and maximum sizes, and `1fr` lets the columns share the remaining space. This makes the same layout usable inside both a full-width page and a smaller nested panel.

Grid items are aligned to the start of their tracks by default. Add `pg-align-stretch` if you want cards in the same row to have matching heights.

### Split layout

A split layout uses a larger preferred minimum width of `22rem`. It is particularly useful for two content areas that should sit next to each other on a wide screen and stack on a narrow screen.

``` html
<div class="pg-split">
  <section class="pg-panel pg-stack">
    <h2>Source</h2>
    <div class="pg-field">
      <label for="source">Plain text</label>
      <textarea id="source"></textarea>
    </div>
  </section>
  <section class="pg-panel pg-stack">
    <h2>Result</h2>
    <pre tabindex="0"><code>Result appears here.</code></pre>
  </section>
</div>
```

The class is designed for larger items, but does not enforce exactly two columns. For the common two-pane pattern, give it two direct children. The transition to a single column depends on the available width, preferred column width and gap, not on a specific device size.

### Master–detail layout

Use `pg-master-detail` when the first pane should be more compact than the detail pane. The layout uses wrapping Flexbox with different preferred minimum sizes and grow factors; both panes can grow to occupy an entire row on narrow screens.

``` html
<div class="pg-master-detail">
  <section class="pg-panel pg-stack">
    <h2>Items</h2>
    <fieldset>
      <legend>Output format</legend>
      <div class="pg-selection-list">
        <label class="pg-choice">
          <input type="radio" name="format" value="xml" checked> XML
        </label>
        <label class="pg-choice">
          <input type="radio" name="format" value="json"> JSON
        </label>
      </div>
    </fieldset>
  </section>
  <section class="pg-panel pg-stack">
    <h2>Details</h2>
    <p>Static example details.</p>
  </section>
</div>
```

The first ordinary pane has a preferred basis of `--pg-master-detail-master-min` (default `16rem`) and grow factor 1. Subsequent ordinary panes have a preferred basis of `--pg-master-detail-detail-min` (default `32rem`) and grow factor 2. Prefer two panes for a conventional master–detail view. Configure these tokens on the container to suit its available space.

This is only a layout. Selecting an item does not populate the detail pane; supply data yourself or compose the radio-based tabs pattern where the available alternatives are static.

### Statistics grid

Use `pg-stat-grid` on a description list with each term and value wrapped in its own direct-child `div`. The grid makes as many columns as fit without separating a term from its value.

``` html
<dl class="pg-stat-grid">
  <div>
    <dt>Elements</dt>
    <dd>3</dd>
  </div>
  <div>
    <dt>Attributes</dt>
    <dd>2</dd>
  </div>
  <div>
    <dt>Encoding</dt>
    <dd>UTF-8</dd>
  </div>
</dl>
```

The preferred minimum column width is `--pg-stat-grid-min` (default `8rem`). Terms use smaller muted text; values are emphasized and use tabular figures when available. Choose a table instead when the data has meaningful rows and columns.

### Form grid

A form grid has a smaller preferred minimum of `12rem`, which allows multiple related fields to share a row.

``` html
<form class="pg-form-grid">
  <div class="pg-field">
    <label for="width">Width</label>
    <input id="width" name="width" type="number" min="1" value="640">
  </div>

  <div class="pg-field">
    <label for="height">Height</label>
    <input id="height" name="height" type="number" min="1" value="480">
  </div>

  <div class="pg-field pg-col-span-full">
    <label for="caption">Caption</label>
    <textarea id="caption" name="caption"></textarea>
  </div>

  <div class="pg-actions pg-col-span-full">
    <button type="submit">Apply</button>
  </div>
</form>
```

The `pg-col-span-full` utility lets a particular field or action group occupy all the explicit columns, including when the grid becomes a single-column grid.

### Explicit columns

If you need a predictable number of columns instead of an intrinsic grid, combine a grid layout with a column-count utility.

``` html
<div class="pg-grid pg-cols-2 pg-gap-3">
  <div class="pg-panel">First</div>
  <div class="pg-panel">Second</div>
  <div class="pg-panel pg-col-span-full">Full width</div>
</div>
```

Here, the two-column utility overrides the intrinsic column definition from the Layout layer. It does not automatically change back to one column on narrow screens. Prefer the intrinsic layouts for general responsiveness, or provide a custom container query when fixed columns are necessary.

## Centering

Different types of centering serve different purposes.

### Center text

``` html
<footer class="pg-text-center">
  <p>Made with ❤️ in Berlin.</p>
  <p>Source code on <a href="https://github.com/openpotato/playground.css">GitHub</a>.</p>
</footer>
```

This centers the lines of text without changing the footer into a flex container. Separate paragraphs continue to occupy separate lines.

### Center a group of items

``` html
<div class="pg-actions pg-justify-center">
  <button type="button" class="pg-secondary">Cancel</button>
  <button type="button">Confirm</button>
</div>
```

In this example, the flex layout already exists, so the justification utility can distribute its items around the center.

### Center content in both directions

``` html
<div class="pg-preview pg-center">
  <p>Preview content</p>
</div>
```

The preview provides a visual surface and a minimum height; it already centers its content, so `pg-center` is optional here. On a plain element, `pg-center` centers children within the grid tracks but does not give the container a particular height.

## Overflow and scrolling

Wide tables, preformatted output and long values can be larger than their parent container. Wrap content that needs independent scrolling in `pg-scroll`.

``` html
<div class="pg-scroll" tabindex="0" role="region" aria-label="Results table">
  <table>
    <thead>
      <tr>
        <th scope="col">Property</th>
        <th scope="col">Value</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th scope="row">Identifier</th>
        <td>a-very-long-identifier-that-may-require-scrolling</td>
      </tr>
    </tbody>
  </table>
</div>
```

A table directly inside the wrapper retains its intrinsic content width when that is greater than its available width. A labeled and focusable scroll region can also be navigated with the keyboard. Give it a meaningful accessible name, particularly when multiple scroll regions exist.

The wrapper does not impose a maximum height. Set one yourself when you want independent vertical scrolling for a long result.

``` css
.result-scroll {
  max-block-size: 24rem;
}
```

The `pg-scroll-stable` utility can reserve space for a classic scrollbar to reduce layout shifts when content changes.

## Responsive changes based on available space

Most layouts need no additional rules for narrow screens. When a horizontal group should instead become vertical, compose a named query container with the narrow-stack utility:

``` html
<section class="pg-panel pg-query-container">
  <div class="pg-toolbar pg-stack-narrow">
    <h2>Output</h2>
    <div class="pg-actions">
      <button type="button" class="pg-secondary">Copy</button>
      <button type="button">Download</button>
    </div>
  </div>
</section>
```

When the query container's inline size is less than `24rem`, the toolbar changes to a vertical flex layout with stretched items. Other toolbar properties, including wrapping, remain in effect. The query utility acts on a descendant of the query container, not the container itself.

See [Utilities](Utilities) for the full list of layout adjustments and [Practical Examples](Practical-Examples) for complete tool layouts.
