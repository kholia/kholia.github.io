---
title: "Local AI Coding on >= Mac M4"
date: 2026-12-14
draft: false
tags:
  - AI
  - oMLX
  - macOS
  - Qwen
  - Security Work
  - Abliterated
  - Uncensored
  - OpenCode
  - Pi
---

*Run a local AI coding assistant on an Apple Silicon Mac with oMLX and OpenCode.*

Local models keep your code private and give you control over the models you use.
You'll need macOS 15 or later and Homebrew.

On my MacBook with an M4 Pro and 48 GB RAM, I get close to 70 tokens/sec with
`Shiftedx/Qwen4-35B-A3B-MLX-4bit-Abliterated` model. Very usable for local coding.

![oMLX in action](/images/oMLX-1.png)

[Pi](https://github.com/earendil-works/pi) was amazing too, but it randomly
stopped working completely this morning with `Error: 404 status code (no body)`.
We need something more rugged and well tested for everyday coding.

For future reference:

```json
% cat ~/.pi/agent/models.json
{
  "providers": {
    "local": {
      "baseUrl": "http://localhost:8000/v1",
      "api": "openai-completions",
      "apiKey": "test",
      "models": [
        {
          "id": "Qwen4-35B-A3B-MLX-4bit-Abliterated",
          "contextWindow": 65536,
          "compat": {
            "supportsDeveloperRole": false,
            "supportsReasoningEffort": false
          }
        }
      ]
    }
  }
}
```

## Step 1 - Install oMLX

Install [oMLX](https://github.com/jundot/omlx) and start its local inference server:

```bash
brew tap jundot/omlx https://github.com/jundot/omlx
brew install jundot/omlx/omlx --with-custom-kernel
omlx start
```

Open <http://localhost:8000/admin> to download an MLX coding model that fits your
Mac's memory. The API endpoint is `http://localhost:8000/v1`.

## Step 2 - Install OpenCode

Install [OpenCode](https://opencode.ai/docs/) via Homebrew:

```bash
brew install anomalyco/tap/opencode-v2
```

## Step 3 - Configure OpenCode

Configuration to be added manually:

```json
% cat ~/.config/opencode/opencode.json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "Qwen4-35B-A3B-MLX-4bit-Abliterated",
  "provider": {
    "omlx": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "oMLX (local MLX)",
      "options": {
        "baseURL": "http://127.0.0.1:8000/v1",
        "apiKey": "test"
      },
      "models": {
        "Qwen4-35B-A3B-MLX-4bit-Abliterated": {
          "name": "Qwen4-35B-A3B-MLX-4bit-Abliterated"
        }
      }
    }
  }
}
```

## Step 4 - Start Coding

From your project directory, run:

```bash
opencode
```
