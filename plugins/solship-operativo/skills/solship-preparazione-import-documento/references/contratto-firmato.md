# Contratto firmato dell'import

- La risposta di `prepara_import_documento` contiene un contratto con le righe e una firma.
- `rivedi_import_documento` richiede contratto e firma immutati, le righe corrette (`rowId` + `payload`) e la
  conferma della revisione. Un contratto scaduto, alterato o di un altro account viene rifiutato dal server.
- Il server applica la policy del pagante e segnala righe bloccate: una riga bloccata non va "sistemata"
  cambiando a mano firma o pagante.
- Questa procedura non arriva mai alla creazione: niente commit, niente finalizzazione.
