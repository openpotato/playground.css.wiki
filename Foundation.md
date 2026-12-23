The Foundation layer defines how a standalone document looks before any classes are added. It establishes the design tokens, color scheme, document sizing, typography, media constraints and keyboard focus styles used by the remaining layers.

## Semantic HTML

Semantic HTML elements describe the purpose of their content. For example, a heading identifies a section, a label names a form control and a button performs an action.

Playground.css styles many native elements directly:

| Element | Purpose |
| --- | --- |
| `body` | Document background, foreground, font and vertical page shell. |
| `h1`–`h6` | Headings with a responsive hierarchy and balanced line wrapping. |
| `p`, `strong`, `em`, `small` | Prose, emphasis and secondary information. |
| `ul`, `ol`, `li`, `dl`, `dt`, `dd` | Lists and descriptions. |
| `a` | Underlined navigation links. |
| `blockquote`, `hr` | Quotations and thematic separators. |
| `code`, `kbd`, `samp`, `pre` | Code examples, keyboard references and output. |
| `figure`, `figcaption` | Self-contained examples with captions. |
| `img`, `video`, `canvas`, `svg`, `iframe` | Media constrained to the available inline size. |

Native elements in the [Components](Components) layer, including inputs, buttons and tables, receive additional styles. Use the actual elements instead of recreating them with generic divisions.

``` html
<section>
  <h2>Document inspector</h2>
  <p>Choose an input format before processing the document.</p>

  <ul>
    <li>XML</li>
    <li>JSON</li>
    <li>Plain text</li>
  </ul>

  <p><a href="#output">Go to the output</a></p>
</section>
```

The example requires no special typography classes. The browser continues to expose meaningful headings, list information and navigation links to users and assistive technologies.

## The CSS cascade

A CSS cascade layer groups declarations and gives that group an explicit position in the cascade. Playground.css declares four layers:

``` css
@layer playground.foundation,
       playground.components,
       playground.layout,
       playground.utilities;
```

The order is an architectural contract. For normal author declarations, a later layer wins over an earlier layer even if the earlier selector has higher specificity. Normal unlayered author CSS has precedence over all four library layers.

For example, the following panel uses the Foundation tokens and the Components layer for its appearance, Layout for its children and Utilities for an explicit padding override:

``` html
<section class="pg-panel pg-stack pg-p-4">
  <h2>Results</h2>
  <p>Three elements were found.</p>
</section>
```

| Declaration | Layer | Result |
| --- | --- | --- |
| Page typography and color tokens | Foundation | Text uses the document's active theme. |
| `pg-panel` | Components | The section receives a border, surface, radius and padding. |
| `pg-stack` | Layout | Direct children are arranged vertically. |
| `pg-p-4` | Utilities | Panel padding becomes spacing token 4. |

The order of class names in the HTML attribute does not change CSS precedence. Within one layer, specificity and source order still matter.

### Important declarations and hidden states

Important declarations reverse the cascade layer order. In Playground.css, certain native hidden states are deliberately protected with `display: none !important`. This prevents a normal layout utility from unintentionally exposing an inactive tab panel, closed dialog, closed popover or element with the ordinary `hidden` attribute.

Do not use `!important` as a general customization strategy. Override the public tokens or use a correctly scoped unlayered rule.

### Low-specificity selectors

Many defaults are written with the CSS `:where()` selector, which contributes zero specificity. This makes normal element styles easy to override. The stylesheet also uses some ordinary element selectors where needed, so the complete cascade still depends on the matching selector.

When writing your own CSS, define it outside the library's named layers if you want to override normal library declarations.

``` html
<link rel="stylesheet" href="playground.css">
<link rel="stylesheet" href="my-tool.css">
```

``` css
/* my-tool.css */
:root {
  --pg-page-width: 64rem;
}

.tool-heading {
  letter-spacing: normal;
}
```

See [Themes and Customization](Themes-and-Customization) for a complete token reference and examples of scoped overrides.

## Document defaults

### Box sizing

By default, the browser may calculate width before adding padding and borders. Playground.css applies `box-sizing: border-box` to elements and their before and after pseudo-elements.

With border-box sizing, a requested width normally includes the element's padding and border. This makes common form and layout calculations easier.

### The document shell

