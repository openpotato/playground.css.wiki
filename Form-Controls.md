Playground.css styles native HTML form controls without replacing their browser functionality. The Components layer handles their visual appearance; the Layout layer provides `pg-field` and `pg-form-grid` for arranging related controls.

For junior developers, the most important distinction is between the appearance of an input and the meaning of its value. CSS styles the control. HTML defines its type, form participation and validation attributes. Your application decides how to read, validate and process its data.

## Working with a field

A field typically contains a label, a native control and optional supporting information.

``` html
<div class="pg-field">
  <label for="document-name">Document name</label>
  <input id="document-name" name="documentName" type="text"
         placeholder="Untitled document">
</div>
```

The `pg-field` class arranges its children vertically with a compact gap. It is not a control itself and does not create accessible relationships.

The `id` uniquely identifies the input. The label's `for` attribute refers to that ID. The `name` attribute is the key used in native form submission or when reading a form with `FormData`.

A placeholder is supplemental guidance, not a replacement for a label.

## Text-like inputs

Most text-like inputs use the full available inline width, a shared minimum height, control border, surface, padding and radius.

``` html
<div class="pg-form-grid">
  <div class="pg-field">
    <label for="title">Title</label>
    <input id="title" name="title" type="text" placeholder="Library">
  </div>

  <div class="pg-field">
    <label for="contact">Email</label>
    <input id="contact" name="contact" type="email"
           placeholder="name@example.com">
  </div>
</div>
```

Choose the appropriate native input type:

| Type | Typical use |
| --- | --- |
| `text` | Names, identifiers and general text. |
| `search` | Search queries. |
| `email` | Email addresses. |
| `url` | URLs. |
| `password` | Masked text entries for passwords. |
| `tel` | Telephone numbers. |
| `number` | Numeric values with optional minimum, maximum and step. |
| `date` | Calendar dates. |
| `time` | Clock values. |
| `datetime-local` | Local date and time values without a time zone. |
| `month`, `week` | Month or week values, where supported. |

The browser may provide different keyboard layouts, validation or pickers depending on the input type and platform. Playground.css does not normalize dates, numeric values or presentation conventions across different browsers.

### Numeric and date controls

Native attributes provide useful constraints:

``` html
<div class="pg-form-grid">
  <div class="pg-field">
    <label for="limit">Maximum results</label>
    <input id="limit" name="limit" type="number" min="1" max="1000"
           step="1" value="100">
  </div>
  <div class="pg-field">
    <label for="valid-from">Valid from</label>
    <input id="valid-from" name="validFrom" type="date">
  </div>
  <div class="pg-field">
    <label for="start-time">Start time</label>
    <input id="start-time" name="startTime" type="time" value="09:30">
  </div>
</div>
```

The visible date or time picker may differ by device or locale. The value is obtained through the ordinary HTML control APIs. The stylesheet includes a WebKit-specific sizing adjustment for date/time-family inputs on iOS, removing their button-style appearance while preserving the native picker. Verify actual iPhone Safari behavior on your target devices.

### Search input

Use a search input for textual filtering:

``` html
<div class="pg-field">
  <label for="search">Search elements</label>
  <input id="search" type="search" placeholder="Element name">
</div>
```

The stylesheet provides the appearance but does not implement filtering. Your application can respond to the browser's `input` or `change` event.

## Textareas

Use a textarea for longer or multiline text, including XML, JSON and Markdown.

### Standard textarea

``` html
<div class="pg-field">
  <label for="source">Source code</label>
  <textarea id="source" name="source" class="pg-mono" rows="8"
            spellcheck="false"></textarea>
</div>
```

The standard textarea has a minimum block size of `7rem`, full inline width and vertical resizing. The native `rows` attribute supplies its preferred height. The CSS minimum may make a short textarea taller than its requested row count.

Use `pg-mono` for content where a monospace font is helpful. Setting `spellcheck="false"` can be useful for source code, but natural-language fields should generally retain ordinary spelling assistance.

### Content-sized textarea

Add `pg-autosize` to let a supported browser size a textarea according to its contents, within defined limits:

``` html
<div class="pg-field">
  <label for="notes">Notes</label>
  <textarea id="notes" class="pg-autosize" rows="4"
            placeholder="Type several lines"></textarea>
</div>
```

In browsers that support `field-sizing: content`:

+ The textarea retains its full inline width.
+ It grows vertically starting from a minimum block size of `4rem`.
+ Its maximum block size is `24rem`.
+ Its contents scroll when necessary.

A browser without field-sizing support uses the standard textarea behavior and the supplied `rows` attribute. Vertical manual resizing remains available, although a browser or explicit consumer height may affect automatic resizing.

