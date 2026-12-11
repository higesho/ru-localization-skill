# Russian as the source language

Notes for translating a game **from Russian** into other languages. Facts marked with a code come from the sources listed at the end; unmarked items are working practice and should be checked per title.

## Finding and extracting text
- **Encodings to try, by era**
  - DOS games: **CP866**, letters at 80–AF and E0–EF, Ё/ё at F0/F1; box drawing kept from CP437 (UMAP, WP866).
  - Windows games of the 1990s–2010s: **cp1251** (А–Я C0–DF, а–я E0–FF, Ё A8, ё B8) (UMAP). Text files and XML of that era often declare `windows-1251`.
  - Unix, mail and old web text: **KOI8-R** (capitals E0–FF, lowercase C0–DF in Latin-sound order; RFC1489). Rare in games.
  - Modern engines: UTF-8 (every letter 2 bytes, lead byte D0 or D1) or UTF-16LE (second byte 04).
- **Byte patterns for common UI words** (search for these to locate string tables):

| Word | cp1251 | CP866 | KOI8-R | UTF-8 | UTF-16LE |
|---|---|---|---|---|---|
| Сохранить (save) | D1 EE F5 F0 E0 ED E8 F2 FC | 91 AE E5 E0 A0 AD A8 E2 EC | F3 CF C8 D2 C1 CE C9 D4 D8 | D0 A1 D0 BE D1 85 D1 80… | 21 04 3E 04 45 04 40 04… |
| Загрузить (load) | C7 E0 E3 F0 F3 E7 E8 F2 FC | 87 A0 A3 E0 E3 A7 A8 E2 EC | FA C1 C7 D2 D5 DA C9 D4 D8 | D0 97 D0 B0 D0 B3 D1 80… | 17 04 30 04 33 04 40 04… |
| Выход (exit) | C2 FB F5 EE E4 | 82 EB E5 AE A4 | F7 D9 C8 CF C4 | D0 92 D1 8B D1 85 D0 BE D0 B4 | 12 04 4B 04 45 04 3E 04 34 04 |

- **Mojibake in delivered files:** "РЎРѕС…" (UTF-8 read as cp1251), "Ñîõðàíèòü" (cp1251 as Latin-1), box drawing (cp1251 as CP866). Fix the reading before extracting.
- **Fonts in the original:** usually a 256-entry bitmap table ordered by cp1251 or CP866, or a proportional font with a width table; the high half is full of Cyrillic. A Latin-script target with accented letters (fr, de, pl, pt, tr) has to reuse those slots, and the game's case table (often a ±0x20 rule over C0–FF) must be re-checked for the new letters. Japanese, Chinese and Korean targets need a new font path altogether.
- **Russian-specific code to find and replace:** plural selection by `n % 10` / `n % 100` (three forms; CLDR), ending selection by the player's sex, case-form tables for names, soft-hyphen insertion. English needs two plural forms, Japanese none; keep the gender hook for targets that mark gender.

## What Russian does not mark (the translator must decide)
- **Definiteness:** no articles. Choose a/the (der/ein, le/un) from context.
- **"You" plural vs polite:** вы is both "you all" and polite "you" to one person. Verbs are plural either way; only a full adjective or noun (вы такая умная) reveals a single addressee and their gender.
- **Gender in the present and future:** verbs do not show the speaker's gender outside the past tense and short adjectives; a character may stay ungendered for many lines.
- **Imperatives:** do not show the gender of the one addressed.
- **Emphasis by word order:** "Волка убил охотник" (it was the hunter who killed the wolf) uses order, not grammar, for focus; English needs clefts or stress, other targets their own devices.

## What Russian marks that targets may lose
- **Speaker gender in the past tense** (я пришёл / пришла) and in short adjectives (готов / готова). English and Japanese lose it; record it in the character sheet so gendered targets keep it.
- **ты / вы** and switches between them, which signal changing relationships. Languages with T/V (fr, de, es, it, pt, pl, tr) map directly; English loses it unless rendered by word choice; Japanese uses speech levels.
- **Aspect** (perfective / imperfective: сделал / делал, найти / искать): completed vs ongoing or repeated actions. Map it to the target's tense and aspect.
- **Case** carries the roles: subject and object can come in any order.
- **Diminutives and name forms:** Александр → Саша, Сашенька, Шурик; Иван → Ваня, Ванечка. They express closeness, affection or contempt. Choose one name per character for target readers, or keep the forms and make sure they read as the same person.
- **Patronymics:** Иван Петрович (respectful), or a patronymic alone (Петрович, familiar among older men). Not a surname.

