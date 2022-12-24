## Problème abordé et besoin auquel nous répondons

Le problème abordé est la visualisation des causes de décès dans le monde à travers le temps (de 1990 à 2019). En effet aujourd'hui le taux de mortalité dans le monde est en pleine croissance, nous aimerions donc proposer un outil qui permet de visualiser les pays, les causes, leurs évolutions afin d'aider à identifier les informations pertinentes pour l'utilisateur.

## Public cible et tâches qui seront possibles grâce au projet

L'outil est destiné au grand public, plus précisément il est destiné à toute personne s'intéressant à la mortalité dans le monde et qui sait lire un graphique simple.  
Les tâches possibles:  
* Visualiser l'évolution du nombre de décès ou du taux de mortalité d'un pays en fonction du temps avec la possibilité de faire une visualisation de l'évolution détaillée (du nombre de décès ou du taux de mortalité d'un pays en fonction du temps soit une courbe par cause de mortalité).
* Comparer les pays par rapports au nombre de décès pour des causes données pour une année via une carte géographique colorée en fonction du nombre de morts (pour les causes séléctionnées).
* Visualiser les corrélations (relations) entre les causes de décès.

## Sources de données choisies

Nous avons identifié deux sources de données:
* "Cause of Deaths around the World (Historical Data)" sur kaggle: cette source de données contient les causes de décès dans le monde de 1990 à 2019, ce qui nous permet de répondre à une très grande partie de notre problématique malheureusement nous n'avons pas la taille de la population de chaque pays nous ne pouvons donc directement pas calculer la proportion de mort, aussi nous n'avons les informations que sur les 30 dernières années.
* "World Population 1960-2018" sur kaggle: cette source de données donne la taille de la population de chaque pays du monde de 1960 à 2017, ce qui complète le dataset précédent, malheureusement les données de l'année 2019 nous manquent.

Nous allons fusionner ses deux datasets.  

Si jamais nous avons des imprévus liés aux données nous allons utiliser un outil comme openrefine ou python pour résoudre les problèmes liés aux données.

## Travaux importants liés au projet

Voici trois projets liés au nôtre:
* Un premier projet (de visualisation) qui s'appelle "Moteur de recherche des personnes décédées" (un exemple de visualisation: https://deces.matchid.io/search?view=agg&q=goerge), pour un nom donné nous avons la visualisation des caractéristiques des personnes portant le même nom décédé en France (mois de décès, département de naissance, date de décés, ...) avec différents types de diagrammes, ce projet semble intéressant par rapport au notre car nous partageons des visualisations. Une amélioration de cet outil serait de l'étendre à tous les pays du monde.

* Un deuxième projet (de visualisation) qui s'appelle "Nombre de décès quotidiens" (liens: https://www.insee.fr/fr/statistiques/4931039?sommaire=4487854), ce projet offre plusieurs visualisations sur le nombre de décès quotidiens en France, ce projet semble intéressant par rapport au notre car nous souhaitons pour certaines de nos visualisations faire des visualisations similaires. Une amélioration de cet outil serait d'offrir à l'utilisateur de voir plus de détails sur les visualisations.

* Un troisième projet (de visualisation) qui s'appelle "Visualisations interactives de données de COVID-19" (liens: https://sante-infobase.canada.ca/covid-19/international/), ce projet offre une visualisation sous forme de carte du monde du nombre de cas et de décès et une courbe d'évolution du nombre de cas covid (ou de décès) pour un pays donné. Ce projet semble intéressant par rapport au notre car nous souhaitions faire exactement la même visualisation (pour la carte du monde et l'évolution) mais pour des données différentes. Une amélioration de cet outil serait de proposer la possibilité de zoomer car nous avons du mal à survoler avec la souris les petits pays (ex: Comores).

## Organisation
* Les moyens de communication mis en place sont: Discord (appel vocal et chat).
* Nous avons prévu de travailler 1 jour sur 3 de notre temps libre, les deux autres jours nous allons travailler nos deux autres projets.
* Les rôles de chaque membre du groupe:
  - Abdullatief Noauffal: Lead developer (intervient partout)
  - El-Azouzi Mohamed: Rédaction, Design (intervient partout)
  - Korichi Ilyes: IHM, pré-traitement (intervient partout)
  - Said Raoufdine: Chef de groupe (intervient partout)

## Scan des esquisses finales
