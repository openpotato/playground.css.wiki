Playground.css uses CSS custom properties, also called design tokens, to centralize the values that determine the appearance of a document. You can change colors, fonts, sizes and spacing without editing the stylesheet or rebuilding its minified version.

The default palette is deliberately neutral, with semantic success, error, warning and information accents. It is suitable for technical tools that should emphasize their content rather than brand-specific decoration.

## Light and dark themes

By default, Playground.css follows the user's preferred color scheme. The root element declares support for both light and dark modes through the CSS `color-scheme` property. Color tokens use the modern CSS `light-dark()` function to select the corresponding value.

### Follow the system preference

No additional HTML or JavaScript is needed:

``` html
<!doctype html>
<html lang="en">
```

If the user changes the system or browser color preference, the automatic theme follows it.

### Force a theme

Use the `data-theme` attribute on the document's root element.

``` html
<html lang="en" data-theme="light">
```

Value | Meaning
----- | -------
`light` | Always use the light color scheme.
`dark` | Always use the dark color scheme.
`auto` | Follow the system preference.

Removing the attribute also restores automatic theme selection, unless a radio-based theme switch is present and has another option selected.

### Theme a section

The same attribute can be applied to an individual element. This is particularly useful when previewing light and dark versions of a tool on the same page.

``` html
<div class="pg-split">
  <section class="pg-panel" data-theme="light">
    <h2>Light preview</h2>
    <div class="pg-actions">
      <button type="button">Primary action</button>
    </div>
  </section>

  <section class="pg-panel" data-theme="dark">
    <h2>Dark preview</h2>
    <div class="pg-actions">
      <button type="button">Primary action</button>
    </div>
  </section>
</div>
```

A theme boundary changes the effective color scheme, foreground and accent color. It does not automatically paint an independent background on every arbitrary wrapper. Use a component such as `pg-panel` or the `pg-surface` utility when the section needs its own surface.

### CSS-only theme switch

A theme switch is a group of native radio inputs with the values `auto`, `light` and `dark`.

``` html
<div class="pg-theme-switch" role="radiogroup" aria-label="Color theme">
  <label><input type="radio" name="theme" value="auto" checked>System</label>
  <label><input type="radio" name="theme" value="light">Light</label>
  <label><input type="radio" name="theme" value="dark">Dark</label>
</div>
```

Place each radio directly inside its label, and each label directly inside the switch, as shown above, to expose the selected and focused styles. Keep these inputs in one radio group. The root element uses `:has()` to detect the checked light or dark control. Selecting System allows the automatic color scheme to apply. The actual radios are visually hidden; the labels expose selection and focus. If `:has()` is unavailable, the switch is hidden and the system preference remains active.

**Important:** Leave the root element's `data-theme` attribute unset when using this CSS-only mechanism. An explicit attribute value, including `auto`, takes precedence and disables the automatic radio-based root selection. Use only one controlling switch per document.

Playground.css does not store a theme preference. If you want to restore the user's selection across visits, application code must store the preference and restore either the radio selection or the root attribute. Do not mix the two mechanisms without synchronizing them.

## Customize your application

Load an application stylesheet after Playground.css:

``` html
<link rel="stylesheet" href="playground.css">
<link rel="stylesheet" href="app.css">
```

In `app.css`, override the root tokens you want to change.

``` css
:root {
  --pg-accent: light-dark(#164eaa, #a9c7ff);
  --pg-on-accent: light-dark(#ffffff, #142548);
  --pg-link: light-dark(#164eaa, #a9c7ff);
  --pg-focus: light-dark(#164eaa, #a9c7ff);
  --pg-invalid: light-dark(#a51d24, #ffb4b4);
  --pg-radius: 0.8rem;
  --pg-control-radius: 0.5rem;
  --pg-page-width: 64rem;
}
```

This changes accent-colored controls, link color, focus indicators, validation accents, corners and the maximum page width. The original component and layout rules remain unchanged.

The browser's normal cascade gives unlayered author rules priority over normal declarations in named CSS layers. Loading your application stylesheet last also helps keep the intended order easy to understand. See [Foundation](Foundation) for details about the cascade.

### Scope tokens to a component

Custom properties inherit from parent elements, allowing an override to apply to a particular section rather than the whole document.

