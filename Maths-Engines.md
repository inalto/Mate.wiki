# Maths engines

Mate has a calculator that is always there and works offline, and an optional path to ask Wolfram|Alpha. Both work on **typed maths** (the maths boxes made with the keyboard), not on handwriting. The engines never edit your ink or your original box. A result is added as a new box under the source.

| Engine | Needs | Network | Where |
|---|---|---|---|
| Compute Engine | nothing | none | Built in. Also draws the graph plotter. |
| Wolfram\|Alpha | a free AppID and your permission | the query goes to Wolfram | Compute menu → Ask Wolfram\|Alpha |

## Upright differentials

Integrals written with an upright differential, `\mathrm{dx}` (what a handwriting recogniser or a pasted formula often gives), are accepted since v1.1.0. A LaTeX normaliser runs before the engine in both the graph panel and the maths panel and rewrites `\mathrm{dx}` and `\operatorname{d}x` to a plain `dx`; the recogniser is also asked for plain `dx`. Nothing else in the formula is changed.

## The Compute menu

Select one typed-maths box. The selection bar shows **Compute ▸**. Pick an operation:

| Operation | What it does | Example (input → inserted box) |
|---|---|---|
| Evaluate | Works out the value | `\frac{1}{3}+\frac{1}{6}` → `=\frac{1}{2}` |
| Simplify | Simplifies the expression | `\frac{x^2-1}{x-1}` → `=x+1` |
| Expand | Multiplies out | `(x+1)^2` → `=x^2+2x+1` |
| Solve | Solves for the unknown | `2x+4=10` → `x=3` |
| Numeric value | A decimal to 6 significant digits | `\pi` → `\approx 3.14159` |

The result becomes a new maths box directly under the source, with the same width, text size and colour. Adding it is one undo step, and the new box is selected.

Rules:

- An expression gets `=` in front of the result, and a numeric value gets `≈`.
- On an equation or an equality chain, Evaluate, Simplify, Expand and Numeric value work on each side: `(x+1)^2=1+3` expanded gives `x^2+2x+1=4`.
- **Solve** needs one equation. With one unknown it solves for that. With several it solves for `x` if there is an `x`. `x^2=4` gives both roots. `x+y=3` gives `x=3-y`.
- A problem shows as a short message, not a result. Examples: "Nothing to compute", "Nothing to solve for", "Several unknowns (a, b) and no x to solve for", "Inequalities cannot be solved here", "Solve one equation at a time", "Could not solve this equation", "This maths could not be read".
- Everything runs on this computer with the Compute Engine library that Mate already bundles. No key, no connection.

The Compute Engine is good at algebra, fractions, powers and roots, trigonometry and basic equations. It does not do integrals, differential equations or hard symbolic problems; see below.

## Check locally

When the tutor has read a line of handwriting and the reading is an equation or an equality chain (it contains an `=`), its card shows **Check locally**. It is a second opinion on the AI that needs no network. It uses the tutor's reading, so the tutor must have read the line first.

Mate takes each pair of neighbouring sides (`a = b = c` is checked as `a = b` and `b = c`) and decides in this order:

1. If the two sides are the same expression after parsing, they agree.
2. If they have no variables, it compares the two values.
3. It simplifies "left minus right". If that is exactly 0, they agree.
4. Otherwise it **samples**. It picks random values for every variable between −5 and 5 (two decimals) and compares both sides. It tries until it has 12 points where both sides are real numbers, giving up after 48 draws. A pair differs if any point is off by more than a relative 10⁻⁹.

What you see:

| Message | Meaning |
|---|---|
| Both sides agree | Every test passed. |
| They differ at x = 1.5 | A value where the sides give different numbers. |
| They differ | Two number-only sides that are not equal (for example `2+2=5`). |
| Could not decide: … | The reason follows, for example the maths could not be read, the sides have no real value at the points tried, or the engine could not load. |

Limits:

- "Agree" after sampling is strong evidence, not a proof. Two expressions can match at 12 random points and still differ somewhere.
- It checks equality of the two sides, not whether the step is a sensible next step.
- If fewer than 3 sample points have a real value for both sides (for example `\sqrt{x}` when most draws are negative), it says it could not decide rather than guess.
- It cannot judge an inequality. A line with `≠`, `≤` or `≥` does not show the button.
- It depends on the tutor having read the line correctly.

## Wolfram|Alpha

Wolfram|Alpha is a remote engine for questions the local one cannot answer. Mate uses its **Short Answers API**: you ask, you get one line back.

### Set up

1. Get a free AppID at developer.wolframalpha.com (create a free Wolfram ID, then an app). The free tier allows 2 000 calls a month for non-commercial use. Check Wolfram's current terms.
2. Open **Settings → Intelligence → Maths engines**.
3. Paste the AppID and press **Save**. It goes to the OS keychain under the account `wolframalpha`. It is never written to `settings.json`, never logged and never shown again.
4. Tick **Send typed maths to Wolfram|Alpha when I ask**. This is the permission. It is off by default.
5. Press **Test**. It asks `2+2`, which contains none of your notes, so it works even before you tick the permission.

**Remove** deletes the AppID from the keychain.

### Use

Select a typed-maths box, open **Compute ▸ → Ask Wolfram|Alpha**. The answer is inserted as a text box under the source, in the same text style.

The menu item is greyed out, with a tooltip, until there is an AppID ("Add a Wolfram|Alpha AppID in Settings first.") and the permission is on ("Wolfram|Alpha is off. Turn it on in Settings."). Mate also refuses on the Rust side if the permission is off, so nothing is sent by accident.

### What is sent

- The one box you chose, converted to plain text (for example `1/2 * x^2 + sqrt(3)`), and your AppID, in a request to `https://api.wolframalpha.com/v1/result`. Units are metric.
- Nothing else: no other box, no page, no ink, no image, no AI tutor data.
- Only when you pick **Ask Wolfram|Alpha**. There is no background call.
- Wolfram|Alpha has its own privacy policy for the queries it receives.

### Messages

| Message | Meaning |
|---|---|
| Wolfram\|Alpha has no short answer for this. | It understood but has no one-line answer (HTTP 501), or the answer was empty. |
| The AppID was not accepted. Check it in Settings. | Wrong or disabled AppID. |
| Wolfram\|Alpha could not understand this. | The input could not be parsed (HTTP 400). Try a simpler box. |
| Wolfram\|Alpha took too long to answer. | Timeout after 20 seconds. |
| Could not reach Wolfram\|Alpha. Check your connection. | Offline or blocked. |

## Studied and deferred

| Engine | Verdict |
|---|---|
| SymPy in Pyodide | The right next step for integrals and differential equations. About 30 to 40 MB to download, so it needs an opt-in. |
| GeoGebra and Desmos embeds | Licence terms for distributed apps need checking. |
| Mathpix and MyScript | Paid handwriting recognition services. |
| Maxima, `wolframscript` | Would need the user to install them. |

See the [[Roadmap]].

## Where it lives

- `src/math/cas.ts`: the five operations, `localCheck` and the plain-text converter. Pure and tested.
- `src/math/computeResult.ts`: where results are inserted. `src/components/ComputeMenu.tsx`: the menu.
- `src/math/useWolframItem.ts`: the Wolfram menu item and when it is enabled.
- `crates/mate-core/src/math/wolfram.rs` and `src-tauri/src/commands/math.rs`: the request and the AppID.
- `src/routes/Settings/sections/MathEnginesSection.tsx`: the settings section.

Settings used: `wolframConsent`. See [[Settings]] and [[Data Model]].
