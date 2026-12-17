# Content editing guide

This guide maps the app's editable content to its source files. The current app is a single-page app in [index.html](./index.html), with curriculum data in the six CSV files under [data/](./data/).

## What is in the CSV files

| File | Content you can edit |
|---|---|
| [data/chapters.csv](./data/chapters.csv) | Chapter tab and title text (`tab`, `title`, `kicker`), topic, background and character image paths (`bg`, `npc_src`), character/guide labels, linked treat (`treat_id`), scene description (`scene_painting`), chapter fun fact (`fun_fact`), and story beats (`story_beats`, with beats separated by `|`). |
| [data/vocab.csv](./data/vocab.csv) | Vocabulary chapter/topic, Chinese (`zh`), pinyin (`py`), English (`en`), and the word's story or memory note (`story`). |
| [data/grammar.csv](./data/grammar.csv) | Lesson titles, grammar sections and points, function, structure, question/negation notes, and examples. |
| [data/exercises.csv](./data/exercises.csv) | Exercise chapter and skill, type, instructions, prompts, answer choices, correct answer, pinyin/English, and explanation. |
| [data/temple_scrolls.csv](./data/temple_scrolls.csv) | Chapter scroll titles, proverbs, translations, Dragon of Wisdom text (`ooguay_dragon_wisdom`), and cultural facts. |
| [data/treats.csv](./data/treats.csv) | Treat names in Chinese/pinyin/English, history or fun fact, and travel buff. The treat image is not in this CSV; see below. |
| [data/cultural_content.csv](./data/cultural_content.csv) | Standalone Tea Ceremony history and Architecture, Pharmacy, and Temple cultural passages. `placement` selects where each row appears (`tea`, `architecture`, `pharmacy`, or `temple`); edit `title`, `body`, and `extra` for the displayed text. `source` is an optional reference field. |

The existing column headers are the ones the app reads. Check the first row of the relevant CSV before editing; an older document named `Overview - data structure.docx` describes some different column names and should not be used as the current schema.

## Content that is not in a CSV

| Content | Where it lives | Notes |
|---|---|---|
| Tea Ceremony section's introductory text | `index.html`, in the Home/Tea section | This explains how the study-guest feature works; it is interface guidance, not cultural history. The Tea Ceremony history itself is in `data/cultural_content.csv`. |
| Interface labels, button names, instructions, and many feedback messages | `index.html` | These are app interface text, not curriculum rows. Changing them means editing HTML or JavaScript. |
| Built-in fallback exercises and default grammar review text | `index.html` | Used when CSV data is missing or a chapter has no exercise for a particular activity. A fallback can therefore still appear even after editing a CSV. |
| Companion/profile cards (names, critters, and portraits) | `index.html` | Adding a profile is not just a content edit: profile identity is also used to select saved progress. |
| Chapter and treat image fallback mappings | `index.html` | Chapter backgrounds and character image paths can also be supplied by `chapters.csv` (`bg`, `npc_src`). Treat images are mapped by treat ID in the code; `treats.csv` currently has no image column. |
| Image and sound files | `images/` and `audio/` | The files themselves are assets, not CSV data. Their paths are referenced by the HTML, CSS, or code. Keep filenames and paths consistent. |
| Layout, colours, fonts, and other visual styling | `index.html` | Defined in the page's CSS. |
| Practice rules and other app behaviour | `index.html` | For example, how answers are checked, how exercises are selected, and when rewards appear. These require code changes, not CSV edits. |

## Saved separately from the site's content

Player progress, studied/mastered status, completed chapters, personal vocabulary, and tagged notes are saved per profile in browser storage and synced through Supabase. They are not written into the curriculum CSVs. Editing a CSV changes the shared learning material; it does not edit a player's saved notes or progress.

## A few safe-editing tips

- Keep the existing CSV filenames and column headers unchanged.
- Keep each row's `id` stable; chapter and treat links rely on IDs and chapter labels.
- Save CSVs as UTF-8 so Chinese characters and pinyin tone marks are preserved.
- Put double quotes around a cell containing commas, and double any quotation marks inside that cell.
- In `story_beats`, a vertical bar (`|`) separates beats. Avoid using `|` inside a beat unless you want it split.
- If an image path is changed, confirm the file exists at that path and that the filename's spelling and capitalization match.
- Make a copy of a CSV before a large edit so it is easy to restore.

The `placement` values in `data/cultural_content.csv` are used by the app to choose the right display area. Keep those values unchanged unless the code is updated to use a new placement.
