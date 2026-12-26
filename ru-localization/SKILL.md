---
name: ru-localization
description: Step-by-step guide for building Russian (русский язык, ru-RU) translation patches for English PC games. Targets DOS/DOSBox games, native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). Covers engine identification and choosing an injection method, adding Cyrillic to games that only know ASCII (CP866, cp1251, KOI8-R, custom mappings, drawing 66 new glyphs, case conversion, keyboard layouts), text expansion and layout, Russian grammar in runtime-assembled text (six cases, gender, animacy, plural forms after numbers, past-tense gender of the player), ты/вы register, LLM-assisted parallel translation with glossaries and style sheets, bilingual review, test harnesses, pre-release checks and handling player bug reports. Use for requests such as "translate this game into Russian", "make a Russian patch", "русификация игры", "русификатор", "перевод игры на русский", "fix a bug in the Russian patch".
---

# Russian Game Localization Patch Skill

A guide for turning English PC games into Russian with a patch. It was derived from a skill written after localizing about 250 games into Japanese: the engine-level techniques (finding text, injecting it, testing, releasing) carry over directly, while encoding, fonts, layout and grammar were rewritten for Russian. Russian needs a second script, so the font and encoding stage is as large as the translation itself. Game titles in parentheses name the game where a technique or lesson came from; use them as leads when you meet a similar engine.

## Rules

1. **Never overwrite the game's files.** Removing the patch DLL or data must bring back the English game. Keep the translation outside the DLL where possible, as UTF-8 text the players can edit. If the game already has an override mechanism that needs no DLL, use it first.
2. **Never ship the original program or data.** Ship images as diffs (XOR etc.) restored at run time, or generate them at run time.
3. **Draw distributed glyphs and images only with freely licensed fonts** (SIL OFL and similar, e.g. PT Sans, Noto). Include the license text and credit it in the readme. Do not use commercial fonts bundled with the OS or office software.
4. **Do not translate strings the game compares or parses**: command words, keywords, resource IDs, strings used to build file names, save-folder names, cheat codes. Translate them only at draw time (references/translation.md, "Strings the game compares").
5. **Every menu item keeps a working hotkey.** Reassign keys from letters of the translated label, unique within each menu, and check how the game reads keys: with the Russian keyboard layout a Cyrillic letter arrives only as a character, never as a key code. Before release, press every key of every menu in the real game, in both keyboard layouts, and finish character creation.
6. **Never print riddle answers outright.** Offer multiple choice with plausible decoys plus "type it yourself". Manual-lookup copy protection is the opposite: showing the answer is fine. If the shipped build already accepts any answer, nothing is needed; check the comparison first.
7. **Fix the house conventions before translating** and record them in the style sheet: ё (everywhere or only where needed), quotes (« » „ “), lowercase вы or courtesy Вы in UI, ты/вы per character, HP/ОЗ-style abbreviations, how names are transcribed. Never mix them inside one text.
8. **Plan the Cyrillic font first.** Every Russian letter is a byte ≥ 0x80 or a multibyte sequence, so the game's case conversion, signed-char handling, code-page conversion, input filters and byte-counted fields must be found and fixed before any text goes in (references/encoding-fonts.md).
9. **Treat text length and grammar as first-class problems.** Labels grow and Cyrillic is wide; templates that insert names or numbers need the right case, gender and plural form. Give the translator per-string limits, detect overflow automatically, prefer relocating strings over truncating them, and give inserted nouns case and gender tags.
10. **Do not disturb the person using the PC.** During tests do not bring the game to the foreground, move the real mouse or go fullscreen. Inject input in the background and capture the screen without taking focus (references/testing.md). If foreground input is unavoidable, ask first.
11. **Keep test code out of release builds.** Guard it with `#ifdef <PREFIX>_TEST` and build it only with `build.bat test`. Give every PE you ship a VERSIONINFO resource (author, project URL, language 0x0419). Test code and missing VERSIONINFO invite antivirus false positives.
12. **A proxy DLL forwards every export of the real system DLL** (winmm has 192). Generate the list from the real DLL; never hand-pick. A partial list breaks other system DLLs that import from it on users' machines.
13. **Write scripts containing backslashes with a file-writing tool**, not a shell heredoc, which mangles `\\`, `\n` and `\1`. Keep Windows batch files in CRLF.
14. **Ask before downloading** fonts, mods, packages or any other external files.
15. **For games with online features, read the EULA first** (translation, modification, mods, server communication) and make sure data sent to servers stays identical to the English game.
16. **Write the Russian the target culture actually uses.** Use Russian vocabulary, ты/вы and forms of address as Russian speakers use them, and Russian typographic conventions. Use grammatical gender and case naturally, give each character the gender the original gives them, and keep one string per player gender (ты нашёл / ты нашла). Do not flatten sentences into neutral wording, slash forms ("нашёл(-ла)") or "Пользователь %s" constructions, and do not adopt inclusive-language forms as a default.

## Workflow

```
0 Triage → 1 Investigation → 2 Injection method → 3 Encoding, fonts, layout
 → 4 Extract, translate, merge → 4b Bilingual review → 5 Testing
 → 6 Pre-release checks → 7 Bug reports
```

