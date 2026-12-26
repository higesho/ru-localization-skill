# Bilingual review (meaning check after translation)

Cases cited in parentheses come from Japanese localization work; the lessons carry over to Russian.

**Before release, compare the translation with the source line by line.** Format checks (length, encoding, tokens, untranslated text, glossary application) find no meaning errors at all. A title shipped without this step had to be fully re-reviewed after players reported errors (Spiderweb Software RPGs).

Error rates found by review (a title of ~18,000 sentences):
- Body text: ~1.2%
- Per-character notes (character sheet): ~4.5%

One error in the character sheet or glossary spreads to many lines and names, so fix those before the body text.

## Sources of errors (cut them off at translation time)

### Character sheet
- **Notes written by the first agent and inherited by later ones spread errors.** With parallel chunks, the first agent guesses the character from a name and a few lines without the introduction; later agents conform, and the error runs through the whole game.
  - Example: an innkeeper woman became a "haughty scholar"; a fortress's chief administrator became a "timid young apprentice", and that voice entered dozens of lines.
  - In Russian the damage is larger: a wrong gender changes every past-tense verb and short adjective the character says about themself (я пришёл / пришла, готов / готова, рад / рада), and a wrong ты/вы changes every verb, possessive and imperative toward the player.
- **Build the sheet before translating, from evidence, with a stronger model.** Decide from:
  1. The introduction: the narration at first appearance ("A tall, matronly woman ...").
  2. Counts of he / she pronouns in narration.
  3. All of the character's lines (at least the original manner: polite or coarse, broken speech).
- **Record per character:** gender (write "unknown" explicitly), how they address the player (ты / вы) and whether it changes, how the player addresses them, own formality, quirks. No gendered self-agreement and no coarse slang or archaic forms for a character without evidence.
- **Do not group characters by English name alone.** Use "file (town) + name"; different people share names.
  - Examples: mayors of different towns, multiple ghosts or statues, a merchant and a mayor with one name.
  - One speaker code may be shared by many townsfolk. Split the code by file or town where possible; otherwise write for the speakers who actually use the line and list the exceptions for hand fixes.

### Glossary and names
- **Decide short words from kind, definition source and usage.** A name plus one example is not enough.
  - Examples: general-goods Plate translated as "латы" (should be тарелка), general-goods Scales as "чешуя" (весы), Divine Host as "хозяин" or "хост" (воинство).
  - Comments in item definitions ("crap items", "junk") and presence in ability lists are clues.
- **Do not fix homographs to one glossary translation** (Ward = rank title vs magical ward; Bolts = болты vs молнии). Translate each name-field entry separately.
- **Record the gender, animacy and case forms of every glossary noun** (секира f., inanimate; волк m., animate: волка, волку, волком, о волке). Templates and reviewers rely on them.
- **Shortening a name to fit a limit is fine; replacing it with another word or cutting letters into a different name is not.**
  - Not allowed: Drake → "Дракон"; Glantris → "Глатрис".
  - Always keep personal names; shorten the title ("Trinket Mage Pryss" → "Маг Присс" is fine; "Маг безделушек" loses the name). The sheet decides маг / волшебница and the agreement that follows.

## Procedure

```
1 make review jobs (character sheet -> glossary -> body text)
2 review sheet/glossary jobs in parallel -> human checks and applies -> push terms into body text
3 rebuild body jobs (to carry the fixed sheet/glossary) -> review in parallel
4 human checks (read every meaning-type fix) -> apply -> format checks + lints -> build -> release
```

### 1. Make jobs
Three kinds; one job = 1,000–2,000 lines (~400 units).

- **Character-sheet job:** per character:
  - current notes
  - English introduction
  - he-type / she-type counts in narration
  - number of lines and sample translations (RU examples), including the address form and self-agreement actually used
- **Glossary job:** per term:
  - English, current translation, gender, animacy, case forms used
  - kind (person, monster, item, ability, quest name, in-text term)
  - length limit and abbreviation, if any
  - definition notes (comments in definition files)
  - usage examples
- **Body job:** in dialogue order.
  - At the top: the sheet entries for characters in that range and the glossary table.
  - Each unit: `@key [kind] {speaker}` with EN / RU, the length limit, and a hint whether it is a fragment displayed joined to its neighbors (runtime-assembled, %s with unknown case or gender).
  - Identical source + identical translation listed once; a fix applies to all.
  - Add mechanical suspicions as `Note:` lines (see the lint lists below). Tell the reviewer to check each one and fix only real errors.

