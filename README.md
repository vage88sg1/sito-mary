# Sito Dott.ssa Maria Grazia Grosso

Sito vetrina (one-page) per la **Dott.ssa Maria Grazia Grosso** — Psichiatra e Psicoterapeuta a Belvedere Marittimo e Scalea (CS).

Sito statico: un singolo file [`index.html`](index.html) con CSS inline e i loghi in [`assets/logo/`](assets/logo). Nessuna build, nessuna dipendenza.

I loghi visibili sul sito e la favicon usano SVG con le scritte convertite in tracciati, nelle varianti per tema chiaro e scuro. Le copie in `assets/logo/` conservano gli spazi e le dimensioni del layout; gli originali vettoriali per la grafica sono in `assets/logo/vettoriali/`. I PNG restano disponibili per l’icona Apple, l’anteprima social e la favicon di riserva.

## Pubblicazione

Il sito è ospitato su GitHub Pages dal ramo `main`, con dominio `dottoressamggrosso.it` registrato su Host.it. Il file `CNAME` mantiene il collegamento al dominio; `www` punta a `vage88sg1.github.io` e viene reindirizzato al dominio principale. Dal 4 novembre 2026 l’indicizzazione è abilitata: entrambe le pagine usano `index, follow`, URL canonici HTTPS e sono elencate in `sitemap.xml`, segnalata anche in `robots.txt`.

## Anteprima in locale

```bash
python3 -m http.server 4521
# poi apri http://localhost:4521
```

## Stack

- HTML + CSS (inline), zero framework
- Font: Cormorant Garamond + Mulish, ospitati in `assets/fonts/`
- Palette ottanio: `#356b77` / `#5f9aaa`

## Contenuti e finalizzazione

I contenuti sono stati aggiornati sulla base delle risposte della dottoressa al questionario del 24 ottobre 2026. Il sito consente l’indicizzazione da parte dei motori di ricerca.

Dati professionali confermati: P.IVA `02586370500`, Ordine dei Medici di Pisa n. `07118`. Email definitiva: `dottoressamg.grosso@gmail.com`. Il sito mostra le durate delle visite. Le tariffe si aggiornano in Appuntoo.

Restano da confermare:

- Stato di conseguimento dei master: sono riportati come percorsi formativi; gli anni non sono pubblicati, come richiesto dall’utente.
- Profilo **Appuntoo**: quello collegato è temporaneamente disattivato e contiene ancora `/pisa`. Verificare sede, prestazioni e tariffe prima di riattivarlo; non ricostruire un nuovo URL per ipotesi.

La pagina **Privacy** riguarda esclusivamente navigazione e funzionamento del sito (hosting, tema, mappa e apertura dei servizi esterni). Prenotazioni, comunicazioni con lo studio e attività clinica saranno disciplinate da un'informativa separata, come indicato dall'utente. Appuntoo è considerato già verificato.

La sezione "Chi sono" presenta biografia e formazione affiancate su desktop e in sequenza su mobile, senza riquadro fotografico. Le due mappe OpenStreetMap in `assets/mappe/` sono immagini locali con attribuzione e link a Google Maps. La visualizzazione delle mappe non carica iframe, cookie o risorse da servizi esterni. Google Maps, OpenStreetMap e WhatsApp si aprono soltanto su richiesta tramite link esterni.

Lo sfondo iniziale usa l’illustrazione approvata dei neuroni stilizzati (`assets/sfondi/neuroni-organici.webp`), ospitata localmente e ottimizzata in WebP. Intensità, tonalità e posizione si adattano al tema e allo schermo; l’immagine è decorativa e non contiene testi o loghi.

La revisione responsive protegge le unità numeriche (durate, anni, telefono e dati professionali) e mantiene il menu entro l’altezza disponibile. Il simbolo WhatsApp è l’asset ufficiale Meta, ospitato localmente; provenienza e condizioni d’uso in `assets/icons/WHATSAPP-SOURCE.md`.

Immagine della mappa e coordinate (`39.617406, 15.858948`) provengono dalla sede di Belvedere Marittimo nel repository [sito-gaetano-grosso](https://github.com/vage88sg1/sito-gaetano-grosso/blob/76457b95decc8ac6760966be8329c297144dbf8b/index.html). La mappa di Scalea (`assets/mappe/studio-scalea-osm.jpg`) è stata composta da un singolo riquadro OpenStreetMap al livello di zoom 17, centrato sulle coordinate fornite (`39.807674, 15.799690`). Dati cartografici © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

> I materiali di riferimento e le bozze del sito sono conservati nella cartella di lavoro principale Studio Mary, in `../_sources/sito-mary/`. Gli altri materiali, le esportazioni e i file temporanei si trovano nelle cartelle `../assets/`, `../output/`, `../_sources/` e `../tmp/`. Il repository contiene solo il sito e le sue risorse.

## Google Search Console

Il 5 novembre 2026 è stata verificata in [Google Search Console](https://search.google.com/search-console?resource_id=https%3A%2F%2Fdottoressamggrosso.it%2F) la proprietà con prefisso URL `https://dottoressamggrosso.it/`. La verifica usa il meta tag `google-site-verification` nella home: non rimuoverlo, perché mantiene la proprietà verificata.

La sitemap `https://dottoressamggrosso.it/sitemap.xml` è stata inviata ed elaborata correttamente da Google, con 2 pagine rilevate (home e privacy). Search Console monitora indicizzazione, ricerche, impressioni e clic; all’attivazione i report indicano che i dati saranno elaborati in uno o due giorni. La verifica della proprietà e l’invio della sitemap non equivalgono all’indicizzazione effettiva delle pagine. Search Console non richiede script, cookie o Google Analytics nel sito.
