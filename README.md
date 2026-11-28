# tanzalab-website

Sito pubblico di Tanzalab. A lungo termine vuole essere il sito di presentazione dell'ecosistema
Tanzalab. Oggi è una landing page molto basica: è nata perché la configurazione dell'applicazione
Google OAuth usata dai backup automatici (Restic su Google Drive, per il codice di infrastruttura)
richiedeva un sito.

## Pagine

| Percorso | Contenuto |
|---|---|
| `index.html` | Home: presentazione di Tanzalab |
| `oauth/` | Tanzalab Backup: cosa fa l'integrazione e quali dati usa |
| `privacy/` | Privacy policy |
| `style.css` | Stile comune |

HTML e CSS statici, senza build né dipendenze. Per gli agenti AI: [`CLAUDE.md`](CLAUDE.md) o
[`AGENTS.md`](AGENTS.md).
