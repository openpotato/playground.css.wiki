Playground.css is intended for modern browsers. Its main styles use native HTML and modern CSS rather than a JavaScript framework, browser-specific polyfills or a separate legacy stylesheet.

Some appearance and motion features are optional enhancements. The stylesheet uses feature queries and media queries so that an unsupported enhancement does not need to prevent the underlying native control from working.

## Core CSS requirements

The baseline includes:

Feature | Used for
------- | --------
[CSS cascade layers](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer) | Foundation, Components, Layout and Utilities.
[CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascading_variables/Using_CSS_custom_properties) | Design tokens and local customization.
[CSS Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout) and [CSS Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout) | Responsive tool layouts.
[Logical properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_logical_properties_and_values) | Sizing, spacing and direction-aware alignment.
[`light-dark()`](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/light-dark) and `color-scheme` | Theme-aware colors.
[`color-mix()`](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/color-mix) | Derived interactive colors.
[`:has()`](https://developer.mozilla.org/en-US/docs/Web/CSS/:has) | Radio-based theme selection and state-aware styling.
[`:focus-visible`](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible) | Keyboard focus indicators.

Browsers without support for cascade layers or modern color functions cannot be expected to render the baseline correctly. Playground.css is not designed to provide an equivalent appearance for legacy browsers, and minification does not add a legacy compatibility layer.

Use maintained versions of Chromium-based browsers, Firefox and Safari as your starting point, and verify the actual versions required by your application. Compatibility is determined by the features used and available in each browser, not solely by its brand.

## Progressive enhancement

A progressive enhancement adds functionality or improved presentation when the browser supports the corresponding feature. The fallback is usually a native browser control or simpler CSS declaration.

### Theme switch and selection controls

The CSS-only theme switch relies on `:has()`. If that selector is unavailable, the switch is hidden and the system color scheme remains active. An explicit `data-theme` attribute can still select a scheme in browsers supporting the color baseline.

Ordinary native radio buttons and checkboxes remain visible in choice labels and selection lists. Enhanced backgrounds and hover feedback reflect their native states; selection does not depend on CSS-generated indicators. Focus follows the browser's `:focus-visible` heuristic. Some WebKit versions can stop matching it when arrow keys change the selected radio; the checked indicator remains visible.

### Date and time controls

A feature-gated WebKit sizing adjustment for iOS removes button-style appearance from date/time-family inputs so they can fit the available field width. Their native pickers remain available. Test date, time and other date-family inputs on physical iPhone Safari with both narrow panels and larger text settings.

### Automatically growing textareas

The `pg-autosize` class uses `field-sizing: content` within a CSS feature query. Supporting browsers allow the textarea to grow with its text within the stylesheet's minimum and maximum constraints.

Without this support, the ordinary textarea appearance, rows and vertical resize handle remain available.

[MDN: field-sizing](https://developer.mozilla.org/en-US/docs/Web/CSS/field-sizing).

### Customizable select controls

Ordinary single selects use the stylesheet's standard select appearance. The optional `pg-select-custom` class uses the newer customizable select model.

This enhancement requires CSS support for `appearance: base-select`, `select::picker(select)` and `select::picker-icon`, and is used only when forced colors are inactive.

In browsers without that combination, a select remains a conventional native select with the baseline styling. In forced-colors environments, the native dropdown indicator is preserved. Multiple selects and list-style selects do not use the single-dropdown enhancement.

[MDN: Customizable select elements](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Customizable_select).

### Responsive layout utilities

The basic intrinsic grids do not need container queries. They calculate columns using the space available to the grid itself.

The optional `pg-query-container` and `pg-stack-narrow` utilities use CSS container queries. If container queries are not available, the narrow stacking rule is ignored and the existing flex behavior remains. Build the ordinary layout so it wraps or otherwise works independently.

[MDN: CSS container queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries).

### Native disclosures

The HTML `details` and `summary` elements provide native opening and closing. The optional disclosure transition requires support for `details::details-content`, `interpolate-size: allow-keywords` and discrete transitions, plus a user preference that allows motion.

Without the enhancement, the details element continues to open and close natively without this transition.

[MDN: details](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details).

### Dialogs and popovers

Playground.css styles native `dialog` elements and HTML popovers. The browser provides their interactive behavior.

For modal dialogs, the widely used JavaScript method `showModal()` is an alternative to the newer declarative button `commandfor` and `command` attributes. For popovers, native `popovertarget` or the supported popover methods operate the element. CSS alone cannot create a substitute for an unsupported native HTML API. If the browser does not support the `:popover-open` selector, the stylesheet hides popover surfaces and their declarative invokers. An unsupported modal invoker command still needs a suitable application-level alternative or a documented browser requirement.

Adding `pg-popover-anchor` to the popover enables positioning relative to the invoker when the browser supports the required CSS anchor-positioning properties. Without them, the popover uses its normal centered styling. Supporting browsers can attempt alternative positions to avoid overflowing the available viewport.

Top-layer opening and closing transitions are enabled only when discrete transitions and the overlay property are supported, and reduced motion is not requested. An unsupported transition does not prevent native opening or closing.

+ [MDN: dialog](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog).
+ [MDN: Popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API).
+ [MDN: CSS anchor positioning](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_anchor_positioning).
+ [MDN: transition-behavior](https://developer.mozilla.org/en-US/docs/Web/CSS/transition-behavior).

### Other enhancements

Property or selector | Enhancement | Behavior without support
-------------------- | ----------- | ------------------------
`100dvh` | Dynamic viewport-height page shell. | The preceding `100vh` declaration remains available.
`text-wrap: balance` | More balanced heading line breaks. | Normal wrapping.
`text-wrap: pretty` | Improved prose wrapping when requested. | Normal wrapping.
`scrollbar-gutter: stable` | Reserves classic scrollbar gutter space. | Browser's ordinary scrollbar behavior.
`:user-invalid` | Invalid field styling tied to user interaction. | Native validity behavior remains. The forgiving selector list keeps the `aria-invalid="true"` styling independent of support for `:user-invalid`.

There is no general compatibility polyfill included. Check the browser compatibility information linked from the relevant documentation for your exact deployment targets.

## Detecting support

Use CSS feature queries when adding your own optional styles:

``` css
@supports (field-sizing: content) {
  .custom-textarea {
    field-sizing: content;
  }
}
```

Application code can also test whether a native method is available before calling it:

``` js
const dialog = document.querySelector("dialog");

if (dialog && typeof dialog.showModal === "function") {
  dialog.showModal();
}
```

A feature test is more appropriate than detecting a browser name. A supported CSS declaration is not by itself a guarantee that every interaction or rendering edge case is correct.

## Browser and device testing

Use the [interactive showcase](https://openpotato.github.io/playground.css/) and your own application. The original source includes examples of the main native controls, components, layouts and utilities.

Area | What to check
---- | -------------
Baseline | Text, links, controls, tables, panels and page layout.
Themes | System preference, explicit light/dark mode and locally themed sections.
Forms | Keyboard vs. pointer focus, visible radio and checkbox indicators, selection descriptions, disabled state, validation, textarea resize, code pane scrolling, native and customized selects, date/time sizing.
Responsive design | Narrow and wide containers, wrapping, master–detail and statistics grids, RTL, zoom and increased font size, long labels and media placeholders.
Overlays | Native invocation, close behavior, keyboard focus, anchor placement and fallback.
Accessibility | Keyboard navigation, forced colors, reduced motion and assistive technology.
Distribution | Both original and minified stylesheets load and display correctly.

Test with mouse, keyboard and touch where applicable. Native selects, date inputs, color pickers and file-selection dialogs may look and behave differently across platforms. That variation is expected: Playground.css intentionally preserves native interactions.

The project build generates a minified stylesheet and verifies the release artifacts. The static GitHub Pages distribution includes the showcase, stylesheet files and `llms.txt`. The repository does not ship an automated cross-browser test suite. For an application-specific compatibility promise, maintain and execute your own browser and device test plan.