The body is a Flexbox column with a minimum height equal to the viewport height. The dynamic viewport height unit, where supported, follows the changing visible viewport on mobile devices. The ordinary viewport-height unit is declared first as a fallback.

Direct body children named `header`, `main` and `footer` are automatically centered within the configured page width by the Layout layer. The main element can grow so that the footer follows short content toward the bottom of the viewport.

``` html
<body>
  <header>
    <h1>XML inspector</h1>
  </header>

  <main>
    <p>Choose a document to inspect.</p>
  </main>

  <footer class="pg-text-center">
    <p>Made with Playground.css.</p>
  </footer>
</body>
```

The default page width is `76rem`, and the horizontal gutter changes fluidly between `1rem` and `2rem`. For nested regions, use `pg-container`. See [Layout](Layout) for the page shell rules and alternatives.

### Typography

The default body font is the native system font stack. At the default settings, the base font size is `1rem` and the line-height multiplier is `1.55`.

A relative unit such as `rem` is based on the root font size. It avoids assuming that each visitor uses the same preferred text size.

The original heading hierarchy is:

| Element | Default font size |
| --- | --- |
| `h1` | `clamp(2rem, 4vw, 3.125rem)` |
| `h2` | `clamp(1.25rem, 2.5vw, 1.5rem)` |
| `h3` | `1.08rem` |
| `h4`, `h5`, `h6` | `1rem` |

Headings use a tighter line height, medium-bold weight and balanced wrapping where supported. The first two heading sizes adapt to viewport width within defined minimum and maximum values.

Choose the heading level according to document structure, not the desired font size. Use a typography utility or consumer CSS when a different appearance is required.

``` html
<h1>Document inspector</h1>
<section>
  <h2>Input</h2>
  <h3>Source format</h3>
  <p>XML and JSON are supported by this example application.</p>
</section>
```

### Block spacing

Headings, paragraphs, lists, quotations, figures and preformatted blocks have a shared trailing block margin of `0.8em`. This margin is based on the element's own font size.

Several layout classes reset the block margins of direct children so their own gap controls spacing. Native dialogs and popovers are excluded from these resets to preserve their native overlay positioning. For example:

``` html
<div class="pg-stack pg-gap-2">
  <h2>Output</h2>
  <p>Result is available.</p>
  <p>Last updated just now.</p>
</div>
```

Here, vertical spacing between direct children is provided by Flexbox gap rather than the native paragraph and heading margins. This keeps spacing predictable when composing panels.

## Rich content

### Lists

Use semantic lists to group related items or steps:

``` html
<h2>Supported formats</h2>
<ul>
  <li>XML</li>
  <li>JSON</li>
</ul>

<h2>Processing steps</h2>
<ol>
  <li>Select a file.</li>
  <li>Inspect the contents.</li>
  <li>Review the result.</li>
</ol>
```

List indentation is logical, so it follows the direction of the text rather than always using the left side.

A description list associates a term with its explanation:

``` html
<dl>
  <dt>Encoding</dt>
  <dd>UTF-8</dd>
  <dt>Content type</dt>
  <dd>application/xml</dd>
</dl>
```

### Links and emphasis

Links remain visibly underlined, with a stronger underline on hover. Use them for navigation and downloads. Use a button for an action.

``` html
<p>
  Read the <a href="https://github.com/openpotato/playground.css/wiki">documentation</a>,
  or use <strong>native controls</strong> in your tool.
</p>
```

Avoid using color alone to distinguish links or important text.

### Supporting information

Use `small` for secondary text, `blockquote` for an actual quotation and `hr` for a thematic break between groups of content.

``` html
<p>Results are displayed below.</p>
<small>This example does not upload files.</small>

<hr>

<blockquote>
  Semantic HTML is a useful starting point for accessible applications.
</blockquote>
```

For highlighted contextual messages rather than quotations, use `pg-note` from the Components layer.

## Code and keyboard references

Inline code uses the configured monospace font and a muted background. It is suitable for property names, file names and commands.

``` html
<p>Load <code>playground.css</code> in your document.</p>
<p>Press <kbd>Tab</kbd> to move to the next control.</p>
<p>Output: <samp>Validation complete.</samp></p>
```

