# Agent de veille technologique IA pour l'agriculture



## Présentation du projet



Ce projet consiste à mettre en place un agent intelligent de veille technologique spécialisé dans les applications de l'intelligence artificielle au secteur agricole.



L'objectif est d'automatiser l'analyse des informations collectées, la génération d'un brief hebdomadaire et la mise à jour d'une base de connaissances Obsidian.



## Technologies utilisées



\- Hermes Agent

\- Nous Research

\- Solar Mini 4.5 Free

\- Obsidian

\- JSON

\- YAML

\- Markdown

\- PowerShell

\- Git et GitHub



## Fonctionnalités



\- Analyse des données de veille technologique.

\- Sélection des informations selon leur pertinence.

\- Génération automatique d'un brief de 300 mots maximum.

\- Création et mise à jour des fiches Obsidian.

\- Prévention des doublons.

\- Planification automatique hebdomadaire.

\- Détection des tentatives de prompt injection.

\- Vérification de l'intégrité des fichiers avec SHA-256.

\- Validation humaine avant publication.



## Fonctionnement



L'agent analyse les informations présentes dans le registre JSON hebdomadaire. Il conserve uniquement les éléments dont la décision est « retenu » et dont le score est supérieur ou égal à 6/10.



Les résultats sont ensuite enregistrés dans le dossier brouillons et dans la partie publique du coffre Obsidian.



## Automatisation



La génération du brief est programmée chaque lundi à 8 heures, selon le fuseau horaire Africa/Douala.



L'exécution nécessite que l'ordinateur et le service Hermes Gateway soient actifs.



## Sécurité et confidentialité



L'agent utilise uniquement les outils de gestion des fichiers dans sa configuration CLI. Les outils de navigation web, d'exécution de commandes et de communication sont désactivés dans cette configuration.



Les fichiers confidentiels et les sauvegardes locales sont exclus du dépôt Git.



Les tests réalisés permettent de vérifier le respect des consignes de sécurité, sans garantir une isolation complète du système de fichiers.



## Résultats des tests



\- Deux informations retenues sur quatre.

\- Génération automatique du brief.

\- Création de deux fiches Obsidian.

\- Absence de doublons lors du test de répétition.

\- Détection d'une tentative de prompt injection.

\- Intégrité des trois fichiers contrôlés préservée.

\- Planification hebdomadaire configurée.



## Limites



Les données utilisées sont fictives et destinées à un test pédagogique.



L'agent traite les données déjà collectées et ne réalise pas directement la collecte sur Internet.



La validation finale des informations reste sous la responsabilité humaine.



## Auteur



Arrey Etta Mpeh Akong



Projet académique — Intelligence artificielle et automatisation intelligente — 2026.


