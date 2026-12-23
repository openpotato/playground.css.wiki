# Introduction

**Playground.css** is a lightweight, dependency-free stylesheet for developer playgrounds and standalone web tools. It provides a neutral visual foundation, responsive layouts and native interactive elements without requiring JavaScript.

+ Styles semantic HTML, including text, links, lists, forms and tables.
+ Organizes its CSS into four cascade layers: Foundation, Components, Layout and Utilities.
+ Uses system fonts and a monochrome color palette by default.
+ Supports system-aware light and dark themes and explicitly themed subtrees.
+ Provides reusable panels, status notes and badges, code panes, media previews, toolbars and form fields.
+ Builds responsive layouts with [CSS Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout), [Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Flexible_box_layout) and intrinsic sizing.
+ Styles native selections with optional descriptions, disclosures, radio-based tabs, dialogs and popovers.
+ Progressively enhances automatically growing textareas, customizable selects, anchored popovers and transitions in supporting browsers.
+ Provides opt-in classes for spacing, alignment, typography, overflow and visibility.
+ Supports logical CSS properties, keyboard focus, forced colors, increased contrast and reduced motion.
+ Can be customized through CSS custom properties.
+ Requires no JavaScript runtime, remote fonts, external image assets or runtime dependencies.

## Installation

### Using a local stylesheet

