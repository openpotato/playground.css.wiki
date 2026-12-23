Components are the visual building blocks of a playground. The Components layer styles ordinary HTML elements and provides classes for common surfaces, labels, actions and interactive regions.

The library does not create component instances or maintain JavaScript component state. An ordinary native element keeps its semantics, behavior and browser APIs. Component classes change the appearance, while the [Layout](Layout) and [Utilities](Utilities) layers control composition and explicit overrides.

## Component overview

| Component | HTML element or class | Purpose |
| --- | --- | --- |
| Panel | `pg-panel` | Bordered surface for a group of content. |
| Note | `pg-note` | Contextual information or explanation. |
| Preview | `pg-preview` | Centered preview or output region. |
| Media preview | `pg-preview-media`, `pg-checkerboard`, `pg-preview-placeholder` | Aspect-ratio frame for media or an empty state. |
| Badge | `pg-badge` | Compact status or metadata label. |
| Brand | `pg-brand` | Site identity or brand link. |
| Form controls | Native inputs, selects, textareas and fieldsets | User input and selection. |
| Selection list | `pg-selection-list`, `pg-choice` | Group of native radio or checkbox rows, or application-managed buttons. |
| Code panes | `pg-code-editor`, `pg-code-output`, `pg-code-output-auto` | Bounded source editor and readable output. |
| Theme switch | `pg-theme-switch` | Native radio group for choosing a color scheme. |
| Button | Native button or `pg-button` | Action or button-styled navigation link. |
| Secondary and quiet | `pg-secondary`, `pg-quiet` | Alternative button treatments. |
| Disclosure | `details`, `summary` | Expandable native section. |
| Table | `table` and table variant classes | Structured tabular information. |
| Progress and meter | `progress`, `meter` | Processing progress and scalar measurements. |
| Tabs | `pg-tabs`, `pg-tab-panel` | Radio-based views with CSS-controlled panels. |
| Dialog | `dialog` | Native dialog, including modal behavior when opened as a modal. |
| Popover | `popover` attribute, optional `pg-popover-anchor` | Native transient top-layer content. |
| Skip link | `pg-skip-link` | Keyboard navigation to a main content landmark. |

All classes are used directly in HTML. No registration or initialization is required.

## Panels, notes and previews

### Panel

A panel is a visual container for related information or controls. It provides a themed surface, border, rounded corners, padding and subtle shadow.

``` html
<section class="pg-panel" aria-labelledby="input-heading">
  <header>
    <h2 id="input-heading">Source document</h2>
    <p>Enter the document to inspect.</p>
  </header>

  <div class="pg-field">
    <label for="source">XML source</label>
    <textarea id="source" rows="6"></textarea>
  </div>
</section>
```

The optional direct-child header has separate spacing. The panel does not automatically arrange its children using Flexbox or Grid. Add `pg-stack`, `pg-grid` or another layout class where needed.

``` html
<section class="pg-panel pg-stack">
  <h2>Results</h2>
  <div class="pg-note">The result is ready.</div>
  <pre><code>{ "elements": 3 }</code></pre>
</section>
```

Use a semantic `section` when the panel has a heading and a distinct purpose. A plain `div` is suitable when the panel is only a visual grouping.

The appearance is derived primarily from `--pg-surface`, `--pg-border`, `--pg-radius`, `--pg-panel-padding` and `--pg-shadow`. See [Themes and Customization](Themes-and-Customization).

### Note

Use a note for supplementary instructions, contextual information or an explanation that should stand out from surrounding text.

``` html
<aside class="pg-note">
  <strong>Local processing</strong>
  <p>This example processes data in the browser without uploading it.</p>
</aside>
```

A note uses the muted surface color, a logical accent border on its inline-start edge and a smaller corner radius. The accent border follows the direction of the text.

Use the status variants below for meaningful feedback. A note does not automatically announce new content to a screen reader. For dynamically updated information, use an appropriate live region as described in [Accessibility](Accessibility).

### Status colors

