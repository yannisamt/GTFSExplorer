# GTFS Explorer

Visualiseur GTFS statique et GTFS-Realtime, 100 % côté client (HTML/CSS/JavaScript, sans build).

## Lancer

- **Simple** : ouvrir `index.html` (connexion requise pour la carte).
- **Avec proxy CORS et cookies** : `python3 proxy/server.py` puis http://localhost:8000 (le proxy est détecté automatiquement).
- **Proxy avec `index.html` ouvert par double-clic** : ajouter `--allow-file-origin`, puis saisir `http://localhost:8000/proxy?url={url}` dans « Proxy CORS ».
- **En ligne** : déposer le dossier sur un hébergement statique ; pour un proxy, voir `proxy/cloudflare-worker.js`.

Les URL en `http://` ne sont pas accessibles depuis une page `https://` sans proxy.

## Organisation

| Fichier | Rôle |
|---|---|
| js/worker.js | lecture ZIP/CSV, indexation, export GTFS filtré |
| js/data.js | fusion des flux, calendrier, véhicules, passages |
| js/realtime.js | décodeur GTFS-RT, retards, alertes |
| js/map.js, inspector.js | carte et fiches |
| js/view-*.js, health.js | accueil, tableaux, calendrier, timeline, santé |
| js/storage.js, io.js | mémorisation (IndexedDB, localStorage, cookies), imports, exports |
| js/planner.js, view-planner.js | calculateur d'itinéraire (RAPTOR) |
| js/view-file.js | volet Fichier |
| icons/, js/icons.js | Fluent System Icons (Microsoft, MIT) |
| js/ribbon.js, app.js | ruban et événements |
| js/i18n.js | langues de l'interface : anglais (défaut), français, espagnol, allemand, italien, portugais |

## Limites

- Les véhicules théoriques sont calculés à partir des horaires, ce ne sont pas des positions réelles.
- Avec plusieurs flux actifs, l'horloge suit le fuseau du premier.
- Itinéraires : marche estimée à vol d'oiseau (+25 %), sans réseau piéton ; tarifs et correspondances propres à une ligne (transfers.txt) non pris en compte.
- « Feed Health » ne remplace pas le validateur officiel MobilityData.
