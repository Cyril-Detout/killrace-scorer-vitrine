# Architecture

L'application tourne en local, sur un Mac. Le téléphone lui envoie les captures par le Wi-Fi de la maison.

<picture>
  <source media="(max-width: 600px)" srcset="../images/architecture-telephone.webp">
  <img alt="Le téléphone envoie les captures au Mac : API locale, lecture d'image, tableau enregistré dans SQLite, contrôle du règlement. Une partie non conforme est signalée, hors du total. Sinon le barème calcule les points, je vérifie, et Discord reçoit le résultat" src="../images/architecture.webp" width="100%">
</picture>

## Les briques

| Brique | Rôle | Technique |
|---|---|---|
| Réception | Recevoir les captures, dans n'importe quel ordre | FastAPI |
| Lecture d'image | Trouver chaque texte et sa position | Apple Vision, sur le Mac |
| Remise en tableau | Relier chaque chiffre à la bonne colonne | Positions des textes |
| Conformité | Contrôler l'heure, la télémétrie et les deux onglets | Règles écrites |
| Barème | Appliquer les points du tournoi | Règles écrites |
| Stockage | Garder tournois, parties et captures | SQLite |
| Publication | Envoyer le résultat | Webhook Discord |

## Lire l'affiche d'un tournoi

Chaque organisateur a sa mise en page. L'affiche du barème est donc lue par un modèle Claude, puis chaque valeur est contrôlée. Sans réseau, une lecture locale prend le relais, et l'écran le dit.

C'est la seule image envoyée à une IA en ligne. **Les captures de partie sont lues sur le Mac.**

## Les données

- Les captures et l'historique sont stockés sur le Mac.
- L'adresse du webhook Discord est un secret : elle n'est jamais dans le code.
- Vers Discord, rien ne part sans validation.
