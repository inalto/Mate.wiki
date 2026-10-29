# Dictation

Since v1.0.0 the **Dictate** button in the toolbar records your voice and turns it into text through a speech service you choose. It is optional and sends nothing until you allow it.

## Using it

1. Open **Settings, Dictation** (in the Intelligence group). Pick a speech service, save an API key if it needs one, and tick **Send recordings to the speech service**. **Test** sends half a second of silence to the service to check the key, model and address (it needs the consent to be on, since that audio leaves the device); the **Status** row shows the local setup without any network call.
2. Open a page and press **Dictate** in the toolbar. The button shows the elapsed time while it records. Press it again to stop (**Stop dictating**).
3. The recording is transcribed. The text becomes a new text box at the centre of the view, or is added to the end of the text box you are editing.
4. A recording stops by itself after **5 minutes** (a toast says so) and is still transcribed.

If you have not answered yet, a consent sheet asks whether recordings may be sent to the service. **Allow** saves the answer. **Not now** does not save anything, so Mate asks again the next time you press Dictate. The permission can also be changed in Settings, Dictation.

## Settings

| Key | Setting | Default |
|---|---|---|
| `speechProvider` | Speech service | `openai` |
| `speechModel` | Model (empty uses the service default) | `""` |
| `speechBaseUrl` | Address (Local server and Custom only; empty uses the default) | `""` |
| `speechConsent` | Send recordings to the speech service | `null` (not answered) |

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
- A language hint is sent with the recording, taken from the interface language (nothing is sent when the language is System).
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
- No spoken punctuation commands; the service decides the punctuation.
- Linux and iPad microphones are untested, and the macOS entitlement is missing (see above).

See also [[Settings]], [[AI Providers]] (the tutor's providers and permission) and [[Roadmap]].
