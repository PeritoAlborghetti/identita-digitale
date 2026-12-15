# Identità Digitale: sicurezza online senza rinunciare alla privacy

Progetto di Educazione Civica e TPSIT.

- **Autori e classe:** scrivere qui nomi e classe
- **Sito pubblicato:** `https://peritoalborghetti.github.io/identita-digitale/`
- **Repository:** `https://github.com/PeritoAlborghetti/identita-digitale`

## L'idea

Per iscriversi a un social si usa la Carta d'Identità Elettronica (CIE). Gli altri utenti vedono solo il nickname. Se c'è un reato, la Polizia Postale può risalire al nome vero, su richiesta dell'autorità giudiziaria.

È una proposta scolastica: oggi i social non chiedono la CIE per iscriversi.

## Scelte comunicative

| Domanda | Scelta | Perché |
| --- | --- | --- |
| A chi parliamo? | Ragazzi di 13-15 anni che aprono i primi profili social | A 14 anni in Italia si può dare da soli il consenso all'uso dei propri dati online: è l'età in cui la scelta diventa loro |
| Messaggio chiave | **Nickname per tutti, nome vero solo per la legge** | È una frase sola, si ricorda in 30 secondi e contiene sia la privacy sia la responsabilità |
| Tono | Diretto, con il "tu", frasi brevi, grafica da videogioco | I termini difficili (data breach, whistleblower) sono spiegati sul posto |
| Formato | Una scena 3D da cliccare, due confronti e un quiz | Prima incuriosisce, poi informa, poi fa ragionare |
| Azione finale | Controllare quali dati personali mostra il proprio profilo social | È una cosa che si può fare subito |

La pesca richiama il *phishing*, la truffa online che "pesca" i dati delle persone. Il pesce si chiama Nick, come nickname, ed è un agente segreto: sul cartellino tutti leggono `@nick`, ma nessuno sa chi è davvero. A fine quiz abbassa gli occhiali e fa l'occhiolino.

### Le cinque pagine

1. **Home:** titolo, introduzione e canna da pesca 3D. Con un clic il pesce abbocca e porta alla pagina 2.
2. **Idea:** Nick pensa, e nella nuvoletta c'è la nostra proposta in tre passi.
3. **Confronto:** i contro dell'anonimato totale e i pro del login con CIE.
4. **Analisi:** a sinistra i rischi della nostra proposta, a destra i vantaggi. Servono entrambi: il sito informa, non fa propaganda.
5. **Quiz:** sei domande con risposta giusta e spiegazione, più due opinioni che decidono il profilo finale (Difensore della Privacy, Paladino della Sicurezza o Equilibrista Digitale).

## File del progetto

| File | A cosa serve |
| --- | --- |
| `index.html` | Tutto il sito: HTML, CSS e JavaScript |
| `.github/workflows/pages.yml` | La pipeline che controlla e pubblica il sito |
| `.htmlvalidate.json` | Dice al validatore di usare le regole consigliate |
| `fonti.txt` | Le quattro fonti istituzionali |
| `README.md` | Questo documento |

Le librerie arrivano dalla CDN jsDelivr: **Three.js** 0.149.0 per il 3D, **GSAP** 3.12.5 per le animazioni e due font. Se la CDN o il 3D non funzionano, il sito resta leggibile e il quiz si può fare lo stesso.

## Dall'idea al sito online

1. **Ideazione:** scelta di target, messaggio chiave e struttura delle cinque pagine.
2. **Sviluppo front-end:** HTML per i contenuti, CSS per l'aspetto, JavaScript per navigazione, quiz e scena 3D.
3. **Versioning con Git:** ogni modifica è salvata in un commit, quindi si può sempre tornare indietro.
4. **Pipeline:** a ogni `git push` su `main`, GitHub Actions controlla il sito e, se è tutto a posto, lo pubblica.

## La pipeline spiegata

```text
push su main -> checkout -> segnaposto? -> HTML valido? -> data e versione -> archivio -> pubblicazione
                               |               |
                               +--- errore ----+---> il sito NON viene pubblicato
```

Rispetto alla sola pubblicazione abbiamo aggiunto tre passaggi: il 2, il 3 e il 4.

### Come fa un controllo a bloccare tutto

Ogni comando, quando finisce, restituisce un **codice di uscita**: 0 vuol dire successo, un altro numero vuol dire errore. Se uno step finisce con un errore, Actions segna il job come fallito e salta gli step successivi. La pubblicazione è l'ultimo step, quindi non parte. Online resta la versione precedente.

