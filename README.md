# windows-test-gap

*In English: [README.en.md](README.en.md).*

Un criterio scritto per trovare una classe precisa di difetti: i test che
falliscono **solo su Windows** negli strumenti che leggono i transcript degli
agenti di coding.

Non e' uno strumento, e' un criterio. Il valore non sta nel cercare, sta nel
sapere **dove non cercare**: su quattro progetti verificati ha prodotto due
difetti veri, un verde pulito e un progetto gia' coperto, e all'ultima
applicazione ha restituito una lista vuota. C'e' anche quella qui dentro.

## Il difetto che cerca

Questi strumenti leggono file JSONL sotto `~/.claude/projects` o percorsi simili
e ne ricavano costi, token, sessioni. I percorsi sono l'unica cosa che cambia
forma fra Linux e Windows, e quasi nessuno di questi progetti esegue la suite su
Windows.

**Il difetto vive quasi sempre nei test, non nel prodotto.** E' la cosa piu'
utile che questo criterio ha imparato, ed e' vera in tutti i casi trovati finora.
Ne segue un'inversione di segno che va tenuta a mente:

> un sorgente di produzione che contiene `sys.platform` o un `try/except`
> attorno a un'API POSIX e' codice **consapevole** della piattaforma, quindi in
> media piu' sano. Se lo trovi, non e' un indizio a carico del prodotto: e' un
> indizio che i test potrebbero non essere stati aggiornati con la stessa cura.

## Il criterio, che e' congiunto

Un candidato entra in lista solo se soddisfa **tutte** queste condizioni. Le
prime due sono porte: chi non le passa esce subito, senza leggere una riga di
codice.

1. **Il progetto gira plausibilmente su Windows.** Si decide da come si installa:
   un binario rilasciato, `pip`, `npm`, `cargo install`, un pacchetto. Non ci
   gira un plugin di shell caricato da `.zshrc`, ne' qualcosa che richiede `fzf`
   o `tmux`. Un test che fallisce su Windows in un progetto che su Windows non ci
   gira non e' un difetto, e' rumore.
2. **Il manutentore esiste.** Ultimo push, pull request aperte, attivita' reale.
   Una segnalazione perfetta su un repository che non legge nessuno non e' un
   contributo, e' un file di testo.
3. **Nessuna automazione esercita la suite su Windows.** Attenzione a
   distinguere: un workflow che **compila** per Windows o che pubblica un `.exe`
   non esegue i test li'. Deve girare la suite.
4. **I suoi test** fanno almeno una di tre cose, con una riga citabile.

Le tre famiglie della quarta condizione:

- **A, percorsi trattati come stringhe.** Segmenti scritti con gli slash forward
  dentro una stringa (`".claude/projects"`, `"/tmp/..."`), un `join` unico con
  piu' componenti, confronti fra un percorso e una stringa letterale,
  `str(path)` o `to_string_lossy` seguiti da un confronto.
- **B, API che su Windows non esistono.** `signal.pause`, `signal.SIGKILL`,
  `locale.nl_langinfo`, `os.fork`, `os.getuid`, e gli import di `pwd`, `grp`,
  `fcntl`, `termios`, `resource`. **Vale doppio quando il prodotto avvolge la
  stessa chiamata** in un `try/except`: li' la distanza fra quello che il
  programma sa fare e quello che i suoi test danno per scontato e' gia'
  misurabile senza eseguire niente.
- **C, caratteri che Windows vieta nei nomi di file.** `: < > | ? * "` piu' i
  nomi riservati (`CON`, `PRN`, `AUX`, `NUL`, `COM1`). Il due punti e' il caso
  frequente perche' e' comodo per gli orari, per esempio
  `2026-07-22T10:30:00.jsonl`. **Cercarlo dentro il nome del file, non dentro il
  percorso**, altrimenti si raccoglie solo rumore: un due punti in `C:\Users` e'
  una lettera di unita' e in `https://` e' uno schema.

Un progetto **senza nessuna automazione di test** passa la terza condizione alla
lettera ma vale meno: non c'e' una matrice da estendere, ci sarebbe da inventare
l'automazione da zero, che e' una richiesta molto piu' grande. Va segnalato come
tale invece che messo in cima.

## Il segnale che ordina la lista

Le condizioni dicono **chi entra**. Questa dice **chi sta in cima**, ed e' la
cosa piu' utile del criterio:

> una storia documentata di difetti Windows, **senza** automazione Windows.