Details live in references/. Read only what the current stage needs.

| Stage | Read |
|---|---|
| 0–1 Investigation, versions, engine identification | [references/investigation.md](references/investigation.md) |
| 2 Injection methods | [references/injection.md](references/injection.md) |
| 3 Cyrillic encodings, fonts, keyboard, line breaking, text expansion | [references/encoding-fonts.md](references/encoding-fonts.md) |
| 4 Translation pipeline, conventions, register, grammar of assembled text | [references/translation.md](references/translation.md) |
| 4b Bilingual review (meaning, register, gender, case) | [references/review.md](references/review.md) |
| Sourced facts: code pages, ё, UI conventions, game and D&D terms, locale formats, subtitles, transcription | [references/russian-notes.md](references/russian-notes.md) |
| 5 Test harness | [references/testing.md](references/testing.md) |
| 6–7 Pre-release checklist, bug reports | [references/release.md](references/release.md) |
| Find cases by engine | [references/title-index.md](references/title-index.md) |

### 0. Triage
- Identify the editions: Steam, GOG, Epic, classic vs. remaster, fan patches and mods.
- Look up the same engine or sister titles in [references/title-index.md](references/title-index.md). Translations of sister titles can be reused by exact English match.
- Check for existing official, unlicensed-era or community Russian translations (many 1990s–2000s games had them). Use them for terminology only, and respect their licenses.
- For games with online features, read the EULA (rule 15).

### 1. Investigation
- Create a work folder inside the game folder (e.g. `_ru\`) with `src/ tools/ text/ work/ build/ capture/ orig/ test/`. Keep findings in a notes file, one section per edition.
- Identify the executable format: for DOS, Watcom LE, Borland, EXEPACK, Turbo Pascal; for Windows, 32/64-bit, ASLR, SteamStub, RTTI. Identify the engine.
- Find the text storage format and the fonts. Identify the whole set of drawing functions (draw, width, wrap, line break).
- Text rarely lives in one place. Check exe strings, data files, save data, maps, scripts and text baked into images.
- Check early how many free codes the fonts have, whether bytes ≥ 0x80 survive the text path, and which code page it assumes.

### 2–3. Choosing the approach
1. Consider injection methods in this order:
   1. Override without a DLL
   2. File redirection through a proxy DLL
   3. Replacement at load time
   4. Replacement at draw time (hash of the English string → translation)
2. Choose the byte encoding from what the game's text path and fonts can carry: UTF-8/UTF-16 where supported, cp1251 for ANSI Windows text paths, CP866 positions for DOS fonts, or a custom mapping into free slots. Freeze any custom mapping in a file.
3. Add the 66 Cyrillic glyphs (plus « » — … №) to every font and size; fix case conversion, signed bytes and code-page conversion.
4. Plan for longer text and wider glyphs: relocate strings out of fixed-size slots, widen boxes where the layout is data-driven, define standard abbreviations.

### 4. Translation
1. extract (with per-string length limits and case/gender tags for inserted nouns)
2. chunk (dialogue order, with speakers)
3. Translate in parallel with LLM subagents, attaching the glossary (with gender, animacy and case forms) and the style sheet. Decide proper nouns and the character sheet (gender, ты/вы toward the player, speech style) first with a stronger model; translate the body with a lighter model.
4. check_chunk (placeholders, tags, length, leftover English, mixed scripts, Ukrainian drift, ё and quote policy)
5. merge (priority: fixes.json, then automatic fixes, then out/)
6. postfix (term normalization across case forms)
7. make_data / make_font
8. build
9. **Bilingual review**: compare against the source line by line and re-check the character sheet, glossary, meaning, gender and case ([references/review.md](references/review.md)). Do not release on format checks alone.

Share one glossary across a series.

### 5. Testing
- **Acceptance evidence**: 0 untranslated strings, 0 format-check errors, 0 mismatches between the drawn-text log and the translation, 100% of the lines read in the bilingual review, and source/target pictures of the main screens side by side. For anything left over, write the count and the reason.
- Test builds get a unique window title, input through shared memory, and a drawn-text log (drawn.txt).
- Capture the screen from the back buffer or the SDL surface.
- Read drawn text at full size and compare it with the translation: look for missing letters, boxes or Latin mojibake in place of Cyrillic, wrong case pairs in capitals, clipped Й Ё Д Щ, truncation and overflow.
- After testing, restore cfg files, saves, registry entries, placed DLLs and steam_appid.txt.

### 6. Pre-release checks
- Complete the checklist in [references/release.md](references/release.md). Distribution and hosting are out of scope.

### 7. Bug reports
- Try to reproduce first. Even without a reproduction, fix it if the cause is plausible. Suspect differences in the reporter's setup (edition, mods, settings, Cyrillic paths and user names, DLC, system code page, keyboard layout).
- After a fix, look for the same cause elsewhere: other patches using the same engine or encoding, and every instance of the same code pattern.
- Add lessons that generalize to the references of this skill.
