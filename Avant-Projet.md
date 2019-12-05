# Projet de data visualisation
Structure inspirée du wiki de Nelly

## Contexte

- comment pourrait-on visualiser les liens entre les catégories et la mesure du temps ?
- comment pourrait-on visualiser les similarités et les différences entre les catégories ?
- comment pourrait-on visualiser l'évolution des views en lien avec l'actualité ?
- comment pourrait-on observer les tendances dans les catégories ?
- comment pourrait-on évaluer l'impact des mots dans le titre par rapport au nombre de vues ?
- comment pourrait-on montrer la part de l'industrie porno dans la consommation énergétique mondiale ?
- comment pourrait-on évaluer les termes chercher en fonction de la géographie ?

Axe principal : L'évolution de la consommation en fonction du temps

## Brainstorming

Idées pour récupérer des données:
- contacter des sites et demander à obtenir leurs traces
- créer nous-mêmes les traces en utilisant des API pour vérifier les nombres de vues à intervalles réguliers

## Esquisser les données

Les données seraient disponibles sur l'API de Pornhub. Dans le cas contraire nous les récupérerons par nos propres moyens en scrappant les pages Pornhub.

Ces données seront en JSON avec le titre, les catégories, le type (pro ou amateur) et une évolution dans le temps.
