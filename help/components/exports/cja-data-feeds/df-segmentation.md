---
title: Segmentation dans les flux de données
description: Découvrez comment appliquer des segments aux flux de données Customer Journey Analytics et comment les périodes et la fenêtre de traitement de 30 jours affectent la qualification des segments.
keywords: parcours de navigation;flux de données;flux de données;segmentation;segments;période
feature: Components
hide: true
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
subfeature_v2:
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 3ac48685b2139425c9954b4edc4b911296ee7cb9
workflow-type: tm+mt
source-wordcount: '364'
ht-degree: 0%
---

# Segmentation dans les flux de données

{{release-limited-testing}}

Les flux de données de Customer Journey Analytics prennent en charge la segmentation, ce qui vous permet de filtrer les lignes incluses dans chaque diffusion de flux. Vous pouvez appliquer des segments au niveau de la vue de données, du flux ou des deux.

## Où les segments sont appliqués

Vous pouvez appliquer des segments à un flux de données à deux endroits :

- **Vue de données** : segment configuré dans la vue de données qui s’applique à tous les flux utilisant cette vue de données.
- **Flux de données** : segment appliqué directement à un flux individuel, en plus de tout segment de vue de données.

Lorsque les deux sont configurés, Customer Journey Analytics les combine. Seules les lignes qui répondent aux deux segments sont incluses dans la sortie de flux.

## Segments incluant une période

Vous pouvez utiliser des segments qui incluent des périodes dans un flux de données. Cependant, chaque diffusion contient toujours les événements dans la fenêtre de fréquence du flux (une seule heure ou un seul jour). Si un segment contient une période, il filtre les lignes dans la fenêtre de fréquence sans modifier ni développer la fenêtre elle-même.

Cette procédure est différente de celle d’Analysis Workspace, où l’application d’un segment qui comprend une période modifie la fenêtre de création de rapports active pour correspondre à la période du segment.

## Qualification du segment et fenêtre de traitement

Pour les segments qui utilisent un conteneur Personne ou Session , la qualification est déterminée par les événements dans la fenêtre de traitement, et pas seulement par la fenêtre de fréquence. La période de traitement est une période glissante de 30 jours allant jusqu’à la période de fréquence incluse. Il ne peut pas être modifié. Les événements antérieurs à la fenêtre de traitement ne sont pas pris en compte.

Le paramètre de conteneur détermine la portée :

- **Conteneur d’événements** : seuls les événements correspondant aux critères de segment dans la fenêtre de fréquence sont inclus.
- **Conteneur de sessions** : tous les événements des sessions de qualification dans la fenêtre de fréquence sont inclus, où la qualification de session est évaluée sur la fenêtre de traitement.
- **Conteneur de personnes** : tous les événements de la fenêtre de fréquence sont inclus pour toute personne éligible pendant la fenêtre de traitement.

Pour plus d’informations sur la fenêtre de traitement et son impact sur la qualification des segments, voir [Comprendre la fenêtre de traitement](/help/components/exports/cja-data-feeds/create-feed.md#data-feed-processing-window).

