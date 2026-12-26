# Encoding, fonts, glyphs, and line breaking

> The game titles cited in parentheses come from earlier Japanese localization work. The engine lessons carry over; the Russian-specific parts are new. Russian needs a whole second script, so this stage is much larger than for a Latin-script language. Sourced facts: [russian-notes.md](russian-notes.md).

## Character set to support
- **Letters:** 33 lowercase and 33 capitals, 66 glyphs: А Б В Г Д Е Ё Ж З И Й К Л М Н О П Р С Т У Ф Х Ц Ч Ш Щ Ъ Ы Ь Э Ю Я and their lowercase forms. An ASCII-only game font has none of them.
- **ё:** optional in ordinary Russian print, mandatory in children's texts and useful in names (Правила 1956 §10; 2006 rules). Decide per title whether the text writes ё (Minecraft does, Steam mixes, PlayStation does not), but always put Ё ё in the font: names and dictionary-sourced text will contain them.
- **Symbols:** « » (outer quotes), „ “ (inner, CLDR; Microsoft and Netflix use straight quotes inside), em dash — for dialogue and asides, … , № , and the no-break space. Straight quotes and `--` are fallbacks; decide once per title and record it in the glossary.
- **Not needed:** Ukrainian/Belarusian (і ї є ґ ў) and pre-1918 letters (ѣ ѳ ѵ), unless a name or archaic inscription uses them.
- **Latin look-alikes are different characters.** А В Е К М Н О Р С Т Х and а е о р с у х look like Latin letters but have their own codes. Text that mixes them (a Latin "o" inside a Russian word) breaks search, sorting, uppercasing and spell checks. Lint every word for mixed scripts.
- **Scan the whole translation** (including strings that live in the exe) for every character outside the planned set, and fail the build on any miss. A single unplanned character shows up as a blank or a garbled glyph (LEGO SW).

## Choosing the byte encoding
- **Start from what the game's text path and font actually support**, not from what the OS supports. Dump the font and test one string with each candidate code before writing anything.
- **UTF-8 / UTF-16 engines** (Unity, Unreal, Infinity EE, Electron, most modern code): the encoding is solved; glyphs may still be missing from the atlas. In UTF-8 every Cyrillic letter is 2 bytes (D0 xx / D1 xx), so a byte-limited field holds half as many letters as in English.
- **Windows games with an ANSI text path:** cp1251 is the Russian ANSI code page and holds everything (А–Я C0–DF, а–я E0–FF, Ё A8, ё B8, « » AB BB, — 97, … 85, № B9). Traps:
  - я is 0xFF. Code that stores the byte in a signed `char` and compares it with EOF (-1), or uses 0xFF as a terminator or "no entry" marker, stops at every я.
  - Ё and ё lie outside the C0–FF block, so range tests such as `c >= 0xC0` miss them.
  - A-family APIs show the same bytes as "Ïðèâåò" on non-Russian Windows (below).
