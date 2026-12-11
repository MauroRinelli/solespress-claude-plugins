---
name: solship-lettere-vettura
description: "Prepara ed emette lettere di vettura reali con il collegamento operativo Solship. Usala quando l’utente chiede una LV o una spedizione da emettere, non per la sola consultazione. Richiede permessi, dati completi e conferme esplicite."
---

# Lettere di vettura reali

Usa il collegamento operativo Solship. Le lettere di vettura sono reali e possono comportare addebiti.
La disponibilità degli strumenti non concede credito o permessi: il server applica i controlli
di identità, pagante, prezzi, pagamento, firma e anti-doppione.

## FedEx

1. Identifica il pagante registrato, mittente e destinatario, senza confonderli. Un cliente opera
   solo per se stesso; un admin deve indicare il pagante registrato. Non chiedere dati di accesso in chat.
2. Raccogli colli, pesi, misure, servizio, descrizione merce, valore dichiarato e valuta richiesti
   dallo schema. Non inventare dati, prezzi o servizi e rispetta i limiti geografici del server.
3. Usa `prepare_lv_fedex` per preparare la LV. Conserva request_id, snapshot e confirmation_token
   invariati. Mostra il riepilogo autorevole, il prezzo e la base IVA se presenti, le condizioni,
   gli avvisi e l’anteprima BOSS/MOS solo quando pronta. Un’anteprima non è un’etichetta emessa.
4. Per correggere una preparazione pending usa `correct_lv_fedex` con i riferimenti firmati
   originali. Mostra il nuovo riepilogo e usa esclusivamente i nuovi riferimenti restituiti.
5. Chiedi conferma esplicita dopo aver mostrato il riepilogo e avvertito degli eventuali addebiti.
   Solo dopo chiama `confirm_lv_fedex` con request_id e confirmation_token invariati.
   È questo strumento che emette la LV reale; non usare il vecchio alias di sola preparazione
   `crea_lv_fedex`, non pubblicato nel catalogo OAuth.
6. Se il server richiede prepagamento, segui solo il percorso di acquisto effettivamente esposto:
   preparazione, approvazione commerciale, pagamento esterno e conferma dell’emissione.
   Non usare l’import per aggirare un pagamento e non attestare incassi non verificati.

## Import da testo o tabella con emissione

1. Usa `prepara_import_documento` con uno solo tra textContent e rows. Conserva contratto e firma.
   Chiedi solo i campi mancanti indicati da completion; i profileDefaults sono proposte da confermare.
2. Mostra tutte le righe con pagante, mittente, destinatario, colli, servizio, importi, base IVA,
   avvisi e possibili duplicati. Mostra ogni anteprima solo se preview.ready e preview_complete.
3. Dopo l’approvazione delle righe usa `rivedi_import_documento_lv` con previousContract,
   previousSignature, reviewedRows e confirmedReview=true. Non passare operation o mode.
4. Mostra il nuovo riepilogo firmato e chiedi una seconda conferma esplicita per emettere LV reali.
   Solo dopo usa `conferma_import_documento_lv` con contratto e firma della review invariati
   e confirmFinalize=true. Non passare reviewedRows in questo passo.
5. Usa `finalizza_import_documento` con il contract phase=finalize_confirmed, signature e
   finalizeConfirmation restituiti dal server. Non costruire firme o codici di conferma. Il server verifica
   permessi, dati, pagamento e idempotenza. `commit_import_documento` crea esclusivamente bozze.
6. Una correzione richiede nuova revisione e nuove conferme pertinenti. Non alterare il contratto.

## Risultato e anomalie

- Dichiara emessa una LV solo quando l’esito effettivo del corriere lo conferma, con tracking
  ed etichetta. Il solo stato pending o finalized non prova l’emissione.
- Recupera l’etichetta originale con `get_label_pdf`. Non modificarne il PDF; segnala gli avvisi.
- Distingui sempre Ordine FiC, DDT, ricevuta e fattura. Non attestare documenti non verificati.
- Timeout o stato incerto: riconcilia con i riferimenti originali. Niente retry ciechi,
  cambio di chiave, nuovo pagante o nuovo corriere per aggirare un errore.
- Se mancano strumenti o permessi, spiega il limite. Non usare un altro account per aggirarlo.
