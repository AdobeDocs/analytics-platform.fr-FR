---
title: Plusieurs classements Dimension
description: Cas d’utilisation avec classement de dimensions multiples pour l’extension BI dans divers outils BI dans Customer Journey Analytics
solution: Customer Journey Analytics
feature: Data Views
role: User
exl-id: 7c8d01ac-47a3-4348-83ef-fea66695fbb2
autotag-review: '2026-05-19T09:42:58.473Z'
TQID: 'https://experienceleague.adobe.com/MiPO6srBKMG9f9ijpOP7hFEHzewxjcEGVBpFZaWIilw'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: b3197353-f189-4932-8378-3f3bc40e6071
    internal-label: Data management
subfeature_v2:
  - id: f24857a4-4b64-4b25-b237-d43026362144
    internal-label: BI extension
  - id: e1471301-a189-438e-8d48-264a8db508a6
    internal-label: Data views
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: ff8dd2ce69882beaf23249929b0a3803dbec3550
workflow-type: tm+mt
source-wordcount: '1549'
ht-degree: 1%
---
# Classement de plusieurs dimensions


Dans ce cas d’utilisation, vous souhaitez afficher un tableau qui répartit le chiffre d’affaires et les achats pour les noms de produits au sein des catégories de produits sur 2023. En outre, vous souhaitez utiliser des visualisations pour illustrer les contributions de la distribution par catégorie de produits et de nom de produit au sein de chaque catégorie de produits.

+++ Customer Journey Analytics

Exemple de panneau **[!UICONTROL Classement multiple par Dimension]** pour le cas d’utilisation :

![Panneau Customer Journey Analytics avec classement Dimension multiple](../assets/cja-multiple-dimension-ranked.png)

+++

+++ Outils de BI

>[!PREREQUISITES]
>
>Vérifiez que vous avez validé [une connexion réussie, que vous pouvez répertorier les vues de données et utiliser une vue de données](connect-and-validate.md) pour l’outil BI pour lequel vous souhaitez tester ce cas d’utilisation.
>

>[!BEGINTABS]

>[!TAB Bureau Power BI]

1. Pour que la période s’applique à toutes les visualisations, faites glisser **[!UICONTROL daterangeday]** du volet **[!UICONTROL Données]** vers **[!UICONTROL Filtres sur cette page]**.
   1. Select le **[!UICONTROL daterangeday est (tout)]** parmi les **[!UICONTROL filtres de cette page]**.
   1. Select **[!UICONTROL Date relative]** comme **[!UICONTROL type de filtre]**.
   1. Définissez le filtre sur **[!UICONTROL Afficher les éléments lorsque la valeur]** **[!UICONTROL se trouve au cours des]** `1` **[!UICONTROL dernières années civiles]**.
   1. Select **[!UICONTROL Appliquer le filtre]**.

1. Dans le volet **[!UICONTROL Données]** :
   1. Select **[!UICONTROL datarangeday]**.
   1. Select **[!UICONTROL product_category]**.
   1. Select **[!UICONTROL product_name]**.
   1. Select **[!UICONTROL sum purchase_revenue]**
   1. Select **[!UICONTROL somme des achats]**

1. Pour modifier le graphique à barres verticales en tableau, vérifiez que le tableau est sélectionné et sélectionnez **[!UICONTROL Matrice]** dans le volet **[!UICONTROL Visualisations]**.
   * Faites glisser **[!UICONTROL product_name]** depuis **[!UICONTROL Colonnes]** et déposez le champ sous **[!UICONTROL product_category]**&#x200B;y dans **[!UICONTROL Lignes]** dans le volet **[!UICONTROL Visualisation]**.

1. Pour limiter le nombre de produits affichés dans le tableau, sélectionnez **[!UICONTROL product_name is (All)]** dans le volet **[!UICONTROL Filtres]**.

   1. Select **[!UICONTROL Filtrage avancé]**.
   1. Select **[!UICONTROL Type de filtre]** **[!UICONTROL Top N]** **[!UICONTROL Afficher les éléments]** **[!UICONTROL Top]** `15` **[!UICONTROL Par valeur]**.
   1. Faites glisser **[!UICONTROL purchases]** du volet **[!UICONTROL Données]** sur **[!UICONTROL Ajouter des champs de données ici]**.
   1. Select **[!UICONTROL Appliquer le filtre]**.