The autosize class does not read or process textarea contents with JavaScript.

### Bounded code editor and output

Use `textarea.pg-code-editor` for editable source text and `pre.pg-code-output` for read-only formatted output. They share the default block size, monospace font, line height and whitespace handling. Long lines scroll instead of expanding the page.

``` html
<div class="pg-split" style="--pg-code-block-size: 13rem">
  <div class="pg-field">
    <label for="code-source">XML source</label>
    <textarea id="code-source" name="source" class="pg-code-editor"
              spellcheck="false" autocapitalize="off">&lt;library/&gt;</textarea>
  </div>
  <div class="pg-field">
    <h3 id="code-result-heading" class="pg-text-sm">Sample output</h3>
    <pre class="pg-code-output" tabindex="0" role="group"
         aria-labelledby="code-result-heading"><samp>Root: library</samp></pre>
  </div>
</div>
```

The default shared size is `--pg-code-block-size: clamp(16rem, 45dvh, 24rem)`. Use a scoped override for a larger or smaller pair. A code editor remains a vertically resizable native textarea with a minimum block size of `4rem`.

Use `pre.pg-code-output-auto` when output should grow with its contents between `--pg-code-output-min-size` (default `7rem`) and `--pg-code-output-max-size` (default `24rem`), then scroll.

``` html
<pre class="pg-code-output-auto" tabindex="0" role="group"
     aria-label="Sample JSON output"><code>{ "elements": 3 }</code></pre>
```

Customize code text with `--pg-code-font-size` and `--pg-code-line-height`. For focusable scrolling output, provide a meaningful accessible name. These classes style source and result areas; they do not parse, format or highlight code, or connect an editor to its output.

## Select controls

Use a native `select` when a user should choose one or more options from a predefined set.

### Traditional dropdown

``` html
<div class="pg-field">
  <label for="format">Output format</label>
  <select id="format" name="format">
    <option value="xml">XML</option>
    <option value="json" selected>JSON</option>
    <option value="text">Plain text</option>
  </select>
</div>
```

For a single-selection dropdown, Playground.css removes the usual control arrow and uses a small embedded SVG chevron. The dropdown picker itself remains managed and styled by the browser.

The chevron is placed on the right in left-to-right text and on the left in right-to-left text. It uses the `--pg-select-chevron` token. No image download is required.

An option's visible text is its label. Its `value` is the value submitted or obtained through the native `select` API.

### Customizable dropdown

Use `pg-select-custom` to opt into styling the native customizable picker when the necessary CSS features are supported.

``` html
<div class="pg-field">
  <label for="custom-format">Output format</label>
  <select id="custom-format" name="format" class="pg-select-custom">
    <option value="xml">XML</option>
    <option value="json">JSON</option>
    <option value="text">Plain text</option>
  </select>
</div>
```

The enhanced dropdown uses `appearance: base-select`, the native picker pseudo-element and a customized picker icon. Its picker uses the theme's control border, surface, foreground, radius and shadow. The selected option is visually emphasized.

The enhanced dropdown uses the same embedded SVG chevron as the traditional dropdown through `::picker-icon`.

The enhancement is activated only when the browser supports the base-select appearance, the select picker and the picker icon, and forced-colors mode is not active.

| Environment | Result |
| --- | --- |
| Supported customizable picker | Themed dropdown and picker icon. |
| Missing enhancement features | Traditional dropdown styling. |
| Forced-colors mode | Native platform select appearance. |
| Multiple selection or listbox | Native listbox-style control rather than an enhanced dropdown. |

This enhancement does not change option values or replace native selection, validation, keyboard navigation or form submission.

### Listboxes and multiple selection

Use a size greater than one for a visible listbox:

``` html
<label for="encoding">Character encoding</label>
<select id="encoding" name="encoding" size="3">
  <option selected>UTF-8</option>
  <option>UTF-16</option>
  <option>US-ASCII</option>
</select>
```

For multiple choices, use the `multiple` attribute:

``` html
<div class="pg-field">
  <label for="included">Include sections</label>
  <select id="included" name="included" multiple size="4">
    <option selected>Metadata</option>
    <option>Elements</option>
    <option>Attributes</option>
    <option>Comments</option>
  </select>
</div>
```

These controls do not receive the dropdown's background chevron or customizable picker enhancement. They retain native list selection behavior. Read all selected values through the appropriate browser API, such as `selectedOptions` or `FormData.getAll()`.

## Checkboxes and radio buttons

Checkboxes represent independent Boolean choices. Radio buttons represent choices in a mutually exclusive group.

Use `pg-choice` on a label that directly contains its native checkbox or radio. The class aligns a non-shrinking control with wrapping label text.

### Checkbox