``` html
<section class="pg-panel pg-stack compact-settings">
  <h2>Compact settings</h2>
  <div class="pg-field">
    <label for="limit">Limit</label>
    <input id="limit" type="number" value="10">
  </div>
</section>
```

``` css
.compact-settings {
  --pg-panel-padding: 0.75rem;
  --pg-gap: 0.5rem;
  --pg-control-height: 2rem;
}
```

This panel and its descendants use more compact spacing and control dimensions. Make sure smaller controls are still usable on touch screens and at higher zoom levels.

Some tokens are aliases of other tokens. An alias can already have been resolved on an ancestor before it is inherited. When overriding a token locally, redefine any alias that should follow it:

``` css
.custom-accent {
  --pg-accent: light-dark(#164eaa, #a9c7ff);
  --pg-on-accent: light-dark(#ffffff, #142548);
  --pg-error: light-dark(#a51d24, #ffb4b4);
  --pg-invalid: var(--pg-error);
}
```

The same principle applies to `--pg-link` and `--pg-text`, or to `--pg-space` and `--pg-space-4`. Keep the override and dependent alias at the same scope when you want them to change together.

## Token reference

The following tables list the root defaults in Playground.css v0.0.3. A custom property name starts with two hyphens; use `var(--pg-name)` when referencing it in a CSS declaration.

### Typography

Token | Default | Purpose
----- | ------- | -------
`--pg-font` | `system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif` | Main font stack.
`--pg-font-mono` | `ui-monospace, "Cascadia Code", "SFMono-Regular", Consolas, monospace` | Code and monospace font stack.
`--pg-font-size` | `1rem` | Base text size.
`--pg-line-height` | `1.55` | Base line-height multiplier.

### Colors

Colors with separate light and dark values are declared through `light-dark()` in the stylesheet.

Token | Light | Dark | Purpose
----- | ----- | ---- | -------
`--pg-bg` | `#f5f5f5` | `#101010` | Page background.
`--pg-surface` | `#ffffff` | `#191919` | Main surface, including panels and controls.
`--pg-surface-muted` | `#f0f0f0` | `#242424` | Secondary or muted surface.
`--pg-text` | `#171717` | `#f5f5f5` | Main foreground.
`--pg-muted` | `#595959` | `#b0b0b0` | Secondary foreground.
`--pg-border` | `#dedede` | `#373737` | Subtle borders and dividers.
`--pg-control-border` | `#858585` | `#737373` | More prominent control boundaries.
`--pg-accent` | `#222222` | `#eeeeee` | Accent and primary control background.
`--pg-on-accent` | `#ffffff` | `#141414` | Foreground on the accent.
`--pg-link` | `var(--pg-text)` | `var(--pg-text)` | Link foreground.
`--pg-focus` | `#555555` | `#dddddd` | Keyboard focus indicator.
`--pg-success` | `#216b4b` | `#86dcb6` | Success foreground and status accent.
`--pg-error` | `#b12835` | `#ffa0a9` | Error foreground and status accent.
`--pg-warning` | `#805400` | `#ffd28b` | Warning foreground and status accent.
`--pg-info` | `#1d5e9f` | `#9ecaff` | Information foreground and status accent.
`--pg-invalid` | `var(--pg-error)` | `var(--pg-error)` | Invalid field accent.

The foreground and background pairs must remain legible when overridden. For example, changing `--pg-accent` to a light yellow without also considering `--pg-on-accent` can make button text unreadable.

Note that increased contrast preferences can also change the default muted foreground and border tokens. See [Accessibility](Accessibility).

### Spacing

Token | Default
----- | -------
`--pg-space-0` | `0`
`--pg-space-1` | `0.25rem`
`--pg-space-2` | `0.5rem`
`--pg-space-3` | `0.75rem`
`--pg-space-4` | `1rem`
`--pg-space-5` | `1.5rem`
`--pg-space-6` | `2rem`
`--pg-space` | `var(--pg-space-4)`
`--pg-gap` | `1.25rem`

The numbered tokens supply the spacing utilities. The last two tokens provide reusable spacing and the default gap for several layout classes, respectively. Not all component spacing is derived from these tokens; some compact dimensions are defined directly in the stylesheet.

### Page and layout

