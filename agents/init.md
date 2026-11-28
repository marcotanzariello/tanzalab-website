# Regole comuni a tutti gli agenti

Questo file vale per ogni agente AI che lavora nel repository. Ci si arriva da uno dei due
punti d'ingresso paralleli:

- [`CLAUDE.md`](../CLAUDE.md) per Claude;
- [`AGENTS.md`](../AGENTS.md) per gli altri agenti.

Qui sta solo ciò che vale per tutti. Una regola che riguarda un solo tipo di agente va nel suo
file d'ingresso, non qui.

## Lavoro su GitHub

- Parti dal `main` remoto corrente e usa un branch dedicato per ogni attività, con il prefisso indicato nel tuo file d'ingresso.
- Per gli agenti, `main` è in sola lettura. Non fare commit, push, aggiornamenti diretti o merge su `main`, neppure se GitHub lo consente.
- Proponi le modifiche con una pull request verso `main`. Indica lo scopo, le verifiche svolte e le questioni aperte. L'approvazione e il merge spettano esclusivamente al proprietario del repository. Non approvare o fare merge di PR e non attivare il merge automatico.
- Non modificare permessi, ruleset, protezioni dei branch o autorizzazioni di bypass. Se una regola blocca un'operazione, segnala il blocco e lascia la decisione al proprietario. Verifica le protezioni in sola lettura.

## Documentazione

- Il proprietario fornisce visione, obiettivi, descrizioni, motivazioni e decisioni. L'agente organizza e rivede il testo preservandone il significato. Segnala lacune, incoerenze e debito documentale. Lascia al proprietario la conferma delle decisioni.
- Distingui il ruolo logico, cioè la funzione da svolgere, dall'implementazione tecnica che lo ricopre. Collega la descrizione del ruolo alle implementazioni pertinenti.
- Distingui lo stato attuale verificato da quello desiderato. Indica la fonte delle osservazioni e usa stati espliciti quando utili, come stabile, da implementare, in pausa o abbandonato. Identifica le informazioni riferite, le ipotesi e le verifiche ancora aperte.
- Mantieni una fonte autorevole per ciascun dato e collegala dove serve.
- Escludi credenziali, password, token, chiavi private e altri segreti da commit, documenti, esempi, PR e output condivisi. Usa segnaposto o estratti ripuliti.


## Perimetro del repository

Questo repository contiene il sito statico di Tanzalab: la home (`index.html`, `style.css`), la
privacy policy (`privacy/`) e la pagina `oauth/` di Tanzalab Backup. Lo scopo del sito, il
pubblico e il modo in cui viene pubblicato non sono ancora documentati: segnalali come lacuna e
non dedurli dal codice. Per ruoli e obiettivi dell'ecosistema rimanda a
[tanzalab-home](https://github.com/marcotanzariello/tanzalab-home).
