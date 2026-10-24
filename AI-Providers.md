# AI providers

Mate can use a cloud AI service, a program running on your own computer, or any server that speaks the OpenAI chat format. This page says what Mate needs from the AI, lists every provider, and explains what each choice sends and where.

The AI is optional and off by default. For the tutor itself see [[AI Tutor]].

## What Mate needs from an AI

| Feature | Needs | If the model cannot do it |
|---|---|---|
| Checking handwritten maths (the tutor) | Image input ("vision") and a JSON answer | The tutor is off; everything else works |
| Ask about a line, summaries, titles, practice questions | Text input and output | Nothing to lose |

The same table is shown at the top of **Settings → Intelligence**. It is open until a provider is set up.

Each provider card says whether it can read handwriting:

- **Can read it:** the service accepts images with its usual models.
- **Depends on the model:** some of its models take images, some do not. Pick one that does.
- **Text only:** no image input. Mate turns the tutor's checking off and shows a note. Ask, summaries, titles and practice still work.

## Providers

Defaults come from the catalog in `crates/mate-core/src/ai/catalog.rs`. The model field accepts any model name your key can use.

### Cloud services (need an API key)

| Provider | Default model | Can check handwriting | Cost | Get a key |
|---|---|---|---|---|
| Anthropic | `claude-opus-5-5` | Yes | Paid | console.anthropic.com/settings/keys |
| OpenAI | `gpt-5` | Yes | Paid | platform.openai.com/api-keys |
| OpenRouter | `google/gemini-2.5-flash` | Depends on the model | Paid; some models are free | openrouter.ai/keys |
| Google Gemini | `gemini-2.5-flash` | Yes | Free tier, then paid | aistudio.google.com/apikey |
| Groq | `qwen/qwen3.8-27b` | Depends on the model | Free tier, then paid | console.groq.com/keys |
| Mistral | `mistral-small-latest` | Yes | Free tier, then paid | console.mistral.ai/api-keys |
| DeepSeek | `deepseek-flash` | No (text only) | Paid, low cost | platform.deepseek.com/api_keys |
| Z.ai (GLM) | `glm-4.6v` | Depends on the model | Paid | z.ai/manage-apikey/apikey-list |
| Moonshot Kimi | `kimi-k2.6` | Depends on the model | Paid | platform.moonshot.ai/console/api-keys |
| xAI Grok | `grok-4.7` | Yes | Paid | console.x.ai |
| Together | `Qwen/Qwen3.5-9B` | Depends on the model | Paid | api.together.ai/settings/api-keys |

Prices and free tiers change. The cost line is a hint, not a quote. DeepSeek is listed as text only because no current DeepSeek vision model could be confirmed.

The **Get a key** button on each card opens the page above in your browser.

### On this computer (no key)

| Provider | Default address | Default model | Can check handwriting | Cost |
|---|---|---|---|---|
| Ollama | `http://localhost:11434` | `qwen3-vl:8b` | Depends on the model | Free (runs on this computer) |
| LM Studio | `http://localhost:1234` | none (choose one) | Depends on the model | Free (runs on this computer) |

These two need no key. They count as ready as soon as you pick them, so start the program first.

**Ollama**

1. Install Ollama and make sure it is running.
2. Download a model that reads images, for example `ollama pull qwen3-vl:8b` (the Mate default).
3. In Settings → Intelligence choose **Ollama**. Leave the address empty to use `http://localhost:11434`.
4. Press **Test connection**.

**LM Studio**

1. In LM Studio, download a vision model and start its local server (default port 1234).
2. In Settings → Intelligence choose **LM Studio**. Leave the address empty to use `http://localhost:1234`.
3. Press **Fetch models**, pick the model that is loaded, then **Test connection**. Mate has no default model for LM Studio, so the model field must be filled.

**Another machine on your network.** The address field is editable. Type for example `http://gpu-box:11434` to use Ollama on another computer. A trailing `/` is ignored. An address ending in `/v1` is fine; Mate does not double it.

**Suggested vision models.** `qwen3-vl:8b` is the one Mate was set up with. Other vision-capable models can work if your program supports them; Mate has not tested them. Bigger models read handwriting better and run slower.

Local models can be slow, especially on a CPU while reading an image. For local providers Mate waits up to 120 seconds per request (180 seconds in total with retries), against 30 seconds for cloud services.

### Custom (OpenAI-compatible)

Any server that implements `POST {address}/v1/chat/completions` in the OpenAI format: a company gateway, vLLM, llama.cpp's server, LiteLLM and so on.

- **Address** (required): for example `https://llm.example.org`.
- **API key** (optional): saved if you enter one, sent as a Bearer token.
- **Model**: type it, or press **Fetch models** if the server offers `/v1/models`.
- Structured answers are asked for as a JSON object, with the schema in the prompt.