Si misura con due chiamate e nessun giudizio: le issue che nominano Windows, e il
workflow che esegue la suite. Se le issue Windows sono **chiuse**, il manutentore
le ripara a mano; se in piu' nessuna automazione gira su Windows, quei difetti
tornano perche' niente li intercetta. Ed e' quello l'argomento da scrivere nella
segnalazione: non "il tuo test e' rotto", ma "hai riparato N difetti Windows a
posteriori e non c'e' niente che fermi il prossimo".

Bonus fortissimo: una riga `windows-latest` **commentata o rimossa** dentro un
workflow. Vuol dire che qualcuno ci ha provato e ha rinunciato.

## Come si verifica un candidato

Senza clonare e senza eseguire la suite: e' lavoro di lettura.

1. **L'automazione.** Leggi **tutti** i file in `.github/workflows/`, non il
   primo, e stabilisci su quali sistemi gira davvero la suite.
2. **I test.** Trova dove stanno, che non e' sempre `tests/`. In Rust stanno
   **dentro `src/`**, nei moduli `#[cfg(test)]`: cercare solo in `tests/`
   fa mancare interi progetti. In TypeScript stanno spesso accanto al sorgente,
   come `*.test.ts`.
3. **Chi ci sta gia' lavorando.** Guarda le pull request aperte **prima** del
   codice. "E' rotto" e "lo stanno riparando" sono domande diverse, e decide la
   seconda.

Solo dopo, se vale la pena: fork, un workflow con matrice `[ubuntu-latest,
windows-latest]` e `fail-fast: false`, ed esegui. **La matrice non e' un vezzo:**
senza il controllo su ubuntu un fallimento su Windows non e' interpretabile,
perche' non distingui la piattaforma rotta dalla suite rotta.

## Il bilancio, compresi i buchi

Quattro progetti verificati con la matrice.

| progetto | esito |
|---|---|
| [Piebald-AI/splitrail](https://github.com/Piebald-AI/splitrail) | un test fallisce solo su Windows, difetto del test, non della produzione |
| [Maciek-roboblog/Claude-Code-Usage-Monitor](https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor/issues/238) | 9 fallimenti su 731. Sei erano test che asserivano su un'API POSIX che il programma **aveva gia' aggirato** |
| [junhoyeo/tokscale](https://github.com/junhoyeo/tokscale/issues/997) | 947 passati e 12 falliti su Windows contro 2461 passati e zero su Ubuntu. **Tre dei dodici erano nel programma**, non nei test |
| [phuryn/claude-usage](https://github.com/phuryn/claude-usage) | **pulito**, otto job verdi su otto. Nessuna segnalazione |

Due difetti su quattro. Il quarto e' il caso che conta di piu' per capire il
criterio: e' pulito perche' i suoi test **non asseriscono mai su un percorso
trattato come stringa**, e l'unica occorrenza delle forme sospette in tutta la
suite sta dentro un commento.

## Dove il criterio si esaurisce

L'ultima applicazione, su una nicchia gia' setacciata, ha restituito **una lista
vuota**: nessun candidato non ancora verificato soddisfaceva tutte le condizioni
senza violarne almeno una.

Sta qui perche' un metodo che si sente solo quando becca qualcosa non e' un
metodo. Il criterio ha un tasso, ha dei falsi positivi, e ha un punto in cui
smette di produrre. Tutti e tre sono scritti.

## I due errori del metodo, misurati e non ipotizzati

**Cercare le tre famiglie a freddo campiona, non censisce.** Due esecuzioni
identiche dello stesso screening hanno prodotto due liste **quasi disgiunte**, in
comune un progetto solo. E' la ragione per cui il segnale ordinatore conta piu'
delle tre famiglie: le famiglie servono a **confermare** un bersaglio, non a
trovarlo.

**Un rapporto ben scritto puo' contenere una citazione sbagliata.** Su una
applicazione recente, quattro affermazioni su cinque hanno retto al controllo sul
sorgente vero. La quinta era l'esclusione del candidato migliore, scartato perche'
una pull request aperta sembrava gia' riparare la portabilita'. Aperta quella
pull request: ripara tutt'altro, tocca altri file, e nel proprio corpo dichiara
che i fallimenti Windows sono **preesistenti e non toccati**. L'esclusione era
sbagliata e la lista non era vuota come sembrava.

Senza aprire il documento citato, quell'errore non si vedeva, perche' il rapporto
era scritto benissimo. **Prima di credere a una misura, si misura la misura.**

## Licenza

MIT. Il criterio e' scritto per essere copiato e applicato ad altre nicchie: la
struttura (due porte, una condizione sul codice, un segnale che ordina) non ha
niente di specifico a Windows.
