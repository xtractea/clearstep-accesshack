# ClearStep — One calm step at a time

An accessible daily-task guide for people with low vision, blindness, memory
difficulties, or cognitive disabilities — and for older adults who simply want
one clear step at a time.

Built for **Hack4Service: AccessHack** (accessibility & inclusion; UN SDGs
3, 10, and 11).

**Live demo:** https://xtractea.github.io/clearstep-accesshack/
(If GitHub Pages is still building, open `index.html` directly — it is a single
self-contained file and works fully offline.)

## The problem

Everyday tasks — taking medicine, visiting a doctor, buying groceries — are
usually presented as dense lists, small print, or fast spoken instructions.
For someone with low vision or a cognitive disability, a long list is not
help; it is a barrier. People forget a step, take a double dose, or give up
and lose independence.

## The solution

ClearStep breaks six everyday tasks into short, plain-language steps and shows
**exactly one step at a time**, in very large type, with:

- **Read aloud** for every step (Web Speech API `speechSynthesis`), with
  adjustable speaking speed and an optional auto-read mode
- **Six built-in task templates**: Take my medicine, Go to the doctor, Buy
  groceries, Get ready to go out, Make a simple meal, Start the morning —
  each step includes a practical safety tip
- **My own list**: create a custom step-by-step list for anything
- **Emergency contact card**: one big tap-to-call card, readable aloud
- **Settings that persist**: letter size (18–30 px base), four colour themes
  (standard, black/yellow high contrast, dark, soft low-glare), voice on/off,
  speaking speed
- **Progress saved on-device** (`localStorage`): stop mid-task, come back,
  and resume exactly where you left off; a gentle 7-day history shows
  finished tasks
- **All-steps overview** with large checkboxes, plus printing
- **Full keyboard operation** (Tab, N/→ next, B/← back, R read aloud,
  H home, E emergency), visible focus outline, skip link, ARIA live
  announcements, progressbar semantics, `prefers-reduced-motion` support
- **Private by design**: no account, no tracking, no network calls; all data
  stays in the browser's local storage, with a one-tap "erase everything"

## Tech stack

- HTML5, CSS3 (custom properties for themes), vanilla JavaScript (ES6)
- Web Speech API (`speechSynthesis`) for text-to-speech
- `localStorage` for progress, settings, custom list, emergency card
- No frameworks, no build step, no external assets — one `index.html`
- Accessibility: WCAG-minded contrast, semantic landmarks, ARIA live
  regions, keyboard shortcuts, large (≥64 px) touch targets

## Run it

Open `index.html` in any modern browser, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

Deep links (useful for demos and screenshots):

- `?view=runner&task=medicine` — open a task directly
  (`medicine`, `doctor`, `groceries`, `going-out`, `meal`, `morning`)
- `?view=settings`, `?view=emergency`, `?view=custom`, `?view=help`
- `?theme=contrast&font=30` — preview high contrast / extra-large type

## Screenshots for submission

See [SCREENSHOTS.md](SCREENSHOTS.md) for the exact three-plus shots to take
and the URLs that set each one up.

## License

MIT — see [LICENSE](LICENSE).
