---
title: Configuration d’une visualisation de matrice dans Analysis Workspace
description: Découvrez comment configurer la visualisation de la matrice dans Customer Journey Analytics Analysis Workspace, y compris ses composants, les options d’affichage et les paramètres.
feature: Visualizations
role: User
hide: true
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
subfeature_v2:
  - id: ddf59f64-0e46-4986-a525-056acc143c70
    internal-label: Workspace visualizations
  - id: bee1d787-7e5f-52f2-a27b-db3204cbc423
    internal-label: Visualizations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: d506cd3cb3024b970e4ef8af2fcd5be7d5ea3016
workflow-type: tm+mt
source-wordcount: '2073'
ht-degree: 9%
---

# Configuration d’une visualisation de matrice

La visualisation Matrice est une grille de valeurs qui montre comment les éléments de dimension de deux dimensions se chevauchent ou se corrélent. Chaque cellule affiche l’intersection de l’élément de dimension de la ligne avec celui de l’élément de dimension de la colonne.

![Visualisation de la matrice](assets/matrix-overview.png)

## Présentation de la matrice

Voir [Présentation de la matrice](/help/analysis-workspace/visualizations/matrix/matrix.md) pour en savoir plus sur la visualisation de la matrice, notamment :

* Principales fonctionnalités

* Informations potentielles

* Différences entre les visualisations Matrice, Tableau à structure libre, Venn et Dispersion

## Création d’une visualisation de matrice

