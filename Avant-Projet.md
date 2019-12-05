# Projet de data visualisation
Structure inspirée du wiki de Nelly

## Contexte

- comment pourrait-on visualiser les liens entre les langages de programmation au fur et à mesure du temps ?
- comment pourrait-on visualiser les similarités et les différences entre les langages de programmation ?
- comment pourrait-on visualiser l'évolution des langages de programmation depuis les débuts ?
- comment pourrait-on personnaliser l'expérience utilisateur de GitHub ?
- comment pourrait-on observer les tendances dans les langages de programmation ?
- comment pourrait-on recommander des langages de programmation à un utilisateur selon ses projets ?
- comment pourrait-on visualiser les familles de langages (selon les projets des développeurs et non selon leurs caractéristiques) ?
- comment pourrait-on faciliter la comparaison des langages de programmation ?
- comment pourrait-on évaluer la répartition des langages ?
- comment pourrait-on aider l'utilisateur ?

Question retenue : comment pourrait-on visualiser les liens entre les langages de programmation au fur et à mesure du temps ?

## Brainstorming

Pour ce brainstorming, les langages utilisés font référence aux lanages utilisés dans un projet. Pour que les visualisations soient pertinentes, nous combinerons les données de beaucoup de projets.

- lien entre les langages utilisés (pourcentage du langage par rapport au reste du projet)
- lien avec la taille du projet
- lien avec le nombre de contributeurs du projet
- lien avec l'utilisation (ou non) de l'intégration continue sur le projet
- lien avec le "rating" du projet
- lien avec le nombre de fork du projet
- lien avec la date de création du projet
- lien avec le trafic sur le projet
- lien avec le nombre de "watch"
- lien avec le nombre de "suscribers"

## Esquisser les données

Les données sont disponibles sur l'API de GitHub à l'adresse suivante : https://api.github.com. Les données sont au format JSON et peuvent être requêtées via l'API.

Pour accéder aux données d'un utilisateur en particulier : https://api.github.com/users/{user}

Pour accéder aux projets d'un utilisateur en particulier : https://api.github.com/users/{user}/repos

Pour chaque projet d'un utilisateur, il est possible d'avoir accès :

- aux taux des langages utilisés : https://api.github.com/repos/{owner}/{repo}/languages
- à la taille du projet : https://api.github.com/users/{owner}/repos[indice du projet]["size"]
- au nombre de contributeurs : https://api.github.com/repos/{owner}/{repo}/contributors
- à l'utilisation de la CI :
- au rating du projet : https://api.github.com/repos/{owner}/{repo}["stargazers_count"]
- au nombre de fork : https://api.github.com/users/{owner}/repos[indice du projet]["forks_count"]
- à la date de création : https://api.github.com/users/{owner}/repos[indice du projet]["created_at"]
- au trafic :
- au nombre de watch : https://api.github.com/users/{owner}/repos[indice du projet]["watchers_count"]
- au nombre de suscribers : https://api.github.com/repos/{owner}/{repo}/subscribers

## Données produites :

- similarités entre langages
- représentation de l'importance des langages

## Propositions retenues :

- par rapport aux taux des langages utilisés : https://api.github.com/repos/{owner}/{repo}/languages
- par rapport au rating du projet
- par rapport au nombre de watch
