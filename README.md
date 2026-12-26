# Prompt Forge

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Turn a rough task idea into a clear, structured prompt you can paste into any
AI assistant. Built for coding tasks, writing, research, study help and
image prompts.

- Describe the goal, pick a task type, output format and detail level, add
  optional constraints — the prompt is assembled locally in your browser,
  no account needed.
- One-click presets (fix a bug, write a README, explain a concept, landing
  page) and a short recent-prompts list stored only in your browser.
- Optional "Improve with AI" step rewrites the built prompt with a model:
  visitors connect their own Pollinations account via the
  `<polli-connect>` button (`@pollinations/ui` drop-in) — no key pasting —
  and requests go to `https://gen.pollinations.ai/v1/chat/completions` with
  the visitor's own key, billed to their own Pollinations balance (quest or
  paid pollen). Models: GLM 5.3, DeepSeek V4.1 Flash, Grok 4.3, OpenAI Fast.

Live: https://xolvinn-lab.github.io/polli-chat/

No build step — just `index.html`.
