---
title: Notes de mise à jour actuelles de Customer Journey Analytics
description: Affichez les dernières notes de mise à jour de Customer Journey Analytics, y compris les nouvelles fonctionnalités, les problèmes résolus et les versions reportées pour la période en cours.
exl-id: e8eab856-34e0-4875-b441-b1e680b9e111
feature: Release Notes
TQID: 'https://experienceleague.adobe.com/EQKhna8E33DddZQGWe3ASBKMY9r-UsfuUcJg7DMwH0w'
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
  - id: ad333ea6-e90d-4c8f-8d61-9f8690784d6f
    internal-label: Templates
  - id: ad5685a0-8296-4a0c-814c-658c10b4af12
    internal-label: Content Analytics
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: bc7a5a86-1a70-451f-985c-037b65f091d1
    internal-label: Segments
  - id: bcaa1b08-8269-4ff3-a0c2-f599783b6107
    internal-label: Filters
  - id: cc092ab1-90ba-4bbc-b4c6-6249d87daf5c
    internal-label: Audiences
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
  - id: d3c978ee-1ff0-4475-968a-721e2dd99ef1
    internal-label: Freeform tables
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
  - id: a8e39571-4463-4aa3-8b3f-4e2341ecf3b3
    internal-label: Release notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: ee41180fa5d78c0f18c0e8b5025c2cb5e9c83c6c
workflow-type: tm+mt
source-wordcount: '1535'
ht-degree: 14%
---
# Notes de mise à jour actuelles de Customer Journey Analytics (octobre à décembre 2026)

**Dernière mise à jour** : 11 décembre 2026

Ces notes de mise à jour couvrent la période allant d’octobre à décembre 2026. Les mises à jour d’Adobe Customer Journey Analytics suivent un [modèle de diffusion continue](releases.md) qui permet une approche plus évolutive et plus progressive du déploiement des fonctionnalités. Par conséquent, ces notes sont mises à jour plusieurs fois par mois. Veuillez les vérifier régulièrement.

## Fonctionnalités nouvelles ou mises à jour