1. Pour améliorer la lisibilité, sélectionnez **[!UICONTROL Affichage]** dans le menu supérieur, puis sélectionnez **[!UICONTROL Page vue]** > **[!UICONTROL Taille réelle]** et redimensionnez la visualisation du tableau.

1. Pour ventiler chaque catégorie dans le tableau, sélectionnez **[!UICONTROL +]** au niveau de la catégorie de produits. Votre bureau Power BI doit se présenter comme suit :

   ![Tableau de matrice de classement de plusieurs dimensions de l’appli de bureau Power BI](../assets/uc6-powerbi-data.png)

1. Select **[!UICONTROL Accueil]** dans le menu supérieur, puis sélectionnez **[!UICONTROL Nouveau visuel]**. Un nouvel élément visuel est ajouté à votre rapport.

1. Dans le volet **[!UICONTROL Données]** :
   1. Select **[!UICONTROL product_category]**.
   1. Select **[!UICONTROL product_name]**.
   1. Select **[!UICONTROL purchase_revenue]**.

1. Pour modifier le visuel, sélectionnez le graphique à barres et sélectionnez **[!UICONTROL Treemap]** dans le volet **[!UICONTROL Visualisations]**.
1. Vérifiez que **[!UICONTROL product_category]** est répertorié sous **[!UICONTROL Category]** et que **[!UICONTROL product_name]** est répertorié sous **[!UICONTROL Details]** dans le volet **[!UICONTROL Visualisations]**.

   Votre bureau Power BI doit se présenter comme suit :

   ![Arborescence Classement de plusieurs dimensions de l’appli de bureau Power BI](../assets/uc6-powerbi-treemap.png)

1. Select **[!UICONTROL Accueil]** dans le menu supérieur, puis sélectionnez **[!UICONTROL Nouveau visuel]**. Un nouvel élément visuel est ajouté à votre rapport.

1. Dans le volet **[!UICONTROL Données]** :
   1. Select **[!UICONTROL product_category]**.
   1. Select **[!UICONTROL purchase_revenue]**.
   1. Select **[!UICONTROL achat]**.

1. Dans le volet **[!UICONTROL Visualisations]** :
   1. Pour modifier la visualisation, sélectionnez **[!UICONTROL Graphique linéaire et histogramme empilé]**.
   1. Faites glisser **[!UICONTROL sum_of_purchases]** de **[!UICONTROL l’axe Y de la colonne]** vers **[!UICONTROL l’axe Y de la ligne]**.

1. Dans le rapport, redistribuer les visualisations individuelles.

   Votre bureau Power BI doit se présenter comme suit :

   ![Power BI Desktop Multiple Dimensions Ranked final](../assets/uc6-powerbi-final.png)


>[!TAB Tableau Desktop]

