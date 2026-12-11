# Russian reference notes (sourced)

Facts the other files rely on, with their sources. Where sources disagree, both are given; pick one per title and record it in the style sheet. Items marked *unverified* are common knowledge that no source checked here states.

**Policy: follow the target culture.** Write the Russian a Russian-speaking player expects: grammatical gender and case, the speaker's own forms, the address forms of the setting (ты/вы). Inclusive-language guidance in vendor style guides (rewording to avoid gender, "ответил(-а)" slash forms, neutral "Пользователь {user}") is not adopted as a default; characters keep the gender the original gives them, and player-gender lines get one string per gender.

**Corporate style guides are not the culture.** MS-RU, NF-RU and GPLAY describe Microsoft's, Netflix's and Google's house styles. Real usage can differ: Microsoft avoids ё and recommends gender-neutral restructuring, while Minecraft writes ё throughout and Russian books and games use gendered forms naturally. The default is what speakers actually read and write: games published in Russian, platform UIs, books, player communities, dictionaries and the academic rules (Правила 1956, the 2006 Lopatin handbook). Corporate rules are listed below as such.

## Sources
| Short | Source |
|---|---|
| MS-RU | Microsoft Russian Localization Style Guide — https://download.microsoft.com/download/c/8/a/c8ab1532-a15d-4f94-96c2-9740bc230757/rus-rus-StyleGuide.pdf |
| NF-RU | Netflix Russian Timed Text Style Guide — https://partnerhelp.netflixstudios.com/hc/en-us/articles/215346638 |
| NF-GEN | Netflix Timed Text Style Guide: General Requirements — https://partnerhelp.netflixstudios.com/hc/en-us/articles/215758617 |
| CLDR | Unicode CLDR JSON (ru numbers, delimiters, dates; plurals) — https://github.com/unicode-org/cldr-json |
| CP | Unicode mapping tables CP866, CP1251, 8859-5, APPLE/CYRILLIC, KOI8-R — https://www.unicode.org/Public/MAPPINGS/ |
| RFC1489 | Registration of a Cyrillic Character Set (KOI8-R) — https://www.rfc-editor.org/rfc/rfc1489 |
| WP866 | Wikipedia, "Code page 866" — https://en.wikipedia.org/wiki/Code_page_866 |
| WPYO | Wikipedia (ru), "Ё" — https://ru.wikipedia.org/wiki/Ё |
| WPPER | Wikipedia (ru), "Перенос (типографика)" — https://ru.wikipedia.org/wiki/Перенос_(типографика) |
| WPTR | Wikipedia (ru), "Англо-русская практическая транскрипция" — https://ru.wikipedia.org/wiki/Англо-русская_практическая_транскрипция |
| WPROM | Wikipedia, "Romanization of Russian" — https://en.wikipedia.org/wiki/Romanization_of_Russian |
| WPHP | Wikipedia (ru), "Очки здоровья" — https://ru.wikipedia.org/wiki/Очки_здоровья |
| WPFAR | Wikipedia (ru), "Фаргус Мультимедиа" — https://ru.wikipedia.org/wiki/Фаргус_Мультимедиа |
| MEL | Mel.fm, ordinal endings after digits (2022) — https://mel.fm/gramotnost/kak-pisat/8156927-v-20-y-shkole-20-oy-ili-prosto-20-nuzhny-li-tsifram-bukvennyye-okonchaniya |
| TJ | T-J, capital "Вы" — https://t-j.ru/vy-s-bolshoi-bukvy-hate/ |
| STEAM | Steam client steamui_russian.txt — https://github.com/SteamDatabase/SteamTracking |
| MC | Minecraft Java 1.21.4 ru_ru.json — https://github.com/InventivetalentDev/minecraft-assets |
| WES | Battle for Wesnoth ru.po (community) — https://github.com/wesnoth/wesnoth |
| PS | PlayStation support, ru-ru — https://www.playstation.com/ru-ru/support/subscriptions/ps5-ps-plus-cloud-storage/ |
| KBD | Microsoft, Windows keyboard layouts — https://learn.microsoft.com/globalization/windows-keyboard-layouts |
| GPLAY | Android Developers Blog (2017) — https://android-developers.googleblog.com/2017/08/your-next-growth-market-on-google-play.html |
| ALC | Alconost text-length study, reported by WN — https://wnhub.io/news/analytics/item-2087 |
| IBM | IBM globalization: text expansion — https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_72/nls/rbagstextdatatransdesign.htm |
| DNDSU | dnd.su (fan reference marking official-book material) — https://dnd.su/ |
| HW | Hobby World starter set news (StopGame, 2019) — https://stopgame.ru/newsdata/39463 ; licence ended (Habr, 2021) — https://habr.com/ru/post/597617 |
| GOGFAN | GOG adds Fargus and Zone of Games translations (StopGame, 2016) — https://stopgame.ru/newsdata/27787 |
| HABRH | Habr, Harvester resource analysis (2013) — https://habr.com/ru/articles/184986/ |
| GF | Google Fonts METADATA.pb (licence and subsets) — https://github.com/google/fonts |
| TERM | Terminus Font — https://terminus-font.sourceforge.net/ |

