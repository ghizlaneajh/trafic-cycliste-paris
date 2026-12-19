# Trafic cycliste à Paris — Python, géospatial et Power BI

Analyse des compteurs vélo permanents de la Ville de Paris, croisés avec le Baromètre vélo 2025 (FUB) et la météo Météo-France, pour identifier les zones et périodes d'affluence, les points dangereux perçus et prioriser les aménagements cyclables.

> Projet fil rouge du cursus Data Analyst Mines Paris — travail d'équipe : **Ghizlane AJOUHI et 2 collaborateurs** (voir [AUTHORS.md](AUTHORS.md)).
> Portfolio : https://ghizlane-ajouhi.fr

## Résultats clés
- **885 244 comptages horaires**, **67 sites**, **98 compteurs**, septembre 2024 – septembre 2025.
- Plus de **23 000 points** du Baromètre vélo rapprochés des compteurs par jointure géospatiale (rayon retenu : **125 m**, testé de 25 à 300 m).
- **Score météo sur 100** : température 40 points, précipitations 40, vent 20 — sensibilité du trafic mesurée site par site.
- Saturation évaluée aux seuils Cerema de **1 500 et 3 000 cyclistes/jour** ; études de cas Quai d'Orsay, boulevard Diderot, boulevard de Sébastopol.
- Tableau de bord Power BI : **9 pages, 79 visuels, 57 mesures DAX**, modèle en étoile (11 tables).

![Page d'accueil du tableau de bord Power BI](docs/captures/01-accueil.png)
![Météo et mobilité](docs/captures/02-meteo-mobilite-note-globale.png)
![Sensibilité météo par site](docs/captures/06-sensibilite-meteo.png)
![Focus site](docs/captures/07-focus-site.png)

## Ma contribution — Ghizlane AJOUHI
- **Géolocalisation spatiale** : rapprochement des points du Baromètre et des commentaires usagers avec les sites de comptage (jointure géospatiale, polygones, rayon d'analyse).
- **Création du score météo** (température / pluie / vent) et des indicateurs de sensibilité.
- Nettoyage et structuration des données (Python/Pandas, Power Query), modèle Power BI et mesures DAX.

## Questions traitées
- Quand et où le trafic cycliste est-il le plus dense (heures, jours, saisonnalité, météo) ?
- Où les cyclistes signalent-ils des points dangereux ou satisfaisants ?
- Les zones de fort comptage coïncident-elles avec les zones de danger perçu ?
- Que disent les commentaires libres des cyclistes près des compteurs ?

## Structure
```
notebooks/     01 à 08 : découverte, exploration, baromètre, météo, géospatial, jointure 125 m
utilitaires/   Fonctions Python partagées (fichiers, exploration, géo, export PDF)
references/    Métadonnées des jeux de données et notes de préparation
data/          Sources et reconstruction : voir data/README.md
reports/       Rapport Power BI au format PBIP : voir reports/README.md
docs/captures/ Captures du tableau de bord Power BI
```

## Données
- Comptage vélo, Ville de Paris (Open Data) : https://opendata.paris.fr/explore/dataset/comptage-velo-donnees-compteurs
- Baromètre vélo 2025, FUB (Paris / département 75)
- Météo-France (Paris, 2024-2025)

Détail et procédure de reconstruction : [data/README.md](data/README.md).

## Démarrage
```bash
pip install -r requirements.txt
```
Télécharger les données brutes (voir `data/README.md`), puis exécuter les notebooks dans l'ordre numéroté, de `01_decouverte.ipynb` à `08_rapprochement_commentaires_sites.ipynb`.

## Rapport Power BI
Ouvrir `reports/Rapport_trafic_cycliste.pbip` dans Power BI Desktop et actualiser. Captures des pages principales dans `docs/captures/`.
