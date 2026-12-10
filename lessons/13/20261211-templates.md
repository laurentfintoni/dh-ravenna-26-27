---
marp: true
theme: ravenna
transition: pivot
paginate: true
---

<!-- _paginate: false -->
<!-- _footer: Image: Unsplash. <a href="https://unsplash.com/photos/a-handmade-quilt-with-colorful-fabric-scraps-in-geometric-patterns-bekZQ9eKsLo" target="_blank">Source</a>. -->

![bg right](img/photo-1779359767381-24df1dfca5b0.jpg)

# DH & Data Management per i Beni Culturali (2026/2027)

## 13. Working with templates & GitHub

➡️ Mail: [laurent.fintoni2@unibo.it](mailto:laurent.fintoni2@unibo.it)
➡️ ORCID: [0000-0002-8656-4602](https://orcid.org/0000-0002-8656-4602)
➡️ Sito: [laurent.fintoni2](https://www.unibo.it/sitoweb/laurent.fintoni2)

---

<!-- _footer: Robertson, S. (2016). The Differences between Digital Humanities and Digital History. In M. K. Gold & L. F. Klein (Eds.), *Debates in the Digital Humanities 2016*. University of Minnesota Press. https://doi.org/10.5749/9781452963761 Image: The Valley of the Shadow homepage. <a href="https://valley.newamericanhistory.org/" target="_blank">Source</a>. -->

![bg left](img/valley.jpg)

### C'era una volta...

Nel 1993, è stato lanciato l'archivio digitale <a href="https://valley.newamericanhistory.org/" target="_blank">*The Valley of the Shadow*</a>, che raccoglie testi provenienti da due comunità situate su fronti opposti durante la guerra civile americana.

Si trattò di uno dei primi esperimenti in DH, che consentiva agli utenti di scegliere il proprio percorso narrativo, partendo da centinaia di fonti.

Era gratuito, aperto a tutti ed è diventato  un punto di riferimento nel campo della storia.

---

<!-- _footer: Robertson, S. (2016). The Differences between Digital Humanities and Digital History. In M. K. Gold & L. F. Klein (Eds.), *Debates in the Digital Humanities 2016*. University of Minnesota Press. https://doi.org/10.5749/9781452963761 Image: The Valley of the Shadow / NEH. -->

![bg right contain](img/valley_noaddress_v1.jpg )

### C'era una volta...

Nel 2003, hanno pubblicato un articolo sul progetto per *American Historical Review* e, successivamente, un libro premiato.

Eppure, nel 2016 sembrava che solo un altro studioso avesse citato il progetto nella propria ricerca.

Pubblicare qualcosa online lo rende accessibile al pubblico, ma di per sé non amplia né crea un pubblico per quel contenuto. Il pubblico è costituito da coloro per cui si realizza un progetto, non da coloro che riescono a trovarlo.

---

<!-- _class: impact -->

###### Part 1
# using **templates**
## (or why are we doing this)

---

<!-- _footer: Heil, J. (2023). Teaching from the Middle. In B. Croxall & D. K. Jackaki (Eds.), *What We Teach When We Teach DH*. University of Minnesota Press. https://doi.org/10.5749/9781452969558 Image: Unsplash. <a href="https://unsplash.com/photos/abstract-textile-art-with-colorful-geometric-patterns-7eOPwYtK5io" target="_blank">Source</a>. -->

![bg left](img/photo-1779359708197-643987ed6171.jpg)

### Learning by doing

Come abbiamo visto le DH abbracciano molti aspetti diversi: lavorare con i dati; creare siti web; gestire progetti ecc.

Il modo in cui la maggior parte delle persone, me compreso, impara le diverse competenze, tra loro collegate, necessarie per questo tipo di lavoro è attraverso la pratica: _esplorare, sperimentare, testare, sbagliare, correggere, ripetere_.

Non si tratta di trovare il modo giusto, ma un modo sufficientemente valido. Ogni volta che fai qualcosa, migliori un po’.

---

<!-- _footer: Heil, J. (2023). Teaching from the Middle. In B. Croxall & D. K. Jackaki (Eds.), *What We Teach When We Teach DH*. University of Minnesota Press. https://doi.org/10.5749/9781452969558 Image: Unsplash. <a href="https://unsplash.com/photos/a-black-and-white-checkered-quilt-with-different-colors-05D8hOKAP_k" target="_blank">Source</a>. -->

![bg right](img/photo-1701350659645-a87bde57b5fb.jpg)

### Why templates?

Potrebbe sembrare strano che venga chiesto di realizzare un progetto e poi venga fornito un template che fa “gran parte” del lavoro.

Il template è un invito a scoprire come viene realizzato e come funziona un prototipo in modo che voi iniziate a **capire come le macchine gestiscono e usano i dati**.

⚠️ Il template è lì per essere modificato: _copiare elementi; smontare elementi; riparare elementi; imparare cose nuove_.

---

<!-- _footer: Heil, J. (2023). Teaching from the Middle. In B. Croxall & D. K. Jackaki (Eds.), *What We Teach When We Teach DH*. University of Minnesota Press. https://doi.org/10.5749/9781452969558 Image: Unsplash. <a href="https://unsplash.com/photos/a-red-quilt-with-colorful-fan-patterns-and-embroidered-flowers-SFHceUHxFP8" target="_blank">Source</a>. -->

![bg left](img/photo-1779359590634-ddb3c58afdfa.jpg)

### It's ok to not know

Può essere difficile provare qualcosa di nuovo, come gestire dati o modificare un template.

Tutto il materiale che vi ho condiviso serve proprio a fornirvi un supporto per quando non sapete come procedere.

Allo stesso tempo, però, c’è un grande valore nel provare semplicemente a sperimentare qualcosa e vedere cosa succede. Non abbiate paura di commettere errori!

---

<!-- _footer: Image: Unsplash. <a href="https://unsplash.com/photos/a-red-quilt-with-colorful-fan-patterns-and-embroidered-flowers-SFHceUHxFP8" target="_blank">Source</a>. -->

![bg right](img/photo-1702633958572-93544bd15ea8.jpg)

### Documentation is your friend

😔 Il 50% del lavoro di gestione dei dati, e molto spesso del lavoro nelle DH, consiste nel leggere e decifrare della documentazione.

Dovreste avere a disposizione la documentazione per tutto ciò di cui avete bisogno: templates, OpenRefine, GitHub ecc. È il vostro supporto.

⚠️ Remember: le slide teoriche sono un mix di nozioni generali e di elementi che potrebbero servirvi per il vostro progetto. Ho cercato di rendere chiara la distinzione.

---

<!-- _class: impact -->

###### Part 2
# Your **prototype**
## (or a reminder of how it all fits together)

---

### The prototype requirements

Non esiste un unico modo corretto per affrontare questo progetto, ma tutto ciò di cui avete bisogno si sviluppa logicamente secondo un certo ordine.

1. Oggetti da cui estrarre i dati (lezioni 04, 06) e una domanda di ricerca (02);
2. Un modello di dati: un semplice diagramma E/R (06) + tabella di metadati (schema) (05);
3. Una tabella di dati, che segue il modello e rappresenta gli oggetti (05-09);
4. Collegamenti ad almeno un controllo di autorità (07);
5. Un mini DMP + una panoramica delle licenze e dei diritti relativi ai dati (09);
6. Documentazione: un worklog, un file README e una dichiarazione GenAI (03, 04, 14);
7. Descrizione del lavoro nella pagina About del sito web (10-13);
8. Un repository GitHub pubblico con un sito funzionante (03, 09, 13);
9. Un DOI per il vostro progetto (14).

Tutto questo si trova anche nelle <a href="https://github.com/laurentfintoni/dh-ravenna-26-27/blob/main/exam_guidelines.md" target="_blank">linee guida dell’esame</a>.

---

<!-- _class: table-sm -->

### How does it all fit together?

Tutto ciò che avete visto, per ogni percorso:

| | Map | Text | Collection |
|---|---|---|---|
| **fonti dei dati** (04) | oggetti con componente spaziale | corpus (file `.txt`) | vari oggetti (immagini, testo, video, ecc.) |
| **tabella dei dati** (05) | `Chapters.csv` con i vostri dati | `_data/corpus.csv` con i vostri dati | il vostro CSV in `_data/` |
| **modello** (06) | diagramma E/R + tabella dei metadati (schema) | lo stesso | lo stesso |
| **autorità** (07) | Almeno una connessione nella tabella dati | lo stesso | lo stesso |
| **pulizia** (08) | coordinate | preparazione del testo, stopword | `objectid`, date, `format` |
| **diritti** (09) | `rights`, crediti delle immagini | `rights`, crediti del testo | `rights`, crediti degli oggetti |

Queste sono tutte le cose importanti a cui dovete pensare e includere.

💡 Non dimenticare che con OpenRefine potete reconciliare i dati con Wikidata per ottenere automaticamente coordinate, immagini o altri dati nella vostra tabella! (<a href="https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/08/20261127-workshop02.html" target="_blank">lezione 08</a>)

---

<!-- _class: impact -->

###### Part 3
# Working with **GitHub**
## (commit, working in groups, undoing things)

---

<!-- _footer: Image: Unsplash. <a href="https://unsplash.com/photos/intricate-patchwork-quilt-featuring-diverse-embroidered-patterns-and-shapes-4jO2iQDdCdU" target="_blank">Source</a>. -->

![bg left](img/photo-1779359823015-8d53c62cacaf.jpg)

### Install, activate, configure

➡️ <a href="https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/09/20261130-pratica.html" target="_blank">Lezione 09</a> + I file README contengono le istruzioni per l'installazione e l'attivazione di ciascun template (su cui faremo pratica oggi). Per CollectionBuilder i passaggi sono riportati nella documentazione ufficiale (sono gli stessi degli altri due).

➡️ Ricordatevi che ogni template dispone di opzioni di configurazione da modificare per rimuovere i contenuti predefiniti. Potete farlo quando volete. Ciò include elementi quali titolo, autore, slogan, contenuti demo ecc.

---

### GitHub workflow - How to work with GitHub

Ecco un suggerimento su come utilizzare GitHub nel modo più semplice possibile per il progetto. Esistono anche metodi più avanzati per utilizzarlo. Per chi si senti sicuro o ha voglia di sperimentare, si va su la <a href="https://docs.github.com/en" target="_blank">documentazione di GH</a>.

1. Installare il template sul proprio GitHub.
2. Scaricare i file da modificare per il proprio progetto: il CSV del database, `about.md` (+ `index.md` per la traccia di testo).
3. (facoltativo) Scaricare la cartella contenente i file oggetto se si desidera lavorare con file locali.
4. Modificare questi file localmente. Ogni volta che si desidera vedere come appare il risultato, caricarli su GitHub, eseguire il commit e attendere la compilazione.
5. Modificare i file di configurazione e README.md direttamente su GitHub. Se vi sentite sicuro, potete anche scaricarli e modificarli localmente (poi seguite il passaggio 4).
6. Creare/modificare i vostri file (worklog.md, GenAI dichiarazione) localmente e poi caricarli quando sono pronti. Sono destinati solo a GitHub, non al sito web.

---

<!-- _footer: Isasi, J. (2022). Building a Digital Exhibition with CollectionBuilder and the Internet Archive. *Programming Historian*. https://programminghistorian.org/en/lessons/digital-exhibition-collectionbuilder -->

![bg right contain](img/deployments.jpg)

### Every commit starts a build

Il vostro sito è un sito statico generato dal database (e dai file) **ogni volta che si esegue un commit**.

- Ci vogliono un paio di minuti.
- ✅ un segno di spunta verde: la nuova versione è online.
- ❌ una croce rossa: si è verificato un errore, la versione precedente rimane online.

Controllate la scheda **Azioni** o la sezione **Distribuzione** del repository per verificare lo stato della compilazione.

---

<!-- _footer: Wikle, O. M., & Williamson, E. P. (2025). Static Web Methodology as a Sustainable Approach to Digital Humanities Projects. *Code4Lib Journal*, (60). https://journal.code4lib.org/articles/18372 -->

### Which files change or break the site?

⚠️ Il file `.csv` del database se errato può far falire varie elementi del sito. 

⚠️ Errori nei file di configuration fanno fallire il build. Attenti quando fatte edit!

⚠️ Il file README.md e gli altri file Markdown che aggiungiete (worklog, documentazione GenAI) non modificano il contenuto del sito. Sono destinati esclusivamente a GitHub. Non dovrebbe creare errori con il build. 

⚠️ I file nelle cartelle dei dati (`csv/`, `_data/`), le pagine del sito web (`about.md`, `index.md`, `pages/about.md`), i file di configurazione (`Options.csv`, `_config.yml`) e i file nelle cartelle degli oggetti (`media`, `figures`, `objects`) modificano il contenuto del sito. 

---

### Where everything goes

| What | Where |
|---|---|
| README | `README.md` nel repository GitHub: dovete aggiornare quello esistente! |
| Tabella dei dati | Il file CSV del database (visibile sul sito). |
| Descrizione del progetto | La pagina **About**, `about.md` (visibile sul sito). |
| Worklog, documentazione GenAI | File Markdown presenti nel repository. |
| Diagramma E/R | Un'immagine presente nel repository. |
| Tabella dei metadati | Un file `.csv` vostra presente nel repository. |
| Licenza | `LICENSE` nel repository |

---

<!-- _footer: 1/ GitHub. (n.d.). *Inviting collaborators to a personal repository*. GitHub Docs. https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository 2/ Drucker, J., & Albrezzi, F. (2025). *The Digital Humanities Coursebook* (2nd ed.). Routledge. -->

### Working as a group on GitHub

Se lavorate in gruppo, **è sufficiente inviare un unico repository per il vostro progetto**. Questo viene condiviso da tutti i membri del gruppo.

* **Una persona è il proprietario del repository.** L'indirizzo del sito riporta il suo nome utente.
* Il proprietario invita gli altri: **Impostazioni ➡️ Collaboratori ➡️ Aggiungi persone** (nome utente o e-mail). Ogni persona accetta l'invito tramite e-mail.
* Ogni membro ha accesso allo stesso repository e agli stessi file.
* Ogni commit ha il nome del autore, la cronologia mostra **chi ha fatto cosa** (<a href="https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/03/20261113-workshop01.html" target="_blank">lezione 03</a>).
* **Coordinate il vostro lavoro!** Stabilite ruoli e responsabilità per evitare errori.
* **Non lavorate sullo stesso file contemporaneamente** all’interno di GitHub.
* Se lavorate offline (ad esempio sul database), potete collaborare e poi una persona carica il file nel repository.

---

### Undoing things in GitHub

Quando si lavora con GitHub tramite il browser **non esiste un sistema per annullare un commit**. Ciò significa che, se si carica qualcosa di errato, non è possibile annullarlo. Bisogna invece ripetere l'operazione, eseguendola correttamente.

Se avete già familiarità con GitHub o volete imparare a utilizzarlo in modo più professionale, potete scaricare e utilizzare l’<a href="https://github.com/apps/desktop" target="_blank">applicazione GitHub Desktop</a>.

Vi permette di gestire il repository e i suoi file direttamente dal computer. Crea una copia del repository sul computer e vi consente di eseguire commit delle modifiche direttamente dal computer. Vi permette inoltre di <a href="https://docs.github.com/en/desktop/managing-commits/reverting-a-commit-in-github-desktop" target="_blank">ripristinare</a> o <a href="https:// docs.github.com/en/desktop/managing-commits/undoing-a-commit-in-github-desktop" target="_blank">annullare</a> i commit (in modo da poter tornare indietro senza dover ripetere l’operazione).

Il tutto funziona su due termini: **push** (invia le modifiche al repository); **pull** (scarica l’ultima versione dei file presenti nel repository). Si eseguono operazioni di push per inviare le proprie modifiche e di pull per scaricare quelle di qualcun altro.

⚠️ Questa app è facoltativa!

---

<!-- _class: impact -->

###### Part 3
# Telling a **story** with a prototype
## (or why your table is not enough)

---

<!-- _footer: 1/ Drucker, J., & Albrezzi, F. (2025). *The Digital Humanities Coursebook* (2nd ed.). Routledge. 2/ TODO publisher/URL: Drucker, J., Kim, D., Salehian, I., & Bushong, A. (2014). *Introduction to Digital Humanities: Concepts, Methods, and Tutorials for Students and Instructors*. UCLA. -->

### Every interface tells a story

> "An interface presents an argument about the significance of a project and tells a story through the **organization of the materials**." — _Drucker & Albrezzi_ (2025)

* _Testo_: l’interfaccia è costituita dal saggio o dalla narrazione a scorrimento e dalla selezione delle analisi che si decidono di includere. **Un unico approccio alla storia, lineare**.
* _Mappa_: l’interfaccia è la mappa e potete utilizzare i capitoli della storia come strumento narrativo aggiuntivo. **Un unico percorso nella storia, lineare**.
* _Collezione_: potete scegliere quali elementi dell’interfaccia includere (mappa, linea temporale, tag, navigazione) in base agli oggetti. **Molti percorsi nella storia, non lineare.**

---

<!-- _footer: 1/ Drucker, J., & Albrezzi, F. (2025). *The Digital Humanities Coursebook* (2nd ed.). Routledge. 2/ TODO publisher/URL: Drucker, J., Kim, D., Salehian, I., & Bushong, A. (2014). *Introduction to Digital Humanities: Concepts, Methods, and Tutorials for Students and Instructors*. UCLA. -->

### Narration, navigation, orientation

Il vostro prototipo comprende la **navigazione** (dove si trova l’utente all’interno del sito web), la **narrazione** (a che punto della storia si trova) e **l’orientamento** (la struttura complessiva del progetto, la pagina About).

Quattro domande da tenere a mente:
1. Dove **inizia** la storia (capitolo introduttivo, apertura del saggio, pagina iniziale)?
2. In quale **ordine** i visitatori incontrano gli elementi?
3. Come fanno a sapere **dove si trovano**?
4. La storia corrisponde ai dati? La narrazione di una mostra può corrispondere o meno alla narrazione delle informazioni che contiene.

Questi sono spunti su cui riflettere.

---

<!-- _class: impact -->

###### Part 4
# Three templates, **side by side**
## (or where to look when it breaks)

---

<!-- _class: table-sm -->

### Side by side

| | Map | Text | Collection |
|---|---|---|---|
| Data file | `csv/Chapters.csv` | `_data/corpus.csv` | CSV file in `_data/`, impostato in `_config.yml` |
| Oggetti | `media/` o un link nel campo `Media Link` | `figures/` | `objects/` o un link nel campo `filename` |
| Settings | `csv/Options.csv` | `_config.yml` | `_config.yml`, `_data/theme.yml`, config files in `_data` |
| I vostri metadati | visualizzato automaticamente | visualizzato automaticamente | solo se aggiunto in `_data/config-metadata.csv` |
| Nascondere un metadato | iniziare la colonna con `_` | iniziare la colonna con `_` | non includerlo nella file di config |
| Link per metadati | automatico | automatico | `external_link` = `true` in `config-metadata.csv` |
| About page | `about.md` | `about.md` | `pages/about.md` |
| La vostra storia | `csv/Chapters.csv` | `index.md` | `about.md` (overview) |

---

<!-- _footer: Isasi, J. (2022). Building a Digital Exhibition with CollectionBuilder and the Internet Archive. *Programming Historian*. https://programminghistorian.org/en/lessons/digital-exhibition-collectionbuilder -->

### When something goes wrong

1. **Consultare il file README o la documentazione.** I templates di mappa e di testo contengono una tabella intitolata “Se qualcosa va storto”. Per CollectionBuilder, consultare la <a href="https://collectionbuilder.github.io/cb-docs/" target="_blank">documentazione</a> e le slides della <a href="https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/12/20261210-collections.html" target="_blank">lezione 12</a>.
2. **Su GitHub compare un ❌ rosso.** Si deve rifare il build.
3. **Controllare con attenzione i nomi delle colonne.** `objectID` non è `objectid`; `Chapters.csv` non è `chapters.csv`.
4. **File CSV.** Se possibile, usate LibreOffice o Google Sheets, scegliete sempre **valori separati da virgola + UTF-8** per l’esportazione e verificate che GitHub mostri il file come tabella (alcuni dei file di configurazione `.csv` in CollectionBuilder non vengono visualizzati come tabella su GitHub, ma è normale).
5. **Altro.** Usate un motore di ricerca (o un LLM) per trovare una soluzione. Tutto ciò che vi chiedo di fare dovrebbe avere una documentazione esistente e facile da trovare online.

---

<!-- _paginate: false -->

![bg left](img/photo-1779359767381-24df1dfca5b0.jpg)

# DH & Data Management per i Beni Culturali (2026/2027)

## 13. Working with templates & GitHub ✅

### Thank you 🙏🏻
