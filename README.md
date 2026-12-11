# ru-localization — Russian game localization patch skill

> A combined edition that covers all 13 languages, with any of them as the source or the target, is at [game-localization-skill](https://github.com/higesho/game-localization-skill). Overview of all editions: https://higesho.github.io/ja/skills/

A guide for building Russian translation patches for English PC games, written as a Claude skill (`SKILL.md` plus reference files).

It is derived from [jp-localization-skill](https://github.com/higesho/jp-localization-skill), which collects the techniques, decisions and pitfalls from localizing about 100 English PC games into Japanese, from DOS/DOSBox titles to native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). The engine-level parts (finding text, injection, test harnesses, release checks) carry over directly. Encoding, fonts, layout and grammar have been rewritten for Russian: a whole second script (66 Cyrillic letters) in games that only know ASCII, the code pages old games used (CP866, cp1251, KOI8-R), case conversion and keyboard layouts, longer and wider text, six cases, gender, animacy and plural forms in runtime-assembled text, and ты/вы register.

*Руководство (на английском, с примерами на русском) по созданию русификаторов для англоязычных компьютерных игр.*

## Contents

| File | What it covers |
|---|---|
| `ru-localization/SKILL.md` | Rules and the overall workflow |
| `references/investigation.md` | Identifying executable formats and engines, finding text and fonts, DOSBox build differences, SteamStub, editions, copy protection |
| `references/injection.md` | Injection methods in order of preference, choosing a proxy DLL, string relocation, rebuilding resources, engine-specific runtime hooks, movie subtitles |
| `references/encoding-fonts.md` | Cyrillic code pages and custom mappings, adding glyphs to game fonts, what the game's own text code breaks (case, signed bytes, code pages, keyboard input), text expansion, line breaking, numbers |
| `references/translation.md` | Extract → parallel LLM translation → merge → normalization pipeline, house conventions (ё, quotes, вы), register, grammar of assembled text, strings that must not be translated, LLM pitfalls, check scripts, transcription |
| `references/review.md` | Bilingual review after translation: line-by-line comparison, character sheets and glossary errors, gender, case and plural checks, what not to apply |
| `references/russian-notes.md` | Sourced facts: code pages, ё rules, Microsoft/Netflix style rules, platform and game terms, D&D terms, CLDR formats and plurals, hyphenation, transcription and romanization, fonts |
| `references/testing.md` | Background input injection, screen capture, drawn-text logs and automatic comparison, common traps, cleanup |
| `references/release.md` | Pre-release checklist, package contents, handling bug reports, recurrence-prevention table |
| `references/title-index.md` | Index of cases by engine and technique |

(`references/` means `ru-localization/references/`.)

`source-notes/ru-as-source.md` (outside the skill folder) collects notes for the opposite direction: translating a game made in Russian into other languages.

## Usage

- **Claude Code**: put the `ru-localization` folder in `~/.claude/skills/` or in a project's `.claude/skills/`. Claude loads it for requests such as "translate this game into Russian" or "сделай русификатор".
- **Claude apps (claude.ai etc.)**: zip the `ru-localization` folder and add it with the skill upload feature.
- It also works as a plain manual for people.

## Notes

- The cases cited in the references come from Japanese localization work. The engine techniques transfer, but always verify on the actual game and edition.
- Respect each game's EULA and copyright when making and distributing patches. Do not ship the original program or data, and use only fonts whose license allows it. Be especially careful with games that have online features.
- Respect the licenses of existing official, unlicensed-era and community translations; use them for reference only unless you have permission.
- Script and folder names (`extract.py`, `win.py`, `_ru/` etc.) are working names from the original projects. This repository contains no tools.

## License

[CC0 1.0 Universal](LICENSE): free to use, modify and redistribute.