| Fonctionnalité et description | [Le déploiement commence](releases.md) | [Disponibilité générale](releases.md) |
| -----------|-----------|-----------|
| **Autorisation en lecture seule pour le serveur MCP Customer Journey Analytics**<br/> Les administrateurs peuvent désormais donner aux utilisateurs un accès en lecture seule au serveur MCP Customer Journey Analytics. Le nouvel élément d’autorisation [!UICONTROL Accès en lecture seule MCP] donne aux utilisateurs et utilisatrices l’accès à tous les outils en lecture seule, sans leur permettre de créer des projets, des segments ou des mesures calculées.<p>L&#39;élément d&#39;autorisation [!UICONTROL Accès MCP] existant est renommé [!UICONTROL Accès MCP complet]. Les utilisateurs et utilisatrices bénéficiant de cette autorisation conservent l’accès à tous les outils, y compris ceux qui créent, modifient ou suppriment des composants.</p><p>Pour plus d’informations, voir [Configurer des autorisations](https://developer.adobe.com/analytics-mcp/docs/guides/permissions) dans la documentation du serveur MCP Customer Journey Analytics.</p> | | 6 Octobre 2026 |
| **Analyser les expériences client LLM dans Analysis Workspace avec les informations de conversation**<br/> Customer Journey Analytics apporte désormais des données de conversation non structurées dans Analysis Workspace, ce qui vous permet de créer des rapports sur les expériences de navigation et d’achat basées sur LLM qui se produisent dans vos propriétés.<p>Grâce à cette fonctionnalité, vous pouvez :</p><ul><li>Collectez les invites, les réponses et les métadonnées de l’agent à partir des agents de conversation (les agents personnalisés de votre organisation ou Adobe Brand Concierge) via Web SDK.</li><li>Analysez l’intention, le ton et le sentiment afin de comprendre ce que les clients demandent, comment votre agent répond et ce que vos clients pensent de leurs interactions.</li><li>Analysez à grande échelle à l’aide de votre schéma, de vos jeux de données et de vos vues de données existants, puis obtenez des informations sur les surfaces dans Analysis Workspace.</li><li>Connectez les conversations aux résultats en liant les interactions des agents à vos parcours clients généraux, afin de pouvoir mesurer l’impact réel sur la conversion, l’engagement, etc.</li></ul><p>Auparavant, les expériences basées sur LLM étaient difficiles à mesurer et presque impossibles à connecter à vos parcours clients existants.</p><p>Pour plus d&#39;informations, voir [Informations sur les conversations](/help/conversation-insights/overview.md).</p> | 29 Octobre 2026<p>(Initialement prévu pour le 22 septembre 2026)</p> | À confirmer |
| **Intégration de Adobe Brand Visibility**<br/> Connectez Adobe Brand Visibility aux données Customer Journey Analytics de votre entreprise afin de mesurer la manière dont les découvertes basées sur l’IA se traduisent par un engagement réel sur le site web et des résultats commerciaux.<p>Pour plus d’informations, voir [Intégration de Adobe Brand Visibility](/help/integrations/bv/bv.md).</p> | | 8 octobre 2026 |
| **Zone de travail de Parcours : comparer des pourcentages**<br/> Lors de la comparaison d’un parcours à une période précédente, vous pouvez désormais activer la nouvelle option [!UICONTROL Comparer des pourcentages] pour afficher le changement en points de pourcentage pour chaque nœud, flèche et abandon. Cela s’avère utile pour la comparaison des taux, tels que la rétention entre les nœuds ou les abandons, car la comparaison reste précise même lorsque le nombre de personnes dans le parcours diffère entre les périodes.<p>Pour plus d’informations, voir « Comparer les pourcentages » dans [Configurer une visualisation de zone de travail de Parcours](/help/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings).</p> | | 19 Octobre 2026 |
| **Libellés de légende concis dans les visualisations**<br/> Vous pouvez désormais raccourcir les libellés de légende des visualisations, ce qui vous permet de les distinguer en un coup d’œil. Le paramètre [!UICONTROL Libellés concis] se concentre intelligemment sur les informations qui différencient un libellé d’un autre en supprimant la mesure, le segment, l’élément de dimension ou les noms de période que chaque libellé partage.<p>Sans libellés concis, chaque libellé de légende répète les noms partagés, ce qui peut entraîner des libellés longs dont les différences ne sont visibles qu’au survol.</p><p>Les libellés concis sont désactivés par défaut et sont disponibles pour les visualisations en aires, barres, zone de liste, anneau, histogramme, barre horizontale, ligne et de Venn, y compris les versions empilées.</p><p>Pour plus d&#39;informations, voir [Étiquettes concises](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md#concise-labels).</p> | | 29 Octobre 2026 |
| **Générer automatiquement des descriptions pour les composants et les projets** <br/>Vous pouvez désormais générer automatiquement des descriptions pour les dimensions, les mesures, les mesures calculées, les segments et les périodes. Cela permet aux utilisateurs et utilisatrices de Workspace de savoir quels composants utiliser, en particulier dans les organisations qui disposent de bibliothèques de composants volumineuses. <p>Vous pouvez générer une description pour un seul composant ou générer des descriptions pour de nombreux composants en même temps. Pour plus d&#39;informations, voir [Générer automatiquement des descriptions](/help/components/add-component-descriptions.md#automatically-generate-descriptions).</p><p>Vous pouvez également générer des descriptions pour les projets Workspace lorsque vous [enregistrez un projet](/help/analysis-workspace/build-workspace-project/save-projects.md) ou à partir des [informations et paramètres du projet](/help/analysis-workspace/build-workspace-project/create-projects.md#project-info-settings).</p> | 29 Octobre 2026 | 18 Novembre 2026 |
| **CX Enterprise Coworker : posez des questions sur votre contenu** <br/>Vous pouvez désormais utiliser le Module de conversation des collègues pour obtenir des réponses précises sur votre contenu depuis Content Analytics. Posez une question spécifique, par exemple « Quelles images ont généré le plus de chiffre d’affaires au dernier trimestre ? », ou une question générale, par exemple « Quel type de contenu dois-je privilégier ? ». Il comprend la structure des données Content Analytics et applique les règles de création de rapports d’un analyste expérimenté, de sorte que les spécialistes marketing et les autres utilisateurs professionnels obtiennent des résultats fiables sans expertise approfondie de Content Analytics.<p>Pour plus d&#39;informations, consultez [Poser des questions sur votre contenu avec la discussion avec un collègue](https://experienceleague.adobe.com/fr/docs/coworker/content/chat/use-cases/data-insights/content-performance/ask-content-questions).</p> | 14 Octobre 2026 | 3 Novembre 2026 |
| **Expérience intégrée au produit pour Coworker**<br/> Coworker est désormais disponible dans un panneau de conversation dans Analysis Workspace. Un collègue utilise le projet que vous avez ouvert comme contexte, de sorte que vous pouvez poser des questions sur votre analyse sans expliquer ce que le projet contient.<p>Grâce à l’expérience intégrée au produit pour Coworker, vous pouvez :</p><ul><li>Résumez le projet ouvert, recherchez des informations et exécutez une analyse des causes premières.</li><li>Créez et modifiez le projet avec des invites en langage naturel. Par exemple, vous pouvez ajouter des panneaux et des tableaux, répartir les données, modifier les types de visualisation et les périodes, et créer des segments.</li></ul><p>Pour plus d&#39;informations, voir [Utiliser l&#39;expérience intégrée au produit pour Coworker](/help/analysis-workspace/coworker.md).</p> | 29 Octobre 2026 | 7 Décembre 2026 |
| **API Customer Journey Analytics : rapports avancés sur les tendances des dates**<br/> Un nouveau guide décrit les fonctionnalités avancées des rapports sur les tendances des dates, y compris les comparaisons de périodes et l’ajout de segments.<p>Pour plus d’informations, voir [Rapports avancés de tendances de dates](https://developer.adobe.com/cja-apis/docs/endpoints/reporting/advanced) dans la documentation de l’API Customer Journey Analytics.</p> | | 1er novembre 2026 |



### Correctifs dans Customer Journey Analytics

<!--The following list is up to Dec 11 @3:25pm-->

**Analysis Workspace** : AN-512027, AN-506723, AN-509075, AN-509084, AN-506166, AN-503554, AN-504059, AN-504714, AN-503131, AN-503120, AN-497754, AN-496202, AN-496176, AN-499785, AN-492837, AN-493675, AN-514215, AN-514246, AN-514354, AN-468343, AN-454991, AN-468242, AN-467910, AN-510057
**Composants** :
**Connexions** : AN-511812, AN-510612
**Content Analytics** : AN-497715
**Analyse guidée** : AN-504083, AN-504730
**Exports** : AN-508165, AN-505906, AN-501209, AN-509041, AN-502746, AN-495079, AN-493500, AN-498685, AN-513644, AN-497063
**Vues de données** : AN-511664, AN-506759, AN-505157, AN-501126, AN-503546, AN-504076, AN-504527, AN-497685, AN-497088, AN-496558, AN-460972, AN-442279, AN-517985
**Ingestion de données** : AN-506709, AN-504179, AN-503622, AN-504626, AN-504563, AN-502231, AN-500536, AN-498557, AN-496372, AN-499561, AN-499778, AN-490474, AN-494240, AN-492237, AN-494263, AN-498784, AN-512235, AN-512119, AN-499061, AN-491239, AN-513388, AN-509825
**Mise en œuvre** :
**Report Builder** : AN-507040, AN-503623, AN-498671, AN-496203, AN-495591, AN-499565, AN-499494, AN-502100, AN-513348, AN-452887, AN-441864, AN-377504
**Reporting** : AN-507802, AN-506816, AN-508473, AN-508011, AN-502941, AN-501642, AN-501548, AN-505577, AN-501963, AN-501894, AN-501767, AN-497724, AN-499212, AN-495639, AN-499369, AN-496254, AN-501809, AN-494375, AN-512476, AN-498854, AN-496975, AN-462471, AN-463210, AN-511755, AN-
**Segmentation** : AN-501768, AN-504667, AN-510436, AN-510285, AN-513289, AN-458284, AN-463078, AN-465305
**Rapports planifiés** : AN-512029, AN-509009, AN-498635, AN-494373, AN-493900
**Mesures et dimensions partagées** : AN-503177, AN-496649, AN-512578
**Analyse de l’audience** : AN-503070, AN-502214, AN-498642, AN-430065
**Autre** : AN-458463

## Fonctionnalités reportées

| Fonctionnalité et description | [Le déploiement commence](releases.md) | [Disponibilité générale](releases.md) |
| -----------|-----------|-----------|
| **Rapports sur la population totale**<br/> Vous pouvez désormais analyser et générer des rapports sur les entités définies dans des jeux de données de profil et de recherche qui existent dans une connexion Customer Journey Analytics. Cette analyse et ce compte rendu des performances vont au-delà des séries temporelles d’événements des jeux de données d’événements. <p>Cette fonctionnalité active de nouvelles classes de requêtes, de mesures et de définitions d’audience qui reflètent l’étendue complète de la base de clients d’une entreprise.</p><p>(Lien vers la documentation à suivre.)</p> | | À confirmer<p>(Initialement prévu pour le 22 septembre 2026)</p> |
| **Services de médias en streaming : prise en charge des données de planning** <br/>Vous pouvez désormais charger des données de planning antérieures de contenu de médias en streaming et en direct afin de suivre l’audience plus facilement et avec plus de précision.<p>Voici des exemples de contenu dynamique pris en charge avec le chargement planifié des données :</p><ul><li>Plateformes FAST (Free Ad-Supported TV)</li><li>Flux locaux</li><li>Sports en direct</li></ul><p>Le chargement des données de planning vous permet de suivre les données d’audience de chaque programme diffusé pendant la période que vous indiquez dans le fichier de chargement. Vous pouvez même recueillir des données d’audience pour des sujets ou des segments de programme spécifiques.</p><p>Ces fonctionnalités sont disponibles quelle que soit la manière dont vous avez mis en œuvre Streaming Media Collection.</p><p>Auparavant, il était difficile d’associer avec précision une session donnée à des programmes spécifiques lors de l’analyse du contenu en direct, et il était impossible de l’associer à des sujets ou à des segments de programme individuels.</p><p>Pour plus d’informations, consultez [Charger les données du planning pour suivre le contenu en direct](https://experienceleague.adobe.com/fr/docs/media-analytics/using/media-use-cases/track-schedule-data).</p> | 29 octobre 2025 | À confirmer<p>(Initialement prévu pour le 29 octobre 2025)</p> |

>[!MORELIKETHIS]
>
>* [Notes de mise à jour précédentes de Customer Journey Analytics pour 2026](/help/release-notes/2026.md)
>* [Notes de mise à jour d’Adobe Analytics](https://experienceleague.adobe.com/docs/analytics/release-notes/latest.html?lang=fr)
>* [Notes de mise à jour du module complémentaire Streaming Media Collection](https://experienceleague.adobe.com/docs/media-analytics/using/additional-resources/release-notes.html?lang=fr)
>* [Notes de mise à jour de CX Enterprise](https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html?lang=fr)
>* [Mises à jour de la documentation de Customer Journey Analytics](/help/release-notes/doc-changes.md)