``` html
<label class="pg-choice">
  <input type="checkbox" name="includeComments" checked>
  Include XML comments
</label>
```

Placing the input inside the label automatically associates it with the visible label text.

The native checkbox uses the active accent color where the browser supports `accent-color`.

### Radio group

Use a fieldset and legend to give a related group an accessible name.

``` html
<fieldset>
  <legend>Indentation</legend>
  <div class="pg-inline pg-gap-3">
    <label class="pg-choice">
      <input type="radio" name="indent" value="2" checked>2 spaces
    </label>
    <label class="pg-choice">
      <input type="radio" name="indent" value="4">4 spaces
    </label>
    <label class="pg-choice">
      <input type="radio" name="indent" value="tab">Tabs
    </label>
  </div>
</fieldset>
```

Radios that participate in the same group share a name; give each a distinct value. An initial `checked` attribute selects a default option.

Group related choices using a fieldset instead of presenting unrelated labels without context. Use the Layout layer to arrange them vertically with `pg-stack` or horizontally with `pg-inline`.

### Optional secondary descriptions

The reusable `pg-choice-content` wrapper aligns the title and optional `pg-choice-description` beside a visible native indicator. The same choice markup works with radio buttons and checkboxes, with or without a surrounding selection list.

``` html
<label class="pg-choice">
  <input type="checkbox" name="preserveWhitespace" checked
         aria-labelledby="whitespace-label" aria-describedby="whitespace-description">
  <span class="pg-choice-content">
    <span id="whitespace-label">Preserve whitespace</span>
    <span id="whitespace-description" class="pg-choice-description">
      Keep the original spacing.
    </span>
  </span>
</label>
```

For short labels without a description, use the simple wrapping-label pattern above. Where a longer secondary explanation is useful, the explicit ARIA references distinguish the accessible name from the accessible description. Use unique IDs for each choice.

### Selection lists

Add `pg-selection-list` to a container for grouped, full-width rows with hover feedback and a theme-aware selected background. Keep the semantic group in a surrounding fieldset and legend. The direct children are labels or application-managed buttons, not numbered or bulleted list items.

Single selection uses shared radio names:

``` html
<fieldset>
  <legend>Output format</legend>
  <div class="pg-selection-list">
    <label class="pg-choice">
      <input type="radio" name="format" value="xml" checked
             aria-labelledby="xml-label" aria-describedby="xml-description">
      <span class="pg-choice-content">
        <span id="xml-label">XML</span>
        <span id="xml-description" class="pg-choice-description">Structured markup</span>
      </span>
    </label>
    <label class="pg-choice">
      <input type="radio" name="format" value="json"> JSON
    </label>
  </div>
</fieldset>
```

For multiple selection, use independent native checkboxes:

``` html
<fieldset>
  <legend>Include in output</legend>
  <div class="pg-selection-list">
    <label class="pg-choice">
      <input type="checkbox" name="include" value="elements" checked> Element names
    </label>
    <label class="pg-choice">
      <input type="checkbox" name="include" value="attributes"> Attributes
    </label>
    <label class="pg-choice">
      <input type="checkbox" name="include" value="external" disabled> External entities
    </label>
  </div>
</fieldset>
```

The entire label row activates the native control. Checked state, keyboard behavior, form values, disabled states and native form reset require no JavaScript. Visible radio and checkbox indicators distinguish the two modes even when background colors are unavailable. The extra focus outline follows `:focus-visible`, rather than appearing on ordinary mouse or touch selections.

For application-managed selection, direct child native buttons with `aria-pressed="true"` or `aria-pressed="false"` receive an additional checked treatment. The application must update that state; a button alone does not provide native radio or checkbox behavior. Use native choices whenever they express the intended semantics.

