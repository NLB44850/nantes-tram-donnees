# nantes-tram-donnees

Mises à jour publiques de l'application **Nantes Tram Mobile** (simulateur de conduite de tramway).
L'application lit `manifeste.json` au démarrage et télécharge ce qui a changé.
Ce dépôt ne contient pas le code du jeu.

- `manifeste.json` : version du contenu, dernière version de l'application, liste des fichiers (taille, SHA-256).
- `donnees/` : données lues par le jeu.
- Releases : fichiers APK Android.

## Sources et licences des données

- Horaires (`L1_horaires.json`) : Naolib / Nantes Métropole, GTFS — ODbL.
- Rues, trottoirs, passages (`vie.json`) : © contributeurs OpenStreetMap — ODbL ; IGN BD TOPO — Licence Ouverte 2.0.
- Décor de l'application : IGN (Licence Ouverte 2.0), OpenStreetMap (ODbL), Panoramax (CC BY-SA 4.0), Poly Haven (CC0).

Les bases dérivées de données ODbL restent sous ODbL.
