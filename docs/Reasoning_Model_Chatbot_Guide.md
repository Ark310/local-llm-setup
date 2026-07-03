# Reasoning Model for Chatbot - Short Setup Guide

Prepared for: Contoso
Target PC: Windows gaming PC, AMD Ryzen, RTX 5060 Ti 8GB VRAM, 32GB RAM if available
Purpose: Run a separate local reasoning model for the existing chatbot without mixing it with the KYC setup.

This guide assumes the base dependencies and general local LLM setup are already complete. It focuses only on creating a separate reasoning model endpoint for the chatbot.

## 1. What Was Found In This Folder

- Existing KYC reference guide: `KYC_LLM_Complete_Guide_Final.pdf`
- Existing chatbot bundle: `ContosoKBChatbot-v2.9.2`
- The chatbot folder appears to be a packaged executable plus runtime state, not the source project.
- The chatbot log currently shows `claude-sonnet-4-6` as the active LLM.
- The chatbot log warns that the Chroma database is under a OneDrive-synced path. That can corrupt live SQLite/vector database files.

## 2. Required Decisions Before Production

Do not skip this section. These values must be confirmed before changing the chatbot code or configs:

```text
SERVER_LAN_IP=<the server IP on the local network>
REASONING_GATEWAY_PORT=11500
REASONING_MODEL_NAME=kb-reasoning-qwen3-8b
REASONING_GATEWAY_USER=<team username>
REASONING_GATEWAY_PASSWORD=<team password, stored outside the repo>
CHATBOT_SOURCE_FOLDER=<actual editable chatbot source folder>
```

Do not store the real password in this guide, Git, OneDrive, screenshots, logs, or chat history.

## 3. Recommended Architecture

Use one local model server and one authenticated gateway:

```text
Team chatbot
  -> http://SERVER_LAN_IP:11500
  -> authenticated reasoning gateway
  -> http://127.0.0.1:11434
  -> Ollama model: kb-reasoning-qwen3-8b
```

Rules:

- Keep Ollama bound to localhost where possible.
- Do not expose raw Ollama directly to the LAN unless a separate authentication layer is in place.
- The chatbot should call only the reasoning gateway.
- KYC should keep its own model name, prompts, data, tests, and route.
- Only one model should be active at a time on the 8GB GPU.

## 4. Safe Folder Structure

Use this structure under `C:\LocalAI\LocalLLM_Setup`:

```text
C:\LocalAI\LocalLLM_Setup
  AGENTS.md
  reasoning_chatbot
    config
      reasoning.env.example
      Caddyfile
    prompts
      reasoning_system_prompt.md
    tests
      reasoning_test_prompts.md
      reasoning_test_results.md
    logs
  kyc_llm
    config
    prompts
    test_data
    logs
  shared
    scripts
```

Separation rule:

- `reasoning_chatbot` is for the existing chatbot reasoning model only.
- `kyc_llm` is for the KYC analyst model only.
- `shared` may contain neutral utility scripts only. Do not put prompts, test data, model files, credentials, or analyst data there.

## 5. Model Choice For Reasoning

Recommended first candidate:

```powershell
ollama pull qwen3:8b
```

Why:

- It is a reasoning-capable model family.
- Ollama lists `qwen3:8b` at about 5.2GB with a 40K context window.
- That is a safer first fit for 8GB VRAM than larger 14B+ models.

Do not start with `qwen3:14b` on this PC unless you intentionally accept slower CPU/RAM fallback or reduced reliability. Ollama lists that model around 9.3GB, which is larger than the 8GB VRAM target.

Fallback if VRAM pressure is too high:

```powershell
ollama pull qwen3:4b
```

## 6. Create A Separate Named Reasoning Model

Create the prompt folder:

```powershell
New-Item -ItemType Directory -Force -Path "C:\LocalAI\LocalLLM_Setup\reasoning_chatbot\prompts"
```

Create this file:

```text
C:\LocalAI\LocalLLM_Setup\reasoning_chatbot\prompts\Modelfile.reasoning
```

Put this inside:

```text
FROM qwen3:8b

PARAMETER temperature 0.2
PARAMETER top_p 0.9
PARAMETER num_ctx 8192

SYSTEM """
You are the local reasoning model for the Contoso chatbot.
Use the chatbot's retrieved context when provided.
If the answer is not supported by the provided context, say what is missing and ask for the needed detail.
Do not use KYC analyst prompts, KYC test data, or KYC-only assumptions.
Keep answers clear, practical, and suitable for internal team use.
"""
```

Create the separate Ollama model:

```powershell
ollama create kb-reasoning-qwen3-8b -f "C:\LocalAI\LocalLLM_Setup\reasoning_chatbot\prompts\Modelfile.reasoning"
```

Test locally:

```powershell
ollama run kb-reasoning-qwen3-8b "Explain why the chatbot should not mix KYC prompts with support-ticket knowledge base answers."
```

Unload after testing:

```powershell
ollama stop kb-reasoning-qwen3-8b
```

## 7. Keep Only One Model Loaded

Set Ollama to avoid multiple loaded models on the 8GB GPU:

```powershell
[Environment]::SetEnvironmentVariable("OLLAMA_MAX_LOADED_MODELS", "1", "User")
[Environment]::SetEnvironmentVariable("OLLAMA_NUM_PARALLEL", "1", "User")
```

Restart Ollama after changing these values.

Check what is loaded:

```powershell
ollama ps
```

Unload the reasoning model when switching back to KYC:

```powershell
ollama stop kb-reasoning-qwen3-8b
```

Unload the KYC model before switching to chatbot reasoning:

```powershell
ollama stop <KYC_MODEL_NAME>
```

Replace `<KYC_MODEL_NAME>` only after confirming the exact KYC model name.

## 8. Authentication And LAN Access

Important: do not expose raw Ollama directly to the network as the team endpoint.

Preferred route:

```text
Chatbot -> authenticated gateway -> Ollama localhost
```

If the chatbot change can send HTTP Basic authentication, Caddy is a simple gateway option.

Install Caddy if it is not already installed:

```powershell
curl.exe https://webi.ms/caddy | powershell
```

Create this file:

```text
C:\LocalAI\LocalLLM_Setup\reasoning_chatbot\config\Caddyfile
```

Generate a password hash:

```powershell
caddy hash-password --plaintext "REPLACE_WITH_REAL_PASSWORD"
```

Put this inside the Caddyfile, replacing the IP, username, and password hash:

```text
http://SERVER_LAN_IP:11500 {
    basic_auth {
        REASONING_GATEWAY_USER REPLACE_WITH_CADDY_HASHED_PASSWORD
    }

    reverse_proxy 127.0.0.1:11434
}
```

Run the gateway:

```powershell
caddy run --config "C:\LocalAI\LocalLLM_Setup\reasoning_chatbot\config\Caddyfile"
```

Open the firewall only on the Private network profile:

```powershell
New-NetFirewallRule -DisplayName "KB Reasoning Gateway" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 11500 -Profile Private
```

Security note:

- Basic authentication over plain HTTP is not encrypted.
- Use this only on a trusted private LAN for initial testing.
- For production, use HTTPS, VPN, or an internal API gateway that supports encrypted credentials.

## 9. Chatbot Connection Change

The editable chatbot source should be changed to call the reasoning gateway, not raw Ollama.

Required chatbot config values:

```text
REASONING_LLM_BASE_URL=http://SERVER_LAN_IP:11500/v1
REASONING_LLM_MODEL=kb-reasoning-qwen3-8b
REASONING_LLM_AUTH_TYPE=basic
REASONING_LLM_USERNAME=<from secure config>
REASONING_LLM_PASSWORD=<from secure config>
```

If the chatbot uses the OpenAI-compatible `/v1/chat/completions` route, point it at:

```text
http://SERVER_LAN_IP:11500/v1/chat/completions
```

If the chatbot uses Ollama's native chat route, point it at:

```text
http://SERVER_LAN_IP:11500/api/chat
```

The chatbot must send this header when Basic auth is used:

```text
Authorization: Basic base64(username:password)
```