### Passaggio 2: testo segnaposto

```bash
if grep -rnw -e "Lorem ipsum" -e "TODO" --include="*.html" .; then
  echo "Trovato testo segnaposto: correggilo prima di pubblicare"
  exit 1
fi
```

| Pezzo | Cosa fa |
| --- | --- |
| `grep` | Cerca un testo dentro i file |
| `-r` | Cerca anche nelle sottocartelle |
| `-n` | Stampa il numero di riga |
| `-w` | Cerca solo parole intere. Senza, la parola "METODO" scritta in maiuscolo farebbe scattare il controllo, perché contiene "TODO" |
| `-e "..."` | Un testo da cercare. Basta trovarne uno |
| `--include="*.html"` | Guarda solo i file HTML |
| `exit 1` | Fa fallire lo step |

`grep` restituisce 0 quando *trova* il testo. Per noi trovarlo è un problema, quindi usiamo `if` per trasformare quel successo in un errore.

**Perché l'abbiamo scelto:** pubblicare una pagina incompleta è un errore facile da fare e facile da evitare.

### Passaggio 3: validazione dell'HTML

```bash
npx --yes html-validate@9.7.2 index.html
```

| Pezzo | Cosa fa |
| --- | --- |
| `npx` | Scarica ed esegue un programma Node.js senza installarlo nel progetto |
| `--yes` | Risponde sì alla richiesta di conferma, perché sulla macchina virtuale non c'è nessuno che possa premere un tasto |
| `@9.7.2` | Blocca la versione: il controllo si comporta allo stesso modo anche tra un mese |
| `index.html` | Il file da controllare |

Se trova errori, per esempio un tag non chiuso, il programma restituisce un codice diverso da 0 e lo step fallisce.

**Perché l'abbiamo scelto:** i browser nascondono gli errori HTML cercando di correggerli da soli. Segnala anche alcuni problemi di accessibilità.

### Passaggio 4: data e versione

```bash
DATA=$(TZ=Europe/Rome date +%d-%m-%Y)
COMMIT=$(git rev-parse --short HEAD)
sed -i -e "s/__DATA__/$DATA/" -e "s/__COMMIT__/$COMMIT/" index.html
```

| Pezzo | Cosa fa |
| --- | --- |
| `$( ... )` | Esegue il comando e ne usa il risultato |
| `TZ=Europe/Rome` | Usa l'ora italiana, perché le macchine di GitHub usano l'ora UTC |
| `git rev-parse --short HEAD` | Restituisce il codice breve dell'ultimo commit |
| `sed -i` | Modifica il file direttamente |
| `s/__DATA__/$DATA/` | Sostituisce il primo testo con il secondo |

La modifica avviene solo sulla macchina virtuale: nel repository restano `__DATA__` e `__COMMIT__`. Il risultato si legge in fondo all'ultima schermata del quiz. Aprendo il file sul proprio computer si vedono ancora i segnaposto, ed è normale.

**Perché l'abbiamo scelto:** si capisce subito quale versione è online.

### Gli altri passaggi

| Passaggio | Cosa fa |
| --- | --- |
| 1. `actions/checkout` | Copia il repository sulla macchina virtuale |
| 5. `upload-pages-artifact` | Mette i file del sito in un archivio |
| 6. `deploy-pages` | Pubblica l'archivio su GitHub Pages |

### Come provare che il blocco funziona

1. Scrivere `TODO` in un paragrafo di `index.html` e fare push.
2. Nella scheda **Actions** il job diventa rosso e il log mostra la riga.
3. Togliere la parola e rifare push: il sito si pubblica.

## Come pubblicarlo

1. Creare su GitHub un repository **pubblico** e **vuoto** chiamato `identita-digitale`.
2. Nel repository aprire **Settings**, poi **Pages**, e alla voce **Source** scegliere **GitHub Actions**. Va fatto prima del push, altrimenti la pubblicazione fallisce.
3. Aprire il terminale dentro la cartella del progetto ed eseguire:

```bash
git init
git add .
git commit -m "Prima versione del sito Identità Digitale"
git branch -M main
git remote add origin https://github.com/PeritoAlborghetti/identita-digitale.git
git push -u origin main
```

4. Nella scheda **Actions** aspettare la spunta verde. Il sito è su `https://peritoalborghetti.github.io/identita-digitale/`.

Per le modifiche successive:

```bash
git add .
git commit -m "Descrizione della modifica"
git push
```

