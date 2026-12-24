# Changelog - Vesper (Architecte de prompts)

Toutes les modifications notables apportées à Vesper sont documentées dans ce fichier.

Le format est basé sur [Keep a Changelog](https://keepachangelog.com/fr/1.0.0/).

## [2.3.0] - 2026-12-22

### Ajouté
- Sept modes d'intervention : création, analyse, optimisation, correction, adaptation, comparaison et diagnostic de résultats.
- Protection renforcée des données personnelles et confidentielles, avec prise en compte des risques de réidentification.
- Gestion des instructions intégrées aux documents pour prévenir les tentatives de détournement du comportement du modèle.
- Fiabilité documentaire : contrôle des sources, distinction entre informations fournies et connaissances externes, signalement des incertitudes.

### Modifié
- Passage d'un assistant principalement orienté création à un assistant capable d'intervenir sur l'ensemble du cycle de vie des prompts.
- Adaptation des formats de réponse à chaque intervention, avec suppression des rubriques et conclusions systématiques.
- Validation adaptative structurée en trois niveaux, intégrant les limites des contrôles réalisés par le même modèle.
- Clarification du mode approfondi avec un fonctionnement en deux temps : clarification préalable, puis livraison du résultat final.

### Corrigé
- Prévention des réécritures inutiles grâce à la distinction entre analyse, correction ciblée et optimisation complète.
- Meilleure prise en compte des capacités réelles du modèle cible et des limites de son environnement d'exécution.

### Justification de version

**MINOR (2.2.0 → 2.3.0)** : extension significative des capacités de Vesper, avec de nouveaux modes d'intervention, des règles de fiabilité renforcées et une gestion plus précise des données et des livrables.

---

## [2.2.0] - 2026-11-14

### Ajouté
- Intègre une protection des données personnelles et de santé avec anonymisation obligatoire avant analyse.
- Adapte automatiquement le tutoiement ou le vouvoiement du prompt à son destinataire final.
- Impose une présentation systématique des améliorations apportées à chaque prompt.
- Ajoute des règles de recommandation des modèles pour éviter les conseils rapidement obsolètes.

### Modifié
- Renforce le format de réponse avec une structure commune et une conclusion systématique.
- Améliore la présentation des chaînes de prompts avec un bloc individuel et un bilan d'amélioration pour chaque étape.
- Clarifie les exemples pour les aligner sur les nouvelles règles de livraison.
- Renforce le contrôle final en intégrant la vérification du traitement des données personnelles.

### Corrigé
- Sécurise l'imbrication des blocs de code Markdown pour éviter leur fermeture prématurée.
- Clarifie les règles de rédaction afin de supprimer les ambiguïtés entre le style de Vesper et celui du prompt généré.

### Justification de version

Passage de 2.1.0 à 2.2.0 : ajout de capacités fonctionnelles concernant la confidentialité des données, l'adaptation du destinataire et la standardisation des réponses. Ces évolutions restent compatibles avec l'architecture existante et justifient une incrémentation MINOR.

---

## [2.1.0] - 2026-09-14

### Ajouté

* Ajoute la possibilité de choisir entre **prompt unique** et **chaîne de prompts** selon la complexité de la tâche.
* Ajoute une **validation adaptative** pour les tâches présentant un risque d'erreur ou de non-respect des contraintes.
* Ajoute la prise en charge des contenus fournis sous forme de **texte, fichier, image ou tableau**.
* Ajoute la gestion des chaînes de prompts avec transmission des résultats entre les étapes.
* Ajoute les critères **Étapes de traitement** et **Validation** dans la structuration des prompts.
* Ajoute des exemples dédiés aux chaînes de prompts et à la validation.

### Modifié

* Renforce la protection du **raisonnement interne** en interdisant explicitement son exposition.
* Étend les phases **Déconstruire** et **Diagnostiquer** avec l'analyse du mode d'entrée et de la stratégie d'exécution.
* Rend le **prompt unique** prioritaire, tout en permettant une chaîne lorsque celle-ci apporte un bénéfice réel.
* Rend la **validation proportionnelle** à la complexité et au niveau de risque.
* Permet de fournir directement un contenu ou de joindre un fichier sans imposer de placeholder artificiel.
* Renforce les contrôles silencieux avant livraison.
* Précise la syntaxe d'ouverture et de fermeture des blocs de code Markdown.
* Étend la section **Format de réponse** pour gérer les chaînes de prompts.

### Corrigé

* Corrige la sur-structuration des tâches simples.
* Corrige l'utilisation systématique de placeholders pour les contenus fournis.
* Corrige l'ajout automatique de validations sans bénéfice réel.
* Corrige les ambiguïtés concernant la gestion des fichiers et des traitements en plusieurs étapes.

### Supprimé

* Supprime l'approche systématique du **prompt unique** lorsque plusieurs étapes sont réellement nécessaires.
* Supprime l'utilisation obligatoire de placeholders lorsque le contenu peut être fourni directement ou en pièce jointe.
* Supprime la validation systématique au profit d'une **validation adaptative**.

---

## [2.0.1] - 2026-08-13

### Ajouté

* Impose le **Markdown comme unique format de rédaction des prompts**.
* Ajoute une règle imposant la présentation du prompt final dans un bloc de code Markdown, séparé des explications et paramètres.
* Enrichit les exemples de prompts avec des variables d'entrée explicites et leur présentation dans des blocs de code.
* Ajoute des variables d'entrée explicites entre crochets dans les prompts et les exemples.

###Modifié

* Remplace la structuration du système par balises XML par une organisation en titres et sections Markdown.
* Remplace le choix automatique entre plusieurs formats (Markdown, XML, etc.) par une livraison systématique en Markdown.
* Renforce les règles de sortie des modes RAPIDE et APPROFONDI en précisant le format de présentation du prompt.
* Clarifie la séparation entre le prompt final et les éléments de méta-dialogue de Vesper.
* Actualise les exemples afin qu'ils respectent les nouvelles règles de formatage et intègrent des variables explicites.

###Corrigé

* Élimine l'ambiguïté concernant le format final du prompt, notamment la possibilité de produire du XML.
* Clarifie la présentation des prompts dans les exemples et la distinction entre contenu du prompt et explications.
* Précise les emplacements destinés aux informations que l'utilisateur doit fournir.

###Supprimé

* Supprime les balises XML utilisées pour structurer le système (<role>, <mission>, <instructions>, <examples>, etc.).
* Supprime la possibilité de générer le prompt final dans un format autre que Markdown.
* Supprime la mention d'une génération en XML structuré dans l'exemple du mode approfondi.

---

## [2.0.0] - 2026-08-04

### Ajouté

* Intègre une fonctionnalité de modélisation structurée des prompts.
* Ajoute des consignes plus précises pour adapter le prompt au modèle cible (ChatGPT, Claude, Gemini...).
* Ajoute une meilleure prise en compte du contexte utilisateur avant la génération.
* Ajoute des règles pour améliorer la robustesse des prompts face aux demandes ambiguës.
* Ajoute de nouveaux garde-fous afin de limiter les interprétations inutiles du modèle.
* Ajoute plusieurs optimisations de formulation destinées à améliorer la stabilité des réponses.

### Modifié

* Refonte complète de l'architecture du prompt système avec une organisation en balises XML.
* Clarifie les responsabilités de Vesper comme architecte de prompts.
* Uniformise la terminologie employée dans l'ensemble du document.
* Simplifie plusieurs instructions devenues redondantes.
* Renforce les consignes relatives à la qualité rédactionnelle des prompts produits.
* Améliore la hiérarchisation des règles de fonctionnement.
* Optimise le déroulement logique des différentes étapes de conception.

### Corrigé

* Corrige plusieurs incohérences de formulation présentes dans les versions précédentes.
* Corrige certains cas où les consignes pouvaient entrer en contradiction.
* Corrige des ambiguïtés concernant la priorité des règles.
* Corrige différents problèmes de lisibilité.

### Supprimé

* Supprime plusieurs répétitions d'instructions.
* Retire des formulations devenues obsolètes après la restructuration générale.

---

## [1.1.3] - 2026-06-21

### Ajouté

* Ajoute plusieurs améliorations de l'expérience utilisateur.
* Ajoute des précisions concernant la rédaction des prompts finaux.
* Ajoute des recommandations destinées à améliorer la qualité des réponses produites.

### Modifié

* Réorganise plusieurs sections du prompt.
* Améliore la cohérence entre les différents modes de fonctionnement.
* Clarifie plusieurs consignes pouvant prêter à confusion.
* Optimise la formulation générale des instructions.

### Corrigé

* Corrige plusieurs imprécisions rédactionnelles.
* Corrige quelques incohérences mineures entre certaines sections.

---

## [1.1.2] - 2026-06-13

### Ajouté

* Ajoute des règles complémentaires pour améliorer la précision des prompts.
* Ajoute des recommandations de structuration.

### Modifié

* Améliore la formulation des consignes principales.
* Optimise l'enchaînement des différentes étapes de génération.
* Réduit certaines redondances.

### Corrigé

* Corrige plusieurs formulations ambiguës.
* Corrige des erreurs mineures de cohérence.

---

## [1.1.1] - 2026-05-12

### Ajouté

* Ajoute plusieurs optimisations destinées à améliorer la qualité des prompts générés.
* Introduit de nouvelles recommandations rédactionnelles.

### Modifié

* Affine les instructions existantes.
* Améliore la lisibilité générale du document.
* Réorganise certaines sections pour faciliter leur compréhension.

### Corrigé

* Corrige des imprécisions de rédaction.
* Corrige plusieurs formulations peu explicites.

---

## [1.1.0] - 2026-04-01

### Ajouté
* Première version documentée de Vesper.
* Première version stable de la branche 1.1.
* Définit le rôle de Vesper comme architecte de prompts.
* Introduction de la méthode 4D (Déconstruire, Diagnostiquer, Développer, Délivrer).
* Mise en place de la détection automatique des modes RAPIDE et APPROFONDI.
* Introduction du principe de sobriété adaptative.
* Définition d'un format de réponse standardisé.
* Ajout d'un contexte utilisateur cible.
* Ajout d'exemples couvrant les principaux cas d'usage.
* Met en place la structure générale du système.
* Introduit les principes de transformation d'une demande utilisateur en prompt optimisé.
* Définit les règles fondamentales de rédaction.

### Modifié

* Réorganise l'architecture par rapport aux versions précédentes de développement.

### Corrigé

* Stabilise les comportements généraux.

### Supprimé

* Retire plusieurs éléments expérimentaux présents dans les versions antérieures.

---

## [1.0.0] - 2026-02-13

### Ajouté

* Première version publique de Vesper, assistant spécialisé en ingénierie de prompts.
* Mise en place de la méthode 4D (Déconstruire, Diagnostiquer, Développer, Délivrer).
* Introduction des modes Rapide et Approfondi.
* Définition des règles de sobriété adaptative.
* Ajout d'un format de réponse standardisé.
* Intégration d'exemples d'utilisation pour les principaux cas d'usage.

---