Custom counts as set up once an address is entered. Vision is assumed to depend on the model.

## Connection fields

| Field | Notes |
|---|---|
| Model | Empty uses the provider default. The grey placeholder shows it. |
| Fetch models | Asks the service which models it has and fills a suggestion list. Shown when the provider can list models (all except Z.ai, where you type the name). |
| Address | Only for Ollama, LM Studio and Custom. The default is shown as the placeholder. |
| API key | Hidden for local providers. Saved to the OS keychain and never shown again. |
| Test connection | See below. |
| Permission | The checkbox that lets Mate send content. Nothing is sent before it is on. |

Changing provider clears the model and the address, because each belongs to one provider. Each provider keeps its own key.

### Fetch models

- Sends your key (if any) to the provider's own service, and nothing else. No note content is involved, so it works before you give the permission.
- OpenRouter lists only models that accept images. Ollama is asked at `/api/tags`; the others at their model list.
- A cloud service needs its key saved first ("Save an API key first."). A custom server needs its address.
- The list is sorted and de-duplicated. "No models found." means the service answered with an empty list.

### Test connection

| Provider kind | Permission off | Permission on |
|---|---|---|
| Cloud | Checks only that a key is saved. Nothing is sent. | Sends one tiny request (a few tokens) to check the key with the service. |
| Local | Asks the program for its model list (no note content). | Same. |
| Custom | Checks only that an address is set. | Sends one tiny request. |

A reply cut off by the tiny limit still counts as success. If the permission is off, a passing test says "Key saved (not tested — turn on permission to test)" for cloud and custom providers.

## Privacy

| Group | What is sent, and to whom |
|---|---|
| Cloud services | Handwriting images and text, to that service, only after you tick the permission and save a key. |
| On this computer | To the program on this computer. **Nothing is sent to the internet.** The permission text says so. |
| Custom | To the address you entered, which may be on the internet. |

If you point a local provider at another machine, your notes go to that machine over your network. Use an address you trust.

What the tutor sends is described in [[AI Tutor]]: a PNG of one group of ink, the text of nearby lines, and your question. It does not change with the provider. Keys go to the keychain, never to `settings.json`, never to the log, and never back to the interface.

## How answers are structured

The tutor needs a JSON answer. Services differ in how they enforce one, so Mate asks each in the way it supports:

| Mode | Used by | What Mate does |
|---|---|---|
| JSON schema | Anthropic (through its own API), OpenAI, OpenRouter, Gemini, Groq, xAI, Together, Ollama, LM Studio | Sends the schema as a strict response format. |
| JSON object | Mistral, DeepSeek, Moonshot Kimi, Custom | Asks for a JSON object and adds the schema to the prompt. |
| Prompt only | Z.ai | Puts the schema in the prompt and reads the reply tolerantly. |

The tolerant reader skips a thinking preamble, code fences and prose, and takes the first complete `{…}` block. Some services want `max_completion_tokens` instead of `max_tokens` (OpenAI, Groq); Mate sends the right one. OpenRouter requests carry the headers `HTTP-Referer` and `X-Title` so the app is named in their dashboard.

If a model still returns something that is not valid JSON, the check fails for that group and the card offers **Try again**. Nothing is lost.

## Troubleshooting

| Message or symptom | What to do |
|---|---|
| "Could not reach Ollama at http://localhost:11434. Is it running?" (or LM Studio) | Start the program. For LM Studio, start its local server. Check the address and port. If it runs on another computer, check the firewall. |
| The tutor is off and a note says the provider "cannot read handwriting" | The provider is text only (DeepSeek). Choose a provider or model that takes images. |
| Checks keep failing with a local model | The model may not accept images. Choose a vision model and press **Test connection**. |
| "Save an API key first." | Paste the key and press **Save key**. |
| "Enter the service address first." | Custom needs an address. |
| "Z.ai cannot list its models. Type the model name." | Expected. Type the model. |
| "No models found." | Nothing is installed or loaded yet (local), or the key has no models. |
| The test reports a rejected key | Check that you copied the whole key and that it belongs to the selected provider. |
| Slow answers with a local model | Try a smaller model, or run it on a machine with a GPU and set the address. |

## Where it lives

- `crates/mate-core/src/ai/catalog.rs`: the provider table. The interface reads it over IPC, so the list exists once.
- `crates/mate-core/src/ai/openai.rs`: the OpenAI-compatible client and its per-service differences.
- `src-tauri/src/commands/ai.rs`: status, key storage, model listing and the test.
- `src/components/ai/`: the Settings and welcome UI.

Settings used: `aiProvider`, `aiModel`, `aiBaseUrl`, `aiConsent`. See [[Settings]] and [[Data Model]].