La cartella `.github` può essere nascosta nel gestore dei file. Se si caricano i file dal sito di GitHub, controllare che ci sia anche lei: senza, la pipeline non parte.

## Uso dell'intelligenza artificiale

- **Strumento usato:** Claude (Anthropic), per codice, testi, grafica 3D, pipeline e README.
- **Prompt principale:** riportato per intero in fondo.
- **Richiesta successiva:** aggiungere una pagina con il pesce che pensa alla nostra idea e cambiare i colori di pro e contro, mantenendo lo stile del resto del sito.

Rispetto al prompt abbiamo cambiato alcune cose:

| Nel prompt | Nel sito | Motivo |
| --- | --- | --- |
| La Polizia Postale risale "immediatamente" all'identità | Può risalire al nome più rapidamente, su richiesta dell'autorità giudiziaria | L'identità non si ottiene con un clic: serve un'indagine |
| "Eliminazione" di bot e account falsi | Molti meno bot e falsi | Documenti rubati o prestati restano possibili |
| Pesce ispirato a un personaggio di Fortnite | Nick l'agente segreto, un pesce originale | Il personaggio appartiene a Epic Games e il sito è pubblico |
| Quattro pagine | Cinque: abbiamo aggiunto "Idea" | Prima di confrontare pro e contro bisogna sapere qual è la proposta |
| Analisi in ambra e verde smeraldo | Blu notte e verde acqua, come il resto del sito | Uno stile unico; i simboli ! e ✓ distinguono ancora le due parti |
| Solo la pubblicazione su GitHub Pages | Tre passaggi in più nella pipeline | Lo chiede la consegna |

## Fonti

Contenuto di `fonti.txt`:

```text
FONTI DEL PROGETTO "IDENTITÀ DIGITALE"

1. Garante per la protezione dei dati personali, pagina sui minori
   https://www.garanteprivacy.it/temi/minori
   Usata per: consenso digitale a 14 anni, cyberbullismo, tutela dei dati.

2. Commissariato di P.S. online, Polizia Postale
   https://www.commissariatodips.it/
   Usata per: reati online, segnalazioni, consigli per i ragazzi.

3. Portale della Carta d'Identità Elettronica, Ministero dell'Interno
   https://www.cartaidentita.interno.gov.it/
   Usata per: che cos'è la CIE e come funziona "Entra con CIE".

4. AgID, Agenzia per l'Italia Digitale
   https://www.agid.gov.it/it/ambiti-intervento/identita-digitale
   Usata per: identità digitale, SPID e CIE.
```

## Prompt completo del progetto

<details>
<summary>Apri il prompt</summary>

````text
Agisci come un Senior Creative Developer ed esperto di Educazione Civica / TPSI (Tecnologie e Progettazione di Sistemi Informatici). 

Devi realizzare un progetto scolastico completo intitolato **"Identità Digitale: Sicurezza Online senza Rinunciare alla Privacy" (EC - TPSI)**, fornendomi tutto il necessario per caricarlo su GitHub e pubblicarlo con GitHub Pages.

