# First Steps in Algebra — ಬೀಜಗಣಿತದ ಮೊದಲ ಹೆಜ್ಜೆಗಳು
This is a 100% Claude generated code!!

**An interactive, bilingual (English / ಕನ್ನಡ) introduction to algebra for young students —
four visual lessons in one standalone HTML file. No installation, no internet, no server.**

This is a *teaching* tool, not a drill: it builds the **concept** of algebra from scratch
through things students can see, poke, and even deliberately break. It is the companion to
the [Ganita Abhyasa practice app](./math_practice_v2.html), which drills the same topics
once the ideas have landed.

Copy `algebra_intro.html` to any computer with a modern browser and double-click it.

![Made for rural classrooms](https://img.shields.io/badge/made%20for-rural%20classrooms-green)
![Single file](https://img.shields.io/badge/deployment-single%20HTML%20file-blue)
![Languages](https://img.shields.io/badge/languages-English%20%7C%20%E0%B2%95%E0%B2%A8%E0%B3%8D%E0%B2%A8%E0%B2%A1-orange)

---

## The four lessons

Designed to be taught **in order, one lesson per session**, each ending with a
"💡 Big idea" summary and a collapsible "📖 For the teacher" note with presentation tips.

### 1. Mystery Box · ನಿಗೂಢ ಪೆಟ್ಟಿಗೆ
Mangoes hide inside a box; both sides of "=" hold the same number of mangoes.
Students guess what's hiding, and the box opens to reveal the answer. Beneath the
picture the same puzzle is written two ways — `📦 + 3 = 7` and `x + 3 = 7`.

> **Big idea:** *x* is just a lazy mathematician's box — "the number we don't know yet."

### 2. The Balance · ತಕ್ಕಡಿ
An animated balance scale holding x-bags and unit weights. Legal moves:
*take 1 from both sides* and *share both sides equally* (which only unlocks once the
x-bags stand alone). When x is isolated, the bag opens and reveals the number.

The star of the lesson is the 😈 button — *"take 1 from the LEFT only"* — which makes
the scale visibly tip and wobble before putting itself right. Students learn the golden
rule by being allowed to break it.

> **Big idea:** solving an equation = keeping the balance while making x stand alone.

### 3. Number Machine · ಸಂಖ್ಯಾ ಯಂತ್ರ
A machine that applies a rule ("× 2 then + 3"). **Watch mode** shows the rule and its
algebraic form (n ➝ 2n + 3) as students feed in numbers. **Detective mode** hides the
rule: students experiment, watch an input/output table grow, and then guess the rule.
(Hint for the teacher: feeding in 0 reveals "+ b" instantly.)

> **Big idea:** a letter lets one line describe what happens to *every* number.

### 4. Growing Patterns · ಬೆಳೆಯುವ ನಮೂನೆಗಳು
Matchstick squares (3n + 1 sticks) and triangles (2n + 1 sticks) drawn live as a slider
moves, alongside a growing table. Then the payoff: type n = 100 or 1000 into the formula
box — far too many to draw, but the formula answers instantly.

> **Big idea:** counting is slow, formulas are instant. Find the rule once; it works forever.

## Quick start

1. Download `algebra_intro.html` (or clone this repository).
2. Copy it to the classroom computer.
3. Double-click — it opens in the default browser.
4. Pick the language (top-right) and start with Lesson 1.

Best used teacher-led on a shared/projected screen, with students shouting predictions
before anything is clicked. It also works fine for individual exploration afterwards.

## Suggested classroom flow

| Session | Teach with this tool | Then drill with the practice app |
|---|---|---|
| 1 | Mystery Box | Arithmetic (warm-up) |
| 2 | The Balance | Simple Equations |
| 3 | Number Machine | Simple Equations (higher levels) |
| 4 | Growing Patterns | Geometry (formulas for area/volume) |

## Languages

The English/ಕನ್ನಡ selector switches every label, instruction, and message. The choice is
remembered — and shared with the practice app, so both tools open in the same language.

All translatable text lives in one `S` language pack near the top of the `<script>`
block, as plain editable strings. **Corrections from Kannada-medium teachers are very
welcome** — classroom phrasing beats my dictionary phrasing. Teacher notes are
intentionally English-only.

## Technical notes

- Single HTML file: vanilla JavaScript + SVG, no frameworks, no external assets.
- Sounds (chime, buzzer, clicks) are synthesised with the Web Audio API — no audio files.
- Works fully offline once copied; nothing is sent anywhere.
- The only stored data is the language preference (browser `localStorage`).
- Tested layout down to small screens; a projector or any desktop browser is ideal.

## Contributing

Issues and pull requests welcome, especially:

- Kannada phrasing corrections (the `S` block)
- New lessons — ideas that fit the spirit: variables on both sides of the balance,
  a two-pan mystery for simultaneous equations, pattern galleries from local crafts
- Additional languages: add a new key alongside `en`/`kn` in the language pack

## License

MIT — free to use, copy, and adapt for any classroom.
