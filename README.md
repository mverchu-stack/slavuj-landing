# Slavuj

Landing page for **Slavuj**, a chat-based personal agenda assistant for WhatsApp, Viber and Telegram: you say it, Slavuj remembers it.

Two language versions, plain HTML with inline CSS and no build step. English is the default entry point.

- `landing/index.html`: English (default)
- `landing/index-es.html`: Spanish

## Structure

```
landing/
  index.html         English landing (default)
  index-es.html      Spanish landing
  IMAGE_PROMPTS.md   Prompts used to generate the art
  images/            Hero, chat captures, mascot and section art
resources/           Original generated images
*.md                 Market research notes (ES/EN)
```

## Product and UX

The product package lives in [docs/](docs/README.md): problem and users, user journeys, wireframes, MVP and prioritization, and the delivery acceptance process.

## UX audits

Two pre-launch audits live in [audits/](audits/README.md): the live landing page, with a curated report at [audits/2026-12-03-landing/report.html](audits/2026-12-03-landing/report.html), and the first-run chat flow. Ten findings each, ordered by what blocks the first signup.

## Run locally

Open `landing/index.html` in a browser, or serve the folder:

```bash
cd landing && python -m http.server 8080
```

## Live

- English: https://mverchu-stack.github.io/slavuj-landing/
- Spanish: https://mverchu-stack.github.io/slavuj-landing/index-es.html

Deployed automatically with GitHub Pages on every push to `main`.