See the [selection-list showcase](https://openpotato.github.io/playground.css/#selection-lists).

## Specialized controls

### Range input

A range input allows the user to select a numeric value along a track:

``` html
<div class="pg-field">
  <label for="zoom">Preview scale</label>
  <input id="zoom" name="zoom" type="range"
         min="25" max="200" step="5" value="100">
</div>
```

The track uses the available width and native interaction. The CSS does not automatically display or update a separate numeric output. To show the chosen value next to the slider, update an output element in your application.

### Color input

``` html
<div class="pg-field">
  <label for="accent">Example color</label>
  <input id="accent" type="color" value="#777777">
</div>
```

The native color chooser remains platform-specific. The stylesheet limits the color control's width and provides consistent borders and padding.

Selecting a color does not automatically change the page accent. To implement a theme color picker, set the relevant CSS custom properties from application code and ensure appropriate text contrast. See [Themes and Customization](Themes-and-Customization).

### File input

``` html
<div class="pg-field">
  <label for="file">XML file</label>
  <input id="file" name="file" type="file"
         accept=".xml,text/xml,application/xml">
</div>
```

The stylesheet styles the native file selection button using the same visual foundation as other buttons. The browser opens its native file-selection interface.

The `accept` attribute communicates preferred file types to the chooser but does not guarantee validity or security. Read and validate selected files in your application. Selecting a file does not cause Playground.css to upload, read or parse it.

Use the `multiple` attribute if more than one file may be selected.

## Control states

### Read-only and disabled

``` html
<div class="pg-stack">
  <div class="pg-field">
    <label for="readonly">Encoding</label>
    <input id="readonly" name="encoding" type="text" value="UTF-8" readonly>
  </div>
  <div class="pg-field">
    <label for="disabled-input">Unavailable option</label>
    <input id="disabled-input" name="option" type="text"
           value="Unavailable" disabled>
  </div>
</div>
```

The two states have different meanings:

| State | Browser behavior | Playground.css appearance |
| --- | --- | --- |
| `readonly` | Supported controls are not editable but can normally be focused and submitted. | Muted background. |
| `disabled` | Native control is unavailable for normal interaction and is excluded from form submission. | Reduced opacity and unavailable cursor. |

Not all input types support read-only behavior. A select, for example, cannot be made read-only with the `readonly` attribute.

Disable related controls using a disabled fieldset if appropriate. Native controls inside the fieldset are disabled except for those in its first legend. Use actual native attributes; a muted color or reduced opacity alone is not sufficient.

## Help and validation

### Descriptive help text

Use `pg-field-help` for information that helps the user understand what to enter. Connect it to the relevant control with `aria-describedby`.

``` html
<div class="pg-field">
  <label for="document-id">Document ID</label>
  <input id="document-id" name="id" type="text"
         aria-describedby="id-help">
  <small id="id-help" class="pg-field-help">Use letters, numbers and hyphens.</small>
</div>
```

The class supplies its visual appearance. The matching ARIA attribute establishes the accessible relationship.

### Native constraint validation

Use HTML attributes such as `required`, `pattern`, `min`, `max` and `step` to express constraints where appropriate.

``` html
<form class="pg-stack">
  <div class="pg-field">
    <label for="native-id">Identifier</label>
    <input id="native-id" name="identifier" type="text"
           required pattern="[A-Za-z0-9-]+"
           aria-describedby="native-id-help">
    <small id="native-id-help" class="pg-field-help">
      Letters, numbers and hyphens only.
    </small>
  </div>
  <button type="submit">Validate</button>
</form>
```

This form illustrates native constraint validation. On successful submission, normal browser form submission applies unless the application handles the submit event; Playground.css does not intercept it.

The stylesheet uses `:user-invalid` for supported native validation states so that a user interaction can reveal an invalid control without immediately styling every untouched field as invalid. The invalid border is dashed and uses `--pg-invalid`.

### Application-controlled validation

An application may know about additional errors that HTML cannot express, such as a duplicate identifier or invalid document contents. Set `aria-invalid="true"` when an error exists and include a clear explanation.

``` html
<div class="pg-field">
  <label for="invalid-id">Identifier</label>
  <input id="invalid-id" name="identifier" type="text" value="my id"
         aria-invalid="true" aria-describedby="invalid-id-error">
  <small id="invalid-id-error" class="pg-field-error">
    Identifiers cannot contain spaces.
  </small>
</div>
```

The library supplies a dashed border for the invalid state and emphasized error text. It does not generate error messages or set ARIA attributes automatically.

When the user corrects the value, update the invalid state and error message together. Remove or change the error reference when it no longer applies. For dynamic, important feedback, use an appropriate status or alert pattern, see [Accessibility](Accessibility).

The default invalid accent is the theme-aware error token `--pg-error`, referenced by `--pg-invalid`. The textual error and dashed border provide additional cues; do not rely on color alone.

## Native form submission and reset

Compose a form with a native submit button and a reset button:

``` html
<form class="pg-panel pg-stack">
  <div class="pg-field">
    <label for="query">Search query</label>
    <input id="query" name="query" type="search" required>
  </div>

  <div class="pg-actions">
    <button type="submit">Search</button>
    <button type="reset" class="pg-secondary">Reset</button>
  </div>
</form>
```

The reset button restores native control defaults. Add `pg-secondary` for the secondary appearance on a `button` element; an `input type="reset"` receives it automatically. Submission follows the browser's form rules. In a standalone browser tool, an application handler can prevent ordinary navigation and process the submitted values instead.

Use native form elements and accessible labels even in a client-only application. For a complete working form with optional application logic, see [Practical Examples](Practical-Examples).
