<!--
Copyright Advanced Micro Devices, Inc.

SPDX-License-Identifier: MIT
-->

<!-- @github-only -->
> [!IMPORTANT]
> This playbook uses special tags that GitHub cannot render. Please visit [amd.com/playbooks](https://amd.com/playbooks) to correctly preview this content.
<!-- @github-only:end -->

<!--
=============================================================================
DEV TEAM NOTE — READ BEFORE PUBLISHING
=============================================================================
STATUS: Draft. The Lemonade half is verified end-to-end. The LM Studio half
is NOT verified and is blocked on an external dependency.

1. LM STUDIO SECTION IS UNTESTED AND CURRENTLY UNFOLLOWABLE.
   It instructs the reader to install an "AMD EXTENSOR" plugin from LM Studio
   Hub. That plugin does not exist yet. This section CANNOT ship until the
   plugin is built and PUBLISHED to LM Studio Hub:
     - needs an AMD organization on LM Studio Hub
     - `lms login` (supports --with-pre-authenticated-keys for CI/CD)
     - `lms push` from the plugin folder (--private available for staging)
   Until then the steps will fail for every reader. Keep `published: false`
   or strip the section before release.

2. WHAT THE PLUGIN NEEDS TO DO (design is settled, code is not written):
   Use `setGenerator` from @lmstudio/sdk. GeneratorController supports token
   streaming (`fragmentGenerated`) and the full tool-call lifecycle, so the
   plugin can relay to the EXTENSOR endpoint and stream results back. No
   decoy model files and no modification of LM Studio's own runtimes.

3. LOCAL ALTERNATIVE FOR TESTING BEFORE PUBLISH:
   `lms dev --install --yes` installs a plugin from a local folder with no
   Hub account required. Useful for validating this playbook internally.

4. OPEN QUESTIONS TO SETTLE WHILE TESTING:
   - Must LM Studio be running for `lms dev --install` to succeed?
   - Does the plugin activate live, or is a restart required?
   - What is the clean uninstall path? (no obvious counterpart to --install)
   - `lms dev` / `push` / `login` sit under "Develop & Publish (Beta)" — the
     CLI surface may move.

5. NO @test BLOCKS IN THE LM STUDIO SECTION — deliberately. CI would fail
   against a plugin that does not exist. Add tests once it is published.

6. FOLDER: created locally. playbooks/README.md says folders are managed
   centrally — get a slot allocated before opening a PR.
=============================================================================
-->

## Overview

An EXTENSOR server exposes an OpenAI-compatible endpoint, which is enough for anything that speaks that API — but only once you have told it the URL. Every chat UI, coding agent, and script needs to be configured by hand, and that friction is where a good local model stops feeling like part of your machine.

This playbook connects EXTENSOR to the two applications most people already have open: **Lemonade Server** and **LM Studio**. In both cases the goal is the same — EXTENSOR shows up as a selectable model, and your existing tools reach it without knowing anything about ports.

The two integrations work very differently under the hood, and that difference is worth understanding before you start.

## What You'll Learn

- The difference between an inference **backend** an application spawns and an **endpoint** it forwards to
- How to register EXTENSOR with Lemonade using `lemonade cloud install`
- Why model discovery requires an API key even when your endpoint has no authentication
- How to make the registration survive a restart
- How the LM Studio plugin route differs, and why a single shared endpoint matters

## Prerequisites

A running EXTENSOR server with its OpenAI-compatible endpoint reachable. Note the host and port it is listening on — the examples below use `http://localhost:8099/v1`; substitute your own.

<!-- @require:lemonade -->

<!-- @require:lmstudio -->

## Core Concept: Spawned Backends vs. Forwarded Endpoints

Both Lemonade and LM Studio are built primarily to *run* models — they download weights and launch an inference process. EXTENSOR does not fit that shape, because EXTENSOR is already running the model.

| | Normal local model | EXTENSOR |
|---|---|---|
| Who loads the weights | The application | EXTENSOR |
| Who owns GPU memory | The application's subprocess | The EXTENSOR server |
| What the application stores | A recipe and model files | A name and a base URL |
| At request time | Routes to its own process | Forwards to your endpoint |

This matters more than it might seem. EXTENSOR models are large enough that two resident copies are not possible, so both applications must be configured as **thin clients in front of one shared endpoint** — never as separate engines that each start their own server. Configured correctly, Lemonade and LM Studio can both be connected at the same time, sharing the single EXTENSOR instance.

> **Note:** The endpoint serializes concurrent requests rather than running them in parallel. Two applications connected at once is safe; the second request simply waits.

## Confirming Your Endpoint

Before configuring anything, confirm EXTENSOR is answering:

```bash
curl http://localhost:8099/v1/models
```

You should get a JSON list containing your model's id. Note that id — you will see it again shortly, prefixed by a provider name.

<!-- @test:id=extensor-endpoint-live timeout=120 hidden=True -->
```bash
set -euo pipefail
if ! curl -sf -m 15 http://localhost:8099/v1/models -o /tmp/extensor_models.json; then
  echo "No EXTENSOR endpoint on :8099. Start the EXTENSOR server first."
  exit 1
fi
grep -q '"id"' /tmp/extensor_models.json || { echo "Endpoint responded but returned no models"; exit 1; }
echo "OK: EXTENSOR endpoint is serving models"
```
<!-- @test:end -->

---

# Part 1 — Lemonade

Lemonade supports **cloud providers**: OpenAI-compatible endpoints it forwards to rather than launches. This is exactly the shape EXTENSOR needs.

## Checking Your Lemonade Version

You need **Lemonade Server 11.5.1 or newer** — the `cloud` command does not exist in earlier releases:

```bash
lemonade --version
```

<!-- @test:id=extensor-lemonade-version timeout=60 hidden=True -->
```bash
set -euo pipefail
ver="$(lemonade --version 2>&1 | grep -oE '[0-9]+\.[0-9]+\.[0-9]+' | head -1)"
if [ -z "$ver" ]; then echo "Could not determine Lemonade version"; exit 1; fi
major="${ver%%.*}"; rest="${ver#*.}"; minor="${rest%%.*}"
if [ "$major" -lt 11 ] || { [ "$major" -eq 11 ] && [ "$minor" -lt 5 ]; }; then
  echo "Lemonade $ver is too old; 11.5.1+ required for the 'cloud' command."
  exit 1
fi
echo "OK: Lemonade $ver supports cloud providers"
```
<!-- @test:end -->

If `lemonade cloud` reports *"The following argument was not expected: cloud"*, upgrade before continuing.

## Registering the Provider

```bash
lemonade cloud install extensor --base-url http://localhost:8099/v1
```

Lemonade confirms the provider was installed — and will almost certainly report **`models discovered: 0`**. That is expected; the next step explains why.

> **Note:** The base URL must include `/v1`. Lemonade appends the OpenAI paths itself, so a bare host fails at request time rather than at registration.

## Unlocking Model Discovery

Here is the part that catches people out. Lemonade only probes a provider's `/v1/models` endpoint **when an API key is configured for it**. Your local EXTENSOR server does not check authentication at all — but with no key on the Lemonade side the probe never runs, so nothing is discovered and no model appears.

The key is a formality. Any non-empty value works:

<!-- @os:linux -->
```bash
export LEMONADE_EXTENSOR_API_KEY="sk-extensor-local"
```

Add that to your shell profile so the key is present the next time Lemonade starts.
<!-- @os:end -->

<!-- @os:windows -->
```bash
setx LEMONADE_EXTENSOR_API_KEY "sk-extensor-local"
```

`setx` writes the variable to your user environment so it persists across reboots. It applies only to newly launched processes, so restart Lemonade Server afterwards.
<!-- @os:end -->

Restart Lemonade Server, then confirm:

```bash
lemonade cloud list
```

You should now see `models_discovered=1` rather than `0`.

> **Tip:** For a quick test without touching your environment, `lemonade cloud auth extensor --api-key sk-extensor-local --allow-insecure-http` sets the key immediately. It is held **in memory only**, so the model disappears on the next restart — use the environment variable for anything permanent.

Because the endpoint is plain `http://`, Lemonade warns that traffic and the key are unencrypted. On a loopback address that is expected; nothing leaves your machine.

<!-- @test:id=extensor-provider-registered timeout=120 hidden=True -->
```bash
set -euo pipefail
out="$(lemonade cloud list 2>&1)"
echo "$out" | grep -q "extensor" || { echo "Provider 'extensor' is not registered"; exit 1; }
echo "$out" | grep -q "models_discovered=0" && {
  echo "Provider registered but no models discovered — is LEMONADE_EXTENSOR_API_KEY set and Lemonade restarted?"
  exit 1
}
echo "OK: extensor provider registered with models discovered"
```
<!-- @test:end -->

## Seeing It Work

```bash
lemonade list
```

Look for an entry of the form `extensor.<model-id>` with recipe `cloud`. Now send a request through **Lemonade's** port rather than directly to EXTENSOR:

```bash
curl http://localhost:13305/api/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "extensor.deepseek-v4",
    "messages": [{"role": "user", "content": "Explain mixture-of-experts routing in two sentences."}]
  }'
```

The reply comes from EXTENSOR, but it arrived over Lemonade's API on Lemonade's port. **That is the payoff:** anything already pointed at Lemonade now reaches EXTENSOR with no further configuration, and the model is selectable in the Lemonade web UI.

<!-- @test:id=extensor-chat-through-lemonade timeout=600 hidden=True -->
```bash
set -euo pipefail
model="$(lemonade list 2>/dev/null | grep -oE 'extensor\.[A-Za-z0-9._-]+' | head -1)"
if [ -z "$model" ]; then echo "No extensor.* model found in lemonade list"; exit 1; fi
resp="$(curl -sf -m 300 http://localhost:13305/api/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d "{\"model\":\"$model\",\"messages\":[{\"role\":\"user\",\"content\":\"Say OK.\"}],\"max_tokens\":20}")" || {
  echo "Request through Lemonade failed"; exit 1; }
echo "$resp" | grep -q '"content"' || { echo "Malformed response: $resp"; exit 1; }
echo "OK: chat completion routed through Lemonade to EXTENSOR"
```
<!-- @test:end -->

---

# Part 2 — LM Studio

> [!WARNING]
> **This section is a preview and is not yet usable.** It describes the intended flow for the AMD EXTENSOR plugin, which has **not yet been published to LM Studio Hub**. The steps below cannot be completed today and have not been verified. They are included so the integration design is visible; follow Part 1 for a working setup.

LM Studio takes a different approach from Lemonade. It has no configuration entry for a remote endpoint — its model list is built by scanning local files, so there is no URL field to fill in. Instead, LM Studio exposes a **plugin system**, and a plugin can act as a *generator*: LM Studio delegates generation to the plugin, which relays to your endpoint and streams tokens back.

The practical result is the same as Lemonade — EXTENSOR appears as a selectable model with streaming and tool-calling support — but it arrives as an installable extension rather than a config line.

## Installing the Plugin

Once published, the plugin will be installable from LM Studio Hub, either from within the application or from the terminal:

```bash
lms clone amd/extensor
```

## Pointing It at Your Endpoint

The plugin needs to know where EXTENSOR is listening. Configure it with the same base URL you used above:

```
http://localhost:8099/v1
```

Then select the EXTENSOR model from LM Studio's model dropdown and start a chat.

> **Note:** LM Studio and Lemonade can both be connected to the same EXTENSOR endpoint simultaneously. Neither one loads the model — they are both clients of the single running server.

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `The following argument was not expected: cloud` | Lemonade older than 11.5.1 | Upgrade Lemonade |
| `models discovered: 0` | No API key configured for the provider | Set `LEMONADE_EXTENSOR_API_KEY` and restart Lemonade |
| Model vanished after a restart | Key was set with `cloud auth` (in-memory only) | Use the environment variable instead |
| Model listed but requests fail | EXTENSOR server stopped | Restart it — Lemonade does not health-check providers |
| Slow responses with two apps connected | The endpoint queues concurrent requests | Expected; requests are serialized |
| LM Studio plugin not found on Hub | Not yet published | Follow Part 1 for now |

To remove the Lemonade integration entirely:

```bash
lemonade cloud uninstall extensor
```

## Next Steps

- **Point your existing tools at Lemonade.** Anything already configured for Lemonade now reaches EXTENSOR without further changes — see [Chat with LLMs in Open WebUI](../open-webui-chat/README.md) and [Automating Workflows with n8n and Local LLMs](../../core/n8n-automation-gpt-oss/README.md).
- **Mix local and remote models.** Lemonade's `max_loaded_models` limit does not apply to cloud providers, so a small local model and EXTENSOR can be registered side by side — though they will compete for memory while EXTENSOR holds the weights.
- **Register other endpoints the same way.** `lemonade cloud install` works for any OpenAI-compatible server, so the same pattern covers vLLM, llama.cpp, or a server on another machine.