Use a status modifier together with the base note or badge class. The status foreground and border use the corresponding theme-aware color, while the background mixes a small amount of that color with the active surface.

| Meaning | Note modifier | Badge modifier | Text utility |
| --- | --- | --- | --- |
| Success | `pg-note-success` | `pg-badge-success` | `pg-text-success` |
| Error | `pg-note-error` | `pg-badge-error` | `pg-text-error` |
| Warning | `pg-note-warning` | `pg-badge-warning` | `pg-text-warning` |
| Information | `pg-note-info` | `pg-badge-info` | `pg-text-info` |

``` html
<div class="pg-stack pg-gap-2">
  <div class="pg-note pg-note-success">Both records are valid.</div>
  <div class="pg-note pg-note-warning">One title is missing.</div>
  <span class="pg-badge pg-badge-error">Invalid document</span>
  <p class="pg-text-info">Showing rows 1–10.</p>
</div>
```

The four color tokens are `--pg-success`, `--pg-error`, `--pg-warning` and `--pg-info`. Use meaningful text for each status; classes provide visual treatment only and do not assign ARIA roles or announce updates. See [Themes and Customization](Themes-and-Customization#colors) and [Accessibility](Accessibility).

### Preview

Use a preview to display generated output, an image, a drawing surface or an empty state.

``` html
<div class="pg-preview">
  <div>
    <strong>No document selected</strong>
    <p class="pg-muted">Choose a local file to see its preview.</p>
  </div>
</div>
```

The preview centers its contents on both axes with CSS Grid and has a default minimum block size of `10rem`. It includes padding, a dashed border and automatic overflow scrolling.

The preview container does not generate any visual content by itself:

``` html
<div class="pg-preview">
  <img src="diagram.png" alt="Example document preview">
</div>
```

Provide the displayed media or output in your application. If a preview is a keyboard-scrollable region, give it an accessible name and a suitable focus target.

### Media preview

Use `pg-preview-media` for one direct image, canvas, SVG or video child that should fit inside a predictable frame. Unlike the general preview, it uses an aspect ratio rather than a fixed minimum height and scales the media with `object-fit: contain`. Set `--pg-preview-media-ratio` on the frame or an ancestor to change the default `8 / 5` ratio.

``` html
<figure class="pg-stack pg-gap-1" style="max-inline-size: 16rem">
  <div class="pg-preview-media pg-checkerboard"
       style="--pg-preview-media-ratio: 2 / 1">
    <img src="diagram.png" alt="Example diagram with transparent areas">
  </div>
  <figcaption>Image preview</figcaption>
</figure>
```

Add the optional `pg-checkerboard` utility when transparent areas should be distinguishable from opaque pixels. Its size comes from `--pg-checkerboard-size`; the pattern is removed in forced-colors mode. Omit the class for a solid themed surface.

For an empty state, replace the media with a single placeholder. A textual placeholder can grow beyond the preferred aspect ratio if longer text or increased font size requires it.

``` html
<div class="pg-preview-media" style="--pg-preview-media-ratio: 2 / 1">
  <span class="pg-preview-placeholder pg-muted pg-text-sm">No image selected</span>
</div>
```

Provide alternative text for informative media and keep interactive controls outside the frame when possible. The component does not choose, decode, upload or render a file by itself. See the [media showcase](https://openpotato.github.io/playground.css/#media-browser).

## Labels and branding

### Badge

A badge is a small, rounded label for short information such as a file format, state or category.

``` html
<div class="pg-inline pg-gap-2">
  <span class="pg-badge">XML</span>
  <span class="pg-badge">UTF-8</span>
  <span class="pg-badge">Well-formed</span>
</div>
```

A badge is not a button, link or automatically announced notification. Keep its text short and informative. If a result changes after a user action, update the label through your application and consider an appropriately named status region.

### Brand

The brand class provides a compact, slightly emphasized identity for a site or tool. It removes the ordinary link underline when used on a brand link.

``` html
<header class="pg-toolbar">
  <a class="pg-brand" href="./">XML inspector</a>
  <a href="https://github.com/openpotato/playground.css/wiki">Documentation</a>
</header>
```

Use a real link if the brand navigates to the home page. Use a non-interactive element such as a span if it has no destination.

## Native form controls

Inputs, selects, textareas, fieldsets and legends are styled automatically. You do not need a component class to obtain a consistent control appearance.

``` html
<div class="pg-field">
  <label for="format">Output format</label>
  <select id="format" name="format">
    <option value="xml">XML</option>
    <option value="json">JSON</option>
  </select>
</div>
```

The [Form Controls](Form-Controls) chapter describes input types, dropdown variants, code editors, native validation, help and error text, choice descriptions and selection lists. Use ordinary `pg-choice` labels for independent controls, or place them directly inside `pg-selection-list` for full-width rows.

## Theme switch

The theme switch is a radio-based segmented control. Native radios determine the selected theme when the root element does not have an explicit `data-theme` attribute.

``` html
<div class="pg-theme-switch" role="radiogroup" aria-label="Color theme">
  <label><input type="radio" name="theme" value="auto" checked>System</label>
  <label><input type="radio" name="theme" value="light">Light</label>
  <label><input type="radio" name="theme" value="dark">Dark</label>
</div>
```

Use one root theme switch per document with direct child labels and a radio directly inside each label. The actual radios are visually hidden but remain keyboard-operable. The selected label and focused label receive distinct visible styling. If the browser lacks `:has()`, the switch is hidden and the system theme remains the default.

[Themes and Customization](Themes-and-Customization) explains the exact values, precedence rules and how to force or persist a theme.

## Buttons and action links

Buttons and links have different purposes:

+ A button performs an action, submits a form or changes application state.
+ A link navigates to another resource or a location within the document.

Both may use a similar visual treatment, but their semantics should remain correct.

### Default button

Native buttons have a filled appearance and use the accent color and contrasting foreground text.

``` html
<button type="button">Inspect document</button>
```

The button does not inspect a document by itself. Add application logic or use a native HTML feature such as a declarative popover action.

Set `type="button"` for a non-submitting button inside a form. Otherwise, a button inside a form can submit it by default.

### Button variants

| Class or element | Appearance |
| --- | --- |
| `button` or `input[type="submit"]` | Filled primary action. |
| `input[type="reset"]` | Secondary treatment by default. |
| `pg-secondary` | Outlined action on a themed surface. |
| `pg-quiet` | Borderless, transparent visual treatment. |
| `pg-button` on a link | Filled button appearance while retaining link semantics. |

``` html
<div class="pg-actions">
  <button type="button">Inspect</button>
  <button type="button" class="pg-secondary">Options</button>
  <button type="button" class="pg-quiet">Cancel</button>
  <button type="button" disabled>Unavailable</button>
</div>
```

The `pg-actions` class belongs to the Layout layer. It groups buttons with compact spacing and allows them to wrap.

There is no `pg-primary` class. The filled appearance is the default. Do not combine the secondary and quiet variants on one element.

### Action links

When navigation should have a button appearance, add `pg-button` to an anchor element:

``` html
<a class="pg-button" href="playground.css" download>Get the stylesheet</a>

<a class="pg-button pg-secondary" href="#results">View results</a>
```

An anchor with `pg-button` is still a link. An ordinary link does not support the native `disabled` attribute. If the destination is unavailable, choose meaningful non-interactive content or handle the state explicitly; do not make an anchor appear disabled while leaving it activatable without explanation.

Use actual buttons for operations that do not navigate.

### Hover, press and disabled states

Hover treatment is restricted to devices with a primary pointer that can hover. The pressed state changes the button's border color. Fast color transitions are enabled only when the user has not requested reduced motion.

Native disabled controls are visually subdued and retain their disabled behavior. CSS does not simulate disabled semantics for links or generic elements.

Custom button colors are derived from `--pg-accent`, `--pg-on-accent`, `--pg-focus`, the surface tokens and `--pg-control-border`.

## Native disclosure

A disclosure presents optional content that can be expanded or collapsed by the user. Use the native `details` and `summary` elements.

``` html
<details>
  <summary>Show example input</summary>
  <p>Enter an XML document with a single root element.</p>
  <pre><code>&lt;library/&gt;</code></pre>
</details>
```

The summary should be the first child. It provides the visible, keyboard-operable disclosure control. The content follows it.

Set the `open` attribute to display the content initially:

``` html
<details open>
  <summary>Document settings</summary>
  <p>Encoding: UTF-8</p>
</details>
```

Native disclosure elements receive a themed bordered surface, padding and rounded corners. When available, newer CSS features animate the intrinsic expansion and collapse of the content. The disclosure still opens and closes natively when those animation features are unavailable.

Do not replace an ordinary disclosure with a scripted generic element only to obtain a visual effect.

## Tables and data displays

### Semantic tables

Use a table when the content represents rows and columns of related information.

``` html
<table>
  <caption>Document properties</caption>
  <thead>
    <tr>
      <th scope="col">Property</th>
      <th scope="col">Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Root element</th>
      <td>library</td>
    </tr>
    <tr>
      <th scope="row">Encoding</th>
      <td>UTF-8</td>
    </tr>
  </tbody>
</table>
```

The stylesheet supplies a full-width table, collapsed borders, consistent cell padding, shaded column headers and row dividers. The final body row does not receive a trailing row divider by default.

The caption and scope attributes help explain the table's structure to users and assistive technologies.

### Table variants

| Class | Apply to | Effect |
| --- | --- | --- |
| `pg-table-striped` | Table | Shades even-numbered body rows. |
| `pg-table-bordered` | Table | Adds borders around every header and data cell, including the final row. |
| `pg-table-compact` | Table | Reduces the cell padding. |
| `pg-numeric` | Header or data cell | Aligns at the logical end and requests tabular numerals. |

These variants are composable:

``` html
<table class="pg-table-striped pg-table-compact">
  <caption>Element counts</caption>
  <thead>
    <tr>
      <th scope="col">Element</th>
      <th scope="col" class="pg-numeric">Count</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">library</th>
      <td class="pg-numeric">1</td>
    </tr>
    <tr>
      <th scope="row">book</th>
      <td class="pg-numeric">2</td>
    </tr>
  </tbody>
</table>
```

Use tabular numerals for comparable numeric data. They occupy equal-width figure positions when the chosen font provides them. The class uses logical end alignment rather than assuming a left-to-right writing direction.

### Wide tables

Wrap a wide table in a scroll container rather than allowing it to force the entire page to scroll horizontally:

``` html
<div class="pg-scroll" tabindex="0" role="region" aria-label="Document properties">
  <table class="pg-table-bordered">
    <thead>
      <tr>
        <th scope="col">Property</th>
        <th scope="col">Value</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th scope="row">Namespace</th>
        <td>https://example.com/documents/library</td>
      </tr>
    </tbody>
  </table>
</div>
```

A table directly inside `pg-scroll` receives an intrinsic minimum inline size of `max-content`. The user can reach wide content by scrolling the wrapper. Keep the focusable scroll region named and test keyboard scrolling.

The stylesheet does not implement sorting, filtering, row selection, pagination, virtualization or editable grid cells. Those behaviors belong to your application.

### Progress and meter

Use a native progress element to indicate the completion of a task:

``` html
<div class="pg-field">
  <label for="processing">Processing document</label>
  <progress id="processing" value="68" max="100">68%</progress>
</div>
```

Omit the `value` attribute for native indeterminate progress when the amount of work is unknown. Your application is responsible for updating the value.

A meter indicates a scalar measurement within a known range, rather than completion of a task:

``` html
<div class="pg-field">
  <label for="capacity">Storage use</label>
  <meter id="capacity" min="0" max="100" low="20" high="80"
         value="42">42%</meter>
</div>
```

Both elements receive a common full-width track size while retaining native rendering and semantics. Their visual presentation is platform-dependent.

## Radio-based tabs

Use `pg-tabs` when a small number of alternative views share the same space, such as a source view and an output view. The library uses native radio buttons rather than implementing a separate scripted tab widget.

### Basic example

``` html
<div class="pg-tabs" role="group" aria-label="Document views">
  <input type="radio" name="view" id="view-source" checked
         aria-controls="panel-source">
  <label for="view-source">Source</label>
  <section class="pg-tab-panel" id="panel-source" aria-label="Source">
    <pre tabindex="0"><code>&lt;library/&gt;</code></pre>
  </section>

  <input type="radio" name="view" id="view-result"
         aria-controls="panel-result">
  <label for="view-result">Result</label>
  <section class="pg-tab-panel" id="panel-result" aria-label="Result">
    <p>Example result: well-formed XML.</p>
  </section>
</div>
```

The markup must follow an exact repeated sequence:

1. Direct-child radio input.
2. Immediately following direct-child label.
3. Immediately following direct-child element with `pg-tab-panel`.

All radios in a group share one name. Each input has a unique ID, and the label's `for` attribute matches that ID. Each panel also has a unique ID, which is referenced by the radio's `aria-controls`. Select one radio initially using `checked`.

Use a different radio name for every independent tab group.

### How it works

The stylesheet visually hides the radios without disabling native focus or keyboard operation. Flex ordering places the labels before the active full-width content panel.

The checked radio determines the visible panel. An inactive panel remains hidden even if it also carries a normal layout class.

``` html
<section class="pg-tab-panel pg-stack" id="panel-result" aria-label="Result">
  <p>Example result</p>
  <pre><code>{ "valid": true }</code></pre>
</section>
```

Do not add unrelated elements or wrappers between the radio, label and panel. The CSS relies on their sibling relationships.

### Keyboard and accessibility considerations

The radio group uses native radio behavior. A user can select its options with the keyboard according to the browser's radio-group interaction. The visible label receives the focus outline.

Do not add `role="tablist"`, `role="tab"` or `aria-selected` to this CSS-only pattern. It does not implement the ARIA tab widget's dynamic selection and focus-management model. If your application needs that exact interaction pattern, implement and test the corresponding accessible behavior separately.

The radio selection is document state. Playground.css does not synchronize it with a URL, storage or an application router.

## Dialogs and popovers

A dialog provides a dedicated space for content such as a confirmation or small form. A popover presents transient contextual information or controls. Native HTML manages their open state and top-layer behavior.

The stylesheet supplies a centered, scrollable surface with a themed background, border, padding, corner radius and shadow. The default inline size is at most `28rem`, leaving room around the viewport edges. It also limits the block size so long content can scroll.

Do not simulate dialogs or popovers by changing a generic element's `display` property.

### Opening a modal dialog

Use the native dialog element. Modern browsers that support native invoker commands can open it declaratively:

``` html
<button type="button" commandfor="settings-dialog" command="show-modal">
  Open settings
</button>

<dialog id="settings-dialog" aria-labelledby="settings-heading">
  <form method="dialog" class="pg-stack">
    <h2 id="settings-heading">Settings</h2>
    <p>Choose additional output options.</p>
    <label class="pg-choice">
      <input type="checkbox" checked>
      Include metadata
    </label>
    <div class="pg-actions">
      <button type="submit" value="close">Close</button>
    </div>
  </form>
</dialog>
```

The declarative button requires the browser's [Invoker Commands API](https://developer.mozilla.org/en-US/docs/Web/API/Invoker_Commands_API). Opening a modal dialog makes interaction with the surrounding document unavailable until the dialog is dismissed.

A form using `method="dialog"` closes its containing dialog instead of navigating to a form action. The button value can be used as the result of the dialog operation.

### Opening a dialog with application JavaScript

For environments without declarative dialog commands, or when application logic determines whether the dialog should open, use the standard browser API instead:

``` html
<button type="button" id="show-help">Show help</button>

<dialog id="help-dialog" aria-labelledby="help-heading">
  <h2 id="help-heading">Help</h2>
  <p>Choose an input file and review the result.</p>
  <form method="dialog">
    <button type="submit">Close</button>
  </form>
</dialog>

<script>
  const dialog = document.querySelector("#help-dialog");
  document.querySelector("#show-help").addEventListener("click", () => {
    dialog.showModal();
  });
</script>
```

This JavaScript is application code, not a dependency of Playground.css. The library does not provide a dialog controller.

### Centered popover

A native popover can be opened or closed through a button using the `popovertarget` attribute:

``` html
<button type="button" popovertarget="info">
  Information
</button>

<div id="info" popover role="group" aria-labelledby="info-heading">
  <h2 id="info-heading">Document information</h2>
  <p>Only the selected document is used by this tool.</p>
  <button type="button" class="pg-secondary"
          popovertarget="info" popovertargetaction="hide">
    Close
  </button>
</div>
```

The popover is initially closed. The opening button and the target are connected by their ID. The browser manages the visibility and dismissal according to the native popover behavior.

Unlike a modal dialog, an ordinary popover does not make the rest of the document inert.

### Anchored popover

Add `pg-popover-anchor` when the popover should appear beside its invoker instead of being centered.

``` html
<button type="button" class="pg-secondary" popovertarget="view-settings">
  View settings
</button>

<div id="view-settings" popover class="pg-popover-anchor pg-stack"
     role="group" aria-labelledby="view-settings-heading">
  <h2 id="view-settings-heading">View settings</h2>
  <label class="pg-choice">
    <input type="checkbox" checked>
    Show counts
  </label>
  <button type="button" class="pg-secondary"
          popovertarget="view-settings" popovertargetaction="hide">
    Close
  </button>
</div>
```

In supporting browsers, CSS anchor positioning uses the native implicit relationship between the popover and its invoker. It starts from a logical block-end placement and tries alternatives on both axes if space is limited. The CSS also provides a centered fallback position.

The anchored surface uses a viewport-constrained maximum size, and long content can scroll. A browser without the required anchor-positioning features continues to use the centered appearance. The native Popover API itself must be available to open the element. In browsers without the popover-open selector, Playground.css hides unsupported popover surfaces and their declarative invokers.

### Placement in the document

Native overlays can be placed directly inside a layout container such as `pg-stack`. The library excludes dialogs and popovers from automatic direct-child margin resets, preserving the automatic margins used to center their top-layer surfaces.

``` html
<section class="pg-panel pg-stack">
  <h2>Document inspector</h2>
  <div class="pg-actions">
    <button type="button" popovertarget="help">Help</button>
  </div>
  <div id="help" class="pg-stack" popover
       role="group" aria-labelledby="help-title">
    <h3 id="help-title">Help</h3>
    <p>Use the document controls to get started.</p>
    <button type="button" class="pg-secondary"
            popovertarget="help" popovertargetaction="hide">Close</button>
  </div>
</section>
```

Apply layout classes to the overlay or its inner content where appropriate. Avoid overriding the overlay's positioning or automatic margins accidentally with your own styles. Do not set `display: block` to make a closed overlay appear; its native open state is deliberately protected.

### Motion

Where the required browser features are supported, dialogs and popovers fade in and out using shared motion tokens. Modal dialog backdrops also fade. Motion is disabled when the user requests reduced motion. The native dialog and popover behavior does not depend on these transitions.

See [Browser Compatibility](Browser-Compatibility) for the corresponding feature checks and [Accessibility](Accessibility) for testing overlay focus and dismissal.

## Skip navigation

The `pg-skip-link` class styles an accessible skip link that appears on focus. Place it before the header so users can bypass repeated navigation and reach the main content.

``` html
<a class="pg-skip-link" href="#main-content">Skip to main content</a>
<header>...</header>
<main id="main-content" tabindex="-1">
  <h1>Document inspector</h1>
</main>
```

The matching ID identifies the target. The negative tabindex allows the landmark to receive focus without adding a normal keyboard tab stop.

See [Accessibility](Accessibility) for the complete skip-navigation pattern and the difference between visually hidden and unavailable content.
