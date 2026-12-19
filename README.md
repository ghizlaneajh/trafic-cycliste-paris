# Trafic cycliste à Paris

Analyse des données des compteurs vélo permanents de la Ville de Paris, croisées avec le Baromètre vélo 2025 (FUB) et la météo, pour visualiser les horaires et zones d'affluence et aider à prioriser les améliorations des aménagements cyclables.

> Projet fil rouge — cursus Data Analyst (Mines Paris). Travail d'équipe : voir [AUTHORS.md](AUTHORS.md) (Ghizlane AJOUHI et 2 collaborateurs).

## Questions traitées
- Quand et où le trafic cycliste est-il le plus dense (heures, jours, saisonnalité, météo) ?
- Où les cyclistes signalent-ils des points dangereux (points rouges) ou satisfaisants (points verts) ?
- Les zones de fort comptage coïncident-elles avec les zones de danger perçu ? (jointure spatiale, rayon 125 m autour des sites de comptage)
- Que disent les commentaires libres des cyclistes près des compteurs ?

## Structure
```
notebooks/     Exploration, préparation, jointures spatiales, météo, baromètre (sorties effacées)
utilitaires/   Fonctions Python partagées (fichiers, exploration, géo, export PDF)
references/    Métadonnées des jeux de données et notes de préparation
data/          Sources et reconstruction : voir data/README.md (brut non versionné)
reports/       Rapport Power BI au format PBIP : voir reports/README.md
```

## Données
- Comptage vélo, Ville de Paris (Open Data) : https://opendata.paris.fr/explore/dataset/comptage-velo-donnees-compteurs
- Baromètre vélo 2025, FUB (Paris 75056 / département 75)
- Météo-France (Paris, 2024-2025)

Détail et procédure de reconstruction : [data/README.md](data/README.md).

## Démarrage
```bash
pip install -r requirements.txt
```
Puis télécharger les données brutes (voir `data/README.md`) et exécuter les notebooks dans l'ordre : préparation/exploration → baromètre/météo → jointures spatiales → rapprochement commentaires/sites.

## Rapport Power BI
Ouvrir `reports/Rapport_trafic_cycliste.pbip` dans Power BI Desktop et actualiser. Le `.pbix` binaire n'est pas versionné (voir `reports/README.md`).

## Version nettoyée
Cette copie a été préparée pour relecture externe : sorties de notebooks effacées, données brutes/lourdes et binaires retirés, chemins locaux et tout jeton/secret expurgés. Avant publication, revérifier les paramètres de connexion Power BI et ne jamais committer de jeton (voir `.gitignore`).
