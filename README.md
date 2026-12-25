# Polli Chat

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

A tiny single-page chat app powered by [Pollinations](https://pollinations.ai).

- Visitors connect their own Pollinations account via the `<polli-connect>` button
  (`@pollinations/ui` drop-in) — no key pasting, no app key.
- Requests go to `https://gen.pollinations.ai/v1/chat/completions` with the visitor's
  own key, billed to their own Pollinations balance (quest or paid pollen).
- Models: GLM 5.3, DeepSeek V4.1 Flash, Grok 4.3, OpenAI Fast.

Live: https://xolvinn-lab.github.io/polli-chat/

No build step — just `index.html`.