1. Select l’onglet **[!UICONTROL Feuille 1]** en bas pour basculer depuis la **[!UICONTROL source de données]**. Dans la vue **[!UICONTROL Feuille 1]** :
   1. Faites glisser l’entrée **[!UICONTROL Plage de dates]** de la liste **[!UICONTROL Tableaux]** dans le volet **[!UICONTROL Données]** et déposez-la sur le plateau **[!UICONTROL Filtres]**.
   1. Dans la boîte de dialogue **[!UICONTROL Champ de filtre \[Période\]]**, sélectionnez **[!UICONTROL Période]** et **[!UICONTROL Suivant >]**.
   1. Dans la boîte de dialogue **[!UICONTROL Filtrer \[Période\]]**, sélectionnez **[!UICONTROL Dates relatives]**, sélectionnez **[!UICONTROL Années]** et spécifiez **[!UICONTROL Année précédente]**. Select **[!UICONTROL Apply]** et **[!UICONTROL OK]**.

      Votre Tableau Desktop devrait ressembler à ce qui suit.

      ![Filtre De Classement De Dimension Multiple De Tableau Desktop](../assets/uc6-tableau-filter.png)

   1. Faites glisser **[!UICONTROL Catégorie de produits]** et déposez-la en regard de **[!UICONTROL Colonnes]**.
   1. Faites glisser **[!UICONTROL Chiffre d’affaires d’achat]** et déposez-le en regard de **[!UICONTROL Lignes]**. La valeur passe à **[!UICONTROL SUM(Chiffre d’affaires d’achat)]**.
   1. Faites glisser les achats et déposez-les en regard de **[!UICONTROL Lignes]**. La valeur passe à **[!UICONTROL SUM(Purchases)]**.
   1. Select **[!UICONTROL SOMME(Achats)]** et, dans le menu déroulant, sélectionnez **[!UICONTROL Axe double]**.
   1. Select **[!UICONTROL SOMME(Achats)]** dans **[!UICONTROL Marques]** et sélectionnez **[!UICONTROL Ligne]** dans le menu déroulant.
   1. Select **[!UICONTROL SUM(Chiffre d’affaires d’achat)]** dans **[!UICONTROL Marques]** et sélectionnez **[!UICONTROL Barre]** dans le menu déroulant.
   1. Select **[!UICONTROL Vue entière]** du menu **[!UICONTROL Ajuster]**.
   1. Select le titre **[!UICONTROL Chiffre d’affaires d’achat]** dans le graphique et assurez-vous que le chiffre d’affaires d’achat est dans l’ordre croissant.

      Votre Tableau Desktop devrait ressembler à ce qui suit.

      ![Catégorie Classement De Plusieurs Dimensions De Tableau Desktop](../assets/uc6-tableau-category.png)

1. Renommez la feuille **[!UICONTROL Sheet1]** actuelle en `Category`.
1. Select **[!UICONTROL Nouvelle feuille de calcul]** pour créer une nouvelle feuille et la renommer en `Data`.

   1. Faites glisser l’entrée **[!UICONTROL Plage de dates]** de la liste **[!UICONTROL Tableaux]** dans le volet **[!UICONTROL Données]** et déposez-la sur le plateau **[!UICONTROL Filtres]**.
   1. Dans la boîte de dialogue **[!UICONTROL Champ de filtre \[Période\]]**, sélectionnez **[!UICONTROL Période]** et **[!UICONTROL Suivant >]**.
   1. Dans la boîte de dialogue **[!UICONTROL Filtrer \[Période\]]**, sélectionnez **[!UICONTROL Dates relatives]**, sélectionnez **[!UICONTROL Années]** et spécifiez **[!UICONTROL Année précédente]**. Select **[!UICONTROL Apply]** et **[!UICONTROL OK]**.
   1. Faites glisser **[!UICONTROL Chiffre d’affaires d’achat]** du volet **[!UICONTROL Données]** vers **[!UICONTROL Colonnes]**. La valeur passe à **[!UICONTROL SUM(Chiffre d’affaires d’achat)]**.
   1. Faites glisser **[!UICONTROL Achat]** du volet **[!UICONTROL Données]** vers **[!UICONTROL Colonnes]**, en regard de **[!UICONTROL Chiffre d’affaires d’achat]**. La valeur passe à **[!UICONTROL SUM(Purchases)]**.
   1. Faites glisser **[!UICONTROL Catégorie de produits]** du volet **[!UICONTROL Données]** vers **[!UICONTROL Lignes]**.
   1. Faites glisser **[!UICONTROL Nom du produit]** du volet **[!UICONTROL Données]** vers **[!UICONTROL Lignes]**, en regard de **[!UICONTROL Catégorie de produits]**.
   1. Pour remplacer les deux barres horizontales par un tableau, sélectionnez **[!UICONTROL Tableau de texte]** dans **[!UICONTROL Afficher]**.
   1. Pour limiter le nombre de produits, sélectionnez **[!UICONTROL Achats]** dans **[!UICONTROL Valeurs de mesure]**. Dans le menu déroulant, sélectionnez **[!UICONTROL Filtrer]**.
   1. Dans la boîte de dialogue **[!UICONTROL Filtrer \[Achats\]]**, sélectionnez **[!UICONTROL Au moins]** et saisissez `7000`. Select **[!UICONTROL Apply]** et **[!UICONTROL OK]**.
   1. Select **[!UICONTROL Largeur d’ajustement]** à partir du menu déroulant **[!UICONTROL Ajuster]**.

      Votre Tableau Desktop devrait ressembler à ce qui suit.

      ![Données De Classement Dimension Multiple Tableau Desktop](../assets/uc6-tableau-data.png)

