# Translation pipeline

Cases cited in parentheses come from Japanese localization work; the lessons carry over to Russian. Sourced facts: [russian-notes.md](russian-notes.md).

## Standard flow
```
extract.py       source -> src.json / units.json (ID, speaker, context, max width/bytes, case/gender/number tags)
chunk(s).py      chunks in dialogue order with speakers (text/chunks/cNNN.json)
(translate)      light-model subagents (Haiku class) via Workflow: 7 agents x 4 chunks, max 20 concurrent
check_chunk.py   tokens, tags, length, untranslated, mixed-script, Ukrainian drift, ё and quote policy; re-translate failures
merge.py         priority fixes.json (English key) > fixes_auto > out/; normalizes (ё policy, quotes, dashes, NBSP)
postfix.py       postfix.tsv: term normalization; * and regex allowed; must handle case endings
make_patch.py    patch blob, data files, TLK
make_font.py     collect every character used (А–я Ё ё « » „ “ — … №) and check glyph coverage per font
build.bat [test] build the DLL; make_release.py zips (refuses a test DLL)
```

## House conventions (decide before translating, record in the style sheet)
Russian has one standard variant (Ukrainian and Belarusian are separate languages). Decide instead:
- **ё:** everywhere (Minecraft) or only where needed (все/всё, names); never at random (merge.py can enforce it).
- **Quotes:** « » with „ “ or straight quotes inside. — with spaces; en dash for ranges.
- **UI address:** lowercase вы (Steam, Minecraft, Microsoft) or courtesy-capital Вы (Wesnoth).
- **Stats:** ОЗ / HP, ОМ / MP, Ур. / Lvl; D&D titles use Хиты, Класс Доспеха.
- **Names:** transcribed (practical transcription), translated (speaking names) or Latin; one rule per category.
- **Capitalization:** only the first word of titles and item names (Длинный меч); English Title Case is an error, except proper names (Забытые Королевства).

## Register
- **ты** (close, friends, children, animals, contempt, prayer to gods) vs **вы** (strangers, elders, superiors, more than one person). Verbs, possessives and imperatives follow: ты знаешь / твой / иди ↔ вы знаете / ваш / идите.
- **Polite вы to one person:** verbs and short adjectives are plural (вы были правы, вы готовы), full adjectives and nouns follow the person's gender (вы сегодня такая весёлая). Not "вы был".
- **UI text:** platforms address the player with вы (Steam, Minecraft "Нажмите…", PlayStation). A game that chose a playful ты uses it everywhere.
- **Character sheet:** how each character addresses the player (ты/вы) and where that switches (вы → ты as a relationship grows is meaningful), formality, quirks.
- **Archaic and royal speech:** Ваше Величество, сударь / сударыня, милорд; ибо, дабы, сей in moderation. Gods and kings may say ты to everyone.
- **Colloquial forms** (чё, щас) only where the English is equally marked.

