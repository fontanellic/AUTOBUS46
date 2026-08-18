# SETA 46 LIVE

Pagina web che mostra sulla mappa la posizione realtime della linea RE46 del bacino SETA Reggio Emilia.

## Pubblicazione
Il file `index.html` può essere pubblicato su un hosting statico (per esempio GitHub Pages o Cloudflare Pages).

## Nota tecnica
Il codice legge il feed GTFS-Realtime JSON:
https://proxy.busone.app/seta-re/gtfs-rt/vehicle-positions.json

Filtra:
route_id === "RE46"

e aggiorna la posizione ogni 15 secondi.

Il feed è un servizio rielaborato da BusOne, non un'API ufficiale pubblicizzata da SETA.