Token | Default | Purpose
----- | ------- | -------
`--pg-page-width` | `76rem` | Maximum page/container inline size.
`--pg-page-gutter` | `clamp(1rem, 3vw, 2rem)` | Fluid inline padding of page containers.
`--pg-grid-min` | `19rem` | Preferred minimum column size for grid.
`--pg-split-min` | `22rem` | Preferred minimum column size for split.
`--pg-form-grid-min` | `12rem` | Preferred minimum column size for form grid.
`--pg-stat-grid-min` | `8rem` | Preferred minimum column size for statistics grid.
`--pg-master-detail-master-min` | `16rem` | Preferred flex basis of the master pane.
`--pg-master-detail-detail-min` | `32rem` | Preferred flex basis of the detail pane.

For example, set `--pg-grid-min: 15rem` to allow a grid of compact cards to fit more items in the same space. This is a preferred minimum, not a forced minimum for screens that cannot accommodate it.

### Shapes and controls

Token | Default | Purpose
----- | ------- | -------
`--pg-panel-padding` | `clamp(1rem, 2.5vw, 1.5rem)` | Fluid panel padding.
`--pg-radius` | `0.65rem` | Main component and surface corner radius.
`--pg-control-radius` | `0.4rem` | Control corner radius.
`--pg-control-height` | `2.5rem` | Normal minimum control height.
`--pg-shadow` | `0 1px 2px light-dark(rgb(0 0 0 / 0.05), rgb(0 0 0 / 0.25))` | Subtle surface shadow.

The control height token is a minimum for relevant controls; long labels, multiline content and the user's text settings can affect actual dimensions.

### Media and code panes

Token | Default | Purpose
----- | ------- | -------
`--pg-preview-media-ratio` | `8 / 5` | Preferred aspect ratio of media preview frames.
`--pg-checkerboard-size` | `1.25rem` | Repeat size of the transparency checkerboard.
`--pg-code-block-size` | `clamp(16rem, 45dvh, 24rem)` | Shared initial block size of code editor and bounded code output.
`--pg-code-output-min-size` | `7rem` | Minimum block size of auto-height code output.
`--pg-code-output-max-size` | `24rem` | Maximum block size of auto-height code output.
`--pg-code-font-size` | `1rem` | Font size of code panes.
`--pg-code-line-height` | `1.6` | Line-height multiplier of code panes.

A text placeholder in a media frame may grow beyond its preferred ratio to preserve readability. The code editor remains resizable; auto-height output grows to its maximum size and then scrolls.

### Motion

Token | Default | Purpose
----- | ------- | -------
`--pg-duration-fast` | `120ms` | Short transitions.
`--pg-duration-normal` | `200ms` | Normal transitions.
`--pg-duration-slow` | `300ms` | Longer transitions.
`--pg-easing` | `ease-out` | Shared transition timing function.

The tokens can customize supported transitions. Motion is progressively enabled only in the relevant feature and user-preference conditions. Do not introduce unconditional animations that override the reduced-motion behavior.

### Control artwork

Token | Default | Purpose
----- | ------- | -------
`--pg-select-chevron` | Embedded SVG data URL | Chevron used by supported single-select appearances.

The default image is part of the stylesheet, so an additional icon file or request is not required. The arrow artwork is decorative; it does not supply an accessible name.

If you replace the chevron, provide a data URL or a suitable local asset and check its contrast in both themes. The stylesheet preserves the browser-managed arrow in forced-colors mode for controls that would otherwise use the custom image.

## Reusing tokens in your own styles

You can create a custom component that fits naturally with the rest of the page.

``` css
.output-value {
  padding: var(--pg-space-3);
  border: 1px solid var(--pg-border);
  border-radius: var(--pg-radius);
  background: var(--pg-surface-muted);
  color: var(--pg-text);
  font-family: var(--pg-font-mono);
  overflow-wrap: anywhere;
}
```

Rather than hard-coding colors, this component follows the active scheme and the surrounding token overrides.

If you need to change behavior not exposed by a token, use an application-specific class instead of changing the original distribution. Keep selectors narrowly scoped to avoid accidentally styling unrelated elements.

## Test your customization

Check all customized themes with the system preference set to light and dark, explicit theme boundaries, narrow screens, keyboard navigation, increased contrast, forced colors and reduced motion. In particular, check accented button text, focus indicators, control borders, placeholders and errors. A color change that looks good in one scheme is not necessarily readable in the other.
