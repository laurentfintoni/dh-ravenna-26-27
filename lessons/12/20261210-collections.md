---
marp: true
theme: ravenna
transition: pivot
paginate: true
---

<!-- _paginate: false -->
<!-- _footer: Image: CollectionBuilder logo. -->

![bg right contain](img/cb-logo-solid-vgold-transparent.png)

# DH & Data Management per i Beni Culturali (2026/2027)

## 12. Collections and prototyping

➡️ Mail: [laurent.fintoni2@unibo.it](mailto:laurent.fintoni2@unibo.it)
➡️ ORCID: [0000-0002-8656-4602](https://orcid.org/0000-0002-8656-4602)
➡️ Sito: [laurent.fintoni2](https://www.unibo.it/sitoweb/laurent.fintoni2)

---

<!-- _footer: Meller, P. (2008). *Obvious mistakes caused Europeana site failure*. Network World. https://www.networkworld.com/article/794222/lan-wan-obvious-mistakes-caused-europeana-site-failure.html Image: Europeana logo. -->

![bg left contain](img/500px-Europeana_logo_2015_basic.svg.png)

### C'era una volta...

Europeana, la biblioteca digitale dell’Unione europea, è stata lanciata nel novembre 2008 con circa 2 milioni di documenti provenienti da oltre 1.000 istituzioni di tutto il continente.

A poche ore dal lancio, era evidente che qualcosa non funzionava. Il sito era molto lento ed è stato messo fuori servizio.

Il problema? L’Unione europea aveva previsto meno di 3 milioni di visite all’ora. Il sito ha invece ricevuto oltre 10 milioni.

---

<!-- _footer: Meller, P. (2008). *Obvious mistakes caused Europeana site failure*. Network World. https://www.networkworld.com/article/794222/lan-wan-obvious-mistakes-caused-europeana-site-failure.html Image: Europeana redesign 2018 / uc48. <a href="https://uc48.net/work/europeana" target="_blank">Source</a>. -->

![bg right contain](img/europeana-home.png)

### C'era una volta...

La causa del crash è stata una combinazione di scarsa pianificazione e considerazioni economiche: un maggior numero di visite significava maggiori fondi per le infrastrutture.

Il sito è tornato online un mese dopo, con più capacità infrastrutturale.

Mettere collezioni online comporta non solo la gestione dei dati, ma anche decisioni relative all’interfaccia e alle infrastrutture. I prototipi servono, tra l’altro, a testare queste decisioni.

---

<!-- _class: impact -->

###### Part 1
# Collections as **data**
## (or how the humanities made collections computable)

---

<!-- _footer: Padilla, T., Allen, L., Frost, H., Potvin, S., Russey Roke, E., & Varner, S. (2019). Final Report --- Always Already Computational: Collections as Data (Version 1). Zenodo. https://doi.org/10.5281/zenodo.3152935 Image: Unsplash. <a href="https://unsplash.com/photos/a-black-and-white-photo-of-a-group-of-squares-t_l8Em6aK6k" target="_blank">Source</a>. -->

![bg left](img/photo-1704122545404-56107e7e7adf.jpg)

### Collections as data, again

Nella <a href="https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/04/20261116-search-lit.html" target="_blank">lezione 04</a> abbiamo esaminato brevemente *Collections as Data*, un’iniziativa che aiuta le istituzioni culturali a condividere le proprie collezioni per un uso computazionale responsabile.

Mentre le istituzioni si siano concentrate per oltre 20 anni su pratiche digitali (visione, consultazione, lettura in un ambiente digitale), hanno avuto difficoltà a supportare metodi computazionali, ad esempio, l’apprendimento automatico, l’analisi testuale e la visualizzazione dei dati.

---

<!-- _footer: Padilla, T., Allen, L., Frost, H., Potvin, S., Russey Roke, E., & Varner, S. (2019). Final Report --- Always Already Computational: Collections as Data (Version 1). Zenodo. https://doi.org/10.5281/zenodo.3152935 Image: Unsplash. <a href="https://unsplash.com/photos/a-black-and-white-drawing-of-a-cube-TJwTf6rAWx8" target="_blank">Source</a>. -->

![bg right](img/photo-1704122545115-6ea32eea3187.jpg)

### Collections as data, again

Si tratta di un cambiamento a livello di interazione: gli utenti non vogliono più limitarsi a visualizzare un oggetto digitale, ma desiderano interagire con i dati che lo compongono.

La domanda diventa: "Come si presenta una collezione *sotto forma di* dati?", alla quale non esiste una risposta universale.

*Collections as Data* è un quadro di riferimento che offre diverse soluzioni possibili per soddisfare diversi tipi di esigenze.

---

<!-- _footer: Padilla, T., Allen, L., Frost, H., Potvin, S., Russey Roke, E., & Varner, S. (2019). Santa Barbara Statement on Collections as Data --- Always Already Computational: Collections as Data (Version 2). Zenodo. https://doi.org/10.5281/zenodo.3066209 Image: Unsplash. <a href="https://unsplash.com/photos/a-black-and-white-drawing-of-a-cube-TJwTf6rAWx8" target="_blank">Source</a>. -->

![bg left](img/photo-1699304051471-52df18f6718f.jpg)

### The Santa Barbara Statement

Una serie di principi redatti nel 2018 dalla comunità *Collections as Data*. A noi interessa questi principi:

➡️ _Ciò che è progettato per tutti non serve a nessuno_.

➡️ _I dati e i metadati sono preziosi_.

➡️ _È un processo in continua evoluzione senza una versione definitiva_.

Nel 2023 è stata pubblicata una <a href="https://zenodo.org/records/8342171" target="_blank">nuova dichiarazione</a>.

---

<!-- _footer: Drucker, J., & Albrezzi, F. (2025). *The Digital Humanities Coursebook* (2nd ed.). Routledge. Image: Unsplash. <a href="https://unsplash.com/photos/a-black-and-white-drawing-of-a-cube-TJwTf6rAWx8" target="_blank">Source</a>. -->

![bg right](img/photo-1741335661433-22a9cc95ebaa.jpg)

### Two types of management

Esistono due tipi principali di gestione dei dati: la **gestione delle collezioni** (i dati relativi agli oggetti) e la **gestione dei contenuti** (quali dati vengono mostrati, a chi e in che modo).

La gestione dei contenuti consente alle istituzioni di dare un ordine ai dati delle collezioni, una narrazione (<a href="https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/06/20261123-modelling.html" target="_blank">lezione 06</a>).

*Collections as Data* introduce una nuova prospettiva: gli utenti possono creare la propria narrazione attraverso nuove modalità computazionali.

---

<!-- _footer: Image: Unsplash. <a href="https://unsplash.com/photos/a-black-and-white-drawing-of-a-cube-TJwTf6rAWx8" target="_blank">Source</a>. -->

![bg left](img/photo-1746897785251-48e52e82b269.jpg)

### Collections as data, for you

Cosa significa questo per voi? Trasformando la vostra collezione in dati e inserendo tali dati in una tabella, state creando un piccolo esempio di collections as data.

Il vostro sito web è un database combinato con un layer narrativo.

Ogni scelta che fate sulla base di quanto imparato nelle lezioni 05–09 (campi, modello, autorità, pulizia dei dati, diritti) determina il modo in cui la vostra collezione può essere utilizzata come dati.

---

<!-- _footer: Image: Unsplash. <a href="https://unsplash.com/photos/a-drawing-of-an-abstract-design-with-a-sun-in-the-background-1uu4pL5SQAI" target="_blank">Source</a>. -->

![bg right](img/photo-1704122545782-70dfd9964b4d.jpg)

### Collections as data, for you

Il percorso collezioni è più incentrato su questo aspetto perché consente agli utenti di scaricare i dati in diversi formati (**CSV**, **JSON** e **GeoJSON**) e vi permette di presentarli in diversi modi (collezione, mappa, linea temporale, tag).

💡 Il vostro sito web funge da interfaccia per la navigazione e per un uso computazionale responsabile (analisi testuale, visualizzazione dei dati) poiché il vostro database è accessibile al pubblico. Siete voi a decidere cosa inserire per potenziale riuso.

---

<!-- _footer: Image: CollectionBuilder demo / CollectionBuilder -->

![bg left](img/gh-base.jpg)

### CollectionBuilder

Per il percorso collezioni utilizzerete uno strumento chiamato <a href="https://collectionbuilder.github.io/" target="_blank">CollectionBuilder</a>. Include tutto ciò di cui avete bisogno (e anche di più).

CollectionBuilder è un framework open source per la creazione di siti web dedicati a collezioni digitali e mostre, basati sui metadati e realizzati con moderne tecnologie web statiche.

Si ispira ai valori delle istituzioni GLAM ed è progettato per consentire agli utenti (voi) di assumere il pieno controllo di un progetto e condividerlo con il mondo.

---

<!-- _class: impact -->

###### Part 2
# Minimal **computing**
## (or what do we really need to do DH work?)

---

<!-- _footer: del Rio Riande, G., Calarco, G.A., Crow, J., Youdale, R., Schell, P. (2025). Minimal Computing 101. https://hdlab.space/minimalbook/ Image: Unsplash. <a href="https://unsplash.com/photos/a-drawing-of-an-abstract-design-with-a-sun-in-the-background-1uu4pL5SQAI" target="_blank">Source</a>. -->

![bg right](img/photo-1704121113092-6e4e067e7019.jpg)

### What do you really need?

<a href="https://dhq.digitalhumanities.org/vol/16/2/index.html" target="_blank">Minimal computing</a> è un approccio che interroga come creiamo, conserviamo e condividiamo la ricerca digitale utilizzando meno risorse, con maggiore attenzione e autonomia, e adottando pratiche più sostenibili.

💡 Di cosa abbiamo davvero bisogno per svolgere il nostro lavoro?

💡 Quali nuove possibilità si aprono quando riduciamo le dipendenze tecniche, adottiamo standard aperti e progettiamo sistemi trasparenti, resilienti e accessibili?

---

<!-- _footer: del Rio Riande, G., Calarco, G.A., Crow, J., Youdale, R., Schell, P. (2025). Minimal Computing 101. https://hdlab.space/minimalbook/ Image: Unsplash. <a href="https://unsplash.com/photos/abstract-composition-with-geometric-shapes-and-bold-colors-CXL6Nyf5uY8" target="_blank">Source</a>. -->

![bg left](img/photo-1740508905507-3276e3e42c45.jpg)

### Why minimal computing?

Minimal computing fa parte della teoria dietro l'esame del corso.

Si parte da una conoscenza limitata della gestione dei dati e degli strumenti di DH.

Alla luce di ciò che imparerete, cosa potrete realizzare utilizzando templates incentrati sulla semplicità e che richiedono di mettere in pratica alcuni aspetti della vostra information literacy: come trovare informazioni, come modificare file, come creare metadati, come utilizzare GitHub?

---

<!-- _footer: del Rio Riande, G., Calarco, G.A., Crow, J., Youdale, R., Schell, P. (2025). Minimal Computing 101. https://hdlab.space/minimalbook/ Image: Unsplash. <a href="https://unsplash.com/photos/abstract-art-with-black-brown-and-red-shapes-jHulimASSRM" target="_blank">Source</a>. -->

![bg right](img/photo-1743965127211-871dd1d09e12.jpg)

### What is possible?

Ogni percorso segue questo approccio.

Ciò che state costruendo non richiede database relazionale, grafo, server, o login. Si tratta di **siti web statici**. Il database viene utilizzato una sola volta per creare il sito. Un sito web dinamico, al contrario, interroga costantemente i propri database.

Avete invece alcuni file CSV e alcuni file Markdown, oltre naturalmente alla documentazione e a GitHub, per creare un sito web del progetto che rifletta le vostre idee.

---

<!-- _footer: Wikle, O. M., & Williamson, E. P. (2025). Static Web Methodology as a Sustainable Approach to Digital Humanities Projects. *Code4Lib Journal*, (60). https://journal.code4lib.org/articles/18372 Image: Unsplash. <a href="https://unsplash.com/photos/abstract-art-with-blue-and-brown-elements-9HCh9A6k-kI" target="_blank">Source</a>. -->

![bg left](img/photo-1743965127308-fa66216057b0.jpg)

### Built to be left alone

I progetti DH richiedono un grande impegno durante la fase attiva, ma poi di solito si ritrovano con poche o nessuna risorsa per la manutenzione continua.

Di conseguenza, i siti web dei progetti devono poter funzionare correttamente anche se lasciati incustoditi per lunghi periodi di tempo. I siti statici sono la soluzione più adatta a questo scopo.

Altri vantaggi: basso costo (GitHub) e dati già disponibili in formati aperti e pronti per la conservazione (CSV, JSON).

---

<!-- _footer: Image: GitHub Actions, build status. -->

![bg right contain](img/deployments.jpg)

### Files + build

Un sito statico = files + **build**

Nel vostro caso, ogni volta che eseguite un commit su GitHub, viene ricompilato l’intero sito (deployment) in pochi minuti usando il database.

- ✅ segno di spunta verde: la nuova versione è online;
- ❌ croce rossa: si è verificato un errore; la versione precedente rimane online.

Potete seguire e controllare ogni build nelle sezioni **Actions** o **Deployment** del repository.

---

<!-- _class: impact -->

###### Part 3
# Reading the **interface**
## (or why every interface is an argument)

---

<!-- _footer: Image: Unsplash. <a href="https://unsplash.com/photos/abstract-still-life-with-vase-and-geometric-shapes-gJcfeRdfcME" target="_blank">Source</a>. -->

![bg left](img/photo-1728585255403-e0238c7ad764.jpg)

### User interface

Il termine interfaccia è mutuato dal campo del design e si riferisce all'interfaccia utente (UI).

Il concetto comprende le modalità con cui il layout visivo, gli elementi interattivi e i meccanismi di feedback consentono alle persone (gli utenti) di interagire con un oggetto digitale e di utilizzarlo, che si tratti di un sito web, di un'app o di un dispositivo touchscreen.

Nel caso di questo corso, l'interfaccia è quella del vostro prototipo: semplice (testo) o interattiva (mappa, collezioni).

---

<!-- _footer: Whitelaw, M. (2015). Generous Interfaces for Digital Cultural Collections. *Digital Humanities Quarterly*, *9*(1). https://digitalhumanities.org/dhq/vol/9/1/000205/000205.html Image: Unsplash. <a href="https://unsplash.com/photos/a-painting-of-a-geometric-design-with-black-white-red-and-grey-colors-l-e-D4zNV44" target="_blank">Source</a>. -->

![bg right](img/photo-1689192386988-fa54cf321c9c.jpg)

### Search is ungenerous

> "Search is ungenerous: it withholds information, and demands a query." — _Whitelaw_ (2015)

La maggior parte delle UI delle collezioni online inizia con una casella di ricerca. Per utilizzarla, è necessario sapere già cosa contiene la collezione e cosa cercare. È facile da capire, ma spesso troppo limitata.

---

<!-- _footer: Whitelaw, M. (2015). Generous Interfaces for Digital Cultural Collections. *Digital Humanities Quarterly*, *9*(1). https://digitalhumanities.org/dhq/vol/9/1/000205/000205.html Image: Unsplash. <a href="https://unsplash.com/photos/abstract-geometric-shapes-in-warm-earth-tones-149d9GAl7ww" target="_blank">Source</a>. -->

![bg left](img/photo-1751031388417-ee6a246d3e65.jpg)

### Generous interfaces

1. **Mostrare, non chiedere**: una panoramica dell’intera collezione.
2. **Panoramiche e anteprime dettagliate**: una miniatura è un *sostituto* di un elemento; una panoramica un *sostituto* dell’intera collezione.
3. **Esplorare le relazioni**: collegamenti tra gli elementi (stesso autore, stesso luogo, stesso soggetto).
4. **Mantenere l’orientamento**: l’utente sa sempre dove si trova (tramite menu o altri sistemi di UI).

---

<!-- _footer: Whitelaw, M. (2015). Generous Interfaces for Digital Cultural Collections. *Digital Humanities Quarterly*, *9*(1). https://digitalhumanities.org/dhq/vol/9/1/000205/000205.html Image: CollectionBuilder visualizations / CollectionBuilder. -->

![bg right contain](img/image_1.png)

### An overview is an argument

Per le collezioni, è una buona idea offrire all’utente punti di accesso che fungano da domande, piuttosto che da risposte. Se clicco qui, cos’altro posso trovare?

CollectionBuilder, funziona così:

- **Browse** ➡️ anteprime;
- **Timeline** ➡️ un istogramma;
- **Subjects/Locations** ➡️ panoramiche;
- **Map** ➡️ oggetti presentati nello spazio.

Ognuno di essi espone una riflessione sulla collezione.

---

<!-- _footer: Galey, A., & Ruecker, S. (2010). How a Prototype Argues. *Literary and Linguistic Computing*, *25*(4), 405-424. https://doi.org/10.1093/llc/fqq021 Image: Unsplash. <a href="https://unsplash.com/photos/a-painting-of-two-people-standing-next-to-each-other-uCUkLwTrvco" target="_blank">Source</a>. -->

![bg left](img/photo-1701292154845-0a0d35bfd244.jpg)

### How a prototype argues

Un prototipo digitale può incarnare un **argomento**. Dovrebbe essere contestabile, difendibile e sostanziale.

Il vostro prototipo, così come la collezione che scegliete di creare, sostengono la domanda di ricerca: quali oggetti scegliete, come li descrivete, quale percorso scegliete per esporli e cosa tralasciate.

Il vostro progetto è un esempio su piccola scala per aiutarvi a comprendere questi concetti fondamentali della UI.

---

<!-- _footer: 1/ Padilla, T., Allen, L., Frost, H., Potvin, S., Russey Roke, E., & Varner, S. (2019). Santa Barbara Statement on Collections as Data --- Always Already Computational: Collections as Data (Version 2). Zenodo. https://doi.org/10.5281/zenodo.3066209 2/ Drucker, J. (2012). Humanistic Theory and Digital Scholarship. In M. K. Gold (Ed.), *Debates in the Digital Humanities*. University of Minnesota Press. https://doi.org/10.5749/9781452963754 Image: Unsplash. <a href="https://unsplash.com/photos/abstract-painting-with-yellow-face-and-figures-HAIc4bRaR-U" target="_blank">Source</a>. -->

![bg right](img/photo-1735827945002-ccec7a9bae02.jpg)

### Who is it for?

"Collections as data designed for everyone serve no one" (Santa Barbara, principle 4).

Nella <a href="https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/11/20261204-maps.html" target="_blank">lezione 11</a> abbiamo detto che tutte le mappe sono costruzioni. Lo stesso vale per i siti di collezioni!

💡 Quando si lavora a un progetto digitale, una delle prime domande da porsi è: "A chi è rivolto?"

🤔 Pensate a chi potrebbe essere il pubblico del vostro progetto.

---

<!-- _class: impact -->

###### Part 4
# From **table** to site
## (or how CollectionBuilder reads and uses your data)

---

<!-- _class: steps -->

### What we've seen so far

* ➡️ Gli oggetti scelti si trasformano in dati in due modi principali: versioni digitalizzate (immagini, testo, ecc.) e metadati (chi, cosa, dove, quando, ecc.).

* ➡️ Si modella gli oggetti (entità, relazioni, attributi) e i metadati derivati da questo modello (una tabella di metadati che funge da schema).

* ➡️ Partendo da questo modello e da questo schema, si creano i metadati per gli oggetti e li si inseriscono in una tabella (tabella dei dati).

* ➡️ Questa tabella dei dati viene combinata con i requisiti dei templates per creare il database finale, che viene utilizzato per costruire il sito web (prototipo).

* ➡️ Per il percorso testuale, questo database non ha un impatto reale sul sito; ciò che conta è invece il modo in cui i dati sono utilizzati tramite l’analisi testuale. Per il percorso mapping, invece, il database controlla sia la storia che la mappa.

* 🆕 Per il percorso collezione, il database controlla quasi tutto ciò che è presente sul sito.

---

<!-- _footer: Image: Unsplash. <a href="https://unsplash.com/photos/a-drawing-of-an-abstract-design-with-a-sun-in-the-background-1uu4pL5SQAI" target="_blank">Source</a>. -->

![bg left](img/photo-1704121113092-6e4e067e7019.jpg)

### Data + configuration

Ogni percorso permette di controllare alcune impostazioni del sito tramite file di configurazione:
- testo è il più semplice, basta modificare un file Markdown per scegliere lo stile della storia;
- mapping dispone di un file CSV per controllare impostazioni relative agli stili delle mappe;
- collezione offre il maggior numero di opzioni di configurazione, dalla scelta di ciò che viene visualizzato nel menu alle pagine dei singoli elementi.

---

<!-- _footer: Image: Unsplash. <a href="https://unsplash.com/photos/five-stylized-figures-in-colorful-abstract-outfits-gCazvo5BQtg" target="_blank">Source</a>. -->

![bg right](img/photo-1748202621932-8a40dcc8f1d7.jpg)

### CollectionBuilder configuration

CollectionBuilder crea l'intero sito a partire da un unico file CSV nella cartella `_data`.

A differenza degli altri percorsi, **questa tabella dati può avere qualsiasi nome!**

Dovete quindi indicare quale sia questo nome nel file `_config.yml`, dove si può anche modificare il titolo, lo slogan e la descrizione del sito.

Questo è il passaggio più importante: **punta ai dati della vostra collezione**.

---

<!-- _footer: Image: Unsplash. <a href="https://unsplash.com/photos/african-masks-and-patterns-in-grayscale-art-vSt8of9Ox-k" target="_blank">Source</a>. -->

![bg left](img/photo-1734543921841-9e4b14b146c8.jpg)

### CollectionBuilder configuration

Ci sono altri due file di config CSV che si possono modificare, per gestire la navigazione e la visualizzazione dei metadati:

- `_data/config-metadata.csv`: è dove indicate al sito di visualizzare i vostri metadati, ovvero le informazioni che aggiungiete alla tabella dei dati.
- `_data/config-nav.csv`: se non volete che una pagina compaia nel menu, è qui che si rimuove (ad esempio, nessuna mappa se non ci sono coordinate).

---

<!-- _footer: CollectionBuilder. (n.d.). *Metadata (CollectionBuilder-GH)*. CollectionBuilder Docs. https://collectionbuilder.github.io/cb-docs/docs/metadata/gh_metadata/ -->

### Each column feeds a view

Come per il percorso mapping, alcune colonne sono obbligatorie e ciascuna di esse gestisce una parte diversa del sito:

- `objectid`: univoco, in minuscolo, senza spazi né `/`. Diventa l'identificatore dell'elemento per la sua pagina (`item.html?id=objectid`).
- `filename`: un file nella cartella `objects/`, **oppure** un URL completo che punta a un file ospitato altrove.
- `format`: il tipo di file (`image/jpeg`, `application/pdf`). Si basa sullo <a href="https://www.iana.org/assignments/media-types" target="_blank">standard dei tipi di media</a>. Indica a CollectionBuilder di che tipo di elemento si tratta (un’immagine, un video, un testo ecc.) in modo che sappia come visualizzarlo correttamente.
- `date`: viene utilizzato per la visualizzazione della timeline;
- `subject` e `location`: vengono utilizzati per le visualizzazioni dei tag;
- `latitude`, `longitude`: vengono utilizzati per la visualizzazione sulla mappa.

---

<!-- _footer: CollectionBuilder. (n.d.). *Metadata (CollectionBuilder-GH)*. CollectionBuilder Docs. https://collectionbuilder.github.io/cb-docs/docs/metadata/gh_metadata/ Image: Unsplash. <a href="https://unsplash.com/photos/abstract-artwork-with-faces-and-wavy-lines-t-QSwMALxn4" target="_blank">Source</a>. -->

![bg right](img/photo-1748287444030-66474cdf81b2.jpg)

### Dates

Si dovrebbe usare `yyyy-mm-dd`, ma la timeline utilizza solo l’**anno**. I valori incerti (c. 1500) vengono trattati come se fosse 'validi'.

✅ Inserite **un anno** nella colonna `date` (per la timeline) e mantenete la descrizione completa (intervallo, incertezza, circa) in **una colonna separata**, ad esempio `date_range`.

⚠️ Ricordate <a href="https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/07/20261126-lod.html" target="_blank">lezione 07</a>: l’incertezza deve essere documentata.

---

<!-- _footer: Isasi, J. (2022). Building a Digital Exhibition with CollectionBuilder and the Internet Archive. *Programming Historian*. https://doi.org/10.46430/phen0131 Image: Unsplash. <a href="https://unsplash.com/photos/a-drawing-of-three-naked-men-standing-next-to-each-other-LsCoGcbl-mA" target="_blank">Source</a>.. -->

![bg left](img/photo-1699307386805-e250935dab9d.jpg)

### Linking vs hosting

Due modi per includere oggetti:

- **host**: i file sono nella cartella `objects/` del repository;
- **link**: un URL completo nel campo `filename` (video, immagini IIIF, oggetti dell’Internet Archive ecc.).

Il collegamento a file esistenti vi permette di concentrarvi sulla storia, lasciando la gestione a enti esistenti.

⚠️ È comunque necessario verificare i diritti d’uso degli oggetti a cui si rimanda!

---

<!-- _class: impact -->

###### Part 5
# **prototype** collection
## (or what do you need if you choose this track)

---

### Collection track

Come abbiamo visto nella <a href="https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/09/20261130-pratica.html" target="_blank">lezione 09</a>, ogni percorso ha un proprio template, che è ciò che userete per creare il vostro prototipo (un termine sofisticato per indicare un sito web).

Se scegliete il percorso “collezione”, ecco cosa vi serve (e cosa dovete tenere a mente):

- una collezione di circa **15–20 oggetti** (**dati**), organizzata in base alla vostra domanda di ricerca.
    - 💡 Questo è l’unico percorso in cui potete scegliere una varietà di tipi di oggetti, quindi vi consiglio di rifletterci bene e di trovare un modo per sfruttare questa opportunità.
- una **tabella dei dati** (lezioni 05-08). Questa tabella costituisce il vostro database.
    - potete unire la vostra tabella con quella di esempio inclusa nel template, oppure potete semplicemente utilizzare la vostra (ma assicuratevi che contenga tutti i campi richiesti!).
- una **pagina About** che illustri la domanda di ricerca, le scelte e il messaggio che la raccolta intende trasmettere.

E ovviamente tutti gli altri requisiti indicati nelle <a href="https://github.com/laurentfintoni/dh-ravenna-26-27/blob/main/exam_guidelines.md" target="_blank">linee guida</a>.

---

### Using the template

Il percorso collezione utilizza il <a href="https://github.com/CollectionBuilder/collectionbuilder-gh" target="_blank">template CollectionBuilder-GH</a> così com'è. L'installazione è la stessa descritta nella <a href="https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/09/20261130-pratica.html" target="_blank">lezione 09</a>. La <a href="https://collectionbuilder.github.io/cb-docs/" target="_blank">documentazione</a> di CollectionBuilder copre tutto. Ricordatevi che **state utilizzando il template GH (non quello SHEETS o CSV)**.

Alcuni aspetti specifici da tenere a mente:
- il vostro file CSV va inserito nella cartella `_data/`, e il suo nome va specificato nel file `_config.yml` (`metadata: my-file-name`, senza `.csv`).
- le immagini vanno inserite nella cartella `objects/`.
- i vostri metadati vengono visualizzati tramite i diversi file di configurazione presenti in `_data/`.
- La vostra documentazione va inserita in `pages/about.md` (e in `README.md`).

Esamineremo alcuni di questi aspetti oggi e poi di nuovo nelle lezioni 13 e 14.

---

### The metadata

Come il template di mapping, CollectionBuilder richiede alcuni campi di metadati per funzionare.

1. **Obbligatori**: `objectid`, `filename`, `title`, `format`. Inoltre `youtubeid` o `vimeoid`, ma solo per gli elementi video.
2. **Obbligatori per le visualizzazioni**: `latitude` e `longitude` (mappa), `date` (timline), `subject` (tag per argomento), `location` (tag per località).
3. **Facoltativi**: `creator`, `description`, `source`, `identifier`, `type`, `language`, `rights`, `rightsstatement`. Non sono obbligatori, ma è consigliabile utilizzarli. Ad esempio, `creator` viene utilizzato anche nei tag degli argomenti.
4. **Colonne vostre**: consentite, ma visualizzate solo se elencate nel file `config-metadata.csv` e nei file di configurazione (slide successiva).

Come il vostro modello dati, molti di questi campi corrispondono ai termini Dublin Core (<a href="https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/05/20261119-metadata.html" target=“_blank”>lezione 05</a>) e fungono da schema/modello dati per CollectionBuilder (lezione 06).

---

<!-- _footer: Isasi, J. (2022). Building a Digital Exhibition with CollectionBuilder and the Internet Archive. *Programming Historian*. https://programminghistorian.org/en/lessons/digital-exhibition-collectionbuilder -->

### Your own metadata columns

CollectionBuilder vi permette di aggiungere qualsiasi metadato (colonna) ai vostri oggetti.

Ma se volete mostrare questi metadati agli utenti sul sito, dovete indicarlo al sistema tramite i file di configurazione:

- `_data/config-metadata.csv` ➡️ mostra i metadati nella pagina dell’elemento (e imposta se qualcosa deve essere un link cliccabile);
- `_data/config-search.csv` ➡️ i metadati sono ricercabili (opzionale);
- `_data/config-browse.csv` ➡️ mostra i metadati nella pagina Browse (opzionale);
- `_data/theme.yml`, `metadata-export-fields` ➡️ includere i metadati nei download (opzionale).

Tutto questo è spiegato in dettaglio nella documentazione.

---

<!-- _footer: CollectionBuilder. (n.d.). *Metadata (CollectionBuilder-GH)*. CollectionBuilder Docs. https://collectionbuilder.github.io/cb-docs/docs/metadata/gh_metadata/ -->

### Remove the demo

Ogni percorso include contenuti demo che dovrette sostituire. Per CollectionBuilder, ecco a cosa dovete prestare attenzione:

- Impostare `featured-image` nel file `theme.yml` usando un `objectid` di un vostro oggetto per utilizzarlo come featured image.
- Modificare i valori di `title`, `tagline`, `description` e `author` nel file `_config.yml`.
- Riscrivere il file `pages/about.md` con la vostra documentazione.
- Eliminare i file di demo presenti nella cartella `objects/`.

💡 Ogni template include contenuti dimostrativi che aiutano a comprendere il funzionamento del prototipo, ma che forniscono anche esempi di ciò che è necessario fare. This is information literacy!

---

<!-- _footer: Isasi, J. (2022). Building a Digital Exhibition with CollectionBuilder and the Internet Archive. *Programming Historian*. https://programminghistorian.org/en/lessons/digital-exhibition-collectionbuilder -->

### Plan before building

Ecco alcuni aspetti da considerare se scegliete il percorso collezione.

Poiché si tratta di una forma di mostra digitale, dovreste riflettere e definire gli obiettivi, il pubblico potenziale e l’esperienza che desiderate offrire con la vostra mostra.

- Qual è la domanda di ricerca e quale storia raccontano gli oggetti?
- A chi è rivolta?
- Quali tipi di oggetti: immagini singole, elementi multipagina (lettere, libri), scheda senza un file (metadati only), video?
- Di quali visualizzazioni avete bisogno: timeline, mappa, argomenti, luoghi? Quali campi sono necessari per ciascuna di esse?

---

### Some inspiration + help

Il <a href="https://programminghistorian.org/en/lessons/digital-exhibition-collectionbuilder" target="_blank">tutorial di Programming Historian</a> illustra passo dopo passo come realizzare una mostra con CollectionBuilder-GH, utilizzando immagini collegate dall’Internet Archive. La <a href="https://collectionbuilder.github.io/cb-docs/" target="_blank">documentazione di CollectionBuilder</a> contiene <a href="https://collectionbuilder.github.io/cb-docs/ docs/walkthroughs/gh-walkthrough/" target="_blank">guide walkthrough</a> e una <a href="https://collectionbuilder.github.io/cb-docs/docs/metadata/gh_metadata/" target="_blank">guida completa ai metadati</a>.

Nella lezione 02 abbiamo esaminato due esempi di CollectionBuilder:

- <a href="https://jessierichard.github.io/Letters-to-St.Catharines/" target="_blank">Letters to St. Catharines</a>: un progetto studentesco, molto semplice e simile al minimo che vi chiedo di realizzare;
- <a href="https://ukraines-heritage-attacked.leibniz-gwzo.de/" target="_blank">Ukraine's Built Heritage under Attack</a>: una mostra digitale più complessa, che richiede anche una maggiore quantità di dati e un livello più elevato di personalizzazione.

Il sito web CollectionBuilder offre <a href="https://collectionbuilder.github.io/cb-examples/browse.html" target="_blank">molti altri esempi</a> di mostre digitali a cui potete attingere per trarne ispirazione.

---

### How does it all fit together?

Tutto ciò che avete visto, ma applicato a un percorso specifico:

- **fonti dei dati** (Lezione 04) ➡️ i vostri oggetti;
- **tabella dei metadati + tabella dei dati** (Lezione 05) ➡️ il vostro `.csv` per i metadati (schema) + il CSV (database) che va messo in `_data/`;
- **modello dei dati** (Lezione 06) ➡️ la tabella dei metadati come diagramma E/R;
- **collegamento all'autorità** (Lezione 07) ➡️ almeno un campo dei metadati è collegato a un'autorità;
- **pulizia** (Lezione 08) ➡️ `objectid`, `date`, `format`, i valori separati con `;`;
- **diritti** (Lezione 09) ➡️ le colonne `rights` e `rightsstatement`, crediti per tutti gli oggetti.

---

<!-- _paginate: false -->

![bg right contain](img/cb-logo-solid-vgold-transparent.png)

# DH & Data Management per i Beni Culturali (2026/2027)

## 12. Collections and prototyping ✅

### Thank you 🙏🏻