### 2–3. Parallel review
- Reviewers are a stronger model (Sonnet class). Do not have the light model review its own output.
- Run about 15 in parallel; start the next as each finishes.
- Reviewers return only the fixed units as JSON.
  - Shape: `{"key", "type", "why", "ru"}`
  - `type`: meaning / omission / addition / register / speaker / term / fragment / agreement / case / plural
  - `ru`: the full text of the fixed unit
- Check returned JSON with a script: key exists, token rules, length limit, delimiter count, leading/trailing whitespace, mixed-script words, ё and quote policy.

### 4. Human check and apply
- **meaning / omission / addition / speaker / fragment: read all, with source, old and new side by side.**
- register / term / agreement / case / plural: read the list of reasons (why), open the source only for doubtful ones.
- Rejected fixes go to a reject list; hand rewrites to a manual list that beats reviewer output. Log what was applied; back up first.
- **If the glossary overrides body text, fix the glossary entry too.** Glossary-locked strings (quest names etc.) revert otherwise.
- After applying, redo format checks, lints, term propagation (all case forms) and the build.
- State in the release notes that the text was checked against the source, and the main error types.

## Mechanical flags for Russian (`Note:` lines and post-checks)
- **Mixed scripts:** a word containing both Cyrillic and Latin letters (`[А-Яа-яЁё][A-Za-z]|[A-Za-z][А-Яа-яЁё]`), usually a Latin look-alike (a, e, o, p, c, x, y, A, B, E, K, M, H, O, P, C, T, X). Skip tokens and tags.
- **Ukrainian or Belarusian drift:** і ї є ґ ў, and words such as та (as "and"), що, як, це, але, дуже, будь ласка.
- **Gender vs sheet:** a female speaker's first-person past tense or short adjective in the masculine (я был, я пришёл, я сделал, я готов, я рад, я должен, я уверен) or the reverse (я была, готова, рада, должна); player-directed lines with gender where the engine has no gender token.
- **ты/вы mixing in one speaker's lines toward the same listener:** ты-forms (ты, тебя, тебе, твой, -ешь/-ишь verbs, imperatives without -те) next to вы-forms (вы, вас, вам, ваш, -ете/-ите, imperatives in -те). Also "вы был/была" (should be вы были). Capital Вы mid-sentence where the style sheet chose lowercase, or the reverse.
- **Numbers and plurals:** a digit or %d followed by a noun: flag 1/21/31 + genitive plural, 2–4 + nominative plural, 5–20 + anything but the genitive plural, 11–14 with "one/few" forms; "(-а, -ов)" and "(-ла)" slash forms.
- **Placeholders in an oblique position:** %s after a preposition or a verb that governs a case (в %s, с %s, к %s, убил %s, нет %s) when the inserted table is nominative-only; a gendered participle or past tense right after %s (%s убит).
- **False-friend pairs** (EN word → RU word in the same unit): accurate/аккуратн-, artist/артист, magazine/магазин, family/фамили-, decade/декад-, sympathetic/симпатичн-, actual/актуальн-, fabric/фабрик-.
- **Punctuation and style:** straight quotes or English “ ” where the sheet chose « », a hyphen surrounded by spaces (should be —), three dots instead of …, English Title Case in item names (two or more capitalized Russian words that are not names), a capital after a colon.
- **ё policy:** if consistent ё was chosen, flag common words written with е (её→ее, ещё→еще, всё→все where the context says "everything", идёт, пришёл); if selective, flag only the ambiguous pairs.
- **Length and abbreviations:** the same abbreviation for the same term everywhere (Ур., not Ур and Уров.); counts of each spelling variant of a name or term, across case forms.