1. Ajoutez un panneau vierge à votre projet, sélectionnez l’icône [!UICONTROL **Visualisations**] dans le rail de gauche, puis faites glisser la visualisation [!UICONTROL **Matrice**] dans le panneau. <!-- FOLLOW-UP: add the Matrix icon before the name when it's available in help/assets/icons. -->

   Ou

   Ajoutez une visualisation de la matrice de l’une des manières décrites dans la section [Ajouter des visualisations à un panneau](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md#add-visualizations-to-a-panel) de la [Vue d’ensemble des visualisations](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md).

   <!-- add screenshot of the Matrix configuration fields -->

1. Spécifiez les informations suivantes pour configurer la visualisation de la matrice. Pour obtenir des exemples de configurations, consultez [Informations potentielles](/help/analysis-workspace/visualizations/matrix/matrix.md#potential-insights) dans la [Présentation de la matrice](/help/analysis-workspace/visualizations/matrix/matrix.md).

   | Champ | Fonction |
   |---------|----------|
   | [!UICONTROL **Type de matrice**] | Indique si la visualisation de la matrice affiche le nombre de chevauchements ou la force de corrélation. Certains paramètres ne sont disponibles que pour un seul type.<ul><li>[!UICONTROL **Nombre de chevauchements**] : chaque cellule indique le chevauchement de l’élément de dimension de ligne et de l’élément de dimension de colonne, en tant que valeur de la mesure sélectionnée.</li><li>[!UICONTROL **Force de la corrélation**] : chaque cellule montre à quel point la mesure sélectionnée pour l’élément de dimension de ligne et l’élément de dimension de colonne évolue ensemble au fil du temps.</li></ul><p>Pour plus d&#39;informations, voir [Comprendre le nombre de chevauchements et l&#39;intensité de la corrélation](#understand-overlap-count-and-correlation-strength).</p><!-- FOLLOW-UP: Placeholder. The field name, its options, its position in the build settings, and the default type are TBD. --> |
   | [!UICONTROL **Dimension de ligne**] | Dimension dont les éléments apparaissent sous forme de lignes dans la matrice. |
   | [!UICONTROL **Dimension de colonne**] | Dimension dont les éléments apparaissent sous forme de colonnes dans la matrice. <p>Si vous sélectionnez la même dimension pour les dimensions de ligne et de colonne, la visualisation de la matrice compare les éléments de dimension les uns aux autres. Par exemple, si les deux dimensions sont _Type d’appareil_, chaque cellule affiche le chevauchement ou la corrélation entre deux types d’appareils, tels que _Téléphone mobile_ et _Tablette_. Les valeurs au-dessus et au-dessous de la diagonale se reflètent.</p> |
   | [!UICONTROL **Mesure**] | Mesure affichée par chaque cellule pour la combinaison de son élément de dimension de ligne et de son élément de dimension de colonne.<ul><li>**Nombre de chevauchements :** la mesure est calculée pour les personnes, les sessions ou les événements (selon le conteneur) qui contenaient à la fois l’élément de dimension de ligne et l’élément de dimension de colonne. Avec le conteneur Personne ou Session , cela inclut tous les événements de ces personnes ou sessions, y compris les événements avec d’autres éléments de dimension. Pour comptabiliser les personnes ou les sessions elles-mêmes, choisissez _Personnes_ ou _Sessions_.</li><li>**Force de la corrélation :** La mesure affiche une tendance dans le temps pour chaque élément de dimension.</li></ul><p>Pour plus d&#39;informations, voir [Comprendre le nombre de chevauchements et l&#39;intensité de la corrélation](#understand-overlap-count-and-correlation-strength).</p> |
   | [!UICONTROL **Conteneur**]<p>Disponible uniquement pour le nombre de chevauchements</p> | Conteneur qui détermine l’étendue du chevauchement entre les éléments de dimension de ligne et les éléments de dimension de colonne. Chaque cellule fonctionne comme un segment des personnes, sessions ou événements qui contenaient les deux éléments de dimension et affiche la valeur de la mesure sélectionnée pour ce segment. (Si les noms de vos conteneurs diffèrent des noms par défaut affichés ci-dessous, cela signifie qu’ils ont été personnalisés dans votre vue de données.)<ul><li>**Personne :** (par défaut) Un élément de dimension de ligne et un élément de dimension de colonne se chevauchent lorsqu’une même personne disposait des deux, dans n’importe quel ordre et sur un nombre quelconque de sessions. Par exemple, les produits consultés ou achetés par la même personne.</li><li>**Session :** un élément de dimension de ligne et un élément de dimension de colonne se chevauchent lorsqu’ils se produisent tous deux dans la même session, dans n’importe quel ordre. Par exemple, les produits consultés au cours de la même session.</li><li>**Événement :** un élément de dimension de ligne et un élément de dimension de colonne se chevauchent lorsqu’ils se produisent tous deux sur le même événement. Par exemple, les produits achetés dans la même commande.</li></ul><!-- SME CHECK: Person container behavior was confirmed in the UI (Dec 7, 2026). Confirm Session and Event container behavior. --> |

1. (Facultatif) Choisissez les éléments de dimension qui apparaissent sous forme de lignes ou de colonnes. Par défaut, la visualisation de la matrice affiche les éléments de dimension avec les valeurs les plus élevées pour la mesure sélectionnée. Pour afficher des éléments de dimension spécifiques à la place, ou uniquement les éléments de dimension correspondant à une recherche :

   1. Select de l’icône **Filtrer** ![Filtrer](/help/assets/icons/Filter.svg) en regard des champs [!UICONTROL **Dimension de ligne**] ou [!UICONTROL **Dimension de colonne**]. L’icône s’affiche après avoir sélectionné une dimension. Elle n’est pas disponible pour les dimensions temporelles, telles que _Jour_ ou _Semaine_.

   1. Dans la boîte de dialogue [!UICONTROL **Rechercher**], saisissez un mot ou une expression dans [!UICONTROL **Chercher un mot ou une expression**].

      Pour effectuer une recherche selon plusieurs critères ou pour toujours exclure des éléments de dimension spécifiques, sélectionnez [!UICONTROL **Afficher les paramètres avancés**]. Les options avancées sont les mêmes que lorsque vous filtrez un tableau à structure libre. Pour plus d&#39;informations, voir [Appliquer un filtrage simple ou avancé à un tableau](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md#apply-simple-or-advanced-filtering-to-a-table).

      Pour afficher des éléments de dimension spécifiques, ajoutez un critère [!UICONTROL **Égal à**] pour chaque élément de dimension, puis sélectionnez [!UICONTROL **Si l’un des critères est satisfait**] pour [!UICONTROL **Correspondre**].

   1. Sélectionnez [!UICONTROL **Appliquer**].

   <!-- SME CHECK: Does Row limit still apply to the dimension items that match the search (for example, 15 matches show only the top 10)? Is there a column limit (a built Matrix showed 10 rows but 9 columns)? The Include unspecified (none) check box appeared unavailable in the Search dialog; when is it available? Does the Filter icon change to show that a search is applied? -->

1. (Facultatif) Modifiez l’un des paramètres suivants :

   | Champ | Fonction |
   |---------|----------|
   | [!UICONTROL **Limite de lignes**] | Nombre maximal de lignes affichées par la visualisation de la matrice. La valeur par défaut est 10 et la valeur maximale est 25. |
   | [!UICONTROL **Palette de chevauchement**]<p>Disponible uniquement pour le nombre de chevauchements</p> | Échelle de couleur des cellules qui affichent [nombre de chevauchements](#understand-overlap-count-and-correlation-strength). |
   | [!UICONTROL **Palette de corrélation**]<p>Disponible uniquement pour la force de corrélation</p> | Échelle de couleur des cellules qui affichent [l&#39;intensité de corrélation](#understand-overlap-count-and-correlation-strength). Les corrélations négatives et positives utilisent des couleurs différentes. |
   | [!UICONTROL **Granularité de la corrélation**]<p>Disponible uniquement pour la force de corrélation</p> | Granularité temporelle utilisée pour calculer [l’intensité de corrélation](#understand-overlap-count-and-correlation-strength). Par défaut, la granularité qui correspond le mieux à la période du panneau est sélectionnée. Vous pouvez sélectionner une granularité différente. <p>Les granularités suivantes sont disponibles :</p><ul><li>[!UICONTROL **Heure**] : la valeur par défaut pour les périodes de 7 jours ou moins</li><li>[!UICONTROL **Jour**] : valeur par défaut pour les périodes de plus de 7 jours et de 3 mois au maximum</li><li>[!UICONTROL **Semaine**] : valeur par défaut pour les périodes de plus de 3 mois et de 1 an au maximum</li><li>[!UICONTROL **Mois**] : valeur par défaut pour les périodes de plus d’un an</li></ul><p>Pour plus d’informations sur l’impact de la granularité sur la corrélation, voir [Comprendre le nombre de chevauchements et l’intensité de la corrélation](#understand-overlap-count-and-correlation-strength).</p><!-- SME CHECK: The SME said on Dec 4, 2026 that this setting will be a drop-down list where users choose the granularity, with a default based on the panel date range (the prototype set it automatically). The SME is confirming which granularity options will be available. Also confirm the default for each date range (the thresholds in this list are a best guess; a 14-day panel date range used Day in the prototype), and whether a granularity that you select changes if you later change the panel date range. --> |
   | [!UICONTROL **Valeurs de cellule diagonale**] | Affichage de la visualisation de la matrice dans les cellules où se rencontre un élément de dimension. Ce paramètre n’est disponible que lorsque la dimension de ligne et la dimension de colonne sont identiques.<ul><li>**[!UICONTROL Afficher] :** affiche la valeur.</li><li>**[!UICONTROL Dash]:** affiche un tiret au lieu de la valeur.</li><li>**[!UICONTROL Vide]:** laisse la cellule vide.</li></ul> |

1. Sélectionnez la [!UICONTROL **Version**].

   <!-- add screenshot -->

1. Poursuivez avec la section suivante, [Comprendre le nombre de chevauchements et l&#39;intensité de la corrélation](#understand-overlap-count-and-correlation-strength).

## Comprendre le nombre de chevauchements et l’intensité de la corrélation

<!-- FOLLOW-UP: This popover was written for the info icon on the overlap/correlation toggle, which was removed. Confirm where the info icon appears now (for example, next to the Matrix type field in the build settings). -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_matrix_overlap_correlation"
>title="Nombre de chevauchements par rapport à l’intensité de corrélation"
>abstract="<p>**Le nombre de chevauchements** est la valeur de la mesure sélectionnée pour les personnes, les sessions ou les événements (selon le conteneur) qui avaient à la fois l’élément de dimension de ligne et l’élément de dimension de colonne. Pour les personnes et les sessions, cela inclut tous leurs événements, et pas seulement les événements avec ces deux éléments de dimension.</p><p>**L’intensité de la corrélation** est une corrélation linéaire, de -1 à +1, de la proximité de la mesure pour les deux éléments de dimension qui se déplacent ensemble au fil du temps. Une valeur de +1 signifie qu’ils s’élèvent et baissent ensemble, 0 signifie qu’il n’y a aucune relation, et -1 signifie qu’ils se déplacent dans des directions opposées. L’intensité de corrélation est calculée séparément du chevauchement, de sorte que les éléments de dimension avec peu de chevauchement peuvent toujours avoir une forte corrélation.</p>"

<!-- markdownlint-enable MD034 -->

Lorsque vous [créez une visualisation de matrice](#build-a-matrix-visualization), vous choisissez si elle affiche le nombre de chevauchements ou l’intensité de la corrélation dans le champ [!UICONTROL **Type de matrice**].

* [!UICONTROL **Nombre de chevauchements**] : indique le niveau de chevauchement de chaque élément de dimension de ligne avec chaque élément de dimension de colonne, dans le conteneur sélectionné. Chaque cellule affiche la valeur de la mesure sélectionnée pour les personnes, sessions ou événements (selon le conteneur) qui contenaient à la fois l’élément de dimension Ligne et l’élément de dimension Colonne. Avec le conteneur Personne ou Session , cela inclut tous les événements de ces personnes ou sessions, y compris les événements avec d’autres éléments de dimension. Pour modifier les personnes, sessions ou événements qui comptent comme chevauchements, modifiez le paramètre [!UICONTROL **Conteneur**]. Pour plus d’informations, voir [Création d’une visualisation de matrice](#build-a-matrix-visualization).

* [!UICONTROL **Intensité de la corrélation**] : indique la proximité de la mesure sélectionnée pour chaque élément de dimension de ligne et chaque élément de dimension de colonne se déplace ensemble sur la période du panneau, sous la forme d’une corrélation linéaire de -1 à +1. Une valeur de +1 signifie que les deux éléments de dimension montent et descendent toujours ensemble, 0 signifie qu’il n’y a aucune relation, et -1 signifie qu’ils se déplacent toujours dans des directions opposées. La force de corrélation est calculée séparément du chevauchement, de sorte que les éléments de dimension avec peu de chevauchement peuvent toujours avoir une forte corrélation. <!-- SME CHECK: Confirm that the linear correlation is Pearson. -->

  La corrélation est calculée à l’aide de la granularité temporelle sélectionnée dans le paramètre [!UICONTROL **Granularité de la corrélation**], ce qui peut affecter le résultat. Par exemple, les données quotidiennes fluctuent généralement plus que les données mensuelles. De ce fait, les deux mêmes éléments de dimension peuvent présenter une corrélation plus faible avec la granularité quotidienne et une corrélation plus forte avec la granularité mensuelle. Par défaut, la granularité est basée sur la période du panneau. La modification de la période peut donc également modifier l’intensité de la corrélation. Pour voir la corrélation avec une granularité différente, modifiez le paramètre [!UICONTROL **Granularité de la corrélation**]. Pour plus d&#39;informations, voir [Modifier les paramètres de la matrice](#edit-the-matrix-settings).

Une légende dans le coin supérieur droit de la visualisation Matrice affiche l’échelle de couleurs : faible à élevée pour le nombre de chevauchements ou négative (-1) à positive (+1) pour la force de corrélation.

Pour obtenir des exemples de configurations, consultez [Informations potentielles](/help/analysis-workspace/visualizations/matrix/matrix.md#potential-insights) dans la [Présentation de la matrice](/help/analysis-workspace/visualizations/matrix/matrix.md).

## Afficher les informations

<!-- FOLLOW-UP: Draft based on a prototype screenshot. Add a screenshot of the insight card. -->

Une carte insight au bas de la visualisation Matrice décrit les modèles notables dans les données de la matrice.

<!-- SME CHECK: How are insights generated (AI)? What does the label on the card (such as ABSOLUTE) mean, and what other labels are there? Do the insights differ between the Overlap count and Correlation strength views? Are they updated when you change the settings or the panel date range? Can you hide the card? Are any permissions, entitlements, or AI settings required? -->

Pour afficher des informations :

1. Dans une visualisation de la matrice, affichez la carte insight au bas de la visualisation.

1. Utilisez les flèches de la carte insight pour parcourir les informations disponibles.

## Modifier les paramètres de la matrice

Après avoir créé une visualisation de la matrice, vous pouvez modifier ses paramètres, tels que le type de matrice, les dimensions, la mesure ou le conteneur.

Pour modifier les paramètres de la matrice :

1. Dans une visualisation de matrice, sélectionnez ![Modifier](/help/assets/icons/Edit.svg) en regard du sous-titre en haut de la visualisation. Le sous-titre résume les paramètres actuels, tels que la mesure et les dimensions.

1. Modifiez l’un des paramètres décrits dans [Créer une visualisation de matrice](#build-a-matrix-visualization).

1. Sélectionnez la [!UICONTROL **Version**].

<!-- SME CHECK: Confirm that the Edit icon reopens the build settings. Can you change the Matrix type when you edit the settings (the writer assumes yes), or do you need to build a new Matrix visualization? -->

## Afficher les données de tendance

Vous pouvez afficher les données de tendance d’une cellule dans une [visualisation en ligne](/help/analysis-workspace/visualizations/line.md). La visualisation en ligne montre comment la mesure sélectionnée change au cours de la période du panneau. Les lignes affichées varient selon que la matrice affiche [le nombre de chevauchements ou la force de corrélation](#understand-overlap-count-and-correlation-strength).

Pour afficher les données de tendance :

1. Dans une visualisation de la matrice, cliquez avec le bouton droit sur la cellule pour laquelle vous souhaitez afficher les données de tendance.

1. Sélectionnez [!UICONTROL **Tendance**].

   Une visualisation en ligne est ajoutée au panneau, au-dessus de la visualisation Matrice :

   * [!UICONTROL **Nombre de chevauchements**] : une seule ligne affiche la mesure sélectionnée, filtrée par l’élément de dimension de ligne et l’élément de dimension de colonne.

   * [!UICONTROL **Force de la corrélation**] : deux lignes affichent la mesure sélectionnée, l’une pour l’élément de dimension de ligne et l’autre pour l’élément de dimension de colonne. Comparez les lignes pour voir à quel point les deux éléments de dimension suivent la tendance.

   <!-- SME CHECK: Does the overlap count filter use the Matrix container? Is the time granularity the panel default or the Correlation granularity? Can you select multiple cells? Is the option available for diagonal cells? -->

## Afficher le chevauchement dans une visualisation de Venn

Vous pouvez afficher le chevauchement entre l’élément de dimension de ligne et l’élément de dimension de colonne pour une cellule dans une [visualisation de Venn](/help/analysis-workspace/visualizations/venn.md).

Pour plus d’informations sur l’utilisation d’une visualisation Matrice ou d’une visualisation Venn, consultez [Choix entre les visualisations Matrice, Tableau à structure libre, Venn ou Nuage de points](/help/analysis-workspace/visualizations/matrix/matrix.md#choose-between-matrix-freeform-table-venn-or-scatter-visualizations) dans la [Présentation de la matrice](/help/analysis-workspace/visualizations/matrix/matrix.md).

Pour afficher le chevauchement dans une visualisation de Venn :

1. Dans une visualisation de la matrice, cliquez avec le bouton droit sur la cellule dont vous souhaitez afficher le chevauchement.

1. Select [!UICONTROL **Afficher à Venn**].

   Une visualisation de Venn est ajoutée au panneau. Un cercle représente l’élément de dimension de ligne et l’autre cercle représente l’élément de dimension de colonne. La visualisation de Venn utilise la même mesure que la visualisation Matrice. <!-- SME CHECK: Where is the Venn visualization added? Are segments created for each dimension item, and do they use the Matrix container? Is the option available for diagonal cells and in the Correlation strength view? -->

## Appliquer une répartition

Vous pouvez ventiler les données d’une cellule par une autre dimension pour voir quels éléments de dimension contribuent à la valeur de la cellule.

Pour appliquer une répartition :

1. Dans une visualisation Matrice, cliquez avec le bouton droit sur la cellule à laquelle vous souhaitez appliquer une répartition.

1. Sélectionnez [!UICONTROL **Répartition**].

1. Sélectionnez la dimension à utiliser pour la répartition.

   Les principaux éléments de dimension de la dimension de répartition s’affichent dans un nouveau tableau à structure libre. <!-- SME CHECK: Where is the table added? Does the breakdown use the Matrix metric and container? Can you select multiple cells? Is the option available for diagonal cells and in the Correlation strength view? -->

## Créer un segment

Vous pouvez créer un segment basé sur l’élément de dimension de ligne et l’élément de dimension de colonne pour une cellule. Une fois le segment créé, vous pouvez l’utiliser n’importe où dans Analysis Workspace.

<!-- SME CHECK: Is the segment definition the row dimension item AND the column dimension item? Does it use the Matrix container (Person, Session, or Event)? Can you select multiple cells (joined with OR?)? Is the option available for diagonal cells and in the Correlation strength view? Confirm the exact menu label. -->

Pour créer un segment, procédez comme suit :

1. Dans une visualisation de la matrice, cliquez avec le bouton droit sur la cellule que vous souhaitez utiliser pour créer le segment.

1. Select [!UICONTROL **Créer un segment**].

   Le Créateur de segments s’ouvre. Dans la section [!UICONTROL **Définition**], la définition de segment est créée en fonction de l’élément de dimension de ligne et de l’élément de dimension de colonne pour la cellule que vous avez sélectionnée.

1. Indiquez un titre pour le segment et apportez toute autre modification. Pour plus d’informations sur la création d’un segment, voir [Créateur de segments](/help/components/segments/seg-builder.md).

1. Sélectionnez [!UICONTROL **Enregistrer**] pour enregistrer le segment.

## Créer une audience

Vous pouvez créer une audience des personnes incluses dans une cellule, en fonction de l’élément de dimension de ligne et de l’élément de dimension de colonne de la cellule.

<!-- SME CHECK: Does the audience definition use the row dimension item AND the column dimension item, and the Matrix container? Can you select multiple cells (joined with OR?)? Is the option available for diagonal cells and in the Correlation strength view? Does the Journey canvas note about calculated metrics and summary dataset metrics apply here? Confirm the exact menu label. -->

Pour créer une audience :

1. Dans une visualisation de la matrice, cliquez avec le bouton droit sur la cellule pour laquelle vous souhaitez créer une audience.

1. Select [!UICONTROL **Créer une audience**].

1. Poursuivez la création et la publication de l’audience, comme décrit dans la section [Créer et publier des audiences](/help/components/audiences/publish.md).


