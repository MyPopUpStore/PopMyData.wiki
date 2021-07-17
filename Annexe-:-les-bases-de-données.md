Présentation des bases de données Open Data utilisées par l'outil pour calculer l'indice d'attractivité, créer les points d'intérêt dans la cartographie et rechercher les coordonnées d'une personne morale propriétaire d'un local.

Chaque tableau présente :
- *id* : identifiant de la base de donnée,
- *Nom* : intitulé de la base de donnée,
- *Actualisation* : Indique si la mise à jour des données se fait 
   - automatiquement via leur **API**
   - manuellement via des ETL prévus dans KNIME (**KNIME**)
   - ou si la donnée n'est pas actualisée sur le même lien et devrait faire l'objet de rechercher et d'adaptation (**FIXE**)
- *Périodicité* : quelle est la périodicité de mise à jour des données.
- *Lien* : lien vers la base de donnée open source.

# Les bases de données de l'indice d'attractivité

## Open Data Nationales
id | Nom | Actualisation | Périodicité | Lien
---|-----|---------------|-------------|-----
1 | Base de données des commerces ouverts (Banco)| KNIME | Quotidienne | https://www.data.gouv.fr/fr/datasets/base-nationale-des-commerces-ouverte/
2 | Base permanente des équipements (BPE) | KNIME | Annuelle | https://www.insee.fr/fr/statistiques/3568650?sommaire=3568656&q=bae+permanente+des+equipements#consulter-sommaire
3 | Base nationale des lieux de stationnement | Fixe | Annuelle | https://transport.data.gouv.fr/datasets/base-nationale-des-lieux-de-stationnement
4 | Activité des résidents en 2017 | Fixe | Inconnue | https://www.insee.fr/fr/statistiques/4799323#consulter
5 | Revenus, pauvreté et niveau de vie en 2018 | Fixe | Inconnue | https://www.insee.fr/fr/statistiques/5055909#consulter

## Open Data Paris
id | Nom | Actualisation | Périodicité | Lien
---|-----|---------------|-------------|-----
6 | Stations et gares de métro, RER et Tramway de la région Ile de France | FIXE | Inconnu | https://www.data.gouv.fr/fr/datasets/stations-et-gares-de-metro-rer-et-tramway-de-la-region-ile-de-france/
7 | Accessibilité des arrêts de bus RATP | API | Continue | https://data.ratp.fr/explore/dataset/accessibilite-des-arrets-de-bus-ratp/
8 | Validations sur le réseau ferré (2eme semestre 2019) | Fixe | Semestrielle | https://data.iledefrance-mobilites.fr/explore/dataset/validations-sur-le-reseau-ferre-profils-horaires-par-jour-type-1er-sem/
9 | Vélib: Disponibilité temps réel | API | Continue | https://opendata.paris.fr/explore/dataset/velib-disponibilite-en-temps-reel/table/?disjunctive.name&disjunctive.is_installed&disjunctive.is_renting&disjunctive.is_returning&disjunctive.nom_arrondissement_communes


## Open Data Bordeaux
id | Nom | Actualisation | Périodicité | Lien
---|-----|---------------|-------------|-----
10 | Arrêt physique sur le réseau SAEIV | API | Continue | https://opendata.bordeaux-metropole.fr/explore/dataset/sv_arret_p/information/
11 | Station VCUB en temps réel | API | Continue | https://opendata.bordeaux-metropole.fr/explore/dataset/ci_vcub_p/information/

## Open Data Lille
id | Nom | Actualisation | Périodicité | Lien
---|-----|---------------|-------------|-----
12 | Arrêts physiques ilevia | API | Continue | https://opendata.lillemetropole.fr/explore/dataset/ilevia-physicalstop/
13 | Localisation des stations de métro | API | Continue | https://opendata.lillemetropole.fr/explore/dataset/stations-metro/
14 | V'Lille: Disponibilité en temps réel | API | Continue | https://opendata.lillemetropole.fr/explore/dataset/vlille-realtime/
15 | Nombre de validations par arrêts de métro et de tramway | Fixe | Inconnu | https://www.data.gouv.fr/fr/datasets/nombre-de-validations-par-arrets-de-metro-et-de-tramway/

# Les bases de données des coordonnées
id | Nom | Actualisation | Périodicité | Lien
---|-----|---------------|-------------|-----
16 | Fichiers des locaux et des parcelles des personnes morales | KINME | Annuelle | https://www.data.gouv.fr/fr/datasets/fichiers-des-locaux-et-des-parcelles-des-personnes-morales/#_
17 | Pappers  | API | Continue | https://www.pappers.fr/api
