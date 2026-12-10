---
title: 'Alternative de mise à niveau : envoyez votre couche de données à Customer Journey Analytics'
description: Découvrez comment envoyer l’intégralité de la couche de données à Customer Journey Analytics au lieu de collecter des données avec l’objet XDM.
role: Admin
solution: Customer Journey Analytics
feature: Basics
exl-id: 3a0d03d1-def0-45e6-8eb2-115b88497e6d
autotag-review: '2026-05-19T08:09:26.880Z'
TQID: 'https://experienceleague.adobe.com/IsYrCVRcY1cd2xSYV7A-iJ2jx8Ku-oZ-BtHu8If-55Y'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
subfeature_v2:
  - id: eed59de6-f140-4dd2-beca-afcbb0f6a2c5
    internal-label: Upgrade
  - id: c0173fff-a288-46f9-94aa-2b9ca0aa9ac1
    internal-label: Basics
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 15411e8ab3a6c728ee5788a7f8ded22dbc49c71e
workflow-type: tm+mt
source-wordcount: '744'
ht-degree: 52%
---
# Alternative de mise à niveau : envoyez votre couche de données à Customer Journey Analytics {#data-collection-data-layer}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja-upgrade-data-layer"
>title="Envoyer la couche de données à Adobe"
>abstract="Au lieu d’envoyer des données par le biais d’un objet XDM, vous pouvez envoyer l’intégralité de votre couche de données à Adobe par le biais de l’objet de données.<br><br>Cette option permet de gagner du temps d’implémentation en vous permettant de mapper votre couche de données à XDM, plutôt que de renseigner entièrement un objet XDM. Cependant, ce mappage représente une charge de travail importante, car il contient une quantité importante de données qu’Adobe ne peut pas interpréter facilement. Cette option introduit une complexité supplémentaire au fil du temps, car tout champ ajouté ultérieurement à vos données doit être mappé à XDM dans le train de données."

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja-upgrade-send-data-layer"
>title="Envoyer votre couche de données à Adobe"
>abstract="Configurez votre mise en œuvre pour envoyer des données à Adobe au moment souhaité et configurez la payload JSON de sorte qu’elle corresponde à votre couche de données dans son intégralité."

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja-upgrade-data-layer-map"
>title="Attribuer chaque élément de couche de données à XDM"
>abstract="Mappez chaque élément de couche de données au champ XDM souhaité. Tous les éléments de couche de données qui ne sont pas mappés à un champ XDM sont définitivement supprimés, car Adobe ne sait pas où ni comment stocker ces données."

<!-- markdownlint-enable MD034 -->

{{upgrade-note}}

Lors de la mise à niveau vers Customer Journey Analytics, Adobe [recommande une nouvelle implémentation du SDK web Experience Platform](/help/getting-started/cja-upgrade/cja-upgrade-recommendations.md). Cependant, en fonction de plusieurs facteurs, tels que les contraintes de ressources et de chronologie, les étapes recommandées pour la mise à niveau peuvent ne pas être adaptées à votre organisation.

Vous pouvez envoyer l’intégralité de la couche de données à Customer Journey Analytics au lieu de collecter des données avec l’objet XDM. Cependant, cette alternative introduit une complexité supplémentaire au fil du temps.

## Avantages et inconvénients

Cette méthode s’exclut mutuellement avec [l’utilisation de votre logique de collecte de données AppMeasurement avec Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-alternative-appmeasurement.md), car les deux méthodes accomplissent la même tâche.

Voici les avantages et les inconvénients de cette alternative de mise à niveau :

| Avantages | Inconvénients |
|----------|---------|
| <ul><li>**Fournit tous les avantages de l’hébergement des données dans Experience Edge Network** : <p>Les avantages sont les suivants :</p><ul><li>Rapports et disponibilité des données hautement performants, grâce à Adobe Experience Platform conçu pour optimiser les [cas d’utilisation de personnalisation en temps réel](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/configure-personalization-destinations.html?lang=fr)</li><li>Consolidez l’implémentation de la collecte de données Adobe CX Enterprise entre d’autres produits CX Enterprise (AJO, RTCDP, etc.).</li><li>Pas de dépendance à la nomenclature Adobe Analytics (prop, eVar, événement, etc.)</li></ul><li>**Utilise votre logique de couche de données actuelle** : cette méthode utilise votre logique de couche de données actuelle à la place d’une implémentation de Web SDK conventionnelle. Bien que cette approche nécessite une configuration, elle ne nécessite pas une implémentation entièrement nouvelle à partir de zéro et elle ne nécessite aucun remplissage d’éléments de données ou de règles de balises. Il vous permet de mapper les données de la couche de données à XDM, plutôt que de renseigner entièrement un objet XDM.</li></ul> | <ul><li>**Nécessite un mappage pour l’envoi de données à Platform** : lorsque votre organisation est prête à utiliser Customer Journey Analytics, vous devez envoyer des données à un jeu de données dans Adobe Experience Platform. <p>Comme cette option vous permet de placer l’intégralité de votre couche de données côté client dans l’objet de données et de l’envoyer à Adobe, vous obtenez une quantité importante de données qu’Adobe ne peut pas interpréter facilement. Pour permettre à Adobe d’interpréter les données, vous devez utiliser le mappage de flux de données pour mapper chaque champ individuel au champ XDM souhaité.</p></li><li>**Implémentation rigide** : l’implémentation est limitée à ce que la couche de données fournit au moment de l’envoi de l’accès. Cela peut être acceptable pour les organisations ayant des besoins de données de base, mais la plupart des organisations doivent éviter ce type d’implémentation rigide au profit d’une implémentation plus flexible qui permet de renseigner les éléments de données.</li><li>**Les modifications futures sont plus difficiles à implémenter** : tout champ que vous ajoutez ultérieurement à vos données doit être mappé à XDM dans le flux de données.</li></ul> |

{style="table-layout:auto"}

## Étapes de base

Les étapes de base pour envoyer l’intégralité de la couche de données à Customer Journey Analytics sont les suivantes :

1. Configurez votre mise en œuvre pour envoyer des données à Adobe au moment souhaité et configurez la payload JSON de sorte qu’elle corresponde à votre couche de données dans son intégralité.

   Si votre site utilise la couche de données client Adobe, envoyez son état calculé dans l’objet `data`. Voir [Envoyer la couche de données pour le mappage dans le flux de données](https://experienceleague.adobe.com/en/docs/experience-platform/collection/acdl/web-sdk#data).

1. Mappez chaque élément de couche de données au champ XDM souhaité.

   Tous les éléments de couche de données qui ne sont pas mappés à un champ XDM sont définitivement supprimés, car Adobe ne sait pas où ni comment stocker ces données.