If the chatbot can only send `Authorization: Bearer <token>`, do not use the Caddy Basic auth example as-is. Use a small custom gateway that validates the bearer token, or update the chatbot HTTP client so it can send Basic auth.

## 10. Do Not Mix KYC And Chatbot

KYC must keep:

- Its own model name.
- Its own prompt.
- Its own training/test data.
- Its own API route.
- Its own logs.
- Its own evaluation prompts.

The chatbot reasoning model must keep:

- `kb-reasoning-qwen3-8b` as the model name unless changed intentionally.
- Chatbot-only prompts.
- Chatbot-only test prompts.
- Chatbot-only credentials.
- Chatbot-only gateway route.

Never point the chatbot at the KYC model unless the team explicitly decides to do that later.

## 11. Test Plan

Local model test:

```powershell
ollama run kb-reasoning-qwen3-8b "Give a short answer explaining what information is missing if a support ticket does not include a version number."
```

Gateway rejects bad credentials:

```powershell
curl.exe -i -u wrong:wrong http://SERVER_LAN_IP:11500/api/tags
```

Expected:

```text
HTTP/1.1 401 Unauthorized
```

Gateway accepts correct credentials:

```powershell
curl.exe -i -u REASONING_GATEWAY_USER:REASONING_GATEWAY_PASSWORD http://SERVER_LAN_IP:11500/api/tags
```

Expected:

```text
HTTP/1.1 200 OK
```

Reasoning model through gateway:

```powershell
curl.exe -u REASONING_GATEWAY_USER:REASONING_GATEWAY_PASSWORD http://SERVER_LAN_IP:11500/api/chat -d "{`"model`":`"kb-reasoning-qwen3-8b`",`"messages`":[{`"role`":`"user`",`"content`":`"Answer in one sentence: why should KYC test data stay separate?`"}],`"stream`":false,`"keep_alive`":0}"
```

Check loaded models:

```powershell
ollama ps
```

KYC separation test:

```powershell
ollama run <KYC_MODEL_NAME> "KYC-only smoke test."
ollama stop <KYC_MODEL_NAME>
ollama run kb-reasoning-qwen3-8b "Chatbot-only smoke test."
ollama stop kb-reasoning-qwen3-8b
```

Pass criteria:

- The chatbot uses only `kb-reasoning-qwen3-8b`.
- KYC prompts and test data are not used by the chatbot.
- Chatbot prompts and test data are not used by KYC.
- Bad gateway credentials return 401.
- Correct gateway credentials return 200.
- `ollama ps` does not show both models loaded during normal operation.

## 12. Risks And Fixes

Risk: the current chatbot folder is a packaged executable.
Fix: make the connection change in the editable chatbot source project, then rebuild the executable. Do not patch bundled `_internal` files unless there is no other option.

Risk: Chroma is under a OneDrive-synced path.
Fix: move live chatbot state, especially `chroma.sqlite3`, to a non-synced local folder such as `C:\LocalAI\Chatbot_State`.

Risk: Ollama has no team authentication by itself.
Fix: keep Ollama local and expose only an authenticated gateway.

Risk: 8GB VRAM may not hold both KYC and reasoning models.
Fix: set `OLLAMA_MAX_LOADED_MODELS=1`, use `ollama stop`, and test with `ollama ps`.

Risk: Basic auth over HTTP exposes credentials on the network.
Fix: use only for private LAN testing, then move to HTTPS, VPN, or an encrypted internal gateway before broader rollout.

Risk: the KYC guide references a different VRAM assumption than this request.
Fix: use the 8GB VRAM value from this guide for chatbot reasoning model sizing and retest any KYC model choices separately.

## 13. Sources Checked

- Ollama Qwen3 model page: https://ollama.com/library/qwen3
- Ollama OpenAI-compatible API notes: https://ollama.com/blog/openai-compatibility
- Ollama API docs: https://github.com/ollama/ollama/blob/main/docs/api.md
- Ollama FAQ for model storage and concurrent model behavior: https://docs.ollama.com/faq
- Caddy Basic auth docs: https://caddyserver.com/docs/caddyfile/directives/basic_auth
- Caddy reverse proxy docs: https://caddyserver.com/docs/caddyfile/directives/reverse_proxy