## Runtime-assembled text
Russian inflects nouns, adjectives, pronouns and past-tense verbs. Most English templates break.
- **Cases:** six. "You killed %s" needs the accusative (убили волка, крысу), "with %s" the instrumental (с мечом), "in %s" the prepositional (в Невервинтере). A nominative-only name table cannot fill these slots.
- **Gender and number:** three genders plus plural. Adjectives, participles and past-tense verbs agree: "%s сломан / сломана / сломано / сломаны".
- **Animacy:** masculine animate nouns and all animate plurals take the genitive form in the accusative (убил волка, но взял меч; увидел волков, но взял мечи). Tables need an animate flag.
- **Numbers:** CLDR one / few / many: 1, 21 монета; 2–4, 22 монеты; 0, 5–20, 11 монет; 1,5 монеты. "Выдано %s уровней" is wrong for 1, 2, 21. Use plural keys (gettext nplurals=3, ICU one/few/many/other) if the engine has them; otherwise restructure: "Получено монет: %d" (Microsoft), "Уровень чар: %s" (Minecraft).
- **Past tense and the player's gender:** ты нашёл / нашла; я готов / готова; рад / рада тебя видеть. Keep a masculine and a feminine string per gender token (like dialog/dialogF in BG/EE). If the engine has no token, add one in the patch: read the player's sex from the game state and pick the string at draw time. Use the gender the original gives each character. Do not switch the player from ты to вы (plural вы нашли) only to avoid gender.
- **Word order:** Long Sword → Длинный меч; Sword of Fire → Меч огня or Огненный меч; possessive 's → genitive (Raistlin's Staff → Посох Рейстлина: the name inflects). Name + noun concatenation must be reordered.
- **Strategies:**
  - Case-tagged tables `{nom, gen, dat, acc, ins, prep, gender, animate}` per item, monster and person; templates call `{acc}`, `{ins}`; a hook picks the form at draw time.
  - Template variants keyed by the noun's gender/number tags (`{-ен/-на/-но/-ны}`).
  - Or keep the variable in the nominative: "Получен предмет: %s", "Цель: %s".
  - Whole-sentence keys, not fragments. Write the natural sentence with its cases and agreement; no slash forms ("нашёл(-ла)", "файл(-а, -ов)").
- **Capitalization** of item names mid-sentence: lowercase common nouns (взял длинный меч); decide in the style sheet.

## Before translating
- **Glossary and style sheet** fixing each speaker's register (SpellForce 2), with the case forms of every recurring name.
- **Proper nouns and context-heavy texts with a stronger model (Sonnet class), body text with the light model** (fheroes2).
- **Reuse existing translations.**
  - Sister titles by exact English match (TFTD from UFO 559 lines, HoMM1 from HoMM2 689, FiD from SF2 21,093).
  - Official Russian rules, novels and earlier releases for setting terms (Dungeon Lords). D&D 5e: Hobby World's line (2019–2021) as shown on dnd.su (Хиты, Класс Доспеха, Плут, Следопыт, Дварф, Полурослик). Older Russian D&D games may differ (гном for dwarf); one vocabulary per series glossary.
  - Earlier unlicensed or fan translations (1990s–2000s discs, Zone of Games and other teams): terminology only; **check the license and ask the authors; do not copy without permission.** If the English changed, take a line only when its % formats match.
  - Existing proper nouns beat glossary guesses (BG2EE). One series-wide glossary (classes, races, alignments, skills) for every title.
- **Length.**
  - Give the translator each string's max width or bytes (Cyrillic: 1 byte in cp1251/CP866, 2 in UTF-8).
  - Read loader limits from the exe (MOO2: over-long text aborts). Enforce fixed fields in merge (Dungeon Lords 21/31 bytes); overflow corrupts stats or crashes (Dungeon Hack).
  - Abbreviation glossary used everywhere (Ур., ОЗ, макс., шт.; D&D Сил/Лов/Тел/Инт/Мдр/Хар, КД). Abbreviations end in a consonant (Хар., макс.).
  - Too-tight limits make the model butcher terms; re-expand by regex (Stronghold). What cannot fit stays English and is listed (UA).
- **UI conventions:** buttons in the infinitive or as nouns (Сохранить, Выйти, Настройки, Отмена); instructions in the вы-imperative (Нажмите) unless the title chose ты; errors "Не удалось + infinitive"; no capital after a colon; "Внимание!" for "Caution:" (Microsoft). Translate "your" only where ownership matters.
- **Hotkeys:** reassign from the translated label's letters (Выход → В, Настройки → Н), unique per menu, and check how the game reads keys (encoding-fonts.md, keyboard input). If the game compares Latin key codes, show "[Q] Выход". Press every key before release.

## After translating: bilingual review
**After the format checks, always check meaning against the source**; sheet and glossary first, body after. See [review.md](review.md).
- Build the character sheet before translating, from introductions, pronouns and lines.
- Decide short terms from kind, definition and usage (general-goods Plate = тарелка, not латы).

