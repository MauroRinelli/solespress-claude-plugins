# Solship — Corrieri e piattaforme

Questo documento descrive le voci presenti nel codice del TMS. Non è una statistica delle spedizioni effettuate e non attesta l'abilitazione corrente all'acquisto o all'emissione.

## Corrieri nel catalogo predefinito

1. Solespress
2. BRT
3. Poste Italiane
4. FedEx
5. GLS Pisa
6. GLS Livorno
7. DHL Express
8. UPS
9. HR Parcel
10. Spring
11. Colissimo
12. TNT
13. Sailpost
14. InPost
15. Hermes
16. Spring CDS

GLS Pisa e GLS Livorno sono voci distinte. Spring e Spring CDS sono voci distinte del catalogo.

## Ulteriori denominazioni nell'interfaccia

- GLS: denominazione generica nell'inserimento manuale.
- SDA: presente nell'inserimento manuale.
- Onexpress: presente nell'inserimento manuale.
- PostNL: presente nell'inserimento manuale.
- Cargus: presente nella mappa dei corrieri della pagina tracking.
- Bring Pick Up: presente nella mappa dei corrieri della pagina tracking.

La presenza nell'interfaccia non significa integrazione per l'emissione di una lettera di vettura.

## Piattaforme multicarriere

- PaccoFacile: piattaforma multicarriere, presente anche come voce nel catalogo predefinito.
- SendCloud: piattaforma multicarriere con selezione dei servizi dall'account.

Le piattaforme sono distinte dal vettore che esegue il trasporto. Questo documento non include elenchi dinamici di servizi, tariffe o disponibilità.

## Classificazioni

“Da verificare” è una classificazione provvisoria, non un corriere.

## Fonti del repository

- artifacts/api-server/backend/config/seedData.js
- artifacts/solship/public/js/components/NewShipmentPage.js
- artifacts/solship/public/js/components/TrackingPage.js
- .agents/skills/corrieri-sendcloud-paccofacile/SKILL.md
