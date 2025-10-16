## Web Page Metadata — Key Concepts

### Purpose of `<head>`

- The **`<head>`** element of an HTML document holds **metadata** — information _about_ the document, not content shown on the page. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata "What's in the head? Web page metadata - Learn web development | MDN"))
- Browsers use the metadata in `<head>` to render properly, and external systems (like search engines, social platforms) rely on it for indexing, previews, etc. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata "What's in the head? Web page metadata - Learn web development | MDN"))

---

## Main Elements You’ll Commonly Find in `<head>`

### `<title>`

- Sets the **title of the document** (shown in the browser tab, used in bookmarks, and shown in search results). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata "What's in the head? Web page metadata - Learn web development | MDN"))
- Important distinction: `<title>` is _metadata_, whereas `<h1>` (or heading tags) are part of page content. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata "What's in the head? Web page metadata - Learn web development | MDN"))

---

### `<meta>` — Metadata declarations

`<meta>` is used to embed various metadata into your document.

#### Character Encoding

- `<meta charset="utf-8">` defines the document’s character encoding. UTF-8 is recommended because it supports virtually all human languages. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata "What's in the head? Web page metadata - Learn web development | MDN"))
- If omitted or wrong, characters may display incorrectly (especially non-Latin scripts). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata "What's in the head? Web page metadata - Learn web development | MDN"))

#### Name / Content Pairs (Common Metadata)

- You can use `<meta name="…" content="…">` for descriptive metadata. Two common ones:

  - `name="author"` — who wrote the page
  - `name="description"` — brief summary of page contents (often used by search engines) ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata "What's in the head? Web page metadata - Learn web development | MDN"))

- The description, alongside `<title>`, often appears in search engine result pages (SERPs). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata "What's in the head? Web page metadata - Learn web development | MDN"))

#### Deprecated / Less Useful Metadata

- `<meta name="keywords">` is now ignored by many search engines (due to abuse / spamming) and is generally not useful nowadays. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata "What's in the head? Web page metadata - Learn web development | MDN"))
- Many websites also include custom or “open metadata” (e.g. Open Graph tags — `property="og:…"`). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata "What's in the head? Web page metadata - Learn web development | MDN"))

---

### Custom Icons (Favicons & App Icons)

- You can specify **icons** (favicons) which browsers show in tabs, bookmarks, etc.

  ```html
  <link rel="icon" href="favicon.ico" type="image/x-icon" />
  ```

  ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata "What's in the head? Web page metadata - Learn web development | MDN"))

- More advanced setups include specifying different icon sizes / formats (e.g. `apple-touch-icon`) for various devices / contexts. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata "What's in the head? Web page metadata - Learn web development | MDN"))
- Note: if your site uses a **Content Security Policy (CSP)**, ensure that the policy doesn’t block your favicon or icon files. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata "What's in the head? Web page metadata - Learn web development | MDN"))

---

### Linking Stylesheets & Scripts

These allow you to bring in CSS and JavaScript into your page:

- **CSS**: via `<link rel="stylesheet" href="...">` inside `<head>`. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata "What's in the head? Web page metadata - Learn web development | MDN"))
- **JavaScript**: via `<script src="..." defer></script>`. The `defer` attribute is recommended so the script executes _after_ the HTML is parsed, avoiding issues with scripts trying to access DOM elements that are not yet loaded. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata "What's in the head? Web page metadata - Learn web development | MDN"))
- Note: `<script>` is **not a void element** — it needs a closing tag, even if it has no inner content. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata "What's in the head? Web page metadata - Learn web development | MDN"))

---

### Setting the Document Language (`lang` attribute)

- On the `<html>` root tag, set `lang="…"`, e.g. `<html lang="en-US">`. This helps:

  - Search engines understand language targeting
  - Assistive technologies (screen readers) know which language pronunciation / rules to use ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata "What's in the head? Web page metadata - Learn web development | MDN"))

- You can also mark parts of the page with different languages, e.g. `<span lang="ja">…Japanese text…</span>`. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata "What's in the head? Web page metadata - Learn web development | MDN"))
- Language codes follow ISO standards (e.g. `en`, `es`, `ja`). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata "What's in the head? Web page metadata - Learn web development | MDN"))

---

## Example of a Typical `<head>` Structure

Here’s a minimal but good starting point:

```html
<!DOCTYPE html>
<html lang="en-US">
  <head>
    <meta charset="utf-8" />
    <title>My Web Page Title</title>
    <meta name="description" content="A short page summary." />
    <meta name="author" content="Your Name" />
    <link rel="icon" href="favicon.ico" type="image/x-icon" />
    <link rel="stylesheet" href="styles.css" />
    <script src="script.js" defer></script>
  </head>
  <body>
    … your page content …
  </body>
</html>
```

As your project grows, you may add more `<meta>` tags, icon variations, Open Graph / Twitter cards, etc.