1. Select **[!UICONTROL Nouvelle feuille de calcul]** pour créer une nouvelle feuille et la renommer en **[!UICONTROL Treemap]**.
   1. Faites glisser l’entrée **[!UICONTROL Plage de dates]** de la liste **[!UICONTROL Tableaux]** dans le volet **[!UICONTROL Données]** et déposez-la sur le plateau **[!UICONTROL Filtres]**.
   1. Dans la boîte de dialogue **[!UICONTROL Champ de filtre \[Période\]]**, sélectionnez **[!UICONTROL Période]** et **[!UICONTROL Suivant >]**.
   1. Dans la boîte de dialogue **[!UICONTROL Filtrer \[Période\]]**, sélectionnez **[!UICONTROL Dates relatives]**, sélectionnez **[!UICONTROL Années]** et spécifiez **[!UICONTROL Année précédente]**. Select **[!UICONTROL Apply]** et **[!UICONTROL OK]**.
   1. Faites glisser **[!UICONTROL Chiffre d’affaires d’achat]** du volet **[!UICONTROL Données]** vers **[!UICONTROL Lignes]**. Les valeurs sont modifiées en **[!UICONTROL SOMME(Chiffre d’affaires d’achat)]**.
   1. Faites glisser **[!UICONTROL Achat]** du volet **[!UICONTROL Données]** vers **[!UICONTROL Lignes]**, en regard de **[!UICONTROL Chiffre d’affaires d’achat]**. La valeur passe à **[!UICONTROL SUM(Purchases)]**.
   1. Faites glisser **[!UICONTROL Catégorie de produits]** du volet **[!UICONTROL Données]** vers **[!UICONTROL Colonnes]**.
   1. Faites glisser **[!UICONTROL Nom du produit]** du volet **[!UICONTROL Données]** vers **[!UICONTROL Colonnes]**.
   1. Pour remplacer les deux graphiques à barres verticaux par un Treemap, sélectionnez **[!UICONTROL Treemap]** dans **[!UICONTROL Afficher]**.
   1. Pour limiter le nombre de produits, sélectionnez **[!UICONTROL Achats]** dans **[!UICONTROL Valeurs de mesure]**. Dans le menu déroulant, sélectionnez **[!UICONTROL Filtrer]**.
   1. Dans la boîte de dialogue **[!UICONTROL Filtrer \[Achats\]]**, sélectionnez **[!UICONTROL Au moins]** et saisissez `7000`. Select **[!UICONTROL Apply]** et **[!UICONTROL OK]**.
   1. Select **[!UICONTROL Fit Width]** à partir du menu déroulant **[!UICONTROL Fit]**.

      Votre Tableau Desktop devrait ressembler à ce qui suit.

      ![Données De Classement Dimension Multiple Tableau Desktop](../assets/uc6-tableau-treemap.png)

