## Emphasis and Importance — Key Concepts

### Why semantics matter

- HTML offers semantic elements to mark certain words as **emphasized** or **important**, not just for visual styling, but for meaning, accessibility, and machine processing. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Emphasis_and_importance "Emphasis and importance - Learn web development | MDN"))
- Screen readers can convey emphasis or importance via tone, pausing, or stress. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Emphasis_and_importance "Emphasis and importance - Learn web development | MDN"))
- We should prefer semantic tags over purely presentational ones (e.g. avoid `<font>`, `<big>`, etc.). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Emphasis_and_importance "Emphasis and importance - Learn web development | MDN"))

---

## `<em>` — Emphasis

- Use `<em>` to mark text that you want **emphasized** (as in spoken stress). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Emphasis_and_importance "Emphasis and importance - Learn web development | MDN"))
- Browsers typically render `<em>` in _italic_. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Emphasis_and_importance "Emphasis and importance - Learn web development | MDN"))
- Don’t use `<em>` just for visual italics — it should carry meaning. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Emphasis_and_importance "Emphasis and importance - Learn web development | MDN"))
- Example:

  ```html
  <p>I am <em>glad</em> you weren’t <em>late</em>.</p>
  ```

---

## `<strong>` — Strong importance

- Use `<strong>` to mark text of **strong importance** (words you want to emphasize as important). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Emphasis_and_importance "Emphasis and importance - Learn web development | MDN"))
- Browsers render `<strong>` as **bold** by default. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Emphasis_and_importance "Emphasis and importance - Learn web development | MDN"))
- Again: don’t use `<strong>` just for bold styling — use it when the content actually carries emphasis of significance. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Emphasis_and_importance "Emphasis and importance - Learn web development | MDN"))
- Example:

  ```html
  <p>This liquid is <strong>highly toxic</strong>.</p>
  ```

- You can **nest** `<em>` inside `<strong>`, or vice versa, when appropriate:

  ```html
  <p>
    This is <strong>very <em>important</em></strong> to note.
  </p>
  ```

---

## Presentational tags: `<i>`, `<b>`, `<u>`

These tags were originally intended purely for styling (italics, bold, underline). HTML5 redefined them with limited semantic roles, but they should be used carefully and only when no better semantic element applies. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Emphasis_and_importance "Emphasis and importance - Learn web development | MDN"))

- `<i>` — used for text that is generally presented in italic, but without semantic emphasis: e.g. foreign words, technical terms, names, thoughts, etc. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Emphasis_and_importance "Emphasis and importance - Learn web development | MDN"))
- `<b>` — used for text that is bolded without implying extra importance: e.g. keywords, product names, lead sentences. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Emphasis_and_importance "Emphasis and importance - Learn web development | MDN"))
- `<u>` — used to underline non-link text when there is a semantic reason (e.g. misspelling, proper name), though underline is strongly associated with links on the web. Use cautiously. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Emphasis_and_importance "Emphasis and importance - Learn web development | MDN"))

**Rule of thumb**: only use `<i>`, `<b>`, or `<u>` when there is **no more appropriate semantic element** (like `<em>`, `<strong>`, `<mark>`, etc.). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Emphasis_and_importance "Emphasis and importance - Learn web development | MDN"))

---

## Example: Emphasis + Importance in action

The MDN article gives this completed markup:

```html
<h1><em>Emphasis</em> and <strong>importance</strong></h1>

<p>
  My new coffee machine is called <strong>The Percolator 2000</strong>. It
  produces the most <em>sublime</em> and <em>wonderful</em> brew.
</p>

<p>
  In the dead of winter, it will be <strong>cold</strong>. You should
  <strong>wrap up warm to avoid <em>falling ill</em></strong
  >.
</p>
```

This demonstrates combining `<em>` and `<strong>` where meaning dictates their use. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Emphasis_and_importance "Emphasis and importance - Learn web development | MDN"))