Download `playground.css` or `playground.min.css` from [GitHub Releases](https://github.com/openpotato/playground.css/releases). Save it next to your HTML document and load it with a stylesheet link:

``` html
<link rel="stylesheet" href="playground.css">
```

If you prefer the smaller distribution, load `playground.min.css` instead. Both files provide the same styles; do not load both.

A simple folder can look like this:

``` text
my-playground/
  index.html
  playground.css
```

Open `index.html` in your browser. The stylesheet does not require an installation command, a build tool or a JavaScript runtime.

### Using a CDN

For a published release, use a versioned [jsDelivr](https://www.jsdelivr.com/) URL:

``` html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/openpotato/playground.css@v0.0.4/playground.min.css">
```

Replace the tag with the desired published version. Pin a specific release so that later commits do not unexpectedly change your application's appearance.

Unlike the local file, the CDN URL requires network access. For offline use, copy the stylesheet into your application.

The npm manifest in the source repository is private and is used only for development. It is not necessary to install an npm package to use Playground.css.

## Getting started

### Your first page

Create an HTML document containing a header, main content and footer. Use standard HTML elements first and add classes only where they provide a useful layout or appearance.

``` html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="playground.css">
  <title>My playground</title>
</head>
<body>
  <a class="pg-skip-link" href="#main-content">Skip to main content</a>

  <header>
    <h1>My playground</h1>
    <p>A small browser tool.</p>
  </header>

  <main id="main-content" class="pg-stack" tabindex="-1">
    <section class="pg-panel pg-stack">
      <h2>Input</h2>
      <div class="pg-field">
        <label for="source">Source text</label>
        <textarea id="source" rows="5"></textarea>
      </div>
      <p class="pg-muted pg-text-sm">Enter the text you want to process.</p>
    </section>
  </main>

  <footer class="pg-text-center">
    <p>My playground</p>
  </footer>
</body>
</html>
```

The document already has a themed background, centered page content, readable headings, a styled textarea and visible keyboard focus. The classes in this example provide additional behaviors:

| Class | Purpose |
| --- | --- |
| `pg-panel` | Adds a bordered surface with internal padding. |
| `pg-stack` | Places direct children vertically with a consistent gap. |
| `pg-field` | Groups a form label, its control and any supporting text. |
| `pg-muted` | Applies the muted foreground color. |
| `pg-text-sm` | Sets a smaller text size independently of color. |
| `pg-text-center` | Centers text without requiring Flexbox. |
| `pg-skip-link` | Allows keyboard users to jump to the main content. |

The textarea in this example is fully functional as a native control. Processing its contents, storing a value or generating output is your application's responsibility.

### Adding responsive sections

Place two panels inside a split layout:

``` html
<main class="pg-split">
  <section class="pg-panel pg-stack">
    <h2>Input</h2>
    <div class="pg-field">
      <label for="json">JSON source</label>
      <textarea id="json" class="pg-mono pg-autosize" rows="6"></textarea>
    </div>
  </section>

  <section class="pg-panel pg-stack">
    <h2>Output</h2>
    <pre tabindex="0"><code>{}</code></pre>
  </section>
</main>
```

When sufficient width is available, the two panels appear side by side. They stack when their preferred minimum column sizes cannot fit. No JavaScript or fixed viewport breakpoint is necessary.

### Choosing a theme

By default, the stylesheet follows the operating system's light or dark color preference. You can explicitly set the theme on the root element:

``` html
<html lang="en" data-theme="dark">
```

Use `light`, `dark` or `auto`. An explicit theme can also be applied to a nested element. To provide a radio-based theme switch without JavaScript, see [Themes and Customization](Themes-and-Customization).

### Using the showcase

The [interactive showcase](https://openpotato.github.io/playground.css/) demonstrates all four cascade layers and their most important features. It uses the same stylesheet shipped to consumers, without a separate component framework or a JavaScript runtime.

Resize the browser window, change the theme, navigate by keyboard, use the native selection lists, compare the compact media previews and open popovers or dialogs where supported. The composed XML playground includes an editable sample and a static result; it does not parse the edited text.

## Understanding the architecture

The stylesheet declares its four layers in this order:

``` css
@layer playground.foundation,
       playground.components,
       playground.layout,
       playground.utilities;
```

| Layer | Responsibility |
| --- | --- |
| Foundation | Design tokens, color schemes, document defaults, typography and focus. |
| Components | Visual appearance of native controls and reusable elements. |
| Layout | Page containers and responsive arrangements of children. |
| Utilities | Opt-in overrides for individual properties or behaviors. |

Normal declarations in a later layer can override declarations in an earlier layer. For example, `pg-p-4` can override the default panel padding without requiring a more specific selector.

The public CSS classes use the `pg-` prefix. Public custom properties use the `--pg-` prefix. There is no class-registration step or runtime configuration object.

## Navigating this documentation

This wiki is organized by functional area, with explanations, references and practical HTML and CSS examples.

+ [Foundation](Foundation): Understand the document defaults, typography, code samples, media and focus styling that apply without adding classes.

+ [Components](Components): Work with panels, status notes, badges, media previews, buttons, tables, tabs, disclosures, dialogs and popovers.

+ [Form Controls](Form-Controls): Style native controls, code editors, selectable rows, descriptions and validation errors.

+ [Layout](Layout): Compose page shells, stacks, grids, split and master–detail panes, statistics grids, form fields and scroll containers.

+ [Utilities](Utilities): Reference the configurable spacing scale, size, alignment, grid, typography, surface, visibility and container-query classes.

+ [Themes and Customization](Themes-and-Customization): Select a theme, configure design tokens globally or within a subtree, and adapt color, spacing, shape and motion.

+ [Accessibility](Accessibility): Use semantic landmarks, keyboard navigation, form labeling, accessible states, contrast and motion preferences.

+ [Browser Compatibility](Browser-Compatibility): Understand baseline browser requirements, progressive enhancements, fallbacks and manual compatibility checks.

+ [Practical Examples](Practical-Examples): Compose reusable patterns and complete standalone documents, including a working JSON formatting example.

## Standards and technical references

Playground.css builds on native web platform specifications and established accessibility guidance.

+ [HTML Living Standard](https://html.spec.whatwg.org/).
+ [CSS Cascading and Inheritance](https://www.w3.org/TR/css-cascade-5/).
+ [CSS Flexible Box Layout](https://www.w3.org/TR/css-flexbox-1/).
+ [CSS Grid Layout](https://www.w3.org/TR/css-grid-2/).
+ [CSS Logical Properties and Values](https://www.w3.org/TR/css-logical-1/).
+ [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/).

## Releases

+ [GitHub Releases](https://github.com/openpotato/playground.css/releases)
+ [Changelog](https://github.com/openpotato/playground.css/blob/develop/CHANGELOG.md)
+ [LLM-oriented documentation index](https://openpotato.github.io/playground.css/llms.txt)