1. Bouton de l’onglet **[!UICONTROL Nouveau tableau de bord]** de Select (en bas) pour créer une vue **[!UICONTROL Tableau de bord 1]**. Dans la vue **[!UICONTROL Tableau de bord 1]** :
   1. Faites glisser et déposez la feuille **[!UICONTROL Catégorie]** de l’étagère **[!UICONTROL Feuilles]** sur la vue **[!UICONTROL Tableau de bord 1]** qui indique *Déposez les feuilles ici*.
   1. Faites glisser et déposez la feuille **[!UICONTROL Treemap]** depuis l’étagère **[!UICONTROL Feuilles]** sous la feuille **[!UICONTROL Catégorie]** dans la vue **[!UICONTROL Tableau de bord 1]**.
   1. Faites glisser et déposez la feuille **[!UICONTROL Données]** de l’étagère **[!UICONTROL Feuilles]** sous la feuille **[!UICONTROL Treemap]** dans la vue **[!UICONTROL Tableau de bord 1]**.
   1. Redimensionnez chacune des feuilles de la vue.

   La vue de votre tableau de bord **[!UICONTROL 1]** doit ressembler à ce qui suit.

   ![Tableau De Bord Tableau Desktop 1](../assets/uc6-tableau-final.png)


>[!TAB Looker]

1. Dans l&#39;interface **[!UICONTROL Explorer]** de Looker, vérifiez que vous disposez d&#39;une configuration propre. Sinon, sélectionnez ![Paramètre](/help/assets/icons/Setting.svg) **[!UICONTROL Supprimer les champs et les filtres]**.
1. Select **[!UICONTROL + Filtre]** sous **[!UICONTROL Filtres]**.
1. Dans la boîte de dialogue **[!UICONTROL Ajouter un filtre]** :
   1. Select **[!UICONTROL ‣ Cc Vue De Données]**
   1. Dans la liste des champs, sélectionnez **[!UICONTROL ‣ Date de période]** puis **[!UICONTROL Date de période]**.
      ![Filtre de recherche](../assets/uc2-looker-filter.png)
1. Spécifiez le filtre **[!UICONTROL Date de la plage de dates de la vue de données Cc]**, car **[!UICONTROL est dans la plage]** **[!UICONTROL 2023/01/01]** **[!UICONTROL jusqu’au (avant)]** **[!UICONTROL 2024/01/01]**.
1. Dans la section **[!UICONTROL ‣ Cc Vue de données]** du rail de gauche :
   1. Select **[!UICONTROL Catégorie De Produits]**.
   1. Select **[!UICONTROL Nom du produit]**.
1. Dans la section **[!UICONTROL Champs personnalisés]** du rail de gauche :
   1. Select **[!UICONTROL Mesure personnalisée]** à partir du menu déroulant **[!UICONTROL + Ajouter]**.
   1. Dans la boîte de dialogue **[!UICONTROL Créer une mesure personnalisée]** :
      1. Select **[!UICONTROL Chiffre d’affaires d’achat]** à partir du menu déroulant Champ à mesurer **[!UICONTROL .]**
      1. Select **[!UICONTROL Sum]** à partir du menu déroulant **[!UICONTROL Type de mesure]**.
      1. Saisissez un nom de champ personnalisé pour **[!UICONTROL Name]**. Par exemple : `Sum of Purchase Revenue`.
      1. Select de l’onglet **[!UICONTROL Détails du champ]**.
      1. Select **[!UICONTROL Décimales]** à partir du menu déroulant **[!UICONTROL Format]** et assurez-vous que `0` est saisi dans **[!UICONTROL Décimales]**.
         ![Champ de mesure personnalisé de recherche](../assets/uc5-looker-customfield.png)
      1. Sélectionnez **[!UICONTROL Enregistrer]**.
   1. Select **[!UICONTROL Mesure personnalisée]** à nouveau à partir du menu déroulant **[!UICONTROL + Ajouter]**. Dans la boîte de dialogue **[!UICONTROL Créer une mesure personnalisée]** :
      1. Select **[!UICONTROL Achats]** à partir du menu déroulant **[!UICONTROL Champ à mesurer]**.
      1. Select **[!UICONTROL Sum]** à partir du menu déroulant **[!UICONTROL Type de mesure]**.
      1. Saisissez un nom de champ personnalisé pour **[!UICONTROL Name]**. Par exemple : `Sum of Purchases`.
      1. Select de l’onglet **[!UICONTROL Détails du champ]**.
      1. Select **[!UICONTROL Décimales]** à partir du menu déroulant **[!UICONTROL Format]** et assurez-vous que `0` est saisi dans **[!UICONTROL Décimales]**.
      1. Sélectionnez **[!UICONTROL Enregistrer]**.
   1. Les deux champs sont automatiquement ajoutés à la vue de données.