## Letters, ё, case
- 33 letters (66 with capitals). ё is optional in ordinary print: 1956 Rules §10 require it against misreading, for little-known words and in primers; the 2006 rules (§5) add young children's books and allow consistent ё on request; a 2007 ministry letter (АФ-159/03) asks for it in proper names (WPYO).
- NF-RU: ё mandatory for children under 13; for adults only to distinguish words (все/всё, узнаем/узнаём), rare words and names.
- Practice: MC writes ё throughout (825 strings); STEAM mixes (ещё 13, еще 23); PS none; WES uses it. Pick one policy per title.
- Collation: ё sorts together with е (2006 rules, via WPYO). Not alphabetical in cp866/cp1251 byte order (WP866, WPYO).

## Code pages (CP, RFC1489, WP866; positions computed from the tables)
| Code page | А–Я | а–я | Ё / ё | « » — … № |
|---|---|---|---|---|
| CP866 (DOS) | 80–9F | A0–AF, E0–EF | F0 / F1 | only № (FC); keeps all CP437 box drawing |
| cp1251 (Windows) | C0–DF | E0–FF | A8 / B8 | AB BB 97 85 B9 (“ 93, „ 84, NBSP A0) |
| KOI8-R (cp20866) | E0–FF | C0–DF | B3 / A3 | none (box drawing 80–BF) |
| ISO-8859-5 | B0–CF | D0–EF | A1 / F1 | only № (F0) |
| Mac Cyrillic | 80–9F | E0–FE, я DF | DD / DE | C7 C8 D1 C9 DC |
- CP866 descends from the 1984 "alternative code page"; Russian MS-DOS 4.01 (1990) was the first Microsoft release to use it (WP866).
- KOI8-R: lower half is ASCII (RFC1489), partly based on GOST 19768-74. Letters sit in Latin-sound order (а C1, б C2, в D7), so stripping bit 7 leaves readable, case-inverted Latin ("Привет" → "pRIWET").
- Windows LCIDs: ru 0x0019, ru-RU 0x0419. ANSI code page 1251, OEM 866. Keyboards: Russian 00000419 (ЙЦУКЕН), Russian (Typewriter) 00010419, Russian - Mnemonic 00020419 (KBD).

## Address (ты / вы)
- MS-RU: address the user with lowercase "вы". STEAM (137 mid-sentence "вы", 0 "Вы"), MC (27 / 0, imperatives "Нажмите…") and PS also use вы.
- WES capitalizes the courtesy forms mid-sentence ("Ваш лидер", "Вы пытались").
- Capital Вы: optional courtesy to one addressee in letters, documents and (per the Lopatin handbook as cited in TJ) questionnaires; lowercase in fiction. Writers disagree (TJ).
- GPLAY (house style): keep one form; with ты do not assume gender. This skill instead uses per-gender strings when the game knows the gender.

