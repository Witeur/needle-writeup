# Needle in a Haystack — méthode d'enquête OSINT

Projet d'enquête en **sources ouvertes (OSINT)** réalisé dans le cadre du Bachelor
Epitech (spécialité cybersécurité).

> Ce dépôt décrit **uniquement ma méthode**. Il ne contient **aucune donnée
> personnelle** : ni noms, ni pseudonymes, ni captures, ni preuves concernant des
> personnes réelles. Ces éléments restent privés, par respect de la vie privée des
> personnes concernées.

## Démarche

L'enquête part d'un point de départ minimal et progresse par recoupements
successifs, chaque avancée étant tracée et sourcée.

1. **Collecte** — rassembler les informations publiques disponibles autour du point de départ.
2. **Recherche de pseudonymes** — décliner les variantes d'un identifiant et vérifier leur présence sur de nombreuses plateformes.
3. **Recoupement** — croiser plusieurs sources indépendantes avant de retenir une information.
4. **Analyse de métadonnées** — examiner les fichiers publics (images, documents) à la recherche d'indices (dates, lieux, appareils).
5. **Traçabilité** — enregistrer chaque preuve dans un registre numéroté (identifiant, date, source, ce qu'elle apporte).
6. **Hypothèses et pistes écartées** — documenter aussi ce qui n'a *pas* abouti, et pourquoi (homonyme, métadonnée trompeuse, source non fiable).

## Outils utilisés

| Outil | Usage |
|---|---|
| **Sherlock** | recherche d'un pseudonyme sur de nombreux sites |
| **username-anarchy** | génération de variantes de pseudonymes à tester |
| **exiftool** | lecture des métadonnées de fichiers publics |
| **OSINTracker** | cartographie des entités et des liens entre elles |
| Carte mentale (mindmap) | visualisation des pistes et de leurs relations |

## Méthode de preuve

Chaque élément retenu est enregistré avec :

- un **identifiant** unique ;
- la **date** de collecte ;
- la **source** (URL ou origine) ;
- ce qu'il **apporte** à l'enquête ;
- son **niveau de fiabilité**.

Une **chronologie** et une **matrice d'hypothèses** relient les preuves entre elles
et permettent de distinguer ce qui est établi de ce qui reste supposé.

## Compétences mises en œuvre

- Recherche en sources ouvertes (OSINT) et recoupement de sources
- Vérification d'identité numérique (pseudonymes, présence en ligne)
- Analyse de métadonnées
- Rigueur de traçabilité : tout est sourcé, daté, et les pistes écartées sont conservées
- Souci de la **vie privée** : les données sensibles ne sont pas diffusées
