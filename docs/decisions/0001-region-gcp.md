# 0001 – Localisation des données GCP : multi-région EU

- Date : 2026-12-19
- Statut : accepté

## Contexte
Le projet stocke mes données personnelles Garmin (activités, sommeil,
fréquence cardiaque) dans Cloud Storage puis BigQuery. La localisation
d'un jeu de données BigQuery ne se change pas après création, il faut
donc la choisir avant tout stockage.

## Options envisagées
1. Multi-région EU : localisation `EU`, gérée par Google dans l'UE.
   + souple, aucune contrainte de pays
   - je ne choisis pas le site de stockage
2. Région unique Paris (`europe-west9`) :
   + données localisées en France
   - moins souple, et la localisation reste définitive

## Décision
Cloud Storage et BigQuery utilisent la multi-région `EU`.

## Raisons
- Les données restent dans l'Union européenne, ce qui convient à des
  données de santé personnelles.
- Le volume est faible et la latence sans importance : la précision
  d'un site unique n'apporte rien ici.
- Moins de contraintes de configuration pour un projet d'apprentissage.

## Conséquences
- Même localisation (`EU`) pour le bucket et les jeux de données
  BigQuery, pour éviter les erreurs de chargement.
- Changer de localisation plus tard imposerait de recopier les données.
- Les services de calcul (Cloud Run, Scheduler) ont une région précise :
  elle sera choisie à l'étape d'automatisation, dans l'UE, et notée
  dans une décision séparée.