## Layout assumptions that break
- **Length:** Russian→English text size is roughly equal (Alconost measured about +1.4%; ALC); German and French run longer, CJK far shorter. Russian UIs are often already sized for long words, so English usually fits.
- **Byte limits:** fields sized for one byte per letter (cp1251) hold the same count of unaccented Latin letters, but accented letters cost 2 bytes in UTF-8.
- **Wrapping:** space-based; nothing special for Latin targets. Words with hyphens or soft hyphens inserted for Russian hyphenation must be removed from the target text.
- **Typography:** « » „ “, spaced em dashes, dialogue lines starting with "— ", decimal comma (NF-RU, CLDR): convert to the target's conventions.

## Style features needing target equivalents
- **Register per character:** ты/вы toward each listener, archaic or church-flavoured speech (ибо, дабы, сей), bureaucratic or Soviet-era officialese, criminal slang (феня), regional speech. Choose a target strategy once per character.
- **Profanity (мат):** very strong in Russian; Netflix asks translators to match severity and intent (NF-RU). Do not soften or amplify.
- **Wordplay, rhymes and folk sayings:** riddles and puzzles may depend on Russian letters or word forms; rebuild them rather than translate literally.
- **Names:**
  - Russian names: romanize with BGN/PCGN for English readers (Жуков → Zhukov, Щукин → Shchukin) or with the established spelling; ISO 9 / GOST 7.79-2000 only where reversibility matters; passports follow ICAO Doc 9303 (WPROM). For other targets use that language's own transliteration (German Schtschukin, French Chtchoukine).
  - Female surnames inflect (Иванов / Иванова); keep each person's form.
  - English and other foreign names written in Cyrillic were transcribed (Тернер, Уайтфилд; WPTR): recover the original spelling, never romanize them (Уайтфилд is Whitefield, not Uaitfild).

## Common LLM/MT misreadings
- Subject and object swapped when the word order is not subject-first.
- Aspect lost: repeated or unfinished actions rendered as one completed act.
- ё written as е creates homographs: все / всё (all / everything), узнаем / узнаём (WPYO, NF-RU). Stress homographs too: за́мок (castle) / замо́к (lock), му́ка (torment) / мука́ (flour).
- Polite вы rendered as plural "you all", or plural вы as a polite single person.
- Diminutives and patronymics treated as different characters; patronymic taken as a surname.
- Particles (же, ведь, -то, уж, ну) dropped, losing tone; double negatives (не мог не = could not help but) reversed.
- False friends in reverse: аккуратный (neat, not accurate), артист (performer), магазин (shop), фамилия (surname).
- Мат softened into mild words, or ordinary colloquialisms rendered as strong profanity.

## Sources
- UMAP — Unicode mapping tables CP866, CP1251, KOI8-R: https://www.unicode.org/Public/MAPPINGS/
- WP866 — Wikipedia, "Code page 866": https://en.wikipedia.org/wiki/Code_page_866
- RFC1489 — Registration of a Cyrillic Character Set (KOI8-R): https://www.rfc-editor.org/rfc/rfc1489
- CLDR — Unicode CLDR JSON (ru plurals, numbers, delimiters, dates): https://github.com/unicode-org/cldr-json
- NF-RU — Netflix Russian Timed Text Style Guide (house style): https://partnerhelp.netflixstudios.com/hc/en-us/articles/215346638
- ALC — Alconost text-length study, reported by WN: https://wnhub.io/news/analytics/item-2087
- WPYO — Wikipedia (ru), "Ё": https://ru.wikipedia.org/wiki/Ё
- WPTR — Wikipedia (ru), "Англо-русская практическая транскрипция": https://ru.wikipedia.org/wiki/Англо-русская_практическая_транскрипция
- WPROM — Wikipedia, "Romanization of Russian": https://en.wikipedia.org/wiki/Romanization_of_Russian