- **DOS games:** CP866 ("alternative" code page) is what Russian MS-DOS used. It keeps every CP437 box-drawing glyph, so games that draw frames with them keep working; letters sit at 80–AF (А–Я, а–п), E0–EF (р–я), F0/F1 (Ё/ё). It has no « » or —. Graphics-mode games draw from their own font, whose layout is the real encoding.
- **KOI8-R**, **ISO-8859-5** and Mac Cyrillic are rare in games; recognize them in imported community text.
- **Custom mapping into free slots** when the font is ASCII-only or the high half is taken:
  - 66 letters plus punctuation need about 70 codes. Use the whole high half (0x80–0xFF) at cp1251 or CP866 positions when the engine passes those bytes through; that keeps the text files readable.
  - Exclude every code the engine treats specially: terminators, color and hotkey markers, format characters (`%`, `^`, `@`, `~`), 0xFF and other sentinels (Ultima V lost an NPC action code that was written as 0xFF), codes that skip the following byte (MOO2's 0x1F), tile and rune codes in the same range (Ultima II, Ultima V), and lead-byte checks left from a CJK build (bytes ≥ 0x80 taken as the first half of a two-byte character).
  - If the font table maps each code to a glyph pointer and width, several codes may share one bitmap: Cyrillic А, Е, О, Р, С can point at the Latin glyph data. This saves glyph memory, never codes; each letter keeps its own code.
  - A 7-bit text path has no room for both cases: use an all-capitals small font, an escape code before each Cyrillic letter, or a dynamic ring of slots at draw time (Gold Box, Krynn, Wasteland). Overwriting the Latin glyphs with Cyrillic (an old community technique) makes text files unreadable and breaks any English the game still prints.
- **Freeze the mapping in a file (codes.json).** If a rebuild reassigns codes, names stored in save files turn into garbage (BaA, Apocalypse).

## What the game's own text code breaks (search for all of it)
Every Russian letter is a byte ≥ 0x80 in every 8-bit code page, so bugs that hit only the odd accented letter in a Latin language hit every word in Russian.
- **Case conversion:** toupper/tolower, CharUpperBuff, `add/sub 0x20`, per-byte uppercase tables. Case pairs per code page:
  - cp1251: а–я = А–Я + 0x20, but ё B8 = Ё A8 + 0x10. `& 0xDF` works for every letter except ё.
  - CP866: а–п = А–П + 0x20, р–я = Р–Я + 0x50, ё F1 = Ё F0 + 1. `& 0xDF` turns р–я into box-drawing glyphs.
  - KOI8-R: lowercase C0–DF, capitals E0–FF, ё A3 / Ё B3.
  - In the C locale nothing above 0x7F changes, so headings come out mixed ("МАГИЧЕСКИЙ меч"). Find every call site and patch it to a correct table or a no-op (HoMM1/2, ToEE, Apocalypse, Dungeon Lords).
- **Signed bytes:** `movsx`, signed `isalpha`/`isalnum`, `cbw` make every letter negative, so it indexes outside tables or counts as a separator. Change to `movzx` or route every site through a callback (Menzoberranzan had 11 sites; HoMM4, Krynn).
- **MultiByteToWideChar(CP_ACP)** and the A-family APIs depend on the player's system code page. They work on Russian Windows (1251) and break elsewhere or with the UTF-8 beta option. Pass 1251 explicitly (Divine Divinity, ToEE). Russian user names and folder names are often Cyrillic; save and file names built from player text need W APIs (HoMM3).
- **C-locale `wcstombs` / `wctomb`:** non-ASCII becomes empty or "(null)" (FoT, SpellForce).
- **Keyboard input:** the Russian layout (ЙЦУКЕН, KLID 00000419) shares physical keys with QWERTY. WM_KEYDOWN and scan codes report the Latin key (the key printed Ф is VK_A); only WM_CHAR (or SDL text input) delivers Cyrillic, and only while the Russian layout is active. Players switch layouts with Alt+Shift or Win+Space.
  - Name entry: widen the filter and read WM_CHAR, or keep entry Latin-only and say so on the page.
  - Hotkeys: if the game compares characters, a Cyrillic key works only in the Russian layout and a Latin one only in the English layout; accept both (Ф ↔ A) or show the Latin key: "[S] Сохранить". With scan codes, show the key the code expects.
- **Sorting and comparison:** cp1251 byte order is alphabetical except Ё/ё; CP866 splits the lowercase alphabet into two blocks; KOI8-R is not alphabetical at all. Russian collation puts ё together with е. Case-insensitive compares need Cyrillic pairs. Matters for sorted lists and for typed commands or passwords the game compares (keep compared words untranslated unless the comparison is patched too).
- **Fixed-byte copies:** strncpy, `%c%c%c`, "first 3 characters of the name" cut UTF-8 letters in half; with one-byte codes they are safe but initials collide (Воин / Волшебник / Вор all "В"). Check every slice and guard it with a build-time assert (MM2, MM3, Stronghold).
- **Shadow passes:** engines that draw the text several times for a shadow or outline must apply the mapping on every pass (MOO2).

## Supplying glyphs
- **Draw into the existing bitmap font, matching its style:** same cell, stroke weight, shadow or outline. Make the font draw the glyph through the game's own routine so color and shadow come for free (HoMM4, Divine Divinity's shadow font). To get the text color, draw a known glyph once and read the pixels back (Interceptor).
- **Reuse look-alike shapes:** capitals А В Е К М Н О Р С Т Х and lowercase а е о р с у х copy the Latin glyph (check: Cyrillic к, м, н, т are not Latin k, m, h, t; lowercase в, н, т are small capitals). The rest must be drawn: about 22 capitals and 26 lowercase letters.
- **Wide and tall letters:** Ж Ш Щ Ы Ю М ж ш щ ы ю м need more width than Latin; a 5–6 px cell cramps them, so allow a wider advance in proportional fonts. Д Ц Щ д ц щ (and у р ф) reach below the baseline; Ё and Й carry marks above the cap height. In an 8 px cell, shorten the capitals by one pixel, use one-pixel dots for Ё, or raise the line height (and fix everything positioned from it, EoB1).
- **Cursive** т looks like Latin m and и like u; use upright shapes in pixel fonts.
- **Atlases (modern engines):**
  - Add glyphs per texture and recalculate the UVs of the original glyphs (SpellForce). Enlarge the font page (Dragonshard), merge pages at runtime (Enforcer), or composite into an existing font (Elite's DefineFont3).
  - Enlarging the font file overflowed a fixed buffer; leave the file alone and swap the font in at the setup function. Fill unused cells with space records; zero-width records broke loading (Demon Stone).
  - GL: keep a glyph cache per context, use a reserved texture-name range, and regenerate when widths change (KOTOR).
  - After building an atlas, decode it and compare it with the original; new glyphs must not overlap existing ones (LEGO LOTR). About 70 glyphs per size usually fit.
- **Runtime OS fonts** avoid distributing a font at all (TMP CreateFontAsset in W3, CreateDynamicFontFromOSFont in Fallout Shelter).
- **Missing glyphs often fail silently:** the game skips the character, prints "?", or falls back to an English font. Test every letter in every font size the game uses (Grimoire).

## Fonts (free licenses only)
- **Only SIL OFL or similarly free fonts** for anything distributed: glyphs drawn into bitmap fonts, atlases, and re-rendered images. Never Windows or other commercial fonts. Credit the font and include OFL.txt.
- **High-resolution text and images:** PT Sans / PT Serif / PT Mono (made by a Russian foundry), Noto Sans / Serif, Fira Sans, IBM Plex, Roboto, Rubik all cover Cyrillic and the typographic punctuation.
- **Small pixel sizes:** drawing the Cyrillic set by hand in the game's own style usually looks best. OFL pixel fonts with Cyrillic: Press Start 2P (8x8), Pixelify Sans, Tiny5, Terminus (bitmap, 6x12 to 16x32), GNU Unifont (8x16). Many pixel fonts (Silkscreen, VT323) have no Cyrillic; check coverage first.
- **DOSBox high-resolution overlay** (Drakkhen, Arena, MOO1): an option when an 8 px font cannot show Ж Щ Ы legibly; draw sharper glyphs over the scaled output at recorded positions.

## Advance widths and metrics
- **Proportional fonts need width-table entries** for every new glyph; a missing entry often defaults to 0 (letters overlap) or to the full cell (gaps).
- **Know who adds letter spacing.** Some engines advance by ink width (Infinity EE); some add their own spacing on top of the advance (LEGO ft2). Set the advance accordingly.
- **Baselines:** Scaleform places the baseline at hhea ascent; without adjusting ascent/descent, descenders were clipped (HoMM6). Д Ц Щ hit this first.

## Text expansion and layout
- **Count pixels, not characters.** Russian averages about 9% more characters than English, short labels far more (IBM: +100–200% up to 10 characters), and Cyrillic letters are wider. Long single words (Характеристики, Восстановление) cannot be rephrased shorter.
- **Detect overflow, don't guess:** log each drawn string with its box width, list the overflows, then check them at full size in screenshots.
- **Fixes, roughly in order:** rephrase shorter (with the translator), allow an extra line, widen the box when the layout is data-driven, condense the font or reduce letter spacing, shrink the em until it fits and clip to the window so nothing disappears (Arcanum).
- **Two wrap functions:** if one measures the box and another draws, patch both, or the last line gets cut (Al-Qadim).
- **Abbreviations** for tight fields, each fixed in the glossary and used everywhere: Ур. (уровень), макс., мин., шт., ед. (Minecraft "ед. опыта"), ОЗ (очки здоровья) or the English HP, Сил Лов Тел Инт Мдр Хар for D&D abilities. Cut a word before a vowel, so the abbreviation ends in a consonant (Хар., not Ха.); hyphenated contractions (Хар-ки) also exist. Never abbreviate arbitrarily or two ways.
- **Concatenated strings:** templates like "%s %s %s" assume English word order and no case. Russian needs the right case and gender of every inserted word (translation.md, "Runtime-assembled text"); give the parts tags so the template can agree (Beyond Divinity, Divine Divinity, SpellForce 2).

## Line breaking
- **Space-based wrapping works.** Automatic hyphenation is optional; if you add it, follow the Russian rules (never one letter on a line, never break before ь ъ ы й, keep prefixes whole) or leave words unbroken.
- **Keep together** with U+00A0 (or the engine's glue character) if font and wrap handle it: number and unit (10 км), initials and surname, "т. е.", "1-го" (U+2011); a no-break space before a dash keeps it off the line start.
- **Dialogue dashes:** direct speech starts with a dash ("— Иди, — сказал он."); a wrap that breaks at "—" can strand it at a line end.
- **Bytes vs characters:** wraps that count bytes break UTF-8 lines at half width and can split a letter in half. Patch the count, or measure in pixels.
- **Hard line breaks:** some engines stop auto-wrapping when a string contains `\r\n` (LEGO); keep the original newline convention.

## Numbers, dates, ordinals
- **Only if the engine formats them itself; otherwise leave the game's output alone.**
- Decimal comma; thousands separated by a no-break space: 1 234 567,5. CLDR groups from four digits; Netflix subtitles group only from 10 000 (5000 but 10 000). Pick one.
- Currency 1 234,56 ₽; percent "50 %" (CLDR) or "50%" (Netflix). Dates 31.12.2026, "31 декабря 2026 г." (genitive month, lowercase). Time 18:30.
- Ordinals: 1-й, 2-я, 5-го, 10-му; none with dates (1 мая) or Roman numerals (XX век). Plural forms after numbers: translation.md.

## Wrap tables, paragraph marks, glyph order and code pages
- **Break-space insertion can overflow the game's word or line table.** The crash came several screens later, in a confirmation dialog, so the cause looked unrelated. Break the lines yourself and insert `\n` instead. Pass calls that only measure text (zero-width boxes) through unchanged. An exception handler in the test build that logs the address and the return addresses on the stack led to the caller (Sacred).
- **Paragraph and line marks (`*`, `<pb>`, `<cr>`) are often read as words.** The source always has a space before them. Without it, the last word before the mark was thrown away. Put a break space before the mark and read the end of each paragraph at full size (Eschalon).
- **Some games cut lines by the byte length of the original string.** If the replacement is shorter, its end disappears. Pad with U+200B to the original length (Democracy 3).
- **Decisions based on text length change with the language.** A narration over 600 characters opened a large window; the shorter translation went to the message line instead. Scale the count (Eschalon: Book I).
- **Text aligned with spaces** needs its padding recomputed after translation, and tokens such as `<2>` must not be split at a line end (Gothic 3).
- **A character that touches the right edge of the box may be dropped by the renderer.** Wrap 1-2 pixels earlier (X3).
- **Never reorder glyphs after release; append only.** Saves may store text as positions in the font atlas, or as your custom codes (Silent Storm, X: Beyond the Frontier). Keep the order in a file and feed it to the font builder.
- **A hard-coded code page garbles typed names.** One game always converted with 1250; replacing it with the system code page for calls from the exe fixed save names (Port Royale 2).
- **Dialog controls choose the code page from the font's character set.** Edit and combo boxes were garbled while labels and buttons looked right; send a font with the right charset (WM_SETFONT) before setting the text (X2).
- **Translated default names become file names.** Save, list, load, overwrite and delete with the default name on a system whose code page is a double-byte one. Hook the A-series file functions, and check `_splitpath` and `_fullpath` in the CRT: a lead byte can swallow the `.` (SpellForce 2).
- **Thin strokes fade when they fall between two pixels.** Render at 4x, try quarter-pixel shifts, and keep the sharpest result; leave a 1-pixel border around each glyph (Gothic II).
- **Switch off synthetic italics** for scripts that have none; they left stray marks (Gothic 3).
- **Line height**: a font with large ascent and descent makes message boxes too tall. Reducing the metrics to about 1.2 em fixed it (Sacred).
- **Selection shown by background colour**: if you draw text yourself, check GetBkMode and fill the band, or the selected line looks like the others (The Longest Journey).
- **High-resolution overlay**: record when each glyph was drawn and drop older glyphs that overlap newer ones, or text from the previous page shows through (Betrayal at Krondor).
- **Check where a font file came from.** The font installed with the OS and the freely licensed one can share a name; compare hashes with the official download before you bundle it. Their glyph sets differ too (Gothic, Rune Classic).