1. Dans la section **[!UICONTROL Filtres]**, sélectionnez **[!UICONTROL + Filtre]**. Dans la boîte de dialogue **[!UICONTROL Ajouter un filtre]**. Select **[!UICONTROL ‣ Champs personnalisés]**, puis **[!UICONTROL Chiffre d’affaires d’achat]**.
1. Le Select **[!UICONTROL est >]** et entrez `800000` pour limiter les résultats.
1. Select **[!UICONTROL Exécuter]**.
1. Select **[!UICONTROL ‣ Visualisation]** pour afficher la visualisation Ligne.
1. Select **[!UICONTROL Modifier]** dans **[!UICONTROL Visualisation]** pour mettre à jour la visualisation. Dans la boîte de dialogue contextuelle, réalisez les actions suivantes :
   1. Select de l&#39;onglet **[!UICONTROL Tracer]**.
   1. Faites défiler vers le bas et sélectionnez **[!UICONTROL Modifier la configuration du graphique]**.
   1. Modifiez le fichier JSON dans **[!UICONTROL la configuration du graphique (écrasement)]** comme dans la capture d’écran ci-dessous, puis sélectionnez **[!UICONTROL Aperçu]**.

      ![Configuration de la visualisation Looker](../assets/uc6-looker-visualization.png)

   1. Sélectionnez **[!UICONTROL Appliquer]**.
   1. Select ![CrossSize75](/help/assets/icons/CrossSize75.svg) à côté de **[!UICONTROL Modifier]** pour masquer la boîte de dialogue contextuelle

Vous devriez voir une visualisation et un tableau similaires à ceux présentés ci-dessous.

![Tendance quotidienne des résultats de recherche](../assets/uc6-looker-result.png)


>[!TAB Notebook Jupyter]

1. Saisissez les instructions suivantes dans une nouvelle cellule.

   ```
   import seaborn as sns
   import matplotlib.pyplot as plt
   data = %sql SELECT product_category AS `Product Category`, product_name AS `Product Name`, SUM(purchase_revenue) AS `Purchase Revenue`, SUM(purchases) AS `Purchases` \
               FROM cc_data_view \
               WHERE daterange BETWEEN '2023-01-01' AND '2024-01-01' \
               GROUP BY 1, 2 \
               ORDER BY `Purchase Revenue` DESC \
               LIMIT 10;
   df = data.DataFrame()
   df = df.groupby(['Product Category', 'Product Name'], as_index=False).sum()
   plt.figure(figsize=(8, 8))
   sns.scatterplot(x='Product Category', y='Product Name', size='Purchase Revenue', sizes=(10, 200), hue='Purchases', palette='husl', data=df)
   plt.show()
   display(data)
   ```

1. Exécutez la cellule. Vous devriez voir une sortie similaire à la capture d’écran ci-dessous.

   ![Résultats du notebook Jupyter](../assets/uc6-jupyter-results.png)


>[!TAB RStudio]

1. Saisissez le bloc de code suivant dans un nouveau bloc.

   ```R
   ## Multiple dimensions ranked
   df <- dv %>%
      filter(daterange >= "2023-01-01" & daterange < "2024-01-01") %>%
      group_by(product_category, product_name) %>%
      summarise(purchase_revenue = sum(purchase_revenue), purchases = sum(purchases), .groups = "keep") %>%
      arrange(desc(purchase_revenue), .by_group = FALSE)
   print(df)
   ```

1. Exécutez le bloc. Vous devriez voir une sortie similaire à la capture d’écran ci-dessous.

   ![Résultats RStudio](../assets/uc6-rstudio-results.png)


>[!ENDTABS]

+++
