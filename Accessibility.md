Accessibility means that a tool can be used by people with different abilities, input devices and display preferences. Playground.css provides a foundation for accessible design, but your HTML structure, application behavior and content determine whether the complete tool is accessible.

The stylesheet does not replace accessibility testing or guarantee conformance to a particular accessibility standard.

## Use semantic HTML

Start with elements that describe the purpose of the content.

``` html
<header>
  <h1>JSON formatter</h1>
</header>

<main id="main-content" tabindex="-1">
  <section class="pg-panel" aria-labelledby="input-heading">
    <h2 id="input-heading">Input</h2>
    <div class="pg-field">
      <label for="json">JSON source</label>
      <textarea id="json"></textarea>
    </div>
  </section>
</main>

<footer>
  <p>Source code on <a href="https://github.com/openpotato/playground.css">GitHub</a>.</p>
</footer>
```

Set the document language with `lang` and provide a descriptive document title. Use a meaningful heading hierarchy. Headers, main content and footers give assistive technologies landmarks for navigation. A section with an accessible name can also act as a named region.

A CSS class does not add semantic meaning. A styled `div` does not become a button, and a toolbar layout does not automatically implement an accessible toolbar widget.

## Skip navigation

A skip link lets keyboard users bypass content that appears before the main part of a page.

``` html
<body>
  <!-- First keyboard-accessible link: bypass the page header and navigation. -->
  <a class="pg-skip-link" href="#main-content">Skip to main content</a>

  <header>
    <h1>My playground</h1>
    <nav aria-label="Page navigation">
      <a href="#main-content">Tool</a>
      <a href="#about">About</a>
    </nav>
  </header>

  <main id="main-content" tabindex="-1">
    <h2>Tool</h2>
    <section id="about">
      <h3>About</h3>
      <p>A browser-based developer tool.</p>
    </section>
  </main>
</body>
```

The `pg-skip-link` component appears when keyboard focus reaches it. Its destination is a unique ID, and the negative tabindex allows the main landmark to receive focus without adding it to the ordinary Tab sequence.

Test this by opening the page, pressing Tab and activating the skip link with Enter.

## Keyboard interaction and focus

Playground.css styles keyboard focus using `:focus-visible`. Native buttons, links and form controls already have keyboard behavior. Keep the native behavior rather than reimplementing interactive controls using non-interactive elements.

Element | Common keyboard behavior
------- | ------------------------
Link | Tab to focus, Enter to follow the link.
Button | Tab to focus, Enter or Space to activate.
Checkbox | Space to toggle.
Radio group | Arrow keys move among choices; Space selects.
Native select | Browser and platform selection keys.
Disclosure summary | Enter or Space to toggle open state.
Modal dialog | Native modal focus behavior; Escape normally requests closure.
Popover | Native invoker and dismissal behavior, depending on popover mode.

Exact keys and focus behavior can vary by browser, operating system and assistive technology. Visible native radios and checkboxes use `:focus-visible`, so a mouse or touch selection normally shows only the native checked indicator. Some WebKit versions also stop matching `:focus-visible` when arrow keys move between radios; the checked indicator remains visible as the selection follows focus. The theme switch and tabs retain explicit visible-label focus styling for their hidden native radios. Verify keyboard and pointer behavior in your supported environments.

Do not remove outlines using `outline: none` unless an equally visible replacement is provided. Avoid positive tabindex values: put interactive elements in the DOM in a logical reading order. Visual changes to flex or grid ordering do not necessarily change keyboard navigation.

## Forms and validation

Every control that accepts input needs a label that explains what the user should enter. Prefer visible labels associated with the control using matching `for` and `id` attributes.

``` html
<div class="pg-field">
  <label for="url">Endpoint URL</label>
  <input id="url" name="url" type="url" required
         aria-describedby="url-help">
  <p id="url-help" class="pg-field-help">Enter a complete URL, including its scheme.</p>
</div>
```

