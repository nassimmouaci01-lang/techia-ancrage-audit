# Ancrage du journal d'audit de TechIA

Ce dépôt est tenu par TechIA (hellotechia.fr). Il ne contient **aucune donnée client**.

Le journal d'audit de TechIA est chaîné : chaque ligne contient l'empreinte SHA-256 de la
précédente. Chaque matin, l'empreinte de la dernière ligne du journal est ajoutée au
fichier `ancrages.csv` :

| colonne | contenu |
|---|---|
| `date` | jour de l'ancrage (heure de Paris) |
| `ligne` | numéro de la dernière ligne du journal ce jour-là |
| `empreinte_sha256` | empreinte de cette ligne |

Une même date peut apparaître deux fois si un premier essai a été repris : les deux lignes
sont des points valides de la même chaîne.

## Vérifier

L'historique de ce dépôt est protégé (ni suppression ni réécriture). La date de chaque ligne est
celle du commit GitHub qui l'a ajoutée. Pour vérifier qu'une ligne du journal d'audit n'a pas été
modifiée après coup, TechIA peut recalculer la chaîne jusqu'au numéro de ligne publié : l'empreinte
obtenue doit être identique à celle de ce fichier.

Le rapport mensuel envoyé à chaque client rappelle la dernière empreinte publiée.
