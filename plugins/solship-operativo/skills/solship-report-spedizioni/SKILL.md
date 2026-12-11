---
name: "solship-report-spedizioni"
description: "Consulta le spedizioni Solship e ne prepara un elenco o report tabellare (pagante, destinatario, corriere, tracking, stato) in sola lettura, con ricerca, dettaglio e stato tracking. Usala per richieste come report spedizioni, elenco spedizioni, stato di una spedizione o tracking di un numero. Non crea né modifica spedizioni e non genera file Excel."
---

# Report e consultazione spedizioni (sola lettura)

Questa procedura usa solo strumenti di lettura del connettore Solship. Non concede permessi:
il server decide quali spedizioni l'account collegato può vedere e non va mai aggirato.

## Quando usarla

- L'utente chiede un elenco, un report o uno storico delle spedizioni.
- L'utente chiede lo stato, il dettaglio o il tracking di una spedizione.

## Quando NON usarla

- Creare, modificare, annullare spedizioni o lettere di vettura.
- Importare documenti o destinatari (vedi la procedura di preparazione import).
- Richieste su clienti o spedizioni che non compaiono nei risultati degli strumenti.

## Passi

1. Chiarisci solo ciò che manca: stato, testo da cercare (tracking, destinatario, pagante), numero massimo di righe.
2. Per cercare per testo libero usa `search_shipments`; per un elenco filtrato per stato usa `list_shipments`.
3. Per il dettaglio di una spedizione usa `get_shipment` con l'ID restituito dalla ricerca.
4. Per lo stato e la cronologia usa `track_shipment` con ID oppure numero di tracking.
5. Per una tabella completa usa `export_shipments` (formato `csv` o `json`). Il risultato è testo: presentalo
   come tabella nella conversazione. Non promettere file Excel o PDF scaricabili.
6. Riporta solo ciò che gli strumenti restituiscono. Se il risultato è vuoto o limitato dal parametro `limit`,
   dillo: non dichiarare l'elenco completo se non lo è. Non inventare campi, filtri per data o per corriere
   che gli strumenti non accettano (vedi [campi e limiti](references/campi-e-limiti.md)).

## Regole

- Nessuna operazione con effetti: niente creazione, invio email, documenti contabili o pagamenti.
- Non mostrare dati di altri clienti; se lo strumento risponde "non trovata", comunicalo senza provare alternative.
- Non chiedere né usare dati di accesso in chat.
