This chapter combines the four cascade layers into typical developer tools. The examples start from standard HTML and use Playground.css classes for appearance and layout.

Download the stylesheet and save it alongside the HTML files. Alternatively, replace the local stylesheet link with the versioned CDN link described in [Home](Home).

Playground.css does not require JavaScript. Some complete tools nevertheless need their own JavaScript to process data, store settings or communicate with a service. Such logic belongs to the application, not the stylesheet.

## A standalone reference page

This example requires no JavaScript. It uses native text content, a toolbar, a responsive grid, a disclosure and a footer.

``` html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Developer reference</title>
  <link rel="stylesheet" href="playground.css">
</head>
<body>
  <a class="pg-skip-link" href="#main-content">Skip to main content</a>

  <header class="pg-stack pg-gap-2">
    <div class="pg-toolbar">
      <h1>Developer reference</h1>
      <div class="pg-theme-switch" role="radiogroup" aria-label="Color theme">
        <label><input type="radio" name="theme" value="auto" checked>System</label>
        <label><input type="radio" name="theme" value="light">Light</label>
        <label><input type="radio" name="theme" value="dark">Dark</label>
      </div>
    </div>
    <p>A small collection of useful web development references.</p>
  </header>

  <main id="main-content" class="pg-stack" tabindex="-1">
    <div class="pg-grid">
      <section class="pg-panel pg-stack pg-gap-2">
        <div class="pg-toolbar">
          <h2>HTML</h2>
          <span class="pg-badge">Structure</span>
        </div>
        <p>Describe the structure and meaning of a document.</p>
        <div class="pg-actions">
          <a class="pg-button pg-secondary"
             href="https://developer.mozilla.org/en-US/docs/Web/HTML">HTML reference</a>
        </div>
      </section>

      <section class="pg-panel pg-stack pg-gap-2">
        <div class="pg-toolbar">
          <h2>CSS</h2>
          <span class="pg-badge">Presentation</span>
        </div>
        <p>Control the appearance and layout of a document.</p>
        <div class="pg-actions">
          <a class="pg-button pg-secondary"
             href="https://developer.mozilla.org/en-US/docs/Web/CSS">CSS reference</a>
        </div>
      </section>

      <section class="pg-panel pg-stack pg-gap-2">
        <div class="pg-toolbar">
          <h2>JavaScript</h2>
          <span class="pg-badge">Behavior</span>
        </div>
        <p>Add application behavior and process information.</p>
        <div class="pg-actions">
          <a class="pg-button pg-secondary"
             href="https://developer.mozilla.org/en-US/docs/Web/JavaScript">JavaScript reference</a>
        </div>
      </section>
    </div>

    <details>
      <summary>About this page</summary>
      <p>The links are ordinary HTML anchors and the theme switch uses
        native radio inputs. No application JavaScript is needed.</p>
    </details>
  </main>

  <footer class="pg-text-center">
    <p>Built with <a href="https://github.com/openpotato/playground.css">Playground.css</a>.</p>
  </footer>
</body>
</html>
```

The document illustrates the idea of using the Foundation layer automatically and adding the other layers only when needed:

+ The page landmarks and text elements use native defaults.
+ Panels, badges, action links and the theme switch use component styles.
+ The grid adds responsive columns. The toolbar places headings and associated controls together.
+ Gap and text alignment utilities refine the presentation.

Resize the browser window and switch between light and dark themes. Notice that the cards reflow without application code or fixed viewport breakpoints.

## A working JSON formatter (optional application JavaScript)

A common developer playground presents an input and the corresponding result next to one another. The responsive split layout is useful for this purpose.

The following complete example accepts a JSON string and formats it on form submission. Processing happens locally using application JavaScript and the browser's built-in JSON API. The stylesheet and the JavaScript-free showcase do not perform this processing.

