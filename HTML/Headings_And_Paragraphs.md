## Headings and Paragraphs — Key Concepts

### Purpose & Role

- One of HTML’s main jobs is to **structure text content** so browsers and tools can display and navigate it meaningfully. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs "Headings and paragraphs - Learn web development | MDN"))
- Using **semantic HTML** (rather than cosmetic styling) is important for:

  1.  **Accessibility** (screen readers rely on headings to let users navigate) ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs "Headings and paragraphs - Learn web development | MDN"))
  2.  **SEO / search indexing** (headings carry more “weight” for keywords) ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs "Headings and paragraphs - Learn web development | MDN"))
  3.  Logical document structure (so content is easier to read and maintain) ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs "Headings and paragraphs - Learn web development | MDN"))

---

## Headings (`<h1>` – `<h6>`) & Paragraphs (`<p>`)

### Paragraphs

- Every paragraph of text should be wrapped in a `<p>` element:

  ```html
  <p>This is a paragraph.</p>
  ```

- Browsers render paragraphs with appropriate spacing.

### Headings

- There are **six heading levels**: `<h1>`, `<h2>`, `<h3>`, `<h4>`, `<h5>`, `<h6>`. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs "Headings and paragraphs - Learn web development | MDN"))
- `<h1>` is the **top-level heading** (often page title), and others form subheading levels. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs "Headings and paragraphs - Learn web development | MDN"))
- Example structure:

  ```html
  <h1>Title of the Story</h1>
  <p>By Author Name</p>

  <h2>Chapter 1: Dark Night</h2>
  <p>Some content for chapter 1 …</p>

  <h2>Chapter 2: Eternal Silence</h2>
  <p>Some content for chapter 2 …</p>

  <h3>The Specter Speaks</h3>
  <p>Details for the sub-subsection …</p>
  ```

---

## Best Practices & Hierarchical Logic

- Use **only one `<h1>` per page** to represent the main title. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs "Headings and paragraphs - Learn web development | MDN"))
- **Do not skip heading levels** (e.g. don’t jump from `<h1>` to `<h4>` arbitrarily) — maintain logical order (h1 → h2 → h3 → …). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs "Headings and paragraphs - Learn web development | MDN"))
- Typically use **no more than 3 heading levels** in a single page, unless the content is very complex. Deep heading levels may confuse readers or assistive tech. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs "Headings and paragraphs - Learn web development | MDN"))

---

## Why Structure Matters (Headings & Paragraphs)

- Without proper markup, browsers will render text as one continuous block — you lose structure. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs "Headings and paragraphs - Learn web development | MDN"))
- **Users** often scan pages by headings to find relevant content quickly. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs "Headings and paragraphs - Learn web development | MDN"))
- **Search engines** use headings to understand and index important topics/keywords in a page. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs "Headings and paragraphs - Learn web development | MDN"))
- **Screen readers / assistive technologies** build a “landmark” view or outline from headings, allowing users to jump between sections. Without headings, the entire document may be read linearly without context. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs "Headings and paragraphs - Learn web development | MDN"))
- CSS/JavaScript styling or targeting requires elements (like headings/paragraphs) wrapping content. You can’t style or script “raw text” without it. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs "Headings and paragraphs - Learn web development | MDN"))

---

## Semantics Matter — Don’t Abuse Styling

- Semantic elements carry meaning: `<h1>` implies “top heading,” not just “large text.” ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs "Headings and paragraphs - Learn web development | MDN"))
- You _can_ style any element (e.g. a `<span>` styled to look like a header), but it lacks semantic meaning and won’t help accessibility or SEO. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs "Headings and paragraphs - Learn web development | MDN"))
- It’s better to use the correct semantic element rather than misusing non-semantic elements just for appearance. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs "Headings and paragraphs - Learn web development | MDN"))
