## du 22/11/2022 au 28/11/2022
* recherche du sujet -> causes de décès dans le monde.
* recherche de données sur kaggle et sur internet en général -> https://www.kaggle.com/datasets/iamsouravbanerjee/cause-of-deaths-around-the-world.

## du 29/11/2022 au 08/12/2022
* Prototype des visualisations:
  - Sheet 1:
![Sheet 1](https://static.observableusercontent.com/files/0189db1f5048a79a4771948885bdaf4e8ce9f97f92c222a33438ce1f9a9dceff0ad3997af5d402cfdb5d87841e888d82284191140c52b665ff72e75a65786867)
  - Sheet 2:
![Sheet 2](https://static.observableusercontent.com/files/2090120cd0331d1eafd60ffb46f55248df0e002a5dc1a7f621e76afc7e950be3d24bb355b019015c0547cfa18e205bb74b87a69413ab6775b061abc4dfb734ce)
  - Sheet 3:
![Sheet 3](https://static.observableusercontent.com/files/af80f93da237b97cdafa80ab4604b020b015ab48652bcaf35567361325f675b193bb40a50e47be2f6f52f4a07d8131d8d87f74f01368646e9f00180f3c12ce42)
  - Sheet 4:
![Sheet 4](https://static.observableusercontent.com/files/0c5da3d24aa6edf0ba9fa903fd20c92814771b53e3576bf9a022a00742ad87464d9c4cf2d7e16884244fd5a67a6b052396d3119fec7acb74478fc9f4506cc293)
  - Sheet 5:
![Sheet 5](https://static.observableusercontent.com/files/0f5c5abbdab1fa616f9a4074a81ef584b1089e1c64ae4e9d39421b6b5dd6dc5bc69bf4e03365ca6992729c25ec35e2b5c28edfe063b2f6201606d17795e98a07)
* Chargement des données et visualisation rapide sous D3.
  - notebook observable: https://observablehq.com/d/f522a6762ec0ffa9

## 13/12/2022
* Pour certaines tâches de visualisation, il nous fallait le nombre d'individus par pays par an, nous avons donc cherché des données complémentaires -> https://www.kaggle.com/datasets/imdevskp/world-population-19602018. 

## 19/12/2022 au 23/12/2022
* Rédaction du [document de cadrage](https://github.com/Baragouine/projet-dataviz-death/wiki/Document-de-cadrage).
* Création du cahier d'avancement.
* Recherche de projets similaires.

## 24/12/2022
* Prétraitement des données: Fusion des deux datasets.
* Premier test de D3 en dehors de observable avec un scatterplot.

## 25/12/2022
* Implémentation incomplète de la geomap en D3 sous observable: https://observablehq.com/d/6a0e106fc3fad662.

## 26/12/2022
* Avancement de la geomap.

## 27/12/2022
* Fin de la geomap.
* Ajout de la geomap dans la github page.

## 28/12/2022
* Ajout du hover sur la geomap.
* Affichage des infos du pays survolé sur la geomap.
* Ajout du line chart associé à la geomap.

## 02/01/2023
* Création du scatterplot.

## 09/01/2023
* Amélioration du scatterplot.

## 13/01/2023 au 15/01/2023
* Application des modfifications proposée par le prof:
> - Utilisation d'un "double slider range" au lieu d'un pour la geomap.
> - Pour le sélecteur: soit c'est en "normal" (nombre de mort par cause dans l'intervalle de temps), soit en pourcentage, soit en logscale, avant on pouvait combiner pourcentage et logscale.
> - Finalisation du scatterplot et amélioration du scatterplot.
> - Ajout de nouvelle visualisation proposée par le prof pour voir les causes les plus mortelles et les tendances.

