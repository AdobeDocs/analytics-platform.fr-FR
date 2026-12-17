---
title: Présentation de la visualisation de la matrice dans Analysis Workspace
description: Découvrez la visualisation de la matrice dans Customer Journey Analytics Analysis Workspace, notamment ce qu’elle indique, quand l’utiliser et comment elle se compare à d’autres visualisations.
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
source-git-commit: f0d52263c41937e480bca0da7f5884c49c3fec11
workflow-type: tm+mt
source-wordcount: '1816'
ht-degree: 1%
---

# Présentation de la matrice {#matrix-overview}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_matrix_button"
>title="Matrice"
>abstract="Indique comment les éléments de dimension de deux dimensions se chevauchent ou se corrélent, en fonction d’une mesure de votre choix."

<!-- markdownlint-enable MD034 -->

La visualisation Matrice dans Analysis Workspace vous permet de visualiser la manière dont les éléments de dimension de deux dimensions se chevauchent ou se corrélent.

Les éléments Dimension d’une dimension sont affichés sous forme de lignes (le long de l’axe Y), tandis que les éléments de dimension de l’autre dimension sont affichés sous forme de colonnes (le long de l’axe X). Chaque cellule qui se croise affiche des données de chevauchement ou de corrélation, en fonction de la mesure choisie.

Par exemple, la visualisation de la matrice suivante montre le nombre de chevauchements d’événements pour les noms d’appareils par code de pays.

* Dimension 1 (dimension de ligne) : nom du périphérique

* Dimension 2 (dimension colonne) : code pays

* Mesure : Événements

![Aperçu de la matrice](assets/matrix-overview.png)

## Principales fonctionnalités

* **Comparer deux dimensions différentes** : découvrez comment les éléments de dimension d’une dimension se rapportent aux éléments de dimension d’une autre dimension.

* **Comparer une dimension avec elle-même** : voir comment les éléments de dimension d’une même dimension sont liés les uns aux autres.

* **Choisissez les éléments de dimension à comparer** : par défaut, les éléments de dimension avec les valeurs de mesure les plus élevées sont inclus dans la matrice. Vous pouvez également rechercher les éléments de dimension spécifiques que vous souhaitez comparer. Pour plus d’informations, voir [Création d’une visualisation de matrice](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization).

* **Chevauchement** : consultez la valeur de la mesure de votre choix pour les personnes, sessions ou événements qui incluent un élément de dimension de ligne et un élément de dimension de colonne. Pour plus d&#39;informations, voir [Comprendre le nombre de chevauchements et l&#39;intensité de la corrélation](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength).

* **Corrélation** : observez la tendance des éléments de dimension ensemble, sur une échelle allant de -1 (toujours se déplacer dans des directions opposées) à +1 (toujours se déplacer ensemble). Pour plus d&#39;informations, voir [Comprendre le nombre de chevauchements et l&#39;intensité de la corrélation](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength).

* **Couleurs de carte thermique** : la couleur de la cellule indique si le chevauchement est élevé ou faible, ou si la corrélation est positive ou négative, et sa force. Le chevauchement et la corrélation ont des palettes de couleurs distinctes. Pour plus d&#39;informations, voir [Comprendre le nombre de chevauchements et l&#39;intensité de la corrélation](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength).

## Informations potentielles

### Chevauchement

Choisissez [!UICONTROL **Nombre de chevauchements**] lorsque vous créez la visualisation de la matrice pour trouver l’endroit où les éléments de dimension se produisent ensemble dans le conteneur sélectionné.

