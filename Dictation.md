# Dictation

Since v1.0.0 the **Dictate** button in the toolbar records your voice and turns it into text through a speech service you choose. It is optional and sends nothing until you allow it.

## Using it

1. Open **Settings, Dictation** (in the Intelligence group). Pick a speech service, save an API key if it needs one, and tick **Send recordings to the speech service**. **Test** sends half a second of silence to the service to check the key, model and address (it needs the consent to be on, since that audio leaves the device); the **Status** row shows the local setup without any network call.
2. Open a page and press **Dictate** in the toolbar. The button shows the elapsed time while it records. Press it again to stop (**Stop dictating**).
3. The recording is transcribed. The text becomes a new text box at the centre of the view, or is added to the end of the text box you are editing.
4. A recording stops by itself after **5 minutes** (a toast says so) and is still transcribed.

If you have not answered yet, a consent sheet asks whether recordings may be sent to the service. **Allow** saves the answer. **Not now** does not save anything, so Mate asks again the next time you press Dictate. The permission can also be changed in Settings, Dictation.

## Spoken maths

Since v1.1.0 a dictated equation becomes notation. Say "y equals x plus ten" and Mate inserts an equation box with `y = x + 10`, not the words.

How it works:

1. A **style hint** is sent with the audio, in the language of the interface, so the speech service writes numbers and symbols the way an equation is written. (Nothing is sent for the language System.)
2. The transcript goes through a **local rewriter** that never leaves the device. It turns spoken maths into plain notation (`x^2`, `sqrt(2)*x`, `sin(x)`, `pi`, `(x + 1)/2`) and, if the whole utterance is a valid expression, inserts an equation box at the centre of the view.
3. When you dictate **into a text box**, the notation is appended to the text as text instead of making a box.
4. **Prose is never rewritten.** The result counts as maths only when at least one operator or function was found and nothing is left over (no stray word, no dangling operator, balanced brackets). Otherwise the original text is used unchanged, as a normal text box.

Languages: English, Italian, French, Spanish, German and Portuguese. Other languages (Japanese, Chinese, ...) are kept as text.

| Language | You say | You get |
|---|---|---|
| English | "y equals x plus ten" | `y = x + 10` |
| Italian | "y uguale x più dieci" | `y = x + 10` |
| French | "y égale x plus dix" | `y = x + 10` |
| Spanish | "y es igual a x más diez" | `y = x + 10` |
| German | "y gleich x plus zehn" | `y = x + 10` |
| Portuguese | "y é igual a x mais dez" | `y = x + 10` |
| English | "the square root of x squared plus one" | `sqrt(x^2) + 1` |
| English | "y equals x plus one all over two" | `y = (x + 1)/2` |
| Italian | "y uguale x più uno tutto fratto due" | `y = (x + 1)/2` |

What it understands: number words (0 to 999 999, including compounds such as "venticinque", "fünfundzwanzig", "quatre-vingt-dix"), the usual operators and relations, powers ("squared", "alla terza", "to the n"), roots, fractions, "percent", functions ("sin of x"), Greek letter names and pi. "tutto fratto" / "all over" puts everything since the last `=`, `<` or `>` over the number that follows. A plain "fratto" / "over" between operands is just `/`, so "uno fratto due x" gives `1/2x` and Mate does not guess `1/(2x)`.

Words that are also variables are treated carefully: "a" and Spanish "y" count as variables only next to an operator ("a > b" keeps `a`; "a hundred" drops it). Italian and Portuguese "e" ("and", "is") and Spanish "o", "e", "u" are **never** variables, so "x e y" stays prose. In English a bare "e" is the letter ("e to the x" gives `e^x`); in other languages say "numero di Nepero" and similar for the constant.

## Tidy dictation with the AI assistant

Optional and **off by default**. When on, the transcribed text (never the audio) is sent to the AI provider configured for the assistant, which fixes punctuation and writes maths as notation with LaTeX. It needs the AI assistant to be set up with its **consent** given and a key saved (see [[AI Providers]]); without them the switch does nothing and dictation works as before. If the call fails the plain transcript is used, so nothing is lost. The local rewriter above still runs on the plain transcript when this is off.

## Settings

| Key | Setting | Default |
|---|---|---|
| `speechProvider` | Speech service | `openai` |
| `speechModel` | Model (empty uses the service default) | `""` |
| `speechBaseUrl` | Address (Local server and Custom only; empty uses the default) | `""` |
| `speechConsent` | Send recordings to the speech service | `null` (not answered) |
| `dictationMath` | Convert spoken maths to notation | `true` |
| `dictationTidy` | Tidy dictation with the AI assistant | `false` |