## Grammar in runtime text (MS-RU, CLDR)
- CLDR cardinal plurals: one (1, 21, 31, 101…; not 11), few (2–4, 22–24…; not 12–14), many (0, 5–20, 25–30, 100…), other (fractions). Ordinal category: other only. gettext Plural-Forms nplurals=3 (WES).
- MS-RU options for number placeholders: restructure ("Обнаружено папок: %1"), abbreviate ("осталось %1 дн."), or genitive plural that fits all plural numbers ("не менее %1 секунд"). Never "файл(-а, -ов)". MC uses the same colon pattern ("Уровень чар: %s") but also has bugs such as "Выдано %s уровней".
- MS-RU: move placeholders to where grammar needs them. House style not adopted here: neutral "Пользователь {user} ответил".

## Punctuation and formats (CLDR unless noted)
| Item | Russian |
|---|---|
| Quotes | « » then „ “ (CLDR); MS-RU UI « » with straight quotes inside; NF-RU « » then " " |
| Dashes | em dash with spaces (MS-RU, NF-RU); en dash without spaces in ranges 10–20 (MS-RU); hyphen in compounds without spaces |
| Ellipsis | one … character, no space before (MS-RU, NF-RU) |
| Colon | no capital after it except lists/direct speech; "Note:" → "Примечание." (MS-RU) |
| Numbers | decimal comma; group separator U+00A0: 1 234 567,5; CLDR minimumGroupingDigits 1 (groups 4 digits); NF-RU groups from 10 000 |
| Currency | 1 234,56 ₽ (CLDR, GPLAY); NF-RU allows руб., долл. |
| Percent | CLDR "50 %" (U+00A0); NF-RU "25%", single-digit percentages in words |
| Date | 31.12.2026; long 31 декабря 2026 г. (genitive month, U+202F before г.); months, weekdays lowercase (пн вт ср…) |
| Time | 24-hour HH:mm (CLDR, NF-RU) |
| Ordinals | 1-й, 2-я, 5-го, 2-му (one letter after a vowel sound, two after a consonant); none with dates (1 мая), Roman numerals, or after the noun (таблица 25) (MEL); never break 1-го (WPPER) |
| Acronyms | no periods: ЦРУ, США (NF-RU) |
| Abbreviations | MS-RU list: стр., рис., см., и т. д., и т. п., ч, мин, с, г., мес., нед., дн., КБ, МБ; nothing else arbitrarily |

## Hyphenation (WPPER)
- Never leave or carry a single letter or a vowelless group; never break before ь, ъ, ы, й; keep prefixes and root-initial consonants together (под-бить, по-двиг); do not split capital-letter acronyms or forms like "40%-ный".
- Typography: keep initials with surname, number with unit (1 км), "т. е." together (U+00A0, U+2011).

## Text expansion
- ALC: English→Russian about 9% longer on average (unit not stated). GPLAY: Cyrillic words tend to be longer.
- IBM (space to allow, any language): ≤10 characters +100–200%; 11–20 +80–100%; 21–30 +60–80%; 31–50 +40–60%; 51–70 +31–40%; >70 +30%.

## Subtitles (NF-RU, NF-GEN)
- At most 2 lines of 42 characters (font section says 39); bottom-heavy; do not split "хороший парень". 17 cps adults, 13 children (SDH 20/17); at most 7 s.
- Dual speakers: "- " on each line. Italics for device voices, narration, thoughts, lyrics; not for an off-camera speaker in the scene. Numbers 1–10 in words, 11+ digits; 24-hour time; metric.

