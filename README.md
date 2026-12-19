# Anticiper la saturation cycliste à Paris pour mieux aménager la ville

Analyse des compteurs vélo permanents de la Ville de Paris, croisés avec le Baromètre vélo 2025 (FUB) et la météo Météo-France, pour identifier les zones et périodes d'affluence, les points dangereux perçus et prioriser les aménagements cyclables.

> Projet fil rouge du cursus Data Analyst Mines Paris — travail d'équipe : **Ghizlane AJOUHI et 2 collaborateurs** (voir [AUTHORS.md](AUTHORS.md)).
> Portfolio : https://ghizlane-ajouhi.fr · Rapport portfolio (28 pages) : [docs/Rapport-Mines-Paris-Trafic-cycliste_Portfolio_Ghizlane-AJOUHI.pdf](docs/Rapport-Mines-Paris-Trafic-cycliste_Portfolio_Ghizlane-AJOUHI.pdf)

## Conclusions

1. **Le réseau est fortement hiérarchisé** : le site le plus fréquenté attire environ 28 fois le trafic des axes secondaires les moins fréquentés. Quais, ponts, radiales du Vélopolitain et portes sud concentrent les flux ; plusieurs axes dépassent durablement les seuils Cerema de 1 500 et 3 000 cyclistes/jour.
2. **La pratique est d'abord pendulaire** : les jours ouvrés dominent, avec des pointes le matin et le soir ; le week-end est nettement plus faible. Dimensionner sur une moyenne hebdomadaire masquerait le besoin réel aux heures de pointe.
3. **La météo agit en effet composite** : température, pluie et vent doivent être lus ensemble (score météo sur 100). Attribuer une variation à la seule pluie serait un raccourci.
4. **Les sites réagissent différemment** : le Quai d'Orsay est exposé aux conditions, le boulevard de Sébastopol est saturé, le boulevard Diderot reste fréquenté malgré des problèmes de sécurité signalés, parce que le trajet est contraint.
5. **Le qualitatif change la priorisation** : un axe moyen en volume mais dangereux aux carrefours peut passer avant un axe plus fréquenté mais déjà bien aménagé. 42 sites sur 67 disposent d'au moins un commentaire d'usager dans un rayon de 125 m.

Recommandation qui en découle : prioriser élargissement/séparation sur les axes saturés de façon répétée, traiter les carrefours et discontinuités signalés même à flux moyen, et suivre l'effet des aménagements avant/après avec les mêmes seuils dans le tableau de bord.

## Résultats clés

- **885 244 comptages horaires**, **67 sites**, **98 compteurs**, septembre 2024 – septembre 2025.
- Plus de **23 000 points** du Baromètre vélo rapprochés des compteurs par jointure géospatiale (rayon retenu : **125 m**, testé de 25 à 300 m).
- **Score météo sur 100** : température 40 points, précipitations 40, vent 20 — sensibilité du trafic mesurée site par site.
- Saturation évaluée aux seuils Cerema de **1 500 et 3 000 cyclistes/jour** ; études de cas Quai d'Orsay, boulevard Diderot, boulevard de Sébastopol.
- Tableau de bord Power BI : **9 pages, 79 visuels, 57 mesures DAX**, modèle en étoile (11 tables).

![Page d'accueil du tableau de bord Power BI](docs/captures/01-accueil.png)
*Accueil — vue réseau : flux, carte des compteurs et filtres par site et période.*

![Météo et mobilité](docs/captures/02-meteo-mobilite-note-globale.png)
*Météo et mobilité — le score météo global (température, pluie, vent) lu avec la fréquentation.*

![Sensibilité météo par site](docs/captures/03-sensibilite-meteo.png)
*Sensibilité météo — quels sites perdent le plus de trafic quand les conditions se dégradent.*

![Focus site](docs/captures/04-focus-site.png)
*Focus site — diagnostic d'un compteur : profil horaire, seuils de saturation et commentaires d'usagers à proximité.*

## Ma contribution — Ghizlane AJOUHI

- **Géolocalisation spatiale** : rapprochement des points du Baromètre et des commentaires usagers avec les sites de comptage (jointure géospatiale, comptage des compteurs dans les polygones, rayon d'analyse).
- **Création du score météo** (température 40 / pluie 40 / vent 20) et des mesures DAX de sensibilité associées : `Sensibilité à la météo (points de %)`, `Sensibilité à la pluie (points de %)`, `Effet observé`.
- Nettoyage et structuration des données (Python/Pandas, Power Query), modèle Power BI en étoile et pages Météo et mobilité / Sensibilité météo du tableau de bord.

Le reste du projet (exploration, analyse textuelle, hébergement du dépôt d'équipe, détermination du rayon de 125 m) relève de l'équipe : voir [AUTHORS.md](AUTHORS.md).

## Questions traitées

- Quand et où le trafic cycliste est-il le plus dense (heures, jours, saisonnalité, météo) ?
- Où les cyclistes signalent-ils des points dangereux ou satisfaisants ?
- Les zones de fort comptage coïncident-elles avec les zones de danger perçu ?
- Que disent les commentaires libres des cyclistes près des compteurs ?

## Structure

```
notebooks/     00 démonstration, puis 01 à 08 : découverte, exploration, baromètre, météo, géospatial, jointure 125 m
utilitaires/   Fonctions Python partagées (fichiers, exploration, géo, export PDF)
references/    Métadonnées des jeux de données et notes de préparation
data/          Sources, échantillon de démonstration et reconstruction : voir data/README.md
reports/       Rapport Power BI au format PBIP : voir reports/README.md
docs/          Rapport portfolio PDF et captures du tableau de bord
```

## Données

- Comptage vélo, Ville de Paris (Open Data) : https://opendata.paris.fr/explore/dataset/comptage-velo-donnees-compteurs
- Baromètre vélo 2025, FUB (Paris / département 75)
- Météo-France (Paris, 2024-2025)

Détail, échantillon versionné et procédure de reconstruction : [data/README.md](data/README.md).

## Démarrage

```bash
pip install -r requirements.txt
python -m spacy download fr_core_news_md   # modèle français, une seule fois
```

Vérification rapide après clone : exécuter `notebooks/00_demonstration.ipynb` (échantillon dans `data/sample/`, aucune donnée brute requise). Pour l'analyse complète, télécharger les données brutes (voir `data/README.md`), puis exécuter les notebooks dans l'ordre numéroté, de `01_decouverte.ipynb` à `08_rapprochement_commentaires_sites.ipynb`.

## Rapport Power BI

Ouvrir `reports/Rapport_trafic_cycliste.pbip` dans Power BI Desktop, renseigner une fois le paramètre **DossierProjet** (dossier racine du dépôt cloné, via Transformer les données > Gérer les paramètres), puis actualiser : les tables lisent les CSV locaux de `data/processed/`. Captures des pages principales dans `docs/captures/`.


## Graphiques clés

![Carte des compteurs](notebooks/images/carte_compteurs.png)

*Carte des compteurs : le réseau est concentré sur quelques axes majeurs.*

![Débit souhaité et aménagements](notebooks/images/debit_souhaite_amenagements.png)

*Débit souhaité et aménagements : le ressenti des usagers éclaire la priorisation.*
