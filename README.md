# README Generator

Free, browser-based README generator for open source projects. Paste code or a GitHub repository link, choose a template and output style, and get a structured `README.md` with badges, installation steps, usage examples, an API overview, contribution notes, and a license section.

## Features

- Local rule-based analysis of language, dependencies, entry points, modules, and exported functions. Nothing is uploaded.
- Four project templates (library, CLI, web app, dataset, miscellaneous) and three output styles (Minimal, Comprehensive, Starter).
- Editable Markdown source with a live preview.
- Copy to clipboard, download as `README.md`, or open GitHub to create a repository.
- Responsive layout with a dark-first theme and a light-mode toggle.
- SEO-ready pages: canonical URLs, Open Graph tags, `SoftwareApplication` and `FAQPage` structured data, `sitemap.xml`, `robots.txt`, and `ads.txt`.
- Eight blog articles covering README writing, templates, badges, Markdown, and documentation tooling.

## Run locally

The site is static HTML, CSS, and JavaScript. No build step is required.

```bash
python -m http.server 8899 --directory site
```

Open <http://127.0.0.1:8899/index.html>.

## Deploy

Deploy the `site` directory to Cloudflare Pages with no build command. The canonical domain used in the sitemap and page metadata is `https://readme-generator-9f5.pages.dev`.

## Structure

```
site/
├── index.html          Generator, preview, FAQ
├── about.html          Project background
├── contact.html        Contact form (opens an email draft)
├── faq.html            Frequently asked questions
├── privacy.html        Privacy policy
├── terms.html          Terms of service
├── blog/               Eight articles plus index
├── ads.txt             AdSense publisher verification
├── robots.txt
├── sitemap.xml
└── google5aa71d56b18699db.html   Search Console verification
```

## Contact

JeffYufu@gmail.com