## Names and transliteration
- English names: practical transcription (WPTR, after Ermolovich 2001/2009, Gilyarevsky–Starostin, Rybakin): Lee → Ли, Turner → Тернер, Clay → Клей, Wood → Вуд, Whitefield → Уайтфилд; doubled consonants kept. NF-RU: transliterate names, keep traditional forms of historical names, translate nicknames only when the meaning matters.
- Reverse direction: GOST 7.79-2000 = ISO 9 (reversible, diacritics); BGN/PCGN for English readers (zh, kh, ts, ch, sh, shch, y, yu, ya); passports use ICAO Doc 9303 since 2013 (й → i, ю → iu, я → ia, ъ → ie) (WPROM).

## Game terms
| English | Russian | Source |
|---|---|---|
| Settings / Options | Настройки (MC also Параметры) | STEAM, MC, WES |
| Continue | Продолжить | STEAM, MC, WES |
| Save Game / Load Game | Сохранить игру / Загрузить игру | WES |
| Quit / Quit Game | Выйти / Выйти из игры (Steam: Выход) | WES, MC, STEAM |
| Back / Cancel / Done | Назад / Отмена / Готово | MC, WES |
| Loading… / Saving | Загрузка... / Сохранение мира | WES, MC |
| Controls | Управление | MC |
| Difficulty: Easy / Normal / Hard | Сложность: Лёгкая / Нормальная / Сложная (fem. agreeing with сложность; WES masc.) | MC, WES |
| Inventory | Инвентарь | STEAM, MC |
| Achievements | Достижения | STEAM, MC, WES |
| Screenshots / Controller / Delete | Скриншоты / Контроллер / Удалить | STEAM, MC, PS |
| Experience level / Max Health | Уровень опыта / Максимальное здоровье | MC |
| Armor / Damage / Attack | Броня / Урон / Атака, Атаковать | MC, WES |
| Victory / Defeat / You Died! | Победа / Поражение / Вы умерли! | MC, WES |
| HP / XP / Lvl | ЗД / ОП / Ур (Wesnoth's own choice) | WES |
| Hit points | очки здоровья, очки жизни; abbreviated ОЗ or ПЗ | WPHP |

**D&D 5e:** Hobby World published the Russian starter set in 2019; the licence was reported withdrawn in December 2021 (HW). Terms as shown on DNDSU: Хиты, Класс Доспеха, Скорость, Бонус мастерства, Опасность (challenge); Сил Лов Тел Инт Мдр Хар; classes Варвар, Бард, Жрец, Друид, Воин, Монах, Паладин, Следопыт, Плут, Чародей, Колдун, Волшебник, Изобретатель; races Дварф, Эльф, Полурослик, Человек, Драконорождённый, Гном, Полуэльф, Полуорк, Тифлинг.

## Fan and unlicensed localization history (neutral)
- Unlicensed localizers such as Fargus (1996–2005) and 7 Wolf released translated games; early Fargus work set a quality benchmark, later rushed and machine translations also circulated (WPFAR). GOG later shipped some Fargus translations with publisher permission and partnered with the fan portal Zone of Games (GOGFAN).
- Technique seen in community write-ups: redraw the font's spare glyphs as Cyrillic at cp1251 codes and re-encode text files in cp1251 (HABRH).

## Fonts with Cyrillic (GF, TERM)
OFL with Cyrillic: PT Sans/Serif/Mono, Noto Sans, Fira Sans, IBM Plex, Roboto, Rubik; pixel: Press Start 2P, Pixelify Sans, Tiny5, Terminus (bitmap 6x12–16x32). Silkscreen and VT323 lack Cyrillic.

## Not yet confirmed by a source checked here
Новая игра (New Game), Задание/Квест, Навык/Умение, Экипировать/Надеть, Мана/ОМ; "к" for dice (1к10) and спасбросок in the official Hobby World books; ё key position (left of 1) and № on Shift+3 of the Russian layout; Milchin's rule not to group four-digit numbers in running text; that most Russian-published games address the player with вы in UI and ты/вы per relationship in dialogue; the grammar rule that polite вы takes plural verbs and short adjectives but gendered full adjectives (вы правы / вы такая добрая).
