# Vasari corpus — cap6000 (Lesson 10 practice data)

Supplied sample corpus for the DH Ravenna text track (shape A: one `.txt` per text).

- **What:** 11 artist "lives" from Giorgio Vasari, *Le vite de' più eccellenti pittori, scultori e architettori* (1568).
- **Cap:** each life trimmed to ~6,000 words, cut at a sentence boundary; lives already shorter are complete. A sibling folder holds the other cap for comparison in Voyant.
- **Source:** Italian Wikisource, *Le vite* (1568). Per-file source URL, rights and `text_origin` are in `_data/corpus.csv`.
- **Rights:** the 1568 text is public domain; the Wikisource transcription is CC BY-SA 3.0. The pages are SAL 25% (transcription started, not fully proofread), so expect minor transcription artifacts — a live example of `text_origin` = "existing transcription".
- **Use:** drop `corpus/` and `_data/corpus.csv` into a copy of the text template, publish, and open the Corpus page's Voyant link. `wikidata` is pre-filled only for Botticelli (Q5669) as the worked authority example; the rest is the student exercise.
