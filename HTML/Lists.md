## Lists — Key Concepts

HTML provides semantic ways to markup lists. Lists help present collections of items clearly. MDN covers three main types of lists:

- **Unordered lists** (`<ul>`)
- **Ordered lists** (`<ol>`)
- **Description lists** (`<dl>` with `<dt>` + `<dd>`)  
  ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Lists "Lists - Learn web development | MDN"))

---

## Unordered Lists (`<ul>` + `<li>`)

- Use when the **order of items doesn’t matter** (e.g. shopping items, bullet points) ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Lists "Lists - Learn web development | MDN"))
- Structure:

  ```html
  <ul>
    <li>Item A</li>
    <li>Item B</li>
    <li>Item C</li>
  </ul>
  ```

- Each item is wrapped in `<li>` (list item). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Lists "Lists - Learn web development | MDN"))

---

## Ordered Lists (`<ol>` + `<li>`)

- Use when **order matters**, such as directions, steps, ranking, etc. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Lists "Lists - Learn web development | MDN"))
- Structure is similar to unordered lists, except the container is `<ol>`:

  ```html
  <ol>
    <li>First step</li>
    <li>Second step</li>
    <li>Third step</li>
  </ol>
  ```

- Browsers typically number the items automatically. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Lists "Lists - Learn web development | MDN"))

---

## Nesting Lists

- You can **nest lists** inside other list items. This lets you create hierarchical sub-lists. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Lists "Lists - Learn web development | MDN"))
- Example:

  ```html
  <ol>
    <li>
      Do something
      <ul>
        <li>Subtask A</li>
        <li>Subtask B</li>
      </ul>
    </li>
    <li>Next major step</li>
  </ol>
  ```

- In the MDN recipe example, two instructions are grouped under a sublist inside one of the `<li>` items. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Lists "Lists - Learn web development | MDN"))

---

## Description Lists (`<dl>`, `<dt>`, `<dd>`)

- Description lists (also called definition lists) are used for **pairs** of terms and descriptions (or questions/answers, name/value pairs, etc.) ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Lists "Lists - Learn web development | MDN"))
- Structure:

  ```html
  <dl>
    <dt>Term 1</dt>
    <dd>Description or definition for Term 1.</dd>

    <dt>Term 2</dt>
    <dd>Description for Term 2.</dd>
  </dl>
  ```

- You can have **multiple descriptions** (`<dd>`) for a single term (`<dt>`). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Lists "Lists - Learn web development | MDN"))
- Browsers usually indent descriptions relative to terms by default. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Lists "Lists - Learn web development | MDN"))

---

## Usage in Context (Recipe Example)

- MDN uses a **hummus recipe** as a case study:

  1.  Ingredients list → **unordered list**
  2.  Instructions → **ordered list**
  3.  Within instructions, some steps have sub-instructions → nested list
  4.  Terms and definitions of cooking vocabulary → **description list** ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Lists "Lists - Learn web development | MDN"))

- This shows how the three list types can work together in real content. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Lists "Lists - Learn web development | MDN"))
