---
name: "solship-preparazione-import-documento"
description: "Prepara e rivede i dati di spedizione ricavati da testo o da righe tabellari (nome, indirizzo, città, CAP, peso) fino alla revisione, senza creare bozze né lettere di vettura. Usala quando l'utente incolla un elenco di destinatari o una tabella e vuole verificare come verrebbero importati. Non gestisce allegati binari (PDF, immagini, XLSX) e non emette lettere di vettura."
---

# Preparazione e revisione di un import (senza creazione)

La procedura si ferma alla revisione. Non crea bozze, non emette lettere di vettura e non concede permessi:
firma, pagante, conferme e blocchi sono applicati dal server.

## Quando usarla

- L'utente incolla testo con destinatari o una tabella e vuole un'anteprima strutturata.
- L'utente vuole correggere righe già preparate prima di un eventuale passo successivo.

## Quando NON usarla

- Richieste di creare spedizioni, bozze o lettere di vettura: spiega che questa procedura si ferma alla revisione.
- Allegati PDF, immagini o fogli Excel: il connettore riceve solo testo o righe JSON. Chiedi di incollare il contenuto.
- Consultazione di spedizioni già esistenti (usa la procedura di report).

## Passi

1. Raccogli il contenuto. Usa `prepara_import_documento` con `operation: "initial"` e ESATTAMENTE uno tra
   `textContent` e `rows` (massimo 500 righe). Non passare parametri di revisione.
2. Mostra all'utente le righe restituite con avvisi, blocchi e possibili duplicati. Non nascondere avvisi.
   `preview_complete` e `preview.ready` riguardano solo i PDF, non l'idoneità della spedizione.
   Mostra un link per ogni riga solo quando entrambi sono veri e i documenti sono disponibili.
   Una riga incompleta può avere il PDF pronto. In caso di errore non presentare link come disponibili.
   Per proseguire consulta `completion`: chiedi solo `missingFields`, proponi esclusivamente
   `profileDefaults` verificati dal server e sottoponili alla review prima di usarli.
   Non presumere credito in base all'anzianità: valgono le condizioni registrate.
3. Se l'utente corregge dati, chiama `rivedi_import_documento`, passando
   `previousContract` e `previousSignature` ESATTAMENTE come restituiti, `reviewedRows` (ciascuna con `rowId`
   e `payload`) e `confirmedReview: true` solo dopo che l'utente ha visto e approvato le righe.
   Non passare `operation` o `mode`: questo strumento esegue soltanto la revisione per bozze.
4. Mostra il riepilogo rivisto e fermati. Spiega che la creazione delle bozze richiede un passo separato,
   fuori da questa procedura, con conferma esplicita e i permessi dell'account.

## Regole

- Mai modificare contratto o firma restituiti dal server; ogni modifica passa dalla revisione.
- Mai usare `confirmedReview: true` senza approvazione esplicita dell'utente sulle righe mostrate.
- Non usare `rivedi_import_documento_lv`, `conferma_import_documento_lv`,
  `finalizza_import_documento` né `commit_import_documento`.
- Non riscrivere cifre come CAP e telefoni a memoria: riporta i valori del risultato dello strumento.
- Dati incompleti: elenca i campi mancanti e chiedi all'utente; non inventarli.
- Correzioni parziali: conserva gli altri dati e i rowId; non ricostruire il contratto firmato.
- Note e descrizione merce sono distinte; il valore dichiarato non è il prezzo di vendita.
- Questa anteprima non verifica incassi. Se serve prepagamento, indica il percorso acquisto
  già autorizzato nel canale; non tentare un commit finalize diretto né chiamare strumenti assenti.