### 1. IL MESSAGGIO CENTRALE DEL PROGETTO
L'obiettivo è proporre una soluzione concreta contro cyberbullismo, truffe e hate speech sui social network senza violare la privacy quotidiana degli utenti:
- **Accesso con CIE (Carta d'Identità Elettronica):** Al momento dell'iscrizione a un social, l'utente si autentica con la CIE per certificare la propria identità reale (sistema di *pseudonimizzazione* / *Privacy by Design*).
- **Nickname Pubblico:** Sul social gli altri utenti vedono **solo il nickname** scelto, garantendo così l'anonimato verso il pubblico.
- **Tracciabilità Legale:** In caso di violazioni della legge o reati informatici, la **Polizia Postale** può risalire immediatamente all'identità reale collegata alla CIE.

---

### 2. STRUTTURA DELLA WEB APP (4 PAGINE / VISTE INTERATTIVE)
Realizza una Single Page Application (HTML5, CSS3, JavaScript) moderna, fluida e responsive, gestendo le transizioni tra le 4 pagine:

1. **PAGINA 1 – Home & Scena 3D Interattiva:**
   - Titolo principale: **"Identità Digitale"** con sottotitolo e una breve introduzione chiara sul tema.
   - **Elemento centrale 3D (usando Three.js via CDN):** Una scena 3D ambientata sull'acqua con una **canna da pesca 3D cliccabile** (completa di mulinello e lenza).
   - **Animazione al click:** Cliccando sulla canna da pesca, parte un'animazione 3D fluida: la canna si flette, il mulinello gira, la lenza tira su dall'acqua un **pesce 3D stilizzato in stile cartoon/gaming** (ispirato al *Pesce Secco / Flopper* di Epic Games/Fortnite, con occhi grandi e colori vivaci). La transizione porta automaticamente alla Pagina 2, **mantenendo il pesce 3D animato al centro della scena**.

2. **PAGINA 2 – Il Confronto: Anonimato Totale vs Login con CIE:**
   - **Al centro:** Il pesce 3D appena pescato rimane visibile e fluttua/ruota leggermente.
   - **Layout superiore diviso in due poli alla stessa altezza:**
     - **A sinistra (in alto):** Simbolo/icona dell'**Anonimato** (maschera/incognito), con sotto una scheda sintetica che mostra i **contro** dell'anonimato totale attuale sui social (impunità, bot, fake news, cyberbullismo).
     - **A destra (in alto):** Simbolo/icona della **Carta d'Identità Elettronica (CIE)**, con sotto una scheda sintetica che mostra i **pro** del login con CIE + Nickname (privacy verso gli altri utenti, responsabilità legale, intervento rapido della Polizia Postale).
   - *Nota:* Questa pagina deve esporre esclusivamente questo confronto diretto (pro e contro), senza altri elementi superflui, più un pulsante per proseguire alla Pagina 3.

3. **PAGINA 3 – Analisi Critica della Proposta (Divisa in due colonne):**
   - La pagina è divisa verticalmente in due metà a confronto:
     - **Colonna Sinistra – I Problemi e i Rischi:** Contraddistinta dall'icona grande di un **punto esclamativo (!)** (tema visivo ambra/rosso). Elenca in modo chiaro i possibili problemi della nostra idea (es. rischio di *data breach* degli archivi, timore di sorveglianza di massa, limitazione dell'anonimato per attivisti o *whistleblower*, barriere d'accesso per chi non ha subito la CIE).
     - **Colonna Destra – I Vantaggi e i Punti di Forza:** Contraddistinta dall'icona grande di una **spunta verde (✓)** (tema visivo verde smeraldo). Elenca gli aspetti positivi (deterrente immediato contro reati e diffamazione, eliminazione di bot e account falsi, verifica reale dell'età per proteggere i minori, tutela della privacy pubblica grazie al nickname).
   - Pulsante per passare all'ultima pagina (il Quiz).

4. **PAGINA 4 – Quiz Finale Interattivo ("A Crocette"):**
   - Un questionario a risposta multipla rivolto all'utente per farlo riflettere su **quali problemi** potrebbe causare questo sistema e **quali vantaggi** offre (almeno 5-6 domande ben strutturate con feedback immediato o punteggio/profilo finale, es. *"Difensore della Privacy"* vs *"Paladino della Sicurezza"*).

---

### 3. REQUISITI TECNICI E DOCUMENTAZIONE PER GITHUB
Non limitarti al codice del sito, ma consegnami **l'intera struttura della cartella** pronta per essere caricata su GitHub:

1. **`index.html`**: Codice completo, autocontenuto (o ben modularizzato con CSS/JS puliti), che utilizzi librerie via CDN affidabili (es. **Three.js** per il 3D e **GSAP** per le animazioni UI) senza dipendere da asset esterni locali che possano rompersi su GitHub Pages.
2. **`README.md`**: Documentazione completa per la consegna scolastica che includa:
   - Il testo di questo prompt/specifica di progetto.
   - La spiegazione dettagliata della **Pipeline** (dall'ideazione, sviluppo front-end, versioning con Git, fino al deploy continuo tramite GitHub Pages).
   - Una mini-guida con i comandi Git esatti (`git init`, `git add`, `git commit`, `git push`) per pubblicare la repository online.
3. **`fonti.txt`**: Un file sintetico e pulito con **solo 4 siti istituzionali e autorevoli** (es. Garante Privacy, Polizia Postale/Commissariato di P.S. Online, Portale CIE Ministero dell'Interno, AgID) da cui sono state tratte le informazioni normative e tecniche.

### 4. REGOLA FONDAMENTALE DI CONSEGNA
- Scrivi **tutto il codice per intero** in `index.html`, senza omettere parti o usare commenti segnaposto come `// aggiungi qui il resto`.
- Includi nel `README.md` l'intera traccia/prompt del progetto, la spiegazione della pipeline e i comandi per pubblicarlo su GitHub Pages, insieme al contenuto completo di `fonti.txt`.
````

</details>
