---
description: Découvrez pourquoi les flux de données Customer Journey Analytics peuvent différer des rapports Analysis Workspace, y compris les fenêtres de traitement, le groupement et les événements tardifs.
keywords: flux de clics;flux de données;flux des données;Flux de données
title: Incohérences entre les flux de données et les données Analysis Workspace
feature: Components
hide: true
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 223290a8514c4b6adda896dba3f13f053e810e34
workflow-type: tm+mt
source-wordcount: '945'
ht-degree: 0%
---
# Comprendre les écarts de données entre les flux de données et Analysis Workspace

{{release-limited-testing}}

Les données d’une exportation de flux de données ne correspondent pas toujours exactement aux données affichées dans Analysis Workspace. Les informations de cette page en expliquent quelques-unes des principales raisons.

## Fenêtre de traitement (Flux de données) ou fenêtre de création de rapports (Analysis Workspace) {#processing-window}

Chaque diffusion de flux de données utilise une fenêtre dynamique de traitement de 30 jours. La fenêtre de traitement fournit le contexte historique nécessaire pour classer les événements dans une diffusion de flux de données. Pour plus d’informations sur la fenêtre de traitement, y compris des exemples, voir [Présentation de la fenêtre de traitement](/help/components/exports/cja-data-feeds/create-feed.md#data-feed-processing-window).

En ce sens, la fenêtre de traitement est similaire à la fenêtre de création de rapports dans Analysis Workspace (la période que vous choisissez pour un rapport). Cependant, il existe des différences majeures.

| Principales différences | Créneau de reporting (Analysis Workspace) | Fenêtre de traitement (Flux de données) |
|---------|---------|----------|
| **Période pour la création de rapports**<br/> Quels événements sont inclus dans un rapport ou un flux | Identique à la fenêtre de création de rapports. | Différent de la fenêtre de traitement. <p>La période pour laquelle créer des rapports est la fenêtre de fréquence, qui peut être une heure ou un jour à la fin de la fenêtre de traitement.</p> |
| **Limite des données**<br/> Si les données en dehors de la fenêtre sont incluses ou influencent un rapport ou un flux | Flexible<p>Les événements qui se produisent en dehors de la fenêtre de création de rapports peuvent influencer les données d’un rapport Workspace par l’un des facteurs suivants :</p><ul><li>**Persistance Dimension** : peut persister au-delà de l’intervalle de création de rapports lors de l’utilisation de la session, de l’heure personnalisée ou de la mesure [expiration](/help/data-views/component-settings/persistence.md#expiration-settings). Avec l’expiration du temps personnalisé, la persistance remonte jusqu’à l’expiration définie pour la dimension (jusqu’à 90 jours, ou jusqu’à 13 mois dans B2B edition). Avec l’expiration du créneau de rapport des personnes, la persistance est limitée au créneau de rapport.</li><li>**Qualification du segment** : par défaut, les segments peuvent s’étendre au-delà de la fenêtre de création de rapports.<p>Les utilisateurs peuvent choisir de limiter le segment à la fenêtre de création de rapports lorsqu’ils créent le segment.</p></li><li>**Calcul de session** : les sessions peuvent s’étendre au-delà de la fenêtre de création de rapports. </li><li>**Transformations de champ dérivées** : toutes les fonctions de champ dérivées qui font référence à des conteneurs utilisent la fenêtre de création de rapports.<!--SME CHECK: Confirm that Session- and Person-scoped derived field functions (Deduplicate, Next or Previous, Summarize, Date Math) are limited to the reporting window in Workspace, or whether Session scope can extend beyond it like session calculation. ALSO: In the Segment qualification bullet, add a link to the new docs about limiting a segment to the reporting window.--></li></ul> | Fixe<p>Seuls les événements de la fenêtre de fréquence sont inclus dans un flux de données. Pour plus d&#39;informations, voir la section **Période pour le rapport** ci-dessus.</p><p>Les événements qui se produisent en dehors de la fenêtre de fréquence, mais dans la fenêtre de traitement, peuvent influencer les données d’un flux de données. Les événements qui se trouvent avant la fenêtre de traitement ne le peuvent généralement pas. La fenêtre de traitement limite les facteurs suivants :</p><ul><li>**Persistance Dimension** : impossible de persister au-delà de la fenêtre de traitement lors de l’utilisation de la session, de la fenêtre de création de rapports de personne ou de la mesure [expiration](/help/data-views/component-settings/persistence.md#expiration-settings). Peut persister au-delà de la fenêtre de traitement lors de l’utilisation de l’expiration personnalisée [expiration](/help/data-views/component-settings/persistence.md#expiration-settings), jusqu’à l’expiration définie sur la dimension (jusqu’à 90 jours, ou jusqu’à 13 mois dans B2B edition), comme dans Workspace.<p>**Remarque :** Actuellement, l&#39;expiration du temps personnalisé est également limitée à la fenêtre de traitement. La prise en charge des délais personnalisés qui s’étendent au-delà de la fenêtre de traitement sera bientôt disponible.</p></li><li>**Qualification du segment** : toujours limitée à la fenêtre de traitement.</li><li>**Calcul de session** : toujours limité à la fenêtre de traitement.</li><li>**Transformations de champs dérivés** : toutes les fonctions de champs dérivés qui font référence à des conteneurs utilisent la fenêtre de traitement dans les exportations de flux de données.</li></ul> |

>[!BEGINSHADEBOX]

**Exemple**

Les exemples ci-dessous illustrent comment les différences entre la fenêtre de création de rapports et la fenêtre de traitement peuvent entraîner des incohérences de données entre les rapports Workspace et les diffusions de flux de données.

* **Période pour la création des rapports** : un rapport Workspace avec une période de création de rapports allant du 7 octobre au 5 novembre inclut tous les événements de ces 30 jours. La diffusion quotidienne des flux de données du 5 novembre inclut uniquement les événements du 5 novembre, même si sa fenêtre de traitement couvre les mêmes 30 jours.

* **Qualification du segment** : un utilisateur s’est qualifié pour un segment avec un conteneur Personne il y a 45 jours et a un événement aujourd’hui. Un rapport Workspace avec une fenêtre de création de rapports de 30 jours inclut l’événement de l’utilisateur ou de l’utilisatrice, car les segments peuvent s’étendre au-delà de la fenêtre de création de rapports par défaut. La diffusion des flux de données pour aujourd’hui n’inclut pas l’événement, car la qualification du segment est limitée à la fenêtre de traitement de 30 jours.

<!-- update the following graphic: ![Data differences between workspace and data feeds](assets/data-feed-data-differences.png) -->

>[!ENDSHADEBOX]

## Assemblage de relectures

Chaque fois qu’une relecture d’assemblage s’exécute, les données d’identité historiques sont mises à jour rétroactivement.

Les flux de données et Analysis Workspace traitent différemment l’assemblage des relectures, comme suit :

* **Flux de données** : reflète uniquement l’identité groupée au moment de l’exportation. Les résultats de la relecture ne sont pas appliqués rétroactivement aux fichiers exportés.

* **Analysis Workspace** : affiche les données regroupées les plus récentes, mises à jour rétroactivement chaque fois qu’une relecture s’exécute. Les données historiques changent après chaque relecture, de sorte que Workspace reflète toujours la dernière résolution d’identité.

## Evénements en retard

Dans un flux de données, les événements peuvent arriver après la fermeture de la fenêtre d’exportation du flux de données.

Les flux de données et Analysis Workspace fonctionnent différemment concernant les événements passés, comme suit :

* **Flux de données** : exporte les données dans une fenêtre temporelle fixe (l’heure ou le jour de chaque diffusion), en fonction des horodatages d’événement.

  Avant de traiter chaque diffusion, Customer Journey Analytics attend le [délai de traitement](/help/components/exports/cja-data-feeds/create-feed.md#data-feed-processing-delay) que vous avez choisi. Les événements qui arrivent pendant le délai de traitement sont inclus dans la diffusion. Les événements qui arrivent après le début du traitement ne sont pas inclus dans le fichier de flux de données.

* **Analysis Workspace** : traite les données au moment du rapport, de sorte que les événements soient inclus dans les rapports, quelle que soit la date de réception.

## Traitement par lots de données

Parfois, les données sont envoyées dans un lot qui s’étend sur une période prolongée.

Les flux de données et Analysis Workspace fonctionnent différemment concernant les données par lots, comme suit :

* **Flux de données** : distribue des données par lots sur chaque jour ou heure en fonction des horodatages d’origine. Par exemple, un lot contenant 30 jours de données est réparti sur 30 jours d’exportations. Par conséquent, une seule petite tranche apparaît dans une exportation unique.

* **Analysis Workspace** : affiche toutes les données d’un lot dès qu’elles sont entièrement traitées, quelle que soit la période incluse dans le lot.