## What to put in the reviewer instructions
- The goal is fixing errors, not polishing wording to taste. When unsure, do not submit.
- No skimming. Read 250 lines at a time to the end; for each unit map every EN clause, subject, object, negation and number to RU.
- Errors to catch:
  - **Polysemy and syntax misreadings.** "Haste is requested" (hurry, please) → "Запрашивается Ускорение" (spell name); "So I gathered" (so it seems) → "Так что я собрал"; "more than one space" (two or more squares) → "больше одного пробела".
  - **Subject/object reversal.** "You know what I know", "If I were you". Russian free word order hides it: check who acts by the case endings, not by position.
  - **Negation, wish and certainty confused.** "I hope ..." → "должно быть ..."; "You can't return" → "Тебе не нужно возвращаться".
  - **Literal idioms.** "as far as I can throw one"; "rolls her eyes" → "катает глаза" (закатывает глаза).
  - **Onomatopoeia misread.** "Hawk! Ptooo!" (hawking and spitting) → "Ястреб!".
  - **False friends**, and **"it" given the English gender** instead of the Russian noun's (секира → она).
  - **Omitted sentences and additions** not in the source.
  - **Speaker swaps:** player-side lines translated as NPC lines.
  - **Wrong case or agreement** with inserted names and numbers.
- Register: the sheet is the authority, narration's he/she overrides it. Party lines follow the player character's gender through a gender token (add one in the patch if the engine lacks it). Narration does not address the party in a register that contradicts the style sheet.
- Before applying a sheet entry to a same-named character, confirm identity from the introduction or location.
- Respect length limits and token rules. When fixing register, fix every pronoun, verb form, imperative and possessive in the line (ты знаешь / твой / иди ↔ вы знаете / ваш / идите).
- Do not "fix" the style sheet's choices (ё policy, quote style, HP vs ОЗ, lowercase вы).
- Final reply: count, breakdown by type, keys of the 3 most serious fixes only (no full text).

## Fixes not to apply
- Register fixes applied to a different character with the same name (giving a young female ghost another ghost's archaic speech).
- Names over the length limit; fixes that cut letters from a name or replace part of it with another word.
- Fixing a homograph general word to one glossary translation.
- Changing the spelling of only some entries so they no longer match the rest (if some entries cannot be fixed within limits, keep them all consistent).
- With English-keyed lookup, rewording a one-word shared fragment (verb "break" in DidX, standalone "more"/"less") for one context; every other use of that English changes too. Same for putting a fragment inserted at run time into one case or gender.
- Rewriting a line shared by both player-gender paths into one gender.
- Conforming to general words in an auto-built bilingual table (capitalized ordinary words: Great, Around, A rope). Build those tables only from proper-noun-like terms: multi-word, all-capitalized entries.
- Conforming to bilingual tables that disagree with each other (Freehold vs Yd Freehold translated differently). Count which form dominates the current text, pick one, unify via manual.json (Caves of Qud).
- Rewording into neutral or slash forms to avoid gender ("ответил(-а)", "Пользователь %s"). Where English leaves gender or relation open (cousin, friend, sibling, singular they), decide in Russian, record it in the sheet, and rewrite the line by hand.
- Reviewer Russian that reads unnaturally or as a calque of the English.

## Making sure the review is complete and lands in the right rows
- **Write the reading range as numbers in the request.** "Read to the end" is not enough: 3 of 44 reviewers stopped after about 500 of 1,650 lines and reported the job as done (Queen's Wish). Count the lines first and write, for example: `The file has 1782 lines: read it with offsets 1, 251, 501, ... (limit 250 each) until line 1782 and review every unit; stopping early is not acceptable.`
- **Require the last line number read in the reply**, and compare it and the number of tool calls with the file length. If it falls short, run the job again from the start.
- **Check that fixes did not shift to a neighbouring row.** After applying, compare each new text with the old text of the rows within 4 lines; high similarity to a neighbour means a shift. This was found in released patches (Geneforge 2 and 3). Tell reviewers to look for it as well.
- **Characters whose lines need a different voice get their own job.** Body jobs fix only part of a broken or dialect voice. Collect all lines of that character and review them together (Jagged Alliance).
- **Review what was added later.** For DLC or a new version, extract the pairs that were not in the earlier review and review only those (Caves of Qud).
- **Search term variants from the game's own name lists**, lower-case item names included. Capitalized words alone miss many. Run a separate term job for the units that contain variants, and tell reviewers which words are also used in a general sense.
- **If following the term table gives an unnatural sentence, suspect the table.**
- **Placeholders that the game fills with source text**: rewrite the sentence without them and record it as a manual fix, even if the token check complains.
- **Do not split sentences at key markers** into choice parts; the pieces end up in other sentences.
- **Check subtitle fixes against the sound.** A reviewer can be misled by an error in the transcription.
- **Same name, different person**: a name mentioned in dialogue may be the nickname of someone else (Jagged Alliance 2).
