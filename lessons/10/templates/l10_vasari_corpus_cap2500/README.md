# Vasari corpus — small (2,500 words per text) (Lesson 10 practice data)

This is an example corpus of 11 texts, with each text capped at 2,500 words. 

Source: Giorgio Vasari, _Le vite de' più eccellenti pittori, scultori e architettori (1568)_, [Wikisource](https://it.wikisource.org/wiki/Le_vite_de%27_pi%C3%B9_eccellenti_pittori,_scultori_e_architettori_(1568)).

- **What:** 11 chapters from the book. 
- **Cap:** each file is trimmed to ~2,500 words, cut at a sentence boundary; files shorter than 2,500 are complete. A sibling folder holds a higher cap for comparison in Voyant.
- **Source:** Italian Wikisource. Per-file source URL, rights and `text_origin` are in `_data/corpus.csv`.
- **Rights:** the 1568 text is public domain; the Wikisource transcription is CC BY-SA 3.0. The pages are SAL 25% (transcription started, not fully proofread), so expect minor transcription artifacts.
- **Use:** drop `corpus/` and `_data/corpus.csv` into a copy of the text template, publish. 

### Open the corpus in Voyant

- [Open the 11 text files in Voyant](https://voyant-tools.org/?input=https%3A%2F%2Flaurentfintoni.github.io%2Fdh-ravenna-26-27%2Flessons%2F10%2Ftemplates%2Fl10_vasari_corpus_cap2500%2Fcorpus%2F01_botticelli.txt&input=https%3A%2F%2Flaurentfintoni.github.io%2Fdh-ravenna-26-27%2Flessons%2F10%2Ftemplates%2Fl10_vasari_corpus_cap2500%2Fcorpus%2F02_leonardo.txt&input=https%3A%2F%2Flaurentfintoni.github.io%2Fdh-ravenna-26-27%2Flessons%2F10%2Ftemplates%2Fl10_vasari_corpus_cap2500%2Fcorpus%2F03_bellini.txt&input=https%3A%2F%2Flaurentfintoni.github.io%2Fdh-ravenna-26-27%2Flessons%2F10%2Ftemplates%2Fl10_vasari_corpus_cap2500%2Fcorpus%2F04_raffaello.txt&input=https%3A%2F%2Flaurentfintoni.github.io%2Fdh-ravenna-26-27%2Flessons%2F10%2Ftemplates%2Fl10_vasari_corpus_cap2500%2Fcorpus%2F05_michelangelo.txt&input=https%3A%2F%2Flaurentfintoni.github.io%2Fdh-ravenna-26-27%2Flessons%2F10%2Ftemplates%2Fl10_vasari_corpus_cap2500%2Fcorpus%2F06_giotto.txt&input=https%3A%2F%2Flaurentfintoni.github.io%2Fdh-ravenna-26-27%2Flessons%2F10%2Ftemplates%2Fl10_vasari_corpus_cap2500%2Fcorpus%2F07_masaccio.txt&input=https%3A%2F%2Flaurentfintoni.github.io%2Fdh-ravenna-26-27%2Flessons%2F10%2Ftemplates%2Fl10_vasari_corpus_cap2500%2Fcorpus%2F08_mantegna.txt&input=https%3A%2F%2Flaurentfintoni.github.io%2Fdh-ravenna-26-27%2Flessons%2F10%2Ftemplates%2Fl10_vasari_corpus_cap2500%2Fcorpus%2F09_donatello.txt&input=https%3A%2F%2Flaurentfintoni.github.io%2Fdh-ravenna-26-27%2Flessons%2F10%2Ftemplates%2Fl10_vasari_corpus_cap2500%2Fcorpus%2F10_tiziano.txt&input=https%3A%2F%2Flaurentfintoni.github.io%2Fdh-ravenna-26-27%2Flessons%2F10%2Ftemplates%2Fl10_vasari_corpus_cap2500%2Fcorpus%2F11_piero_francesca.txt): one document per file in the `corpus` folder.

This links uses the files in the teaching GitHub repository. When you add files to your template, the link that is created will be using your files. 

## GenAI disclosure

This corpus was generated with Claude Code (Opus 5.5), which extrated the text from each URL, capped it, and created the text files. This was done with a local temp script. The corpus and documentation has been manually reviewed and edited. 
