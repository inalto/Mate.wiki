# AI tutor

The AI tutor is optional and off by default. It reads handwritten maths, checks each group of ink, and points out mistakes. It needs an AI provider that you set up yourself: an API key from a cloud service, or a model running on your own computer. See [[AI Providers]] for the full list.

## Setup

1. Open **Settings → Intelligence**.
2. Choose a provider and, if you want, a model (leave blank for the default).
3. Paste your API key and save. The key goes straight into the OS keychain. Local providers (Ollama, LM Studio) need no key; start the program instead.
4. Press **Test connection**, then tick the permission to send handwriting images and text to the provider. Nothing is sent before this.
5. Open **Settings → Tutor** and check that **Tutor** is on (it is on by default, but has no effect until steps 3 and 4 are done).

Mate never makes an AI call until the permission is on and the provider is set up (a saved key for cloud services, a running program for local ones).

Checking handwriting needs a provider that reads images. A text-only provider (DeepSeek) turns checking off; ask, summaries and practice still work.

## Providers

Mate supports Anthropic, OpenAI, OpenRouter, Google Gemini, Groq, Mistral, DeepSeek, Z.ai, Moonshot Kimi, xAI Grok and Together as cloud services, Ollama and LM Studio on your own computer, and any OpenAI-compatible server. The defaults, which ones can read handwriting, costs, where to get a key, and troubleshooting are on [[AI Providers]].

The model field accepts any model name your key can use. Cloud requests time out after 30 seconds and are retried twice on rate limits, server errors and network failures. Local models get 120 seconds per request.

## Privacy

- **Keys** are stored in the OS keychain (Windows Credential Manager, macOS Keychain, Linux Secret Service). They are never written to `settings.json`, never logged, and the UI only learns whether a key is saved, the provider and the model.
- **Checking a group of ink** sends: a PNG of that group only (on white, cropped with padding), the recognised text of up to 11 nearby lines, and, for practice answers, the question and expected answer. No other ink and no other page content is sent.
- **Asking about a line** sends that line's recognised text and verdict, the nearby recognised lines and your question. No image.
- **Summaries and suggested titles** send the page's recognised text, truncated to 8 000 characters.
- **Practice** sends the book's recognised text, truncated to 8 000 characters, to generate questions.
- **Test connection** (Settings → Intelligence) makes one small request to a cloud or custom provider (a few tokens) when the permission is on; without it, it only checks that a key is saved and sends nothing. For Ollama and LM Studio it asks the program for its model list and sends no note content.
- **Fetch models** sends your key to the provider's own service to list models, and no note content.
- **Local providers (Ollama, LM Studio) send nothing to the internet.** Your handwriting is processed on this computer. If you set their address to another machine, it goes to that machine. A **Custom** server receives your content at the address you typed.
- **Check locally** on the tutor card (shown for equations) runs entirely on this computer and sends nothing. See [[Maths Engines]].
- **Search, related pages and the graph** run entirely on your machine (SQLite FTS5 and local TF-IDF). They never call a provider.
- **Turning it off:** untick the permission to stop all AI calls (queued checks are dropped), switch **Tutor** off, or remove the key with **Remove key**.

## Settings reference: Tutor

| Setting | Default | What it does |
|---|---|---|
| Tutor | on | Master switch for the tutor. Nothing is checked while it is off. |
| When to check | As I write | *As I write* checks each group once it settles. *Only when I ask* checks a group only when you open its card or ask about it. |
| Underline mistakes | on | Draws a hand-drawn red squiggle under a group the tutor marked wrong. |
| Tick correct work | off | Draws a small green tick beside groups marked right. Groups you mark correct always get a tick. |
| Show when checking | on | Shows a small turning ring beside a group while it is being checked. |
| Double-tap ink to ask | on | Double-tapping a group opens its card with the question box. |
| Hold the pen on ink to ask | on | Holding the pen still on a group for about 0.6 seconds opens the question box, and the stroke is not kept. |

The ink itself is never changed by the tutor.

## How checking works

- **Settling:** a group is checked 1.2 seconds after you lift the pen, and the wait restarts while the pen is down. Ink you are still writing is not sent. Erasing or moving part of a group discards its verdict and checks it again.
- **Markers:** a squiggle means wrong, a tick means right, a turning ring means being checked, and a muted dash means the check failed. Tapping a marker opens the tutor card. With a mouse, hovering over a muted dash shows "Couldn't check — tap for details"; the card it opens has **Try again**.
- **The card:** the verdict and a hint come first. **Why?** shows the explanation and **Next step** shows next steps. Each reveal is recorded locally as a learning event. **Mark as correct** overrides the verdict. **Ask** takes a free question about the group.
- **Failures:** a group whose check fails stays unchecked (its ink is untouched) and the rest of the page keeps working. Temporary failures (no connection, timeouts, rate limits, server errors) are retried on a later settle with back-off, at most three attempts per version of the group's ink. Refusals and cut-off answers are not retried.
- **Try again:** tap the muted dash to open the card and press **Try again**. That clears the failure and the attempt count and checks the group once more.
- **Blocking errors:** a rejected key (401/403), a billing problem or an unknown model stops live checking. A notice explains why. Checking resumes when you change the key, provider or model, or switch consent off and on.
- **Limits:** at most 50 groups can be waiting or in flight per page. Anything beyond that is retried after five seconds.

## Search, related pages and graph

- **Ctrl+K (Cmd+K):** the palette has a *Search everything* section. It searches what the tutor has read on every page (full-text, ranked by BM25) and jumps to the group, flashing its bounds.
- **Page actions in the palette:** summary, suggested title and related pages. Summaries and titles call the provider only when you ask. Related pages use local TF-IDF similarity over the recognised text.
- **Graph view:** pages are nodes and similar pages are linked. A similarity slider hides weaker links; clicking a node opens the page.

## Practice from a book

Open a book's menu and choose **Practice from this book…**. Choose how many questions (up to 20) and which kinds. Mate generates the questions from the book's recognised text and places them on a new page called *Practice — <date>*, one undo step. Write your answers beneath each question. Each answer is checked against the expected answer that is stored with its question. That answer is not shown on the page, and the hint never reveals it.
