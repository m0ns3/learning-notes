## Basic HTML Syntax (MDN) — Key Concepts

### What is HTML?

- HTML (HyperText Markup Language) is a **markup language**, not a programming language.
- It tells browsers how to **structure** content on web pages, by wrapping parts of text or media in tags (`<tag> … </tag>`).
- HTML documents are plain text files (usually with `.html` extension). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax "Basic HTML syntax - Learn web development | MDN"))
- Tags are **not case-sensitive**, but best practice is to write them in **lowercase** for consistency. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax "Basic HTML syntax - Learn web development | MDN"))

---

### Anatomy of an HTML Element

An element generally consists of:

1.  **Opening tag**: `<tagname>`
2.  **Content**: inner text or nested elements
3.  **Closing tag**: `</tagname>`

```html
<p>My cat is very grumpy</p>
```

- If you omit the closing tag (for elements that require them), you may get strange rendering or browser “guessing.” ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax "Basic HTML syntax - Learn web development | MDN"))

#### Nesting Elements

- You can put elements inside other elements (nesting).
- Proper nesting is essential: you must close child elements before closing their parent.

  - ✅ Correct: `<p>My cat is <strong>very</strong> grumpy.</p>`
  - ❌ Incorrect: `<p>My cat is <strong>very grumpy.</p></strong>`

- Incorrect nesting leads browsers to “guess” your intention, which may produce unexpected results. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax "Basic HTML syntax - Learn web development | MDN"))

---

### Void (Empty) Elements

- Some elements don’t have any inner content; these are called **void elements** (or “empty elements”).
- They consist of a single tag. Example: `<img src="…" alt="…">`
- In HTML, it’s valid **with or without** a trailing slash (`/`) at the end.

  ```html
  <img src="cat.jpg" alt="A cat" /> <img src="cat.jpg" alt="A cat" />
  ```

- The trailing slash style is more relevant when aiming for XML / XHTML compatibility. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax "Basic HTML syntax - Learn web development | MDN"))

---

### Attributes

- Attributes provide **extra information** about elements.
- Syntax: within the opening tag, after the tag name.

  ```html
  <element attr1="value1" attr2="value2"> … </element>
  ```

- Attribute rules:

  - Must have a **space** before the first attribute.
  - Use `name="value"` syntax (with quotes).
  - Multiple attributes separated by spaces.

- Examples (using `<img>` tag): `src`, `alt`, `width`, `height`. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax "Basic HTML syntax - Learn web development | MDN"))

#### Boolean Attributes

- Some attributes are **Boolean**: their mere presence is enough to set them to “true.”
- You may write them without a value or with `name="name"`.

  ```html
  <input type="text" disabled /> <input type="text" disabled="disabled" />
  ```

- Even if you assign `disabled="false"`, it is still treated as **true** (presence = truthy). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax "Basic HTML syntax - Learn web development | MDN"))

#### Omitting Quotes (Not Recommended)

- In specific (simple) cases, browsers allow attribute values without quotes, but this can easily lead to errors when adding more attributes.
- E.g.:

  ```html
  <a href=https://www.mozilla.org/>favorite website</a>
  ```

- However, when you add more attributes, the parsing may fail in ways you don’t expect — so it's best to **always use quotes**. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax "Basic HTML syntax - Learn web development | MDN"))

#### Single vs Double Quotes

- You can use either single (`'…'`) or double (`"…"`).
- Just be consistent and don’t mix them incorrectly.
- If you need the same quote type inside the attribute, use **character references** (e.g. `&quot;`). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax "Basic HTML syntax - Learn web development | MDN"))

---

### Anatomy of an HTML Document

A complete HTML file typically has:

```html
<!DOCTYPE html>
<html lang="en-US">
  <head>
    <meta charset="utf-8" />
    <title>My test page</title>
  </head>
  <body>
    <p>This is my page</p>
  </body>
</html>
```

Components:

- `<!doctype html>` — HTML5 doctype. Historically it referred to document rules, but now it’s just a required artifact. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax "Basic HTML syntax - Learn web development | MDN"))
- `<html>` — root element; it wraps all content.
- `<head>` — holds metadata (non-visible content), like `<meta>`, `<title>`, CSS links, etc.
- `<meta charset="utf-8">` — declares character encoding (UTF-8 is recommended).
- `<title>` — defines the title shown in browser tabs or bookmarks.
- `<body>` — contains all visible content: text, images, links, etc. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax "Basic HTML syntax - Learn web development | MDN"))

---

### Whitespace & Formatting

- Browsers collapse **sequences of whitespace** (spaces, newlines, tabs) into a **single space** when rendering.
- That means:

  ```html
  <p id="noWhitespace">Dogs are silly.</p>
  <p id="whitespace">Dogs are silly.</p>
  ```

  render the same. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax "Basic HTML syntax - Learn web development | MDN"))

- Whitespace in your code is mostly for **readability**. Use indentation for clarity. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax "Basic HTML syntax - Learn web development | MDN"))

---

### Character References (Escaping)

- Some characters (`<`, `>`, `"`, `'`, `&`) have special meaning in HTML syntax. To include them as literal characters, use **character/entity references**:

  Literal Character

  Reference

  `<`

  `&lt;`

  `>`

  `&gt;`

  `"`

  `&quot;`

  `'`

  `&apos;`

  `&`

  `&amp;`

- Example:

  ```html
  <p>Use &lt; &gt; to show angle brackets.</p>
  ```

- Modern browsers generally support most characters — you only need references when characters conflict with markup syntax. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax "Basic HTML syntax - Learn web development | MDN"))

---

### HTML Comments

- Comments allow you to insert notes in your HTML, ignored by the browser.
- Syntax: `<!-- comment content -->`
- Example:

  ```html
  <p>Visible paragraph.</p>
  <!-- <p>This is a commented-out paragraph.</p> -->
  ```

- Comments are useful for explaining code, leaving reminders, or temporarily disabling parts of markup. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax "Basic HTML syntax - Learn web development | MDN"))
