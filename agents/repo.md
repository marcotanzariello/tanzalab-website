# Come è fatto il repo

Guida tecnica per ogni agente. Scopo e pagine stanno nel [`README.md`](../README.md); le regole di
lavoro in [`init.md`](init.md).

## Struttura

Sito statico: `index.html`, `oauth/index.html`, `privacy/index.html` e un solo `style.css`. Nessuna
build, nessuna dipendenza, nessun JavaScript da compilare: ciò che sta nel repo è ciò che viene
servito. Il sito è pubblicato con GitHub Pages (impostazioni del repo, non visibili da qui).

## Vincoli

- **Il repo e il sito sono pubblici.** Niente dettagli dell'infrastruttura privata: indirizzi IP,
  hostname interni, nomi di VM o dischi, percorsi, account, configurazioni dei backup. Il sito
  descrive l'integrazione solo al livello già pubblico nella pagina `oauth/`.
- **Indirizzi stabili.** La home, `oauth/` e `privacy/` servono alla configurazione
  dell'applicazione Google OAuth dei backup (pagina iniziale e privacy policy). Non rinominare né
  spostare queste pagine senza che il proprietario aggiorni prima la configurazione su Google.
- La pagina `oauth/` deve restare coerente con ciò che l'integrazione fa davvero (permesso
  `drive.file`, dati cifrati con Restic prima del caricamento): una modifica all'integrazione si
  riflette qui nella stessa occasione.

## Verifiche

Non ci sono test. Dopo una modifica: apri le tre pagine nel browser (anche da telefono) e
controlla che i link del menu e del piè di pagina funzionino.
