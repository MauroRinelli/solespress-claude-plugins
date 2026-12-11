# Solship Operativo per Claude

Plugin di nir srl per usare il TMS Solship da Claude tramite il proprio account Solship autorizzato.

## Cosa fa

- `solship-lettere-vettura`: prepara ed emette lettere di vettura REALI. La skill chiede all'utente una conferma esplicita prima di ogni emissione; per FedEx e per l'import da documento il server applica anche preparazione con anteprima e conferma firmata, mentre le LV Solespress e HR Parcel sono emesse dal server in una sola chiamata (Solespress crea anche un ordine in Fatture in Cloud). Le LV sono addebitate al cliente pagante secondo contratto.
- `solship-report-spedizioni`: elenco, dettaglio, tracking e report delle spedizioni in sola lettura.
- `solship-preparazione-import-documento`: revisione di dati incollati come testo o righe, senza creare bozze né lettere di vettura.
- `solship-corrieri`: riferimento sui corrieri e sulle piattaforme presenti nel TMS.
- `solship-telegram`: guida al collegamento Telegram e ai bot.

## Collegamento

Il plugin si collega a un solo server remoto Solship. L'utente accede con il proprio account
sulla pagina di accesso Solship e non scrive mai i propri dati di accesso in chat. Il plugin non concede
credito, non aggira pagamenti e non amplia i permessi dell'account: identità, pagante, tariffe e permessi
di emissione sono applicati dal server Solship.

## Dati trattati e destinazioni

I dati di spedizione vengono inviati solo al server Solship.
Privacy, termini e supporto sono indicati nella scheda del plugin.
