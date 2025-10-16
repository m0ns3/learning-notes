## Advanced Text Features — Key Concepts

This page extends HTML’s **text-level semantics** by showing less common but useful elements for:

- Quotations (block & inline)
- Abbreviations / acronyms
- Contact / address markup
- Superscript & subscript
- Representing computer code
- Marking up times & dates

These are not exhaustive but common “advanced” text features. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features "Advanced text features - Learn web development | MDN"))

---

## Quotations

### Block quotations — `<blockquote>`

- Use `<blockquote>` for **block-level quotes** (multiple paragraphs, blocks of text). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features "Advanced text features - Learn web development | MDN"))
- Optionally include a `cite` attribute pointing to the source URL.

  ```html
  <blockquote cite="https://example.com/source">
    <p>Quoted block content …</p>
  </blockquote>
  ```

- Browsers typically render blockquotes with indentation or styling to distinguish them. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features "Advanced text features - Learn web development | MDN"))

### Inline quotations — `<q>`

- Use `<q>` for **short, inline** quotations inside a paragraph. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features "Advanced text features - Learn web development | MDN"))
- You can also supply a `cite` attribute. The browser will usually render it using quotation marks.

  ```html
  <p>
    The quote element — <q cite="https://...">…</q> — is intended for short
    quotes.
  </p>
  ```

### `<cite>` element

- The `<cite>` element is used to mark the **title or name** of a work (e.g. book, article, site). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features "Advanced text features - Learn web development | MDN"))
- It is _not_ the same as the `cite` attribute on `<blockquote>` / `<q>`.
- Often `<cite>` is wrapped in an `<a>` if you want to link to the source.

  ```html
  <a href="..."><cite>Title of Source</cite></a>
  ```

---

## Abbreviations / Acronyms — `<abbr>`

- Use `<abbr>` to mark abbreviations or acronyms. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features "Advanced text features - Learn web development | MDN"))
- Best practice: on first use, include the full term along with the abbreviation.

  ```html
  <p>We use <abbr>HTML</abbr>, Hypertext Markup Language, …</p>
  ```

- Or, use the `title` attribute to provide the full expansion (especially when including full text is less practical):

  ```html
  <abbr title="Looks Good To Me">LGTM</abbr>
  ```

- The deprecated `<acronym>` element should _not_ be used; `<abbr>` now covers both purposes. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features "Advanced text features - Learn web development | MDN"))

---

## Contact / Address — `<address>`

- Use `<address>` to mark up **contact information** for the author of the current document or article. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features "Advanced text features - Learn web development | MDN"))
- Could include name, physical address, email, phone, etc.

  ```html
  <address>
    Jane Doe<br />
    Some City, Country<br />
    <a href="mailto:jane@example.com">jane@example.com</a>
  </address>
  ```

- It’s valid to include more complex HTML inside `<address>` (paragraphs, lists). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features "Advanced text features - Learn web development | MDN"))
- Important: it should relate to the closest enclosing `<article>` or the document as a whole, not arbitrary addresses not relevant to content. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features "Advanced text features - Learn web development | MDN"))

---

## Superscript & Subscript — `<sup>` / `<sub>`

- Use `<sup>` for superscript (e.g. ordinal suffixes, exponents) and `<sub>` for subscript (e.g. chemical formulas). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features "Advanced text features - Learn web development | MDN"))

  ```html
  <p>My birthday is on the 25<sup>th</sup> of May.</p>
  <p>Caffeine: C<sub>8</sub>H<sub>10</sub>N<sub>4</sub>O<sub>2</sub></p>
  <p>If x<sup>2</sup> = 9, x = 3 or –3.</p>
  ```

---

## Representing Computer Code

HTML provides several elements for different roles in representing code or user input:

Element - Use / Role

`<code>` Inline or short code snippets (part of a sentence)

`<pre>` Preserve whitespace and line breaks for blocks of text (often wrap with `<code>` inside)

`<var>` Mark variable names (e.g. in pseudocode)

`<kbd>` Mark keyboard input (or user input)

`<samp>` Represent sample output of a program

- Example combining `<pre>` and `<code>`:

  ```html
  <pre><code>
  const para = document.querySelector('p');
  para.onclick = function() {
    alert('Hello!');
  }
  </code></pre>
  ```

- Use `<var>` for variable names:

  ```html
  <p>The variable <var>x</var> equals 5.</p>
  ```

- Use `<kbd>` to mark user keystrokes:

  ```html
  <p>Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to copy.</p>
  ```

- Use `<samp>` for output:

  ```html
  <pre>$ <kbd>ping example.com</kbd>
  <samp>PING example.com (…): … bytes …</samp></pre>
  ```

- Avoid using old presentational tags like `<font>` or `<center>` for code — use semantic ones instead. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features "Advanced text features - Learn web development | MDN"))

---

## Times & Dates — `<time>`

- Use `<time>` to mark up times or dates in a **machine-readable** format (via the `datetime` attribute). This allows software / scripts to parse the date/time unambiguously. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features "Advanced text features - Learn web development | MDN"))
- Example:

  ```html
  <time datetime="2016-01-20">20 January 2016</time>
  ```

- You can specify:

  - just year + month (`datetime="2016-01"`)
  - just date
  - time only (`"19:30"`)
  - full datetime with optional time zone offset (`"2016-01-20T19:30+01:00"`)
  - week number notation (`"2016-W04"`) etc. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features "Advanced text features - Learn web development | MDN"))

- Using `<time>` helps if you want to extract dates from a page and use them in scripts, calendars, etc. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features "Advanced text features - Learn web development | MDN"))