A placeholder can show an example, but it does not replace the label. Use fieldsets and legends to describe groups of radio buttons or checkboxes. This also applies when the controls are styled as a `pg-selection-list`. Preserve the native radio or checkbox indicator, and use `aria-describedby` to associate an optional secondary description with the control. If needed, use `aria-labelledby` to identify only the title as its accessible name; see [Form Controls](Form-Controls#optional-secondary-descriptions).

For an error produced by application validation, provide both a visual and a textual indication:

``` html
<div class="pg-field">
  <label for="port">Port</label>
  <input id="port" type="number" min="1" max="65535"
         value="70000" aria-invalid="true" aria-describedby="port-error">
  <p id="port-error" class="pg-field-error">Enter a port between 1 and 65535.</p>
</div>
```

The stylesheet styles invalid fields without depending entirely on a red color. Your application is responsible for adding and clearing `aria-invalid` and updating the error message when it performs custom validation.

For an error that appears dynamically, make sure it is communicated to the user. Depending on the situation, an associated description, moving focus appropriately to the invalid field, or a suitable live region can help. Do not announce every keystroke as an error.

See [Form Controls](Form-Controls) for more examples.

## Links, actions and disabled states

Use a link to navigate to a destination and a button to perform an action. A link with `pg-button` still has link semantics; the class merely changes its appearance.

For buttons inside a form, specify `type="button"` if the button should not submit the form. Use native `disabled` for unavailable buttons and form controls, with a nearby explanation when the reason is not apparent.

An anchor does not support a native disabled attribute. Adding `aria-disabled="true"` alone does not prevent navigation or event handlers. If an application needs an unavailable navigation choice, render suitable non-interactive content or implement and test the behavior explicitly.

## Tabs, dialogs and popovers

The tabs component uses native radio inputs and labels to show a related panel. It is not a complete ARIA tab widget with the full tablist/tab/tabpanel keyboard contract. Keep its radio semantics, unique IDs and one shared group per tab set. Do not add tab roles merely for appearance.

Use native `dialog` for dialogs and the HTML popover API for non-modal contextual material. Provide a clear accessible name using visible heading text, and provide explicit ways to dismiss overlays.

``` html
<dialog id="confirmation" aria-labelledby="confirm-title">
  <h2 id="confirm-title">Confirm action</h2>
  <p>Do you want to continue?</p>
  <form method="dialog" class="pg-actions">
    <button value="cancel" class="pg-secondary" autofocus>Cancel</button>
    <button value="confirm">Continue</button>
  </form>
</dialog>
```

This example must be opened with a native modal dialog API or an appropriate declarative invoker. Do not set display to `block` to simulate opening a dialog. Choose sensible initial focus, check keyboard dismissal and ensure focus returns to a meaningful control.

For more details, see [Components](Components).

## Hidden content

There are two distinct requirements:

+ Content unavailable to everyone: use the native `hidden` attribute or the `pg-hidden` utility.
+ Content that is visually absent but remains available to assistive technologies: use `pg-visually-hidden`.

For example, an icon-only action needs an accessible name:

``` html
<button type="button" class="pg-secondary">
  <span aria-hidden="true">×</span>
  <span class="pg-visually-hidden">Close preview</span>
</button>
```

The accessible name is Close preview. An explicit `aria-label="Close preview"` on the button is another option when there is no suitable visible or visually hidden label.

Do not use the visual hiding class directly on focusable controls unless the design makes their focused state visible. Otherwise keyboard users may reach a control they cannot see.

## User display preferences

### Light and dark themes

Both themes use the user's preferred color scheme by default. If you provide a theme switch, label it clearly and ensure keyboard users can reach and select each option.

### Increased contrast

When the browser reports `prefers-contrast: more`, the stylesheet strengthens the default muted foreground and ordinary border tokens. Application-level overrides may replace those defaults, so check both contrast settings after customization.

### Forced colors

In a forced-colors environment, the browser may replace author colors with the user's system colors. Playground.css provides targeted adjustments for focus rings, buttons, panels, notes, badges, selected theme controls, selection lists, tabs, skip navigation and select indicators. Native choice indicators remain visible; selected theme controls and toggle buttons use additional visible state cues. Checkerboard artwork is removed in forced-colors mode.

Avoid globally disabling forced-color adjustments. Do not rely solely on a background color to communicate selection or state. Test whether boundaries and focus remain visible.

### Reduced motion

The optional transitions are enabled under `prefers-reduced-motion: no-preference` where their CSS feature support conditions are met. Users requesting reduced motion therefore retain the ordinary native interactions without these enhancements.

If you add your own motion, respect the same preference:

``` css
@media (prefers-reduced-motion: no-preference) {
  .custom-preview {
    transition: opacity var(--pg-duration-normal) var(--pg-easing);
  }
}
```

Do not require motion to understand an action or read its result.

## Responsive content and readable text

Intrinsic grid and wrapping layouts improve reflow as available width changes. They do not guarantee that all application content fits.

Test at a narrow window width, with larger fonts and at high zoom. Check that long labels, error messages and translated strings remain visible. For code and data tables that require another dimension, provide an explicitly scrollable region. Use meaningful text for any status shown through a badge, rather than relying solely on color.

When choosing new colors, verify contrast for normal and muted text, interactive controls, links and focus indicators against their actual backgrounds in both themes.

## Communicate application results

A tool that processes data should make success, failure and progress clear. Use a meaningful label with the theme-aware success, error, warning or information note, badge or text variant (see [Components](Components#status-colors)). Styling a message does not create an accessible announcement. A status region can announce a short message without moving keyboard focus.

``` html
<p id="status" role="status">Ready.</p>
```

Your JavaScript can update its `textContent` when processing finishes. For example, announce that JSON was formatted successfully or that there is an invalid expression. Do not announce an entire large output document through a live region; announce a concise summary and provide access to the actual output separately.

## Review checklist

+ The document has a language, a meaningful title, landmarks and an understandable heading hierarchy.
+ All actions and fields can be reached and operated with the keyboard.
+ Focus indicators remain visible, including in dialogs and scroll regions.
+ Every input has an accessible name; instructions and errors are programmatically associated.
+ Meaning does not depend on color, position or icon artwork alone.
+ The UI remains usable with zoom, narrow widths, light and dark themes, forced colors and reduced motion.
+ Dynamic results and important errors are communicated to users.
+ Native controls and overlays have been checked with appropriate assistive technologies.

## Further reading

+ [Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/).
+ [WAI Forms Tutorial](https://www.w3.org/WAI/tutorials/forms/).
+ [WAI ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/).
+ [MDN: HTML accessibility](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/HTML).
