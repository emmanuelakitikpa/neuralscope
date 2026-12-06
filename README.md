# NeuralScope

> An independent, bilingual (English / French) media on AI tools: reviews, comparisons, guides and practical methods to get better results from AI.

**Live site:** https://emmanuelakitikpa.github.io/neuralscope

## Why NeuralScope

Many people get weak results from AI because they lack clear, practical examples of how to use it in their own field. NeuralScope closes that gap. It helps individuals, entrepreneurs, content creators and professionals understand AI, pick the right tools and learn to use them concretely.

## What it does

- Publishes **reviews, comparisons and step-by-step guides** on AI tools, in English and French (each topic gets an EN and an FR article).
- Covers topics such as chatbots and assistants, image and video generation, productivity, business automation and AI writing tools.
- Includes **full-text search** across the site, **RSS feeds** for each language, a **sitemap**, and a cookie consent script.
- Ships a browser-based **editor** (`/admin`) to write and publish articles without touching the code.
- Is run with a written editorial plan: see [`STRATEGY.md`](./STRATEGY.md) (categories, SEO approach, monetization hypotheses) and [`sujets.md`](./sujets.md) (the prioritized list of article topics).

## Tech stack

- [Astro](https://astro.build) with built-in i18n (`/en/...` and `/fr/...`)
- [Pagefind](https://pagefind.app) for static search
- Markdown content collections for articles (`src/content/articles/en` and `fr`)
- SVG illustrations for articles and AI tool logos
- Hosted on GitHub Pages

## Getting started

Requires Node.js (see the `engines` field in `package.json`).

```bash
# 1. Clone the repository
git clone https://github.com/emmanuelakitikpa/neuralscope.git
cd neuralscope

# 2. Install dependencies
npm install

# 3. Run the development server
npm run dev
```

Then open http://localhost:4321/neuralscope/.

| Command           | Action                                              |
| :---------------- | :-------------------------------------------------- |
| `npm run dev`     | Start the local dev server                          |
| `npm run build`   | Build the site to `./dist/` and index it for search |
| `npm run preview` | Preview the production build locally                |

## Project structure

```text
/
├── public/            # static files, images, article illustrations, /admin editor
├── src/
│   ├── components/    # reusable UI (article cards, table of contents, affiliate links)
│   ├── content/       # articles in English and French
│   ├── i18n/          # translations of the interface
│   ├── layouts/       # page layouts
│   ├── pages/         # routes: /en and /fr
│   └── scripts/       # client scripts (cookie consent)
├── STRATEGY.md        # editorial and monetization strategy
└── sujets.md          # prioritized article topics
```

## Adding an article

Create a Markdown file with the same slug in `src/content/articles/en/` and `src/content/articles/fr/`, with the required frontmatter (title, category, etc.), or use the `/admin` editor.

## Project status

Live and growing. New articles are published regularly, and this project is built in public.

## Author

**Emmanuel Akitikpa**, physics and chemistry student building AI systems.

[GitHub](https://github.com/emmanuelakitikpa) · [X](https://x.com/EAkitikpa) · [Substack](https://substack.com/@emmanuelakitikpa)