The API key is not a setting. It is in the system keychain under the account `speech:<provider id>`, for example `speech:openai` (see [[Data Model]]). It is never shown again after saving and never reaches the web page.

## Providers

| Service | Id | Default model | Address | Key | Get a key |
|---|---|---|---|---|---|
| OpenAI | `openai` | `gpt-4o-mini-transcribe` | `https://api.openai.com/v1` | required | https://platform.openai.com/api-keys |
| Groq | `groq` | `whisper-large-v3-turbo` | `https://api.groq.com/openai/v1` | required | https://console.groq.com/keys |
| Mistral | `mistral` | `voxtral-mini-latest` | `https://api.mistral.ai/v1` | required | https://console.mistral.ai/api-keys |
| Local server | `local` | `whisper-1` | `http://127.0.0.1:8000/v1` (editable) | optional | |
| Custom | `custom` | `whisper-1` | you enter it | optional | |

All of them use the OpenAI-style `POST {address}/audio/transcriptions` form. **Local server** is for a program on your computer or network that speaks that API, for example a Whisper server such as the whisper.cpp server, speaches or LocalAI; the audio then stays on your network. Anthropic has no speech endpoint, so it is not in the list.

An address must be `https://`, or `http://` on a local host (localhost, a loopback address or a private network address). Anything else is refused.

## Privacy

- Mate makes no speech call unless **Send recordings** is allowed **and** a service is set up (a key saved, or an address for the local and custom services). Rust checks this again for every recording.
- The recording is made on this device and sent to the service you chose, and only to it. Mate keeps neither the audio nor the transcript apart from the text box you get.
- A language hint and a short style hint (so numbers and symbols come out as in an equation) are sent with the recording, taken from the interface language (nothing is sent when the language is System).
- The spoken-maths rewriter runs on the device. **Tidy dictation with the AI assistant** is the one step that sends text elsewhere: the transcript (not the audio) goes to your AI provider, only when that switch, the AI permission and a key are all in place.
- How the audio travels: the web page hands the recording to Rust as the raw request body, with two headers, `x-speech-mime` (the recording type) and `x-speech-language` (optional). Rust reads your settings and key, builds the multipart request and sends it, so the key never passes through JavaScript. Recordings over 25 MiB are refused.

## Platform notes

| Platform | Microphone permission |
|---|---|
| Windows | WebView2 asks for the microphone the first time. If you refused, allow it in Windows Settings, Privacy and security, Microphone. |
| macOS | The app carries a microphone usage description (`NSMicrophoneUsageDescription` in `src-tauri/Info.plist`), so macOS asks the first time. A hardened-runtime audio-input entitlement is **not** set up yet, so a signed and notarised build may be refused the microphone until it is added. |
| Linux | Left to WebKitGTK; untested. |
| Android | `RECORD_AUDIO` is in the manifest; the system asks at the first recording and the WebView forwards the request. |
| iOS / iPad | Not built yet. |

## Troubleshooting

- **No microphone was found.** Plug one in or choose one in the system sound settings.
- **Mate is not allowed to use the microphone.** Allow it in the system privacy settings, then press Dictate again.
- **Dictation is off** or **Choose a speech service.** Open Settings, Dictation (the toast has a Settings button).
- **Nothing was heard.** The recording was silent; try again closer to the microphone.
- **Dictation failed: ...** shows the service's own message: a wrong or expired key, no quota left, an unknown model name, or a network error. For a local server, check that the program runs, that the address ends in `/v1` and that the model name exists there.
- **Status** in Settings, Dictation shows whether a key or address is saved, without contacting anything. **Test** sends a 0.5 s silent WAV to the service with the same checks, timeouts and one retry as a dictation; success means the service answered (an empty transcript counts). Errors are worded for dictation (key refused, service unreachable, dictation off).
- Cloud services time out after 120 s, local and private-network addresses after 300 s; a 5xx or busy 429 is retried once.
- If you leave the page or close the toolbar while recording, the recording is discarded and nothing is sent; a dictation started on one page never lands on another.

## Limits

- One recording at a time, at most 5 minutes; no live (streaming) transcription.
- No spoken punctuation commands; the service decides the punctuation (the AI tidy-up can fix it).
- Spoken maths: number words above 999 999 and units are not handled; no operator precedence is inferred beyond what the words say; a power takes one operand, so a longer exponent needs spoken parentheses; a mixed or unclear sentence stays as text. It is a best effort on a transcript, so check the box.
- Live provider calls (including the AI tidy-up) have not been tried against real services yet.
- Linux and iPad microphones are untested, and the macOS entitlement is missing (see above).

See also [[Settings]], [[AI Providers]] (the tutor's providers and permission) and [[Roadmap]].
