---
title: Paramètres du composant Inclure/Exclure les valeurs
description: Incluez ou excluez de façon conditionnelle un élément de dimension en fonction de sa valeur.
exl-id: 1a3f8ab5-bd82-415a-989a-f93e6714df4b
solution: Customer Journey Analytics
feature: Data Views
role: Admin
autotag-review: '2026-05-19T09:12:42.139Z'
TQID: 'https://experienceleague.adobe.com/0va5zHIULYiYki8qoMMDIvBj-waTB8jAu6--uqfGJ8Y'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: b3197353-f189-4932-8378-3f3bc40e6071
    internal-label: Data management
subfeature_v2:
  - id: e1471301-a189-438e-8d48-264a8db508a6
    internal-label: Data views
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: a05097c6a462301be1f1e45e0c1aa3cfa0676ff6
workflow-type: tm+mt
source-wordcount: '357'
ht-degree: 88%
---
# Paramètres du composant Inclure/Exclure les valeurs {#include-exclude-values-component-settings}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="dataview_component_metric_includeexcludevalues"
>title="Valeurs d’inclusion/exclusion"
>abstract="Filtre de mesure permettant de ne comptabiliser que les valeurs correspondant à un critère spécifique."

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="dataview_component_dimension_includeexcludevalues"
>title="Valeurs d’inclusion/exclusion"
>abstract="Précisez une dimension afin de n’inclure que les valeurs correspondant à des critères spécifiques. Les inclusions et les exclusions se produisent avant l’affectation et la segmentation dans les rapports. Déterminez si la logique de segment spécifiée respecte la casse."

<!-- markdownlint-enable MD034 -->

Les valeurs dʼinclusion/exclusion vous permettent de créer des règles qui dépendent de la valeur dʼun élément de dimension. Les valeurs qui ne correspondent pas au critère que vous avez défini sont traitées dans Analysis Workspace comme si elles nʼavaient jamais existé, bien que les données soient toujours présentes dans le jeu de données sous-jacent.

![Fenêtre Vues de données mettant en surbrillance les valeurs d’inclusion et d’exclusion](../assets/include-exclude.png)

| Paramètre | Description/Cas d’utilisation |
| --- | --- |
| [!UICONTROL Définir les valeurs d’inclusion/exclusion] | Case à cocher permettant dʼactiver les conditions dans lesquelles les données sont incluses dans une vue de données. |
| [!UICONTROL Respect de la casse] | Visible sur les types de données du schéma de chaîne. La valeur par défaut est « activé ». Ce paramètre sʼapplique uniquement à la logique [!UICONTROL Valeurs dʼinclusion/exclusion], et non à la valeur obtenue. Il vous permet d’indiquer si la règle respecte la casse. |
| [!UICONTROL Correspond à] | Permet de spécifier les valeurs à prendre en compte pour le compte rendu des performances avant l’attribution et les segments (par exemple, utilisez uniquement des valeurs contenant l’expression « erreur »). Vous pouvez définir **[!UICONTROL Si tous les critères sont satisfaits]** ou **[!UICONTROL Si au moins lʼun des critères est satisfait]**. Séparez les valeurs par un espace. |
| [!UICONTROL Critères] | Permet de spécifier la logique de correspondance à appliquer à une règle de segment spécifique.<ul><li>**Chaîne** : [!UICONTROL Contient lʼexpression], [!UICONTROL Contient nʼimporte quel terme], [!UICONTROL Contient tous les termes], [!UICONTROL Ne contient aucun terme], [!UICONTROL Ne contient pas lʼexpression], [!UICONTROL Est égal à], [!UICONTROL Nʼest pas égal à], [!UICONTROL Commence par], [!UICONTROL Se termine par]</li><li>**Doublon/Entier** : [!UICONTROL Est égal à], [!UICONTROL Nʼest pas égal à], [!UICONTROL Est supérieur à], [!UICONTROL Est inférieur à], [!UICONTROL Est supérieur ou égal à], [!UICONTROL Est inférieur ou égal à]</li><li>**Date** : [!UICONTROL Est égal à], [!UICONTROL Nʼest pas égal à], [!UICONTROL Est ultérieur à], [!UICONTROL Est antérieur à], [!UICONTROL A lieu dans]</li></ul> |
| [!UICONTROL Opérande correspondant] | Permet de définir lʼopérande de correspondance auquel lʼopérateur de correspondance doit être appliqué.<ul><li>**Chaîne** : champ de texte</li><li>**Doublon/Entier** : champ de texte avec des flèches haut/bas pour les valeurs numériques</li><li>**Date** : sélecteur de granularité journalière (calendrier)</li><li>**Date/heure** : sélecteur de granularité de la date et de lʼheure</li></ul> |
| [!UICONTROL Ajouter une règle] | Permet de définir un opérateur et un opérande correspondant supplémentaire. |

{style="table-layout:auto"}
