## Structuring Documents — Key Concepts

This article addresses how to build **well-structured HTML documents** using semantic sectioning tags, rather than relying purely on `<div>` containers. It explains the roles of elements like `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, and `<footer>`, and how to think about document and site structure. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents "Structuring documents - Learn web development | MDN"))

### Why structure matters

- Beyond marking up paragraphs or images, HTML supports **block-level semantic containers** to define major parts of a page (e.g. header, navigation, main content). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents "Structuring documents - Learn web development | MDN"))
- Using the correct semantic elements improves **accessibility**, **readability**, **maintainability**, and helps assistive tools (e.g. screen readers) understand what each region is. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents "Structuring documents - Learn web development | MDN"))
- Too many generic `<div>`s (“div soup”) loses meaning. Use semantic elements where appropriate. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents "Structuring documents - Learn web development | MDN"))

---

## Common Structural (Sectioning) Elements

Here are the main HTML elements for structuring a page, with ideal usage:

Element - Purpose / Role - Notes / Best Practice

`<header>` Introductory or navigation header for a page or section

If used inside `<body>`, typically global header; inside `<article>` or `<section>`, it’s the header for that sub-section. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents "Structuring documents - Learn web development | MDN"))

`<nav>` Navigation links / menu

Contains primary navigation links. Secondary or peripheral links generally shouldn’t go here. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents "Structuring documents - Learn web development | MDN"))

`<main>` Primary content unique to that page

Use **only once** per page, and place it directly inside `<body>`, not nested inside other sectioning elements. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents "Structuring documents - Learn web development | MDN"))

`<article>` Self-contained content block that could be independently syndicated

e.g. blog post, news item, comment block. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents "Structuring documents - Learn web development | MDN"))

`<section>` Thematic grouping of content within a page or article

Each should usually start with a heading. You can nest `<section>`s inside `<article>` or vice versa, depending on context. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents "Structuring documents - Learn web development | MDN"))

`<aside>` Content tangentially related to main content

e.g. related links, sidebars, quotations, author info. Can be inside `<main>` or adjacent to it. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents "Structuring documents - Learn web development | MDN"))

`<footer>` Footer / ending content

Global footer (for entire page) or section-level footer (for an article or section). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents "Structuring documents - Learn web development | MDN"))

`<div>` Generic block-level container (nonsemantic)

Use only when there is no suitable semantic element, and preferably with a descriptive class. Overuse leads to less meaningful HTML. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents "Structuring documents - Learn web development | MDN"))

---

## Line Breaks & Thematic Breaks

Two less common but useful structural elements:

- **`<br>`** (line break)  
  Use to force a line break inside text (e.g. in addresses, poems). It’s the only HTML way to enforce line breaks in text flow. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents "Structuring documents - Learn web development | MDN"))
- **`<hr>`** (horizontal rule / thematic break)  
  Denotes a shift in topic or thematic break (e.g. “scene change,” or transition). Displays as a horizontal line by default. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents "Structuring documents - Learn web development | MDN"))

---

## Example: Putting Structure Together

Here is a simplified example (from MDN) combining the structural tags:

```html
<!DOCTYPE html>
<html lang="en-US">
  <head>
    <!-- metadata, title, CSS, etc. -->
  </head>
  <body>
    <header>
      <h1>Header</h1>
    </header>

    <nav>
      <ul>
        <li><a href="#">Home</a></li>
        <li><a href="#">Our team</a></li>
        <li><a href="#">Projects</a></li>
        <li><a href="#">Contact</a></li>
      </ul>
      <form>
        <input type="search" name="q" placeholder="Search query" />
        <input type="submit" value="Go!" />
      </form>
    </nav>

    <main>
      <article>
        <h2>Article heading</h2>
        <p>Some content …</p>

        <section>
          <h3>Subsection</h3>
          <p>Details …</p>
        </section>

        <section>
          <h3>Another subsection</h3>
          <p>More details …</p>
        </section>
      </article>

      <aside>
        <h2>Related</h2>
        <ul>
          <li><a href="#">Related link 1</a></li>
          <li><a href="#">Related link 2</a></li>
        </ul>
      </aside>
    </main>

    <footer>
      <p>© 2050 by nobody. All rights reversed.</p>
    </footer>
  </body>
</html>
```

This shows how major parts combine to form the skeleton of a well-structured page. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents "Structuring documents - Learn web development | MDN"))

---

## Structuring a Website (Beyond Single Page)

- After structuring individual pages, think about **site-wide consistency**: which parts should be shared across pages (e.g. header, navigation, footer). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents "Structuring documents - Learn web development | MDN"))
- Sketch a sitemap: draw pages as boxes and link them logically. The homepage often sits at the center or top, with links to most pages. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents "Structuring documents - Learn web development | MDN"))
- Use **card sorting** (grouping content items into categories) to help decide page divisions and how content is clustered. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents "Structuring documents - Learn web development | MDN"))
- Decide which elements are “common to all pages” (e.g. navigation, footer, branding) and which are unique per page. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents "Structuring documents - Learn web development | MDN"))
