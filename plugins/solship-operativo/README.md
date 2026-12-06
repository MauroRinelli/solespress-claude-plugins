# Solship Operativo per Claude

![Solship](.claude-plugin/icon.png)

Plugin di nir srl per usare il TMS Solship (https://soltms.net) da Claude tramite il proprio account Solship autorizzato.

## Cosa fa

- `solship-lettere-vettura`: prepara ed emette lettere di vettura REALI, con riepilogo autorevole del server e conferma esplicita. Le spedizioni possono comportare addebiti.
- `solship-report-spedizioni`: elenco, dettaglio, tracking e report delle spedizioni in sola lettura.
- `solship-preparazione-import-documento`: revisione di dati incollati come testo o righe, senza creare bozze né lettere di vettura.
- `solship-corrieri`: riferimento sui corrieri e sulle piattaforme presenti nel TMS.
- `solship-telegram`: guida al collegamento Telegram e ai bot.

## Collegamento

`.mcp.json` dichiara un solo server MCP remoto, `https://soltms.net/mcp`, con accesso OAuth
(registrazione dinamica del client, scope `read` e `shipments:write`). L'utente accede solo sulla pagina
di login Solship: password e token non vanno mai scritti in chat. Il plugin non concede credito,
non aggira pagamenti e non amplia i permessi dell'account: identità, pagante, tariffe e permessi
di emissione sono applicati dal server Solship.

## Dati trattati e destinazioni

I dati di spedizione vengono inviati solo al server Solship indicato sopra.
Privacy: https://soltms.net/solship-privacy.html · Termini: https://soltms.net/solship-termini.html · Supporto: https://soltms.net/solship-supporto.html
