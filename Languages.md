# Languages

Mate's interface comes in eight languages. English and Italian are complete and reviewed. The other six are machine-translated first passes and are marked as such in the picker. Native-speaker review is welcome.

The name *mate* is a friend, and in Italian it is also what students call *matematica*. That is why Italian is a first-class language here.

## Change the language

1. Open **Settings → General**.
2. Choose **Language**, the first row.
3. The interface changes at once, in every open window. No restart.

**System** (the default) follows your operating system: Mate picks the first language in your OS list that it supports, and falls back to English. `pt-BR` and `pt-PT` both give Portuguese, and `zh-CN` and `zh-TW` both give Chinese (Simplified). The setting is `language`; it holds `system` or a code from the table.

Each language is shown in its own name, so you can find yours when the interface is in a language you do not read.

## Available languages

| Language | Code | Status |
|---|---|---|
| English | `en` | Complete. The source of truth. |
| Italiano | `it` | Complete and reviewed. |
| Español | `es` | Machine translated, review welcome |
| Français | `fr` | Machine translated, review welcome |
| Deutsch | `de` | Machine translated, review welcome |
| Português (Brasil) | `pt` | Machine translated, review welcome |
| 日本語 | `ja` | Machine translated, review welcome |
| 中文（简体） | `zh` | Machine translated, review welcome |

In the picker the machine-translated entries carry a note in their own language, for example "Español (traducción automática)".

A language whose catalogue is missing or fails to load stays in English.

## What is translated

- Menus, buttons, dialogs, toasts, the settings pane (labels, hints, options), the welcome flow, the About dialog, shortcut and palette action names.
- The tutor card and the sentences for AI errors (the interface maps the error kind to a translated sentence).
- MathLive's own texts (the maths keyboard and menus) follow the language.
- Dates and numbers use the language's own format.

What is not translated:

- The **What's new** notes themselves. The frame around them is translated, the notes stay English.
- Technical Rust error messages that are shown as they come. They are rare.
- What the AI says. Hints and explanations come back in whatever language the model answers in.
- Your notes. Mate never translates content.

## Contribute a translation

You can improve a machine-translated language, or add a new one. You need a text editor and the repository. No code is needed to fix words.

### File layout

```
src/locales/
  en/translation.json     the source of truth
  it/translation.json
  es/translation.json
  ...
src/i18n/
  index.ts                starts i18next; English is built in, other languages load on demand
  language.ts             the language list, native names, system language mapping
  __tests__/catalogues.test.ts
```

Each file is plain JSON, nested by area (`common`, `nav`, `settings`, `tutor`, `dialogs`, `export`, `import`, `share`, `math`, `errors`, `welcome`, `about`).

### Rules for keys and strings

- **Keys never change in a translation.** Only change the text on the right. English is the source: a new or renamed key is added to `en` first.
- **Keep every `{{placeholder}}` exactly as written.** `"Saved to {{path}}"` becomes `"Salvato in {{path}}"`. Do not translate the name inside the braces.
- **Do not build sentences from pieces.** Each key is a whole sentence so that word order can change. If a sentence needs a number or a name, it has a placeholder.
- **Plurals** use suffixes: `pages_one` and `pages_other`. Give the forms your language needs: Italian, Spanish, French, German and Portuguese use `_one` and `_other`; Japanese and Chinese use only `_other`; other languages may need `_few` or `_many`. The test checks them against the language's rules.
- **Keys are identifiers, not English text.** Never use the English sentence as a key.
- **`meta.machineTranslated`**: a machine-translated file starts with `"meta.machineTranslated": true`. Remove it when a native speaker has reviewed the whole file. `meta.*` keys are ignored by the key check.
- Keep the tone short and plain, like the English. The Italian file addresses the user informally ("tu") and uses school vocabulary ("equazione", "svolgimento", "suggerimento").

### Fix a word in an existing language

1. Edit the value in `src/locales/<code>/translation.json`.
2. Run the checks (below).
3. Open a pull request.

### Add a new language

1. Copy `src/locales/en/translation.json` to `src/locales/<code>/translation.json` and translate the values. Use the two-letter code.
2. Add the code and its native name to the language list in `src/i18n/language.ts`. If it is machine translated, add the note in its own language so the picker shows it.
3. Run the checks.
4. Open a pull request.

### The catalogue test

`src/i18n/__tests__/catalogues.test.ts` runs for every `src/locales/*/translation.json`. For each language other than English it checks:

- **Exactly the English keys.** A missing key fails. An extra key fails.
- **Plural categories** are valid for the language, and `_other` exists.
- **Placeholders match** the English text.

Run it with:

```
npm test -- catalogues
```

A second test, `src/i18n/__tests__/language.test.ts`, covers the system-language mapping.

## For developers

- Library: i18next with react-i18next, plain JSON, `Intl.PluralRules` for plurals.
- English is imported into the bundle. Other languages are loaded the first time they are chosen.
- Components use `useTranslation()` and `t("area.key")`. The type of the English file types the keys.
- Never put a user-visible sentence in a component as a literal. A guard test fails on hard-coded text.
- The setting is `language` in `settings.json` (default `system`). See [[Settings]] and [[Data Model]].