## Strings the game compares: do not translate
**Strings the game compares, stores or parses stay English; translate only at draw time.**
- **Detection:** intersect strings in scripts/data with exe constants; for each hit, check the exe: push offset then strcmp/strncmp means a keyword. List them in the builder's NEVER list (keep_en.json).
- **Cases:** Dark Sun END/CLOSE/MAP/BOOK (translated, conversations stalled); Wizardry 7 answer lists `{02}…/`; Arena's Seth temple name (same padding as the compare source); BTTF LED dates, `[empty]`, resource IDs (HoMM4 "Middle" crashed); cheat codes (MOO1/2), NPC party names (Ravenloft), "paragraph N" (Wasteland); name tables that build sprite file names (HoMM1: keep an English copy, repoint); literals merged with config keys (BaA), save names, input fields.
- **Save-folder and profile names stay English** (BG2EE: "disk full" on one reporter's PC). Cyrillic folder names add path bugs.
- **Translated labels compared with English: map back before the compare** (Arcanum follower commands).
- **Engines using a name's first N letters** for compares or file names: keep a Russian→English map (LoL voice files, Ultima V JOIN).
- **Words used as exe literals and in file I/O:** handle each use separately (Eschalon EMPTY).
- **Typed answers and passwords:** if the patch can hook the compare, accept English and Russian, case-insensitive, with ё = е. Otherwise show the keyword: "мэр (MAYOR)" plus "type the answer in English" (the player must switch the keyboard layout).
- **Riddles:** never print the answer. Check needed numbers and names survived (MM3). Multiple choice: the answer, decoys, "type it yourself" (Bard's Tale). Manual-lookup copy protection is the opposite: showing the answer is fine.

## LLM pitfalls and post-processing
- **Deduplicated short strings lose context:** E/N/S/W (В/С/Ю/З), Space (космос vs Пробел), Save (Сохранить vs Спасти), Open (Открыто vs Открыть). Review short UI strings separately (ui_short.py); fix per ID (keyfix.json).
- **unify_dupes erases per-speaker, per-register and per-gender variants** (Geneforge). A line shared by several speakers must fit each of them; split it per speaker where the engine allows (Arcanum).
- **Glossary general words get over-forced** (Divine Divinity). Unify by explicit replacement, not fuzzy (DA:O Shade/Fade); a Russian replacement must cover every case form (меч, меча, мечу, мечом, мече, мечи…).
- **Names:** transcribed two ways (Рейстлин / Райстлин), declined in one line and frozen in another; names that should stay get translated (Stone, Hawk). Restore % format case (HoMM4).
- **Lyrics may be refused**; translate by hand (DA:O). Reject fixes that drop English brand names (Elite). No quotation marks the English lacks (SpellForce).
- **"it"** → он / она / оно by the Russian noun (меч → он, секира → она), not by English.
- **Russian-specific:**
  - False friends: accurate ≠ аккуратный (точный), artist ≠ артист (художник), magazine ≠ магазин (журнал), family ≠ фамилия (семья), decade ≠ декада, actual ≠ актуальный (настоящий), fabric ≠ фабрика (ткань).
  - Calques ("делает смысл" for имеет смысл), a possessive for every "your", passive chains, English word order and Title Case; straight quotes, hyphen for a dash, missing commas before что / который.
  - Gender: a female speaker with masculine past tense ("я пришёл"), the player's gender guessed, ты and вы mixed in one speaker.
  - Script drift: Latin look-alikes inside words; Ukrainian (і, ї, є, та, що); transliteration instead of translation ("хелс поушен"). Wrong plural after numbers; ё inconsistent.
  - Missing letters or "?" usually mean an ASCII fallback in the pipeline; fix the encoding step.
- **False "keep English" detection** ("Ghost Planet 1.1" taken as a file name, HoMM2). Split long texts: empty pieces marked "-" (Gold Box).

## Check scripts
- **check_all.py:** MISSING / TOKENS / MIXED_SCRIPT / MOJIBAKE / NO_GLYPH (SpellForce 2).
- **Lints:** register, gender vs sheet, plural after numbers, false friends, Ukrainian drift (lists in [review.md](review.md)); name_scan.py, glosscheck.py for spelling variants of names across case forms.
- **English left / missed extraction:** scan_gap.py, cache_scan.py.
- **Overflow:** texttest.py (every string through width, wrap, draw); reject over-long output.
- **qa_text.py:** conditional prompts, quantity fragments, color spans (Eschalon). *_slots.py: shared pointers.

## Voice and movie transcription
- faster-whisper with word timestamps; re-run some videos with VAD off.
- movie_words.py → movie_units.py (FIX dictionary) → hand translation into movies_ru.txt → movie_build.py → gen_moviesub.py (FoT, SpellForce, KOTOR, DeathKeep).
- Netflix Russian norms: at most 2 lines of 42 characters, one line unless it exceeds the limit, bottom-heavy; adults up to 17 characters per second (children 13); at most 7 s per subtitle.
- Never split close pairs (хороший парень). Two speakers: "- " on each line. One … character. Italics for device voices, narration, inner monologue, songs. Numbers one to ten in words.

## Review builds (for helpers)
- F12 toggles English/Russian and shows bilingual-table IDs (MOO2, BaA). ID tags in short fixed fields crashed; test save/load.
- Review code inside `#review{ }` markers, stripped at release (pkg.py); rebuild the normal version afterwards.

## Post-release fixes
- `fixes.json` (English key, highest priority). If re-extracting shifts IDs, add via fixes (HoMM6). Per-key overrides (keyfix.json); output without overrides must stay byte-identical (HoMM7).
- Translation in a UTF-8 TSV outside the DLL: players can fix it, fewer AV false positives (W3, Darkest Hour).

## Template and list pitfalls
- **Strip placeholders before testing "English left?"** `$day`, `=name=`, `*x*` counted as English and good templates were discarded (CoQ).
- **Reorder "A, B and C" → "A, B и C" only when every item is translated.** Passing capitalized words as names turned "Save and Quit" into "Save, Quit".

## Names, shared lines and leftovers
- **Names in scripts must match the translated table.** `drop_item (Name)` found no match and created the last item in the table instead. Translate every script that looks names up, or none (Eschalon).
- **A lookup without a match can loop forever.** A shop scanned its list until a name was found. If you map translated names back to the source, make sure every name used in scripts has an entry, and report names that map back to two sources (Eschalon: Book III).
- **Hints that paraphrase an item name can collide with another item.** "The sword of courage" was translated as the name of a different sword. Check the item number in the event data (Might and Magic II).
- **Glossary entries of one kind overwrite another kind.** A creature got the name of its trophy, and a skill the name of a profession. List every row where the glossary replaced a better translation (Gothic 3).
- **The same choice text used by several characters** needs either a neutral voice or a key that includes the place of use (Gothic II). For other words with one spelling and two meanings, key by the preceding string (The Quest).
- **Tokens may expand to whole phrases.** A key token became "press 'z'" or "hold 'z'"; write the rest of the sentence to follow that. Test each token type once (Sniper Elite).
- **Runtime word order**: mark the slots, then reorder in one function just before drawing ("Slay 8 X", prefix + item + suffix) (Din's Curse, SpellForce 2).
- **Half-translated lines pass the untranslated check.** Log lines that mix a translated part and a source part (Return to Krondor), and finally read every line that contains only Latin letters; a choice "END" had been missed (ArcaniA).
- **Lines the original gets wrong.** If a label and its action are swapped in the source, translate what actually happens, and note it (Ten Dates, Geneforge 5).
- **Know the order of your override files.** Layers applied after the term replacement keep old terms. Run the term check on the merged result, not on the inputs (Return to Krondor, Queen's Wish 2).
- **Sequels**: reuse by ID + source text first, then by source text alone. For one expansion only about 4,500 lines were left to translate (Gothic 3: Forsaken Gods).
