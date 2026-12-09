# Supplied question source

Format: JSONL, 153 records, one object per line. Original source is retained at `public/data/questions.jsonl`.

Fields observed include `qid`, `exam`, `year`, `paper`, `subject`, `question`, `options`, `solution`, `correct`, `source_concept`, `bucket`, `decision`, `chapter`, `concept`, `concept_source`, `solution_images`, `marks_pos`, `marks_neg`, `type`, `tags`, `confidence`, `n`, `paper_meta`, `held_on`, `shift`, `tier`, `source_subject`.

Adapter maps `qid` to UI `id`, `question` to `stem`, `correct` (1-based string) to `answerIndex` (zero-based), `solution` to explanation, and nested `paper_meta` values to display metadata. Full original source object is preserved under `source`.

Observed coverage: SSC-CGL only; GK only; pre tier only; MCQ only; 2019–2025; 153 records; 125 paper identifiers; 142 records chapter `ancient-indian-history`, 11 `agriculture`. Four options on every supplied record. No dedicated Hindi explanation field. Some optional values are null or absent.
