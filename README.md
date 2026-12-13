# Workbook: Email Spam Detection System using AI

A Google Colab notebook that classifies email messages as spam or not spam using the
Claude API (Anthropic), built while following an AI course originally taught with OpenAI's API.

## How it works

`classify_message(message)` sends the message text to Claude (`claude-haiku-5-5`) with a
system prompt instructing it to act as a spam detection algorithm, and returns the model's
classification.

## Setup

1. Install the SDK: `pip install anthropic`
2. Get an API key from [console.anthropic.com](https://console.anthropic.com) (Settings → API Keys)
3. In Colab, add the key via the built-in Secrets manager (key icon in the left sidebar) under
   the name `ANTHROPIC_API_KEY` — the notebook reads it from there via `google.colab.userdata`,
   so no key is ever stored in the notebook file itself.

## Notes

- Ported from an OpenAI-based course example (`openai.chat.completions.create` → Anthropic's
  `client.messages.create`); request/response shapes differ between the two APIs.
