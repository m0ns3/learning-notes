## Creating Links — Key Concepts

Links (hyperlinks) are fundamental to the web — they allow navigation among pages, documents, and resources. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))

This article covers:

- The `<a>` element and `href` attribute
- Absolute vs. relative URLs / paths
- Linking to document fragments (intra-page)
- Best practices for link text and behavior
- Navigation menus
- Email (`mailto:`) links

---

## Anatomy of a Link — The `<a>` Element

- To create a hyperlink, wrap the content (text, images, etc.) in an **anchor** (`<a>`) element, and use the `href` attribute to specify the target URL. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))

  ```html
  <p>
    Link to <a href="https://www.mozilla.org/en-US/">the Mozilla homepage</a>.
  </p>
  ```

- The target of `href` can be any resource (HTML page, image, PDF, media, etc.). If the browser cannot handle it, it may offer to download. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))

### Block-level & image links

- You can wrap block-level elements (e.g. headings) in `<a>` to make them clickable as links:

  ```html
  <a href="https://developer.mozilla.org/en-US/">
    <h1>MDN Web Docs</h1>
  </a>
  ```

- Similarly, make images into links by wrapping `<img>` in `<a>`:

  ```html
  <a href="https://developer.mozilla.org/en-US/">
    <img src="mdn_logo.svg" alt="MDN Web Docs" />
  </a>
  ```

---

## Title Attribute on Links

- Use the `title` attribute to give extra information about the link (a “tooltip”).

  ```html
  <a
    href="https://www.mozilla.org/en-US/"
    title="More info about Mozilla’s mission and how to contribute"
  >
    the Mozilla homepage
  </a>
  ```

- Caution: `title` tooltips are only shown on hover, which may not be accessible / useful for keyboard or touch users. If the information is critical, include it in the link text or nearby visible content. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))

---

## URLs, Paths & Linking Between Pages

To properly link between files in your site, you need to understand **relative and absolute URLs** and path notation. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))

### Directory / path examples

Assume a file structure like:

```
creating-hyperlinks/
├── index.html
├── contacts.html
├── projects/
│   └── index.html
└── pdfs/
    └── project-brief.pdf

```

Case | Example link | Explanation

- Same directory

`<a href="contacts.html">contacts page</a>`

index.html → contacts.html ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))

- Subdirectory

`<a href="projects/index.html">project homepage</a>`

index.html → projects/index.html ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))

- Go up & down

`<a href="../pdfs/project-brief.pdf">project brief</a>`

from `projects/index.html` up one, then into `pdfs` ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))

You can combine `..` (go up) and forward slashes (`/`) to navigate complex paths. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))

---

## Fragments / Linking Within a Document

- You can link directly to a section within a document using **fragment identifiers**.
- First, mark an element with an `id`:

  ```html
  <h2 id="Mailing_address">Mailing address</h2>
  ```

- Then link to it using `#id`:

  ```html
  <a href="contacts.html#Mailing_address">mailing address</a>
  ```

  or within the same document:

  ```html
  <a href="#Mailing_address">company mailing address</a>
  ```

---

## Absolute vs. Relative URLs

- **Absolute URLs** include the full path: protocol + domain + path. They always refer to the same location, regardless of where the link is used. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))  
  Example: `https://www.mozilla.org/en-US/projects/index.html`
- **Relative URLs** describe the path relative to the current page. They can change meaning if the file is moved. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))

Be careful: if you move a file, your relative links may break. So manage links structure consciously. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))

---

## Link Best Practices & Accessibility

Good link writing improves clarity, usability, and accessibility. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))

- Use **descriptive link text** — users (especially screen reader users) may hear just the link text out of context.

  - ✅ Good: `<a href="https://www.firefox.com/en-US/">Download Firefox</a>`
  - ❌ Bad: `<a href="https://www.firefox.com/en-US/">Click here</a> to download Firefox` ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))

- Avoid duplicating URLs in link text; avoid phrases like “link to …” in link text. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))
- Keep link text concise; avoid linking the same visible text to different URLs in the same context. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))
- **Linking to non-HTML resources** (PDFs, media, downloads): warn users in the text what will happen (e.g. file size, download, open in new tab). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))

---

## `download` Attribute

- For links that should cause a download (rather than navigate), you can use the `download` attribute, optionally specifying a default filename:

  ```html
  <a
    href="https://download.mozilla.org/?product=firefox-latest-ssl&os=win64&lang=en-US"
    download="firefox-latest-64bit-installer.exe"
  >
    Download Latest Firefox for Windows
  </a>
  ```

---

## Opening Links in a New Tab / `target="_blank"`

- By default, links open in the **same tab/window**.
- You can force a link to open in a new tab/window via `target="_blank"`:

  ```html
  <a href="https://www.mozilla.org/en-US/" target="_blank"
    >Mozilla Foundation</a
  >
  ```

- But this should be a conscious design choice:

  - Opening in new tab can help “parallel” navigation
  - But may disorient users or break the “Back” experience
  - Screen reader users might not realize a new tab opened
  - It’s good practice to signal when links open in a new tab (e.g. with an icon or text) ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))

---

## Navigation Menus (Linking Pages)

- Often, websites replicate the same navigation menu across pages (so users feel continuity). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))
- Typical approach: use an unordered list of links in `<nav>`:

  ```html
  <nav>
    <ul>
      <li><a href="index.html">Home</a></li>
      <li><a href="projects.html">Projects</a></li>
      <li><a href="pictures.html">Pictures</a></li>
      <li><a href="social.html">Social</a></li>
    </ul>
  </nav>
  ```

- On each page, you may omit the link to the current page (so it doesn’t link to itself). ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))

---

## Email Links (`mailto:`)

- Use `mailto:` URLs to make links that open an email client instead of navigating:

  ```html
  <a href="mailto:nowhere@mozilla.org">Send email to nowhere</a>
  ```

- You can include query parameters for `subject`, `cc`, `bcc`, `body`:

  ```html
  <a
    href="mailto:nowhere@mozilla.org?
            cc=name2@rapidtables.com&
            bcc=name3@rapidtables.com&
            subject=The%20subject%20of%20the%20email&
            body=The%20body%20of%20the%20email"
  >
    Send mail with cc, bcc, subject and body
  </a>
  ```

  - Use URL-encoding (percent-escaping) for spaces and special characters. ([developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links "Creating links - Learn web development | MDN"))
