# Free Claude Desktop & Claude Code Setup Guide (via `free-claude-code`)

A practical guide to running **Claude Desktop** (and **Claude Code**) on macOS using free-tier AI APIs, tier-based model routing, and automatic multi-provider fallback via [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) (FCC).

> **Note on Contributing Upstream:** Per `Alishahryar1/free-claude-code`'s `CONTRIBUTING.md`, standalone documentation PRs are reserved for the repository owner. This repository is a standalone community guide and GitHub Pages site you can host on your own GitHub account.

---

## 1. Important Compatibility Notes

* **Claude Free (`claude.ai`) & Claude Pro/Max:** FCC does **not** use consumer `claude.ai` web logins or cookies as a backend. Official Anthropic models in FCC require a pay-as-you-go `ANTHROPIC_API_KEY`.
* **Google AI Pro (Consumer Plan):** Consumer Google One / AI Pro subscriptions are **not** supported. Instead, use **Google AI Studio (`GEMINI_API_KEY`)**, which has its own generous free API tier.
* **What *Does* Work for Free:** You can connect **Claude Desktop** (or `fcc-claude`) to FCC and route requests to free-tier APIs (NVIDIA NIM, Google AI Studio, Cerebras, Mistral, OpenRouter `:free`, Groq, SambaNova) or local models (Ollama, LM Studio).

---

## 2. Install & Start `free-claude-code` (macOS)

If you already have [`uv`](https://docs.astral.sh/uv/) installed (`~/.local/bin/uv`):

```bash
uv tool install --python 3.14.10 git+https://github.com/Alishahryar1/free-claude-code.git
```

Start the local proxy server:

```bash
fcc-server
# or launch the macOS menu-bar app:
fcc-desktop
```

Open the local Admin UI in your browser:

```text
http://127.0.0.1:8082/admin
```

---

## 3. Recommended Free Providers (High Tokens & Large Context)

| Provider | Best For | Key / Setup |
| --- | --- | --- |
| **NVIDIA NIM** | Strong default reasoning & tool use | `NVIDIA_NIM_API_KEY` from [build.nvidia.com](https://build.nvidia.com/settings/api-keys) |
| **Google AI Studio (Gemini)** | Huge 1M+ token context windows | `GEMINI_API_KEY` from [aistudio.google.com](https://aistudio.google.com/apikey) |
| **Cerebras Inference** | Fast responses & high daily free tokens | `CEREBRAS_API_KEY` from [cloud.cerebras.ai](https://cloud.cerebras.ai/) |
| **Mistral La Plateforme** | 128k–256k context coding models (`codestral`, `devstral`) | `MISTRAL_API_KEY` from [console.mistral.ai](https://console.mistral.ai/) |
| **OpenRouter (`:free`)** | Dynamic pool of free models (`openrouter/free`) | `OPENROUTER_API_KEY` from [openrouter.ai/keys](https://openrouter.ai/keys) |
| **Groq** | Ultra-fast inference fallback | `GROQ_API_KEY` from [console.groq.com](https://console.groq.com/keys) |
| **SambaNova** | High-throughput open-weight fallback | `SAMBANOVA_API_KEY` from [cloud.sambanova.ai](https://cloud.sambanova.ai/apis) |

### Troubleshooting Optional Providers
* **Cloudflare Workers AI (`HTTP 403`):** Requires **both** `CLOUDFLARE_API_TOKEN` (with **Account → Workers AI → Read & Edit** permission) and `CLOUDFLARE_ACCOUNT_ID`.
* **GitHub Copilot (OAuth):** Requires exact `copilot` CLI **`v1.0.83`** on `PATH` (from `github/copilot-cli` releases) and an active Copilot Free/Pro entitlement on your GitHub account.

---

## 4. Tier-Based Routing & Automatic Fallback

In **Admin UI → Model Config**, split traffic by Claude tier so heavy tasks get frontier reasoning/context while fast tasks use high-quota free providers:

* **Default (`MODEL`) & `Opus` (`MODEL_OPUS`):** `nvidia_nim/nvidia/nemotron-3-ultra-550b-a55b`
* **`Sonnet` (`MODEL_SONNET`) & `Fable` (`MODEL_FABLE`):** `gemini/models/gemini-2.5-flash`
* **`Haiku` (`MODEL_HAIKU`):** `cerebras/gpt-oss-120b`
* **Fallback Models (`MODEL_FALLBACKS`):**
  1. `gemini/models/gemini-2.5-flash`
  2. `cerebras/gpt-oss-120b`
  3. `mistral/codestral-latest`
  4. `open_router/openrouter/free`
  5. `groq/openai/gpt-oss-120b`
  6. `sambanova/GLM-5.3`

> **How fallback works:** FCC routes to your configured primary/tier model first and automatically fails over down the `MODEL_FALLBACKS` list if a provider returns a rate-limit or error before output starts.

---

## 5. Connect Claude Desktop

1. **Fully quit Claude Desktop** (`Cmd + Q`).
2. In **http://127.0.0.1:8082/admin**, go to **Integrations → Claude Desktop** and click **Connect**.
3. Reopen **Claude Desktop** and select your FCC model from the model picker.
4. Keep `fcc-server` or `fcc-desktop` running while using Claude Desktop.

To return to your normal `claude.ai` sign-in at any time, quit Claude Desktop and click **Disconnect** on the same card.

---

## Publish as a GitHub Page

1. Create a new repository on GitHub (e.g. `fcc-free-setup-guide`).
2. Push this directory to `main`.
3. In your GitHub repository, open **Settings → Pages**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
