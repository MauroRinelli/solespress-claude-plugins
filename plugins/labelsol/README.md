# Labelsol per Claude

![Labelsol](.claude-plugin/icon.png)

Labelsol è un servizio di Solespress (NIR SRL) per ottenere preventivi di spedizione
e preparare un Modulo Ordine di Servizio (MOS) senza un account Solship.

## Cosa fa

- Preventivo indicativo con soli dati logistici: origine, destinazione, numero colli, peso e dimensioni.
- Preparazione del MOS con mittente, destinatario e acquirente come ruoli separati, riepilogo e PDF di anteprima.
- Conferma esplicita, poi pagamento anticipato tramite checkout esterno SumUp. Nessun dato di carta viene raccolto in chat.
- Verifica del pagamento lato server, ricevuta non fiscale e recupero dell'ordine.

Il pagamento NON crea automaticamente una spedizione o un'etichetta: il MOS pagato viene trasferito
al sistema di gestione spedizioni (TMS) di Solespress per revisione. Servizio attuale: FedEx nazionale
Italia, un collo fino a 25 kg, salvo disponibilità.

## Cosa contiene

- `skills/labelsol/SKILL.md`: procedura guidata per preventivo, MOS, conferma, pagamento e recupero.
- `.mcp.json`: un solo server MCP remoto, `https://labelsol.org/mcp/public-shipping`, senza autenticazione.
  Le autorizzazioni sui singoli ordini sono gestite dal server con token per ordine.

## Dati trattati e destinazioni

I dati di spedizione (indirizzi, recapiti, contenuto, valore, nome ed email dell'acquirente) vengono inviati
solo al server Labelsol indicato sopra. Il pagamento avviene sulla pagina SumUp aperta dall'utente.
Privacy: https://labelsol.org/privacy · Termini: https://labelsol.org/termini · Supporto: https://solespress.it/contatti/