``` html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>JSON formatter</title>
  <link rel="stylesheet" href="playground.css">
</head>
<body>
  <a class="pg-skip-link" href="#main-content">Skip to main content</a>

  <header>
    <h1>JSON formatter</h1>
    <p>Format JSON directly in your browser.</p>
  </header>

  <main id="main-content" class="pg-stack" tabindex="-1">
    <div class="pg-split" style="--pg-code-block-size: 16rem">
      <form id="formatter" class="pg-panel pg-stack">
        <h2>Input</h2>

        <div class="pg-field">
          <label for="source">JSON source</label>
          <textarea id="source" name="source" class="pg-code-editor"
                    rows="8" required
                    aria-describedby="source-help source-error">{"name":"Playground.css","active":true}</textarea>
          <p id="source-help" class="pg-field-help">Enter valid JSON.</p>
          <p id="source-error" class="pg-field-error" hidden></p>
        </div>

        <div class="pg-field">
          <label for="indent">Indentation</label>
          <select id="indent" name="indent">
            <option value="2">2 spaces</option>
            <option value="4">4 spaces</option>
          </select>
        </div>

        <div class="pg-actions">
          <button type="submit">Format</button>
          <button type="reset" class="pg-secondary">Reset</button>
        </div>
      </form>

      <section class="pg-panel pg-stack" aria-labelledby="output-heading">
        <h2 id="output-heading">Output</h2>
        <pre class="pg-code-output" tabindex="0" role="group"
             aria-label="Formatted JSON"><code id="output"></code></pre>
        <p id="status" role="status">Ready to format JSON.</p>
      </section>
    </div>
  </main>

  <footer class="pg-text-center">
    <p>Built with <a href="https://github.com/openpotato/playground.css">Playground.css</a>.</p>
  </footer>

  <script>
    const form = document.getElementById("formatter");
    const source = document.getElementById("source");
    const indent = document.getElementById("indent");
    const output = document.getElementById("output");
    const status = document.getElementById("status");
    const error = document.getElementById("source-error");

    function clearError() {
      source.removeAttribute("aria-invalid");
      error.hidden = true;
      error.textContent = "";
    }

    form.addEventListener("submit", (event) => {
      event.preventDefault();
      clearError();

      try {
        const value = JSON.parse(source.value);
        output.textContent = JSON.stringify(value, null, Number(indent.value));
        status.textContent = "JSON formatted successfully.";
      } catch {
        output.textContent = "";
        source.setAttribute("aria-invalid", "true");
        error.textContent = "Enter valid JSON and try again.";
        error.hidden = false;
        status.textContent = "Could not format JSON.";
        source.focus();
      }
    });

    source.addEventListener("input", () => {
      clearError();
      output.textContent = "";
      status.textContent = "Ready to format JSON.";
    });

    indent.addEventListener("change", () => {
      output.textContent = "";
      status.textContent = "Ready to format JSON.";
    });

    form.addEventListener("reset", () => {
      clearError();
      output.textContent = "";
      status.textContent = "Ready to format JSON.";
    });
  </script>
</body>
</html>
```

### How it works

The form uses native labels and controls. The submit button triggers a normal form submission event, but the application prevents navigation and handles it locally. The `required` attribute lets the browser handle empty input.

The JavaScript parses the source text using `JSON.parse()` and formats the result using `JSON.stringify()`. Dynamic output is written with `textContent`, not `innerHTML`, so entered text is treated as text rather than interpreted as markup.

Invalid JSON sets the field's accessible invalid state, reveals its associated error message, and returns focus to the input. Editing or resetting the form clears the old output, preventing stale results from being mistaken for current results.

The status element announces a short processing summary. The output itself remains separate, readable and scrollable when necessary. The editor and output use the shared code-block size token; these styles do not depend on the formatter logic.

This small example demonstrates the UI pattern rather than a production-grade streaming JSON processor. Large inputs can block the main thread and consume memory; larger applications should consider input limits, cancellation and worker-based processing.

## An options panel with a native dialog

Native dialogs are useful for short, focused decisions or additional tool settings. This JavaScript-free fragment can be placed inside a stack or other layout container in a document that already loads Playground.css. It requires the browser’s native declarative dialog commands.

``` html
<div class="pg-stack">
  <div class="pg-actions">
    <button type="button" commandfor="native-settings" command="show-modal">Options</button>
  </div>
  <dialog id="native-settings" aria-labelledby="native-settings-title">
    <form method="dialog" class="pg-stack">
      <h2 id="native-settings-title">Formatting options</h2>
      <label class="pg-choice">
        <input type="checkbox" checked> Preserve whitespace
      </label>
      <button type="submit" class="pg-secondary">Close</button>
    </form>
  </dialog>
</div>
```

When an application must distinguish committed settings from draft changes, it can use its own optional JavaScript, as the following example demonstrates.

``` html
<button id="open-settings" type="button" class="pg-secondary">Options</button>

<dialog id="settings" aria-labelledby="settings-heading">
  <form method="dialog" class="pg-stack">
    <h2 id="settings-heading">Formatting options</h2>
    <div class="pg-field">
      <label for="line-width">Line width</label>
      <input id="line-width" name="line-width" type="number" min="20" value="80">
    </div>
    <div class="pg-actions pg-justify-end">
      <button value="cancel" class="pg-secondary" formnovalidate>Cancel</button>
      <button value="apply">Apply</button>
    </div>
  </form>
</dialog>

<p id="settings-status" role="status">No changes.</p>

<script>
  const settings = document.getElementById("settings");
  const width = document.getElementById("line-width");
  const status = document.getElementById("settings-status");
  let appliedWidth = 80;

  document.getElementById("open-settings").addEventListener("click", () => {
    width.value = String(appliedWidth);
    settings.returnValue = "";
    settings.showModal();
  });

  settings.addEventListener("close", () => {
    if (settings.returnValue === "apply") {
      appliedWidth = Number(width.value);
      status.textContent = "Line width set to " + appliedWidth + ".";
    }
  });
</script>
```

