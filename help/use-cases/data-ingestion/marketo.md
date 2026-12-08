---
title: Rapport sur les données Marketo Engage
description: Découvrez comment créer des rapports sur les données Marketo Engage dans Customer Journey Analytics
solution: Customer Journey Analytics
feature: Use Cases
exl-id: ef8a2d08-848b-4072-b400-7b24955a085b
role: Admin
TQID: 'https://experienceleague.adobe.com/UXeVx5LF0ww0guz-62swqmGapSfjiTduYjojcZqqIYQ'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
subfeature_v2:
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: bc7a5a86-1a70-451f-985c-037b65f091d1
    internal-label: Segments
  - id: bcaa1b08-8269-4ff3-a0c2-f599783b6107
    internal-label: Filters
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: f2ef16dc-055a-4bb7-baa5-7039653f3966
    internal-label: Report Builder
  - id: bf2b169f-d8b2-488a-97b9-f3bc9532e35c
    internal-label: Use cases
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 9d4f64103cb8a270fd34e2ff4b55806b83fb3215
workflow-type: tm+mt
source-wordcount: '1497'
ht-degree: 7%
---
# Rapport sur les données Marketo Engage

Pour fournir des solutions d’analyse et de création de rapports utiles aux spécialistes du marketing B2B, exploitez les jeux de données Marketo Engage disponibles dans Experience Platform. Créez ensuite des rapports sur ces jeux de données dans Customer Journey Analytics.

Gardez à l’esprit que :

* Le compte rendu des performances de Marketo Engage est idéal pour mesurer et optimiser les programmes marketing directement dans Marketo. Il est rapide, normatif et convivial pour les marketeurs.
* Customer Journey Analytics offre une solution d’analyse personnalisable et plus large pour les parcours clients qui s’étendent sur plusieurs canaux, produits et unités commerciales, y compris, mais sans s’y limiter, les données Marketo.

