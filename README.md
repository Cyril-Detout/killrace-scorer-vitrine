<img alt="Killrace Scorer : les captures entrent, les points sortent" src="images/banniere.webp" width="100%">

# 🏆 Killrace Scorer, vitrine du projet

**Compter les points d'un tournoi Warzone à partir des captures d'écran.**

![Le podium de la soirée : les trois meilleures parties](images/killrace-scorer-podium.webp)

> Ce dépôt présente le projet. Il contient la documentation et des captures, **pas le code**. Tournoi de démonstration : équipes, pseudos et scores inventés.

## 🎯 Le problème

Après chaque partie, il fallait 7 à 8 manipulations pour envoyer les captures, puis calculer les points à la main. Une capture incomplète pouvait être refusée par l'organisateur.

## 🎮 Ce que fait l'outil

| Étape | Ce qui se passe |
|---|---|
| 1. Partager | Les captures partent du téléphone vers le Mac |
| 2. Lire | L'outil lit les chiffres sur l'image (OCR) |
| 3. Vérifier | Il contrôle que la capture respecte le règlement |
| 4. Calculer | Il applique le barème du tournoi |
| 5. Valider | Je relis, je corrige si besoin, je décide |
| 6. Publier | Discord reçoit les meilleures parties |

![L'écran de vérification avant envoi](images/killrace-scorer-verification.webp)

## 📊 En vrai

- **5 soirées de tournoi** jouées avec l'outil.
- **1 143 points** comptés au 3e tournoi : le même total que l'organisateur.
- **321 tests automatiques**, tous réussis le 25 décembre 2026.

## 📚 Documentation

| Document | Pour quoi faire |
|---|---|
| [Architecture](docs/ARCHITECTURE.md) | Comprendre comment c'est construit |
| [Décisions](docs/DECISIONS.md) | Savoir pourquoi c'est fait ainsi, et ce qui a raté |

## 🎼 Qui a fait quoi

**Moi :** le besoin, les règles, les choix, les essais en tournoi et la validation.
**Mes agents IA :** l'écriture du code, sous ma direction.

[Portfolio](https://portfolio.cissouhub.cloud/technique/)
