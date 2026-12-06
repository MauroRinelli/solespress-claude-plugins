# Campi e limiti degli strumenti di consultazione

| Strumento | Parametri accettati | Note |
| --- | --- | --- |
| `list_shipments` | `status`, `search`, `limit` (max 100) | Elenco con pagante, destinatario, città, CAP, tracking, corriere |
| `search_shipments` | ricerca testuale secondo lo schema dello strumento | Usa lo schema esposto dal connettore |
| `get_shipment` | `id` | Dettaglio completo della spedizione visibile all'account |
| `track_shipment` | `id` oppure `tracking_number` | Stato e cronologia tracking |
| `export_shipments` | `status`, `search`, `limit`, `format` (`csv`/`json`) | Testo tabellare, non un file |

Stati comuni: pending, picked_up, in_transit, out_for_delivery, delivered, cancelled.
Non esistono filtri per intervallo di date o per corriere negli strumenti indicati: se servono,
spiega il limite e filtra soltanto le righe già restituite, dichiarando che il filtro è parziale.