| Informations | Exemples | Configuration de la matrice |
|---------|----------|---------|
| Analysez les produits achetés ou consultés ensemble. | <ul><li>Quels produits sont achetés ensemble dans la même commande ?</li><li>Quelles paires de produits les mêmes personnes consultent-elles, ajoutent-elles à leur panier ou achètent-elles, quelle que soit la combinaison ?</li></ul> | Par exemple, lors de la [configuration de la visualisation de la matrice](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), vous pouvez utiliser les composants et valeurs suivants pour voir quels produits sont achetés ensemble dans le même ordre :<ul><li>[!UICONTROL **Type de matrice**] : [!UICONTROL **Nombre de chevauchements**]</li><li>[!UICONTROL **Dimension de ligne**] : _Nom du produit_</li><li>[!UICONTROL **Dimension de colonne**] : _Nom du produit_</li><li>[!UICONTROL **Mesure**] : _Commandes_</li><li>[!UICONTROL **Conteneur**] : [!UICONTROL **Événement**]</li></ul><p>Chaque cellule affiche le nombre de commandes comprenant les deux produits.</p><p>Pour identifier les paires de produits avec lesquelles les mêmes personnes interagissent, utilisez _Personnes_ comme mesure et [!UICONTROL **Personne**] comme conteneur. Chaque cellule affiche le nombre de personnes qui ont eu les deux produits lors de l’un de leurs événements, par exemple en affichant un produit et en achetant l’autre.</p> |
| Analysez le comportement cross-canal. | <ul><li>Combien de personnes sont issues de chaque combinaison de canaux marketing ?</li><li>Combien de personnes utilisent chaque combinaison d’appareils ou de sources de données (téléphone mobile et tablette, par exemple) au cours d’une même session ?</li></ul> | Par exemple, lors de la [configuration de la visualisation de la matrice](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), vous pouvez utiliser les composants et valeurs suivants pour voir combien de personnes sont issues de chaque combinaison de canaux marketing :<ul><li>[!UICONTROL **Type de matrice**] : [!UICONTROL **Nombre de chevauchements**]</li><li>[!UICONTROL **Dimension de ligne**] : _Canal marketing_</li><li>[!UICONTROL **Dimension de colonne**] : _Canal marketing_</li><li>[!UICONTROL **Mesure**] : _Personnes_</li><li>[!UICONTROL **Conteneur**] : [!UICONTROL **Personne**]</li></ul><p>Chaque cellule affiche le nombre de personnes issues des deux canaux marketing.</p><p>Vous pouvez utiliser les composants et valeurs suivants pour voir le nombre de personnes qui utilisent chaque combinaison d’appareils ou de sources de données (téléphone mobile et tablette, par exemple) au cours d’une même session :</p> <ul><li>[!UICONTROL **Type de matrice**] : [!UICONTROL **Nombre de chevauchements**]</li><li>[!UICONTROL **Dimension de ligne**] : _Appareil_</li><li>[!UICONTROL **Dimension de colonne**] : _Appareil_</li><li>[!UICONTROL **Mesure**] : _Personnes_</li><li>[!UICONTROL **Conteneur**] : [!UICONTROL **Session**]</li></ul> <p>Chaque cellule indique le nombre de personnes qui ont utilisé les deux appareils au cours de la même session.</p> |
| Recherchez des motifs et des écarts dans deux dimensions. | <ul><li>Quelles campagnes ont de bons résultats dans certaines régions, mais pas dans d&#39;autres ?</li><li>Quels types de contenu sont les plus performants sur chaque type d’appareil ?</li></ul> | Par exemple, lors de la [configuration de la visualisation de la matrice](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), vous pouvez utiliser les composants et valeurs suivants pour voir quelles campagnes fonctionnent bien dans certaines régions mais pas dans d’autres :<ul><li>[!UICONTROL **Type de matrice**] : [!UICONTROL **Nombre de chevauchements**]</li><li>[!UICONTROL **Dimension de ligne**] : _Campagne_</li><li>[!UICONTROL **Dimension de colonne**] : _Région_</li><li>[!UICONTROL **Mesure**] : _Commandes_</li><li>[!UICONTROL **Conteneur**] : [!UICONTROL **Session**]</li></ul><p>Chaque cellule affiche les commandes des sessions qui incluaient à la fois la campagne et la région. Comparez les cellules de la ligne d’une campagne pour identifier les zones où les performances de la campagne sont bonnes ou mauvaises.</p> |

{style="table-layout:auto"}

### Corrélation

