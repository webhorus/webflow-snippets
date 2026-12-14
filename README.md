# Webflow Snippets by WebHorus

Small, copy-paste code snippets we use on real Webflow client builds at [WebHorus](https://webhorus.com), a Webflow-first web design and development agency founded in 2018.

Every snippet is plain HTML, CSS or JavaScript. Paste it into a Webflow Embed element, or into Page / Site settings > Custom code.

## Snippets

| File | What it does | Where to paste |
| --- | --- | --- |
| [`lazy-load-embeds.html`](lazy-load-embeds.html) | Loads YouTube / Vimeo iframes only when they scroll into view, to cut page weight | Before `</body>` |
| [`current-year.html`](current-year.html) | Keeps the footer copyright year up to date | Before `</body>` |
| [`external-links-new-tab.html`](external-links-new-tab.html) | Opens external links in a new tab with `rel="noopener"` | Before `</body>` |
| [`cms-reading-time.html`](cms-reading-time.html) | Adds an estimated reading time to CMS blog posts | Collection template, before `</body>` |
| [`faq-schema.html`](faq-schema.html) | Builds FAQPage JSON-LD from a Webflow FAQ section, for SEO and AI search | Page, before `</body>` |
| [`smooth-anchor-offset.css`](smooth-anchor-offset.css) | Smooth scrolling to anchors without the sticky navbar covering headings | Site head code |

## How to use

1. Open the file and copy its contents.
2. In Webflow, paste it into the place listed above.
3. Change the class names or attributes marked `// change me` to match your project.
4. Publish and test on the staging domain first.

## About WebHorus

WebHorus builds fast, SEO and AI-search ready websites on Webflow, WordPress, Shopify and Wix for startups, SaaS companies and growing brands worldwide. Based in Lahore, Pakistan.

- Website: https://webhorus.com
- Blog: https://blogs.webhorus.com
- Contact: info@webhorus.com

## License

MIT. Use these in any project, personal or commercial.