The opener invokes the native modal dialog method. The dialog's form closes it rather than submitting to a URL; the application checks the return value to distinguish Apply from Cancel. Dismissing with Escape does not apply the draft settings. Reopening restores the last applied value.

You can also use declarative dialog commands in supporting browsers; see [Components](Components).

## Native output choices without JavaScript

A native form can group single and multiple choices using the same full-width selection list appearance. A reset button restores their original HTML defaults. This example does not need application scripting.

``` html
<form class="pg-panel pg-stack">
  <h2>Output options</h2>
  <div class="pg-grid" style="--pg-grid-min: 14rem">
    <fieldset>
      <legend>Format (single selection)</legend>
      <div class="pg-selection-list">
        <label class="pg-choice">
          <input type="radio" name="format" value="xml" checked
                 aria-labelledby="format-title" aria-describedby="format-help">
          <span class="pg-choice-content">
            <span id="format-title">XML</span>
            <span class="pg-choice-description" id="format-help">Structured markup</span>
          </span>
        </label>
        <label class="pg-choice">
          <input type="radio" name="format" value="json"> JSON
        </label>
      </div>
    </fieldset>
    <fieldset>
      <legend>Include in output (multiple selection)</legend>
      <div class="pg-selection-list">
        <label class="pg-choice">
          <input type="checkbox" name="include" value="elements" checked> Elements
        </label>
        <label class="pg-choice">
          <input type="checkbox" name="include" value="attributes"> Attributes
        </label>
      </div>
    </fieldset>
  </div>
  <div class="pg-actions">
    <button type="reset" class="pg-secondary">Reset options</button>
  </div>
</form>
```

The native controls own their selected state. Use [Form Controls](Form-Controls#selection-lists) to add descriptions or arrange choices without a selection-list container.

## A data inspection panel

Tables are useful for structured metadata. A stack groups the heading, table and status, while compact, striped and numeric styles make the data easier to scan.

``` html
<section class="pg-panel pg-stack">
  <h2>Document metrics</h2>
  <div class="pg-scroll" tabindex="0" role="region" aria-label="Document metrics">
    <table class="pg-table-striped pg-table-compact">
      <caption>Parsed document</caption>
      <thead>
        <tr>
          <th scope="col">Metric</th>
          <th scope="col" class="pg-numeric">Value</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th scope="row">Elements</th>
          <td class="pg-numeric">24</td>
        </tr>
        <tr>
          <th scope="row">Attributes</th>
          <td class="pg-numeric">16</td>
        </tr>
      </tbody>
    </table>
  </div>
  <p class="pg-note pg-note-success">Processing completed.</p>
</section>
```

The data here is static. A real application would generate rows using DOM operations and update the status after processing. Keep the table's native headers, caption and cell structure when inserting dynamic data.

For a compact summary instead of a table, use a statistics grid:

``` html
<dl class="pg-stat-grid">
  <div>
    <dt>Elements</dt>
    <dd>24</dd>
  </div>
  <div>
    <dt>Attributes</dt>
    <dd>16</dd>
  </div>
  <div>
    <dt>Encoding</dt>
    <dd>UTF-8</dd>
  </div>
</dl>
```

See [Layout](Layout#statistics-grid) for the responsive description-list pattern.

## Common mistakes and troubleshooting

Problem | What to check
------- | -------------
The stylesheet has no effect. | Check the stylesheet URL and browser network or console errors. Ensure the document uses a supported modern browser.
A footer is not centered. | Add `pg-text-center` for text or a flex layout plus `pg-justify-center` for items.
A responsive grid stays in multiple columns. | Remove an explicit column-count utility, or provide a custom responsive rule.
A theme switch does not change the page theme. | Check the radio values, shared group name and whether the document root has a `data-theme` attribute.
A dialog does not open. | Invoke a native dialog method or a supported declarative command, rather than altering display.
A popover appears in the center. | Check the `pg-popover-anchor` class on the popover and the browser's anchor-positioning support.
A field's label is not connected. | Ensure the label's `for` value exactly matches the unique control ID.
A long result stretches the page. | Use a bounded code output or constrained scroll wrapper and allow grid or flex items to shrink.
A selection list does not change state. | Use direct child labels with native radios or checkboxes; a button with `aria-pressed` requires application-managed state.
A utility does not override an application style. | Inspect the cascade; normal unlayered author CSS takes precedence over layered styles.
A custom palette has poor contrast. | Check foreground/background token pairs, including both themes and system display preferences.

For a more extensive interactive overview, explore the [showcase](https://openpotato.github.io/playground.css/). You can inspect its source to see how individual examples use the four cascade layers.
