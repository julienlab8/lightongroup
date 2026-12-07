# LIGHT ON · lightongroup.com

Page d'accueil du groupe LIGHT ON : elle présente les quatre univers et renvoie vers leurs sites.

- LIGHT ON TRI : https://www.lightontri.com/
- LIGHT ON RUN : https://www.lightonrun.com/
- LIGHT ON TRAIL : https://www.lightontrail.com/
- LIGHT ON BIKE : https://www.lightonbike.com/ (patch « Nouveau 2027 »)

Site statique (une page HTML, pas de build). Aperçu local : `python3 -m http.server 8080` à la racine, puis http://localhost:8080.

## Contenu

- `index.html` : toute la page (styles et script inclus).
- `assets/logo/` : `light-on.svg` = logo groupe officiel (Drive « Logo LIGHT ON / SVG / LIGHT_ON-02 », blanc + orange). Les logos TRI, RUN, TRAIL et BIKE sont repris de leurs sites.
- `assets/fonts/` : Lemon Milk (titres) et Roboto (textes), mêmes fichiers que les autres sites.
- `assets/img/` : une photo par univers, reprise du site concerné (`hero.webp` = départ du TRI Madine).

## Mettre à jour

- Dates de la saison : cartes des univers, section « Calendrier 2027 » et liste `events` du script en bas de page (bandeau « Prochain départ », qui passe seul à l'événement suivant).
- DA : noir `#232323`, orange `#ed5f3e`, Lemon Milk + Roboto, `<em>` pour le mot orange des titres, pas d'italique, pas de superlatifs, pas d'animation de fondu au défilement. Charte complète : Drive « Charte LIGHT ON.pdf » (angles droits, pas de rond, pas d'ombre ni de halo, filets fins avec trait orange, chiffres orange et étoiles blanches en exposant, coupe en biais une seule fois par page : ici le patch « Nouveau » de BIKE).
