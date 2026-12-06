# Solship — Utilizzo di Telegram

Questa guida descrive comandi e controlli implementati. Non contiene attestazioni sullo stato di attivazione dei bot o delle notifiche in produzione.

## Collegare la chat al TMS

1. Aprire l'assistente nel TMS.
2. Chiedere “Collega Telegram”.
3. Ricevere il codice di collegamento.
4. Inviare al bot Telegram: `/collega CODICE`.

Il codice è monouso e ha validità di 15 minuti.

Per gli invii dall'assistente TMS al bot principale, la chat deve essere collegata all'account e inclusa nell'elenco delle chat autorizzate.

## Comandi del bot principale

| Comando | Funzione |
|---|---|
| `/start` | Avvia una nuova conversazione e mostra le istruzioni iniziali. |
| `/aiuto` oppure `/help` | Mostra le istruzioni d'uso. |
| `/annulla` oppure `/reset` | Reimposta la conversazione operativa corrente. |
| `/collega CODICE` | Collega la chat all'account TMS. |
| `/scollega` | Rimuove il collegamento della chat all'account TMS. |

Il comando di annullamento della conversazione non è un comando di annullamento delle spedizioni già emesse.

## Preparare una spedizione

Il bot accetta i dati della spedizione in un messaggio testuale: pagante, mittente, destinatario, corriere, peso e dimensioni; per l'estero, anche i dati merce e doganali richiesti dalla procedura.

Prima dell'emissione viene presentato un riepilogo. La conferma avviene secondo la procedura applicabile, tramite testo o pulsanti. Il canale Telegram non elimina i controlli su identità, permessi, pagante, pagamento, corriere e documentazione.

## Ricevere documenti

Il sistema implementa l'invio di messaggi, PDF delle lettere di vettura, documenti prodotti dall'assistente e link di tracking.

## Procedure dedicate sul bot principale

I comandi amministrativi includono:

| Comando | Funzione |
|---|---|
| `/skill lista` | Elenca le procedure operative. |
| `/skill usa <nome>` | Attiva la procedura selezionata. |
| `/skill esci` | Esce dalla modalità procedura. |

La modalità procedura ha una scadenza di 30 minuti di inattività.

## Bot personali

I bot personali sono collegati all'account del proprietario e ne applicano i permessi. L'amministratore può assegnare una procedura dedicata al bot personale. I comandi amministrativi `/skill` sono riservati al bot principale.

## Formati dei messaggi

Il percorso di conversazione esaminato legge il testo dei messaggi e gestisce i pulsanti. Questa guida non attribuisce al bot funzioni di interpretazione di vocali, fotografie o PDF ricevuti.

## Fonti del repository

- artifacts/api-server/backend/services/telegramBot.js
- artifacts/api-server/backend/services/telegramLinks.js
- replit.md
