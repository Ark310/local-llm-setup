# Local LLM Setup: Two Isolated Models on One 8 GB GPU

> Runbook and PowerShell automation for hosting two separate local LLM workloads (a KYC-analyst model and a knowledge-base chatbot's reasoning model) on one Windows gaming PC, with an authenticated, per-user LAN gateway in front of Ollama.

![PowerShell](https://img.shields.io/badge/PowerShell-5.1-5391FE?logo=powershell&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-local%20LLM-000000?logo=ollama)
![Caddy](https://img.shields.io/badge/Caddy-basic--auth%20gateway-1F88C0?logo=caddy)
![Qwen](https://img.shields.io/badge/model-qwen2.5%3A7b--instruct-6f42c1)
![GPU](https://img.shields.io/badge/GPU-RTX%205060%20Ti%208GB-76B900?logo=nvidia)
![License](https://img.shields.io/badge/license-MIT-green)
![Built with Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code%20%2B%20Codex-d97757?logo=anthropic)

<!-- showcase:banner:start -->
> 🧭 Part of **Abdul Raqeeb Khatri's portfolio**: [📂 Hub](https://github.com/Ark310/portfolio) · [🌐 Site](https://portfolio.khatris.ca) · [💼 Experience](https://github.com/Ark310/experience)
<!-- showcase:banner:end -->

## Overview

A team wanted a *local* reasoning model for its internal knowledge-base chatbot, served from a shared AI PC on the office LAN. The catch: the same PC (AMD Ryzen, **RTX 5060 Ti 8 GB**, 32 GB RAM) already hosts a **KYC-analyst model** whose prompts, test data and routes must never mix with the chatbot's. Two 7B-class models don't fit in 8 GB of VRAM together, and raw Ollama has no authentication.

This repo holds the rules, the design guide and the scripts that make the setup repeatable:

- **One model server, two named models, one active at a time** (`OLLAMA_MAX_LOADED_MODELS=1`, `ollama stop` to switch).
- **Ollama stays on localhost**. Colleagues reach the reasoning model only through a Caddy reverse proxy with **per-user Basic auth**.
- **Hard separation** between the KYC and chatbot folders, prompts, test data, logs and routes, written down in `AGENTS.md` so AI coding agents follow it too.

<!-- showcase:why-impact:start -->
## 💡 Why I Built It

A team wanted a local reasoning model for its knowledge-base chatbot on a shared AI PC that already hosted a confidential KYC-analyst model. Two 7B models don't fit in 8 GB of VRAM together, and raw Ollama has no authentication.

## 📈 Impact

- Repeatable PowerShell automation replaces a hand-built setup: one model server, two named models, one active at a time.
- Colleagues reach the model only through a Caddy gateway with per-user bcrypt credentials that can be revoked individually.
- Hard separation of prompts, data, logs and routes between the two workloads, written into AGENTS.md so AI coding agents follow it too.

`2 models on 8 GB` · `per-user auth` · `10 scripts verified`
<!-- showcase:why-impact:end -->

## Features

- **`AGENTS.md` project rules**: separation, VRAM and "explain before you change a file" rules that Codex / Claude Code read automatically.
- **Design guide** ([docs/Reasoning_Model_Chatbot_Guide.md](docs/Reasoning_Model_Chatbot_Guide.md)): architecture, safe folder layout, model sizing for 8 GB, gateway setup, chatbot connection values, a KYC-separation test plan, and the risks found in the existing chatbot bundle.
- **Numbered, idempotent scripts** (`reasoning_gateway/00…06`): validate → install → provision users → firewall → start/stop → test.
- **Deterministic reasoning model**: `Modelfile.reasoning` pins `qwen2.5:7b-instruct` with temperature 0, seed 42, an 8K context and a "answer only from retrieved context" system prompt.
- **Per-user credentials that never touch disk**: 20-character random passwords are shown once. Only Caddy **bcrypt hashes** are stored in a git-ignored `config/users.txt`, and adding or revoking a colleague regenerates the Caddyfile and hot-reloads it.
- **Firewall that matches reality**: opens the port on the NIC's *active* profile(s). A Private-only rule silently drops traffic on a Domain-joined server, and the client sees a `WinError 10060` timeout.
- **End-to-end test**: bad creds → 401, good creds → 200, a `/v1/chat/completions` round-trip, and `ollama ps` to confirm only one model is loaded.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Model server | Ollama (native + OpenAI-compatible `/v1` API) |
| Reasoning model | `qwen2.5:7b-instruct` (≈4.7 GB), fallback `qwen3:8b` / `qwen3:4b` |
| Gateway | Caddy 2 static binary: `basic_auth` + `reverse_proxy` |
| Automation | Windows PowerShell 5.1 scripts, `.env`-style config |
| Host | Windows Server / Windows 11, RTX 5060 Ti 8 GB |

## Architecture

```mermaid
flowchart LR
    subgraph LAN
      A[Team KB chatbot<br/>Local provider] -- "HTTP Basic (per user)" --> G
    end
    subgraph AI PC
      G[Caddy gateway<br/>:11500, bcrypt users] --> O[Ollama<br/>127.0.0.1:11434]
      O --> R[(kb-reasoning-qwen25-7b)]
      O -.one model loaded at a time.-> K[(KYC analyst model)]
    end
    K --- KF[kyc_llm/<br/>own prompts, data, logs]
    R --- RF[reasoning_chatbot/<br/>own prompts, tests, logs]
```

## Getting Started

On the AI PC (Ollama already installed), from `reasoning_gateway\` in Windows PowerShell 5.1:

```powershell
git clone https://github.com/Ark310/local-llm-setup.git
cd local-llm-setup\reasoning_gateway

Copy-Item .\reasoning.env.example .\reasoning.env
notepad .\reasoning.env                   # set SERVER_LAN_IP
.\00_validate_env.ps1                     # config + Ollama reachable + GPU
.\01_install.ps1                          # pull base model, create kb-reasoning-qwen25-7b, fetch Caddy
# restart Ollama so OLLAMA_MAX_LOADED_MODELS=1 takes effect
.\02_provision_user.ps1 -Username alex    # prints URL + one-time password
.\04_firewall.ps1
.\05_start_gateway.ps1
.\06_test.ps1 -Username alex -Password "<printed password>"   # expect ALL GATEWAY TESTS PASSED
```

Switching workloads:

```powershell
ollama stop kb-reasoning-qwen25-7b     # before using the KYC model
ollama ps                              # should never list both
```

## Configuration

`reasoning_gateway/reasoning.env` (git-ignored; copy from the example):

| Key | Example | Notes |
|-----|---------|-------|
| `SERVER_LAN_IP` | `YOUR_SERVER_LAN_IP_HERE` | Address clients target (Caddy binds all interfaces) |
| `REASONING_GATEWAY_PORT` | `11500` | LAN port |
| `REASONING_MODEL_NAME` | `kb-reasoning-qwen25-7b` | Named Ollama model, separate from KYC |
| `OLLAMA_BASE_MODEL` | `qwen2.5:7b-instruct` | Base weights pulled by `01_install.ps1` |
| `OLLAMA_LOCAL_URL` | `http://127.0.0.1:11434` | Ollama stays on localhost |

The chatbot's "Local" provider then needs: base URL `http://<SERVER_LAN_IP>:11500/v1`, the model name, and the user's Basic-auth credentials (kept in the OS keyring, not in files).

## Project Journey

1. **2026-07-03: rules and design.** A Codex session scanned the AI-PC folder (an existing 35-page KYC setup guide PDF plus a packaged chatbot build) and wrote `AGENTS.md` and a short reasoning-model guide. It recommended `qwen3:8b`, one shared gateway credential, a Private-profile firewall rule, and flagged that the chatbot's Chroma DB sat in a OneDrive-synced folder.
2. **2026-07-09: automation.** The gateway was scripted as part of the KB chatbot's v3.0.1 rebuild ("Phase 4 / Wave 1: a real local endpoint to build against"), then exercised from the chatbot with a smoke-test script against the live gateway. Several guide decisions changed once they met the real machine:
   - **Model:** `qwen3:8b` → **`qwen2.5:7b-instruct`**, deterministic (temp 0, seed 42).
   - **Auth:** one team password → **per-user bcrypt entries** with one-time display and individual revocation.
   - **Firewall:** Private-only → **active profile(s)**. The Domain-joined host dropped the SYNs and clients timed out.
   - **Bind:** one IP → **all interfaces**, because the host has several NICs.
   - **Caddy install:** `winget` / webi → **direct static download** (not available on the server OS).
3. **Next (planned in the gateway README):** a fine-tuned model replaces the base model only if it beats it on the chatbot's evaluation harness.

History was reconstructed from file modification times: the docs are dated 2026-07-03, and the gateway scripts share one timestamp (2026-07-09 09:53), so their split into commits is logical rather than minute-accurate.

**Not included:** model weights, the KYC guide PDF, the packaged chatbot bundle and its runtime state, and any customer or KYC data.

## 🤖 Built with AI

- **OpenAI Codex**: 1 session, 1 detailed prompt (about 12 minutes on 2026-07-03) produced `AGENTS.md` and the design guide, including reading the existing KYC PDF for structure.
- **Claude Code**: the gateway scripts came out of the KB chatbot's long-running v3.0.1 Claude Code session (2026-07-06 to 07-09), which also drove a chatbot-side smoke-test script against the live gateway.
- **8** content commits plus the portfolio-layer commit, all with a `Co-Authored-By: Claude` trailer.
- Verified for this release: all 10 `.ps1` files parse cleanly (PowerShell AST parser), and `Import-ReasoningEnv` + `Write-Caddyfile` were run against a synthetic users file to render a valid Caddyfile.

## License

MIT, see [LICENSE](LICENSE). Model licences (Qwen, etc.) apply to the weights you pull, which are not distributed here.

<!-- showcase:footer:start -->
---

<p align="center"><a href="https://github.com/Ark310/portfolio">← Back to the portfolio hub</a> · <a href="https://portfolio.khatris.ca">Interactive site</a> · <a href="https://github.com/Ark310/experience">Experience</a></p>

**Related projects:** [Knowledge Base Assistant](https://github.com/Ark310/knowledge-base-assistant) · [BLNS: Sanctions Screening R&D](https://github.com/Ark310/blns-sanctions-screening-rag) · [Enhancement Spec Generator](https://github.com/Ark310/enhancement-spec-generator)
<!-- showcase:footer:end -->

## Author

**Abdul Raqeeb Khatri** ([@Ark310](https://github.com/Ark310))