Voir [comparaison des rapports](#reporting-comparison) pour plus d’informations.

>[!NOTE]
>
>Utilisez le [B2B edition Customer Journey Analytics](/help/getting-started/cja-b2b-edition.md) pour tirer le meilleur parti des données Marketo Engage. Vous pouvez combiner des jeux de données Marketo Engage avec des jeux de données de compte et de recherche. Et créer des rapports sur le niveau de compte et d’opportunité dans Customer Journey Analytics B2B edition.
>


Pour créer des rapports sur les données Marketo Engage dans Customer Journey Analytics, procédez comme suit :

+++Stratégie de Select ID

Si vous souhaitez ingérer des données d’activité Marketo dans Customer Journey Analytics, vous devez sélectionner une stratégie d’identifiant appropriée pour vous assurer que les données Marketo peuvent être liées aux données Customer Journey Analytics.

Les données Marketo ne contiennent pas nativement d’ECID, mais le champ ECID peut être ajouté en tant que champ personnalisé collecté avec la bibliothèque `munchkin.js`. Cet ajout crée un identifiant partagé entre Marketo et les données web Customer Journey Analytics existantes.

Pour lier les données Marketo et Customer Journey Analytics, utilisez [l’assemblage basé sur les graphiques](/help/stitching/gbs.md) sur les jeux de données appropriés. Vous pouvez utiliser plusieurs identifiants disponibles en fonction de votre implémentation :

* ECID, fourni par Experience Platform Identity Service
* Courriel
* Munchkin ID, fourni par Marketo Engage
* ID de revendeur
* Dunn &amp; Bradstreet Duns\#
* ID Demandbase
* (potentiellement d’autres)

L’assemblage basé sur les graphiques offre les avantages suivants :

* Conserve un identifiant persistant sur les événements web.
* Utilise le graphique d’identités pour résoudre les identités connues (comme les e-mails) si possible.
* S’il n’existe aucune correspondance déterministe, le groupement basé sur les graphiques revient à l’identifiant persistant, au lieu de supprimer l’événement.

L’assemblage basé sur les graphiques est une solution viable pour lier les données Marketo et Customer Journey Analytics, car :

* Les données d’événement web possèdent un identifiant persistant sur chaque ligne (par exemple, ECID).
* Les données Marketo comportent des identifiants fiables dans les données avec Munchkin ID, ECID et adresse e-mail.
* L’assemblage basé sur les graphiques relie de manière déterministe l’ECID à l’ID Munchkin, à l’adresse e-mail ou à tout autre identifiant disponible dans les données Marketo.
* L’assemblage basé sur des graphiques utilise les règles de liaison et les espaces de noms du graphique d’identités configurés explicitement.

Pour vérifier cette stratégie d’ID, exécutez un pilote de groupement contrôlé basé sur les graphiques.

1. Ajoutez ECID en tant que champ personnalisé dans Marketo et ajoutez le champ personnalisé au code JavaScript côté client munchkin.js pour la collecte de données Marketo Engage.
1. Configurez une connexion temporaire au Parcours client qui comprend au moins un jeu de données Marketo et un jeu de données d’événement web.
1. Définissez une plage de données étroite pour importer une quantité limitée mais représentable de données.
1. Vérifier l’assemblage à travers la configuration d’une vue de données et de rapports dans Workspace. Pour plus d’informations, reportez-vous aux étapes ci-dessous.

Pour garantir un comportement plus stable de l’ingestion des données et de la gestion des identités, consultez [Migrer le mappage ECID du jeu de données Personne vers le jeu de données Activité](https://experienceleague.adobe.com/fr/docs/experience-platform/sources/connectors/adobe-applications/marketo/migration){target="_blank"} dans la documentation Experience Platform.

+++

+++Mapper les champs de données sources Marketo à leurs cibles XDM

Mappez les objets [Personnes](https://experienceleague.adobe.com/fr/docs/experience-platform/sources/connectors/adobe-applications/mapping/marketo) et [Activités](https://experienceleague.adobe.com/fr/docs/experience-platform/sources/connectors/adobe-applications/mapping/marketo) à leurs champs cibles de schéma XDM respectifs.

+++

+++Ingestion de données Marketo dans Adobe Experience Platform

Utilisez le [connecteur Marketo Engage](https://experienceleague.adobe.com/fr/docs/experience-platform/sources/connectors/adobe-applications/marketo/marketo) pour importer les données de Marketo dans Experience Platform et les tenir à jour à l’aide des applications Experience Platform.

+++

+++ Configurer une connexion à ce jeu de données dans Customer Journey Analytics

Pour générer des rapports sur des jeux de données Experience Platform, vous devez d’abord établir une connexion entre les jeux de données dans Experience Platform et Customer Journey Analytics. Voir [Créer ou modifier une connexion](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-connections/create-connection).

+++


+++Créer une ou plusieurs vues de données

Une [vue de données](/help/data-views/data-views.md) est un conteneur spécifique à Customer Journey Analytics qui vous permet de déterminer comment interpréter les données d’une connexion. Elle spécifie toutes les dimensions et mesures disponibles dans Analysis Workspace, y compris les mesures et dimensions spécifiques à Marketo. Elle spécifie également les colonnes à partir desquelles ces dimensions et mesures obtiennent leurs données. Les vues de données sont définies pour préparer le compte rendu des performances dans Analysis Workspace.

+++ 

+++Rapport dans Analysis Workspace

Un cas d’utilisation à explorer est le suivant : combien de visites de pages web par prospect aviez-vous entre avril et juin 2020 ?

1. Ouvrez [Analytics Workspace](/help/analysis-workspace/home.md) et créez un projet.
Les clients disposant de la plateforme de données clients B2B/B2P peuvent effectuer une analyse de type B2C dans Customer Journey Analytics. Les objets B2B ne sont pas encore disponibles.

1. Créez un [segment](/help/components/segments/seg-create.md) pour les pages vues web comme suit - Type d’événement = web.webpagedetails.pageViews :

   ![Fenêtre de définition affichant l&#39;événement et le type d&#39;événement](../assets/marketo-filter.png)

1. Extrayez le segment que vous avez créé dans le tableau à structure libre - Pages vues web, puis extrayez la période Mois. Cette action permet d’obtenir les visites de pages web par prospect chaque mois :

   ![Tableau à structure libre affichant les événements par mois.](../assets/marketo-freeform.png)

1. Vous pouvez également inclure les dimensions suivantes : Clé de la personne ou Adresse e-mail professionnelle. Cette action vous donne les visites de pages web par prospect :

   ![Tableau à structure libre affichant les événements et workEmail.Address et les vues de page web.](../assets/marketo-freeform2.png)

Les données Marketo Engage dans Customer Journey Analytics peuvent différer des rapports dans Marketo Engage.

+++


## Comparaison des rapports

La comparaison suivante entre les rapports dans Customer Journey Analytics et Marketo Engage présente certaines différences importantes au niveau des fonctionnalités d’analyse, de la flexibilité, des sources de vérité et des cas d’utilisation.

### Customer Journey Analytics

Customer Journey Analytics est un outil d’analyse cross-canal avancé basé sur Adobe Experience Platform. Customer Journey Analytics est conçu pour les équipes d’entreprise qui ont besoin de rapports puissants, flexibles et personnalisables sur les sources de données numériques et hors ligne.

#### Fonctionnalités principales

* **Sources de données** : peut combiner plusieurs jeux de données (web, CRM, e-mail, centre d’appel, hors ligne, Marketo, etc.) pour les rapports de parcours client à 360°.
* **Analyse en libre-service** : faites glisser et déposez l’espace de travail avec des tableaux de bord et des visualisations hautement interactifs et personnalisables.
* **Attribution avancée** : prend en charge des modèles d’attribution complexes, multipoint et personnalisés pour toutes les données connectées, et pas seulement pour les programmes marketing.
* **Analyse de l’audience et du cheminement** : segmentation profonde, analyse des cohortes et analyse du cheminement sur les parcours acheteur.
* **Informations exploitables** : permet une orchestration pilotée par les données (par exemple, l’envoi d’informations aux moteurs de marketing ou de personnalisation).
* **Échelle de l’entreprise** : adapté aux organisations ayant besoin d’une gouvernance d’entreprise, de plusieurs marques et d’un volume de données élevé.

#### Cas d’utilisation standard de Customer Journey Analytics

* Mappage avancé du parcours client sur plusieurs canaux et points de contact.
* Segmentation et combinaison complexes des données en ligne et hors ligne.
* Tableaux de bord des indicateurs clés de performance personnalisés pour le reporting exécutif et opérationnel.
* Modélisation de l’attribution (au-delà du numérique ou des e-mails).


### Marketo Engage

Marketo Engage offre des rapports in-app axés sur les indicateurs clés de performance de l’automatisation marketing, la mesure des programmes et des campagnes et l’analyse de l’impact marketing. Tous ces rapports sont directement liés à l’activité dans Marketo.

#### Fonctionnalités principales

* **Analyse marketing native** : rapports standard pour l’e-mail, les pages de destination, les campagnes, les prospects, les opportunités, le pipeline et l’attribution des recettes (première, dernière, multicontact).
* **Advanced BI Analytics (module complémentaire)** : faites glisser et déposez le créateur de rapports personnalisé (par glisser-déposer) pour analyser les données de programme/compte/prospect (voir Présentation récente d’Advanced BI Analytics).
* **Tableaux de bord préconfigurés** : pour les performances de la campagne, l’efficacité des canaux, la contribution du pipeline/du chiffre d’affaires.
* **Analyse des programmes et des canaux** : attribution et retour sur investissement spécifiques aux parcours gérés par Marketo.
* **Axé sur le marketing** : axé sur les utilisateurs qui ont besoin de transparence dans le funnel marketing : statistiques sur les e-mails, formulaires, campagnes intelligentes et impact sur le chiffre d’affaires.


#### Cas d’utilisation standard de Marketo Engage

* Suivez et optimisez les performances des e-mails, des programmes et des campagnes.
* Attribuer des pistes et un pipeline aux tactiques marketing.
* Surveillez les tendances d’engagement et les pistes de score.
* Partagez des informations avec les équipes de vente/marketing sans ressources d’ingénierie de données.
* Accédez à des rapports prêts à l’emploi et adaptés aux marketeurs.


Consultez ci-dessous un tableau de comparaison rapide des fonctionnalités de création de rapports entre Marketo Engage et Customer Journey Analytics :

| Fonctionnalité | Marketo Engage | Customer Journey Analytics |
|---|---|---|
| **Focus Principal** | Programme marketing et reporting centré sur la campagne. | Analyse et création de rapports holistiques, omnicanales, et parcours comportementaux. |
| **Sources de données** | Données générées dans et via Marketo Engage. | Combine des données issues de toutes les données compatibles avec Experience Platform, notamment Marketo, un site web, une application mobile, des canaux hors ligne, etc. |
| **Attribution** | Attribution unique et multipoint sur les données Marketo. | Attribution cross-canal personnalisée sur toutes les données disponibles dans la solution. |
| **Rapports personnalisés et flexibilité** | Advanced BI (module complémentaire) pour les séances approfondies sur les programmes et les comptes. | Très flexible dans la façon dont vous créez des espaces de travail, des tableaux de bord ou des rapports personnalisés à l’aide de toutes les données disponibles. |
| **Analyse de l’audience** | Filtrer et segmenter les listes de programmes, l’engagement et les listes intelligentes. | Visualisations riches en rôles et en parcours, cheminement des audiences et analyse du chevauchement des segments. |
| **Utilisateurs prévus** | Marketeurs, opérateurs marketing, intervenants dans la génération de la demande, agents des recettes. | Analystes, spécialistes des données, stratèges marketing, professionnels de l’expérience client. |
| **Déduplication des mesures** | Pour les rapports de performances des e-mails, les mesures sont automatiquement dédupliquées par l’identifiant du prospect, l’identifiant de campagne et l’identifiant de ressource de messagerie. Si plusieurs e-mails sont créés à partir de la même ressource e-mail et sont envoyés au même prospect à partir du même programme, ces e-mails ne seront comptabilisés que comme un seul. | Sans filtres et mesures supplémentaires appliqués, les données de rapports par e-mail sont signalées comme un nombre total de performances des e-mails sans [déduplication des mesures](/help/data-views/component-settings/metric-deduplication.md). |

{style="table-layout:fixed"}