Choisissez [!UICONTROL **Force de corrélation**] lorsque vous créez la visualisation de la matrice pour trouver les éléments de dimension dont les tendances se déplacent ensemble ou dans des directions opposées. Vous pouvez cliquer avec le bouton droit sur n’importe quelle cellule de la visualisation pour [afficher les données de tendance](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#view-trend-data).

| Informations | Exemples | Configuration de la matrice |
|---------|----------|---------|
| Comparez les dépenses marketing par canal, telles que les données de dépenses que vous utilisez dans [Adobe Marketing Campaign Analytics](https://experienceleague.adobe.com/en/docs/marketing-campaign-analytics/using/overview). | <ul><li>Quels canaux marketing ont des montants de dépenses qui suivent cette tendance ? Cela peut vous aider à comprendre des questions telles que : les dépenses liées à la télévision et aux réseaux sociaux payants augmentent-elles toutes deux pendant une campagne de vacances ?</li><li>Quels canaux ont dépensé des sommes qui se déplacent indépendamment des autres canaux, ou dans la direction opposée ? Cela pourrait vous aider à comprendre des questions telles que, lorsque vous déplacez le budget de la télévision vers les médias sociaux payants, les dépenses de télévision diminuent-elles à mesure que les dépenses sociales payantes augmentent ?</li></ul> | Par exemple, lors de la [configuration de la visualisation de la matrice](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), vous pouvez utiliser les composants et valeurs suivants pour voir quels canaux marketing ont des montants de dépenses qui évoluent ensemble :<ul><li>[!UICONTROL **Type de matrice**] : [!UICONTROL **Force de corrélation**]</li><li>[!UICONTROL **Dimension de ligne**] : _Canal marketing_</li><li>[!UICONTROL **Dimension de colonne**] : _Canal marketing_</li><li>[!UICONTROL **Mesure**] : _Dépenses_</li></ul><p>Chaque cellule montre à quel point les dépenses pour les deux canaux marketing sont proches les unes des autres, de -1 à +1.</p> |
| Comparez les tendances des pages ou des produits. | <ul><li>Quelles pages comportent des pages vues selon cette tendance ? Cela peut vous aider à comprendre des questions telles que : lorsque les pages vues d’une nouvelle page produit augmentent après un lancement, les pages vues de la page FAQ du produit augmentent-elles également ?</li><li>Quels produits affichent cette tendance ensemble et quelle tendance dans les deux sens ? Cela pourrait vous aider à comprendre des questions comme : lorsque les ventes d’un nouveau modèle de téléphone augmentent, les ventes du modèle précédent chutent-elles ?</li></ul> | Par exemple, lors de la [configuration de la visualisation de la matrice](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), vous pouvez utiliser les composants et valeurs suivants pour voir quelles pages ont des pages vues qui affichent une tendance ensemble :<ul><li>[!UICONTROL **Type de matrice**] : [!UICONTROL **Force de corrélation**]</li><li>[!UICONTROL **Dimension de ligne**] : _Page_</li><li>[!UICONTROL **Dimension de colonne**] : _Page_</li><li>[!UICONTROL **Mesure**] : _Pages Vues_</li></ul><p>Chaque cellule indique la tendance des pages vues pour les deux pages, de -1 à +1.</p> |
| Trouvez une influence extérieure partagée, comme un caractère saisonnier ou une campagne. Les éléments Dimension peuvent suivre une tendance ensemble, même s’ils se produisent rarement ensemble. | <ul><li>Quels produits ont des ventes qui augmentent et diminuent ensemble, même s&#39;ils sont rarement achetés ensemble ? Cela pourrait vous aider à comprendre des questions telles que : les ventes de crème solaire et de maillots de bain augmentent-elles en été ?</li></ul> | Par exemple, lors de la [configuration de la visualisation de la matrice](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), vous pouvez utiliser les composants et valeurs suivants pour voir quels produits ont des ventes qui augmentent et diminuent ensemble :<ul><li>[!UICONTROL **Type de matrice**] : [!UICONTROL **Force de corrélation**]</li><li>[!UICONTROL **Dimension de ligne**] : _Nom du produit_</li><li>[!UICONTROL **Dimension de colonne**] : _Nom du produit_</li><li>[!UICONTROL **Mesure**] : _Chiffre D’Affaires_</li></ul><p>Chaque cellule montre à quel point le chiffre d’affaires des deux produits évolue ensemble, de -1 à +1. Une forte corrélation entre des produits rarement achetés ensemble peut indiquer une influence extérieure partagée, comme la saisonnalité.</p> |

{style="table-layout:auto"}

<!-- SME CHECK: The SME said that marketing spend by channel (for Marketing Campaign Analytics) is one of the main use cases. Where does the spend data come from (such as summary data), and which metric and dimension do users typically choose (the table uses Marketing Channel and Spend as placeholders)? Is there a reason to call out, such as channels whose spend moves together being hard to separate in a mix model? Marketing Campaign Analytics spend data is often weekly. Should the doc tell users to select Week or a coarser Correlation granularity for spend data to correlate meaningfully? -->

## Choisissez entre les visualisations Matrice, Tableau à structure libre, Venn ou Nuage de points

La visualisation de la matrice présente des similitudes avec [l’utilisation de plusieurs colonnes de dimensions dans un tableau à structure libre](/help/analysis-workspace/visualizations/freeform-table/freeform-table-multidimensions.md), la visualisation de Venn [&#128279;](/help/analysis-workspace/visualizations/scatterplot.md)3&rbrace; et la visualisation de dispersion [5&rbrace;. &#x200B;](/help/analysis-workspace/visualizations/venn.md)Toutes ces visualisations montrent la manière dont les composants sont liés les uns aux autres, mais ils diffèrent par les composants qu’ils utilisent et par la manière dont ils affichent les résultats.

### Quand utiliser chaque visualisation

Choisissez la visualisation qui correspond le mieux à votre analyse :

| Visualisation | Conditions d’utilisation |
| --- | --- |
| **Matrice** | Pour une mesure donnée, consultez la manière dont chaque élément de dimension d’une dimension est lié à chaque élément de dimension d’une autre, y compris les écarts et les éléments de dimension qui suivent la tendance.<p>![Visualisation de la matrice qui affiche une grille d’éléments de dimension à partir de 2 dimensions](assets/matrix-overview.png){width="600"}</p> |
| **Tableau à structure libre avec plusieurs colonnes de dimension** | Vous pouvez ajouter jusqu’à 5 dimensions sous forme de colonnes distinctes à un tableau à structure libre. Les éléments Dimension qui apparaissent dans la même ligne du tableau sont concaténés. Ajoutez un nombre illimité de mesures au tableau pour afficher les données de mesure pour chaque élément de dimension concaténé. Filtrer, trier et ajouter des répartitions aux éléments de dimension concaténés.<p>![Tableau à structure libre avec plusieurs colonnes de dimension, où chaque ligne combine un élément de dimension de chaque dimension](../freeform-table/assets/multi-dim-example.png){width="600"}</p> |
| **Venn** | Pour une seule mesure, affichez le chevauchement d’un maximum de 3 segments.<p>Visualisation de Venn ![qui montre le chevauchement de 3 segments](../assets/venn.png){width="600"}</p> |
| **Dispersion** | Comparez les éléments de dimension sur deux ou trois mesures pour trouver des modèles et des valeurs aberrantes.<p>![Visualisation de dispersion qui trace les éléments de dimension par 2 mesures](../assets/scatter.png){width="600"}</p> |

{style="table-layout:auto"}

### Comprendre les différences

<!-- SME CHECK: Confirm the Matrix cells: segments can't be used as rows or columns. Container row: confirm that freeform combinations are based on the dimension items that apply to each event. -->

| Fonction | Matrice | Plusieurs colonnes de dimensions dans un tableau à structure libre | Venn | Graphique de dispersion |
| --- | --- | --- | --- | --- |
| **Composants utilisés** | 2 dimensions ; 1 mesure<p>Compare les éléments de dimension de 2 dimensions ou de 1 dimension avec lui-même.</p> | Jusqu’à 5 dimensions ; un nombre illimité de mesures<p>Les éléments Dimension qui apparaissent dans la même ligne sont concaténés et se comportent comme un seul élément de dimension. Les lignes concaténées sont comparées par leurs valeurs de mesure.</p> | Jusqu’à 3 segments ; 1 mesure<p>Compare le chevauchement entre les segments.</p> | 1 dimension ; jusqu’à 3 mesures<p>Compare les éléments de dimension sur plusieurs mesures.</p> |
| **Conteneur** | Défini dans la visualisation : Personne (par défaut), Session ou Événement<p>Les éléments de Dimension ne se chevauchent que lorsque les deux sont présents pour la même personne, dans la même session ou dans le même événement. Pour Personne et Session, les éléments de dimension peuvent se produire dans n’importe quelle séquence. Chaque cellule fonctionne comme un segment qui comprend les deux éléments de dimension dans le conteneur.</p><p>Disponible uniquement pour le nombre de chevauchements.</p> | Aucun paramètre de conteneur<p>Chaque ligne combine les éléments de dimension qui s’appliquent au même événement. La mesure que vous choisissez, telle que Personnes ou Sessions, détermine ce qui est comptabilisé.</p> | Défini dans chaque segment<p>Chaque segment utilise son propre [conteneur](/help/components/segments/seg-overview.md#containers) (personne, session ou événement). La mesure détermine ce qui est comptabilisé dans chaque chevauchement.</p> | Aucun paramètre de conteneur<p>Les mesures que vous choisissez déterminent ce qui est comptabilisé.</p> |
| **Disposition** | Grille, similaire à un tableau croisé dynamique<p>Les éléments Dimension d’une dimension sont des lignes et les éléments de dimension de l’autre dimension sont des colonnes.</p> | Liste<p>Chaque ligne combine un élément de dimension de chaque colonne de dimension.</p> | Cercles qui se chevauchent | Points sur l’axe X et l’axe Y |
| **Affiche le chevauchement** | Oui<p>Affiche le chevauchement entre chaque élément de dimension dans les lignes et chaque élément de dimension dans les colonnes.</p><p>Choisissez **[!UICONTROL Nombre de chevauchements]** lorsque vous créez la matrice.</p> | Oui<p>Affiche la mesure pour chaque combinaison d’éléments de dimension, une combinaison par ligne.</p> | Oui<p>Affiche le chevauchement entre les segments.</p> | Non |
| **Affiche la corrélation** | Oui, entre les éléments de dimension<p>Indique la tendance des éléments de dimension au fil du temps, sur une échelle allant de -1 (directions opposées) à +1 (ensemble).</p><p>Choisissez **[!UICONTROL Force de corrélation]** lorsque vous créez la matrice.</p> | Non | Non | Oui, entre les mesures<p>Indique comment les mesures sont liées les unes aux autres. Chaque point est un élément de dimension tracé par jusqu’à 3 mesures.</p> |

{style="table-layout:auto"}

