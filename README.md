# Slavuj

Landing page for **Slavuj**, a chat-based personal agenda assistant for WhatsApp, Viber and Telegram: you say it, Slavuj remembers it.

Two language versions, plain HTML with inline CSS and no build step:

- `landing/index.html`: Spanish
- `landing/index-en.html`: English

## Structure

```
landing/
  index.html         Spanish landing
  index-en.html      English landing
  IMAGE_PROMPTS.md   Prompts used to generate the art
  images/            Hero, chat captures, mascot and section art
resources/           Original generated images
*.md                 Market research notes (ES/EN)
```

## Run locally

Open `landing/index.html` in a browser, or serve the folder:

```bash
cd landing && python -m http.server 8080
```

## Live

Published with GitHub Pages.