| Element | Intended use |
| --- | --- |
| `code` | Source code fragments or identifiers. |
| `kbd` | User input, such as a keyboard shortcut. |
| `samp` | Sample output from a program. |
| `pre` | Preformatted, whitespace-sensitive blocks. |

Wrap multiline code in a `pre` element with a nested `code` element:

``` html
<pre tabindex="0"><code>{
  "name": "library",
  "elements": 3
}</code></pre>
```

Preformatted blocks receive a muted background, a border, padding and a horizontal scrollbar when needed. The inner `code` element inherits the block's font size instead of repeating inline code decoration.

If the displayed text contains HTML or XML, encode literal markup characters before putting it into the HTML document:

``` html
<pre tabindex="0"><code>&lt;library&gt;
  &lt;book id="1"/&gt;
&lt;/library&gt;</code></pre>
```

When inserting output from JavaScript, assign it to `textContent`, not `innerHTML`. This preserves it as text rather than interpreting it as HTML.

The optional `tabindex="0"` makes a preformatted scroll region reachable by keyboard. Use it when the content can exceed its available width or height, and give the region a meaningful accessible name (for example, `role="group" aria-label="XML source"`). Use `pg-text-pre` to explicitly preserve whitespace and prevent wrapping, or `pg-text-pre-wrap` when long lines should wrap while retaining indentation. For bounded input and output panes, see [Form Controls](Form-Controls#bounded-code-editor-and-output).

## Media

Images, videos, canvases, SVG elements and iframes are constrained to the available inline size. Images and videos retain their intrinsic proportions unless consumer markup or CSS changes them.

``` html
<figure>
  <img src="diagram.png" alt="The relationship between input and output">
  <figcaption>Document processing pipeline.</figcaption>
</figure>
```

Provide alternative text that explains what an informative image conveys. For a purely decorative image, use an empty alternative text. Provide captions or other alternatives for time-based media where appropriate.

The stylesheet does not load or generate media. The image file, canvas drawing, SVG artwork or iframe source must be supplied by your application. For a bordered, centered output region, use `pg-preview`. Use `pg-preview-media` for media in an aspect-ratio frame and `pg-checkerboard` when transparency should be visible. See [Components](Components#media-preview).

## Theme and design tokens

The document's visual styles are derived from custom properties. The active color scheme controls the default theme-aware colors.

``` css
:root {
  --pg-font-size: 1.0625rem;
  --pg-line-height: 1.6;
  --pg-bg: light-dark(#f5f5f5, #101010);
}
```

These declarations can be added in your own stylesheet after the library stylesheet. You do not need to modify the original CSS file.

[Themes and Customization](Themes-and-Customization) explains the complete design-token reference, automatic and explicit theme selection, nested themes and scoped customization.

## Keyboard focus

Interactive controls retain their native behavior. The stylesheet uses `:focus-visible` to add a visible outline when the browser determines focus should be indicated, such as when navigating with a keyboard.

``` html
<a href="#results">Go to results</a>
<button type="button">Inspect</button>
<section id="results" tabindex="-1">
  <h2>Results</h2>
</section>
```

The default outline is two pixels wide with a three-pixel offset. Visible native checkboxes and radio buttons use a two-pixel offset and the same `:focus-visible` heuristic, so pointer selection does not add a focus ring. The visually hidden radios in the theme switch and tabs display focus on their visible labels. Forced-colors mode uses the platform’s Highlight color for focus indications.

A focus indicator is not merely decoration. Test that it is visible against the surrounding surface, is not clipped and remains visible after you customize the colors.

See [Accessibility](Accessibility) for keyboard navigation, skip links, labels, focus management and preference testing.

## Visibility

Use the native `hidden` attribute to hide content which is not currently available to the user:

``` html
<section id="error-details" hidden>
  <h2>Error details</h2>
  <p>There are no errors to display.</p>
</section>
```

Ordinarily hidden elements and hidden inputs receive a protected hidden state. Closed native dialogs and popovers are protected in the same way, where the corresponding platform features are supported.

The special browser feature `hidden="until-found"` is excluded from the ordinary hidden-state guard so that the browser's find-in-page behavior is not deliberately suppressed. Do not combine it with a utility that explicitly hides the element.

For CSS-based visibility utilities, see [Utilities](Utilities). The stylesheet does not decide when your application should reveal or hide information.
