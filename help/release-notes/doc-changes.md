---
title: Mises à jour de la documentation de Customer Journey Analytics
description: Répertorie les mises à jour de contenu de lʼensemble de la documentation de Customer Journey Analytics depuis décembre 2019.
exl-id: 1cfb9810-e083-4a68-9c58-295e674da8d7
solution: Customer Journey Analytics
feature: Release Notes
autotag-review: '2026-05-19T11:00:09.733Z'
TQID: 'https://experienceleague.adobe.com/hHcvSYqGtYuKbPLvtu2qALBNLA0cogWxEUYxu-ktUvM'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: b743a5d9-dc51-41ed-8b2f-86a1f8de430f
    internal-label: Analytics dashboards
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
  - id: e634a07b-b7ca-4af3-a124-3024ce559e17
    internal-label: Workspace panels
  - id: e75a4a9c-d354-4ca4-9b02-1afeca73fa5e
    internal-label: Integrations
  - id: eb00932f-4d46-46bc-b1d8-10de7588db8d
    internal-label: Data governance
subfeature_v2:
  - id: a8e39571-4463-4aa3-8b3f-4e2341ecf3b3
    internal-label: Release notes
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: e182afd27c3541b9cf06170e75d63b6b3082c724
workflow-type: tm+mt
source-wordcount: '7581'
ht-degree: 90%
---

# Customer Journey Analytics - Mises à jour de la documentation

Les mises à jour suivantes ont été apportées à la documentation de Customer Journey Analytics depuis sa création.

## 2026

| Fonctionnalité | Description |
|---|---|
| **Décembre 2026** | |
| Mécanismes de sécurisation pour l’assemblage des comptes des personnes B2B | Ajout de [mécanismes de sécurisation](/help/technotes/guardrails.md) pour les lignes à signaler par compte et pour la personne B2B qui regroupe les intervalles de recherche en amont et la fréquence de relecture. Suppression également des lignes en double et clarification des noms des mécanismes de sécurisation des vues de données. |
| Mécanismes de sécurisation pour les lignes par connexion et par an | Mise à jour du mécanisme de sécurisation [pour les lignes par connexion et par an](/help/technotes/guardrails.md#data-transfer-limits) avec des limites plus élevées pour certains centres de données. |
| **Novembre 2026** | |
| Utiliser un collègue lors de la mise à niveau vers Customer Journey Analytics | Mise à jour de [Mise à niveau d’Adobe Analytics vers Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-recommendations.md) avec des liens vers de nouvelles fonctionnalités d’Adobe CX Enterprise Coworker, telles que la génération d’étapes de mise à niveau et la validation de vos données. |
| Portée de la déduplication des mesures | Suppression de la mise en garde qui s’appliquait lorsque la portée de déduplication d’une mesure [était définie sur Personne](/help/data-views/component-settings/metric-deduplication.md), qui indiquait que la mesure était évaluée par mois calendaires complets. Pour une mesure dont la portée de déduplication est définie sur Personne, la déduplication s’applique désormais uniquement dans la fenêtre de création de rapports sélectionnée. |
| **Octobre 2026** | |
| Mécanismes de sécurisation pour les vues de données | Mise à jour du [guadrail](/help/technotes/guardrails.md) pour le nombre maximal de vues de données pour une organisation (de 2 000 à 5 000). |
| Joindre des données de média payantes à des données web | [Guide du cas d’utilisation](/help/use-cases/cross-channel/paid-media-web.md) expliquant comment joindre des données de médias achetés à des données web. |
| Verrouiller la sélection pour les visualisations | Restructuré [Gérer les sources de données](/help/analysis-workspace/visualizations/t-sync-visualization.md) pour séparer la configuration des paramètres de source de données du verrouillage de la sélection. Clarification également du fonctionnement de la [sélection du verrouillage](/help/analysis-workspace/visualizations/t-sync-visualization.md#lock-selection) lorsqu’une visualisation est verrouillée sur des lignes dans un tableau à structure libre, y compris ce qui se produit lorsque les lignes de répartition verrouillées ne se trouvent plus dans le tableau. |
| Respect de la casse pour les opérateurs de segment | Clarification du fait que lorsque vous utilisez [des opérateurs standard](/help/components/segments/seg-operators.md#standard-operators), les résultats ne respectent pas la casse, à l&#39;exception de **[!UICONTROL correspondances]** et **[!UICONTROL ne correspondent pas]**. |
| Navigation au clavier pour les colonnes du tableau | Documentation sur la manière de [redimensionner](/help/analysis-workspace/workspace-faq/aw-accessibility.md#resize-columns) et [réorganiser](/help/analysis-workspace/workspace-faq/aw-accessibility.md#rearrange-columns) les colonnes du tableau dans Analysis Workspace à l’aide du clavier, y compris les commentaires du lecteur d’écran. Ajout également d’une section [Actions de colonne de tableau](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#table-column-actions) aux touches de raccourci. |
| Assistant AI et Data Insights Agent remplacés par un collègue | Suppression des articles sur l’assistant AI et Data Insights Agent . Adobe CX Enterprise Coworker remplace les deux fonctionnalités. Pour plus d&#39;informations, voir [Analyse des données avec la conversation de collègue](https://experienceleague.adobe.com/fr/docs/coworker/content/chat/use-cases/data-insights/analytics-overview). Mise à jour également de la prise en charge des fonctionnalités [Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md#cja-not-aa) pour refléter la modification. |
| Canal média payant Content Analytics | [documentation complète](/help/content-analytics/config/paid-media.md) sur la configuration automatique des jeux de données et des composants de vue de données résultant de l’utilisation d’un connecteur source de médias achetés (comme Google Ads ou Meta Ads) ainsi que de la configuration et de l’activation du canal de médias achetés Content Analytics. |
| Statistiques de conversation | [Documentation](/help/conversation-insights/overview.md) pour les informations sur la conversation. |
| Visibilité de la marque | Mise à jour de la documentation pour l&#39;intégration entrante [Brand Visibility](/help/integrations/bv/bv.md#inbound-integration) avec plus de détails. |
| **Septembre 2026** | |
| Comparaison de la zone de travail de parcours sur les flèches et les abandons | Mise à jour du paramètre « [!UICONTROL Comparer à] » dans [Configurer une visualisation de zone de travail de Parcours](/help/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings) afin d’afficher que le pourcentage de changement entre les périodes s’affiche désormais sur chaque nœud, flèche et abandon du parcours. |
| Publications de blog intégrées | Intégration des articles de blog suivants :<ul><li>[Manuel complet de gestion de l&#39;absence de valeur dans Adobe CJA](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/the-complete-playbook-for-handling-no-value-in-adobe-cja-12769?lang=fr#M598)</li><li>[Exploration Approfondie Des Cas D’Utilisation De Sortie De Données Adobe Experience Platform Et Customer Journey Analytics](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/adobe-experience-platform-customer-journey-analytics-data-egress-use-cases-deep-dive-12725?lang=fr)</li></ul>dans notre [cas d’utilisation d’exportation de données](/help/use-cases/data-export/overview.md) et un nouvel article de cas d’utilisation [Aucune valeur](/help/use-cases/data-views/no-value.md). |
| Nouvelles actions de raccourci de redimensionnement | Les nouveaux raccourcis clavier d’Analysis Workspace vous permettent désormais de [redimensionner un panneau ou une visualisation](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#resize-panel-or-visualization) en plus grand, plus étroit, plus grand ou plus court. |
| **Août 2026** | |
| Clarification des informations sur l’actualisation des audiences | Lors de la [publication des audiences](/help/components/audiences/publish.md#audience-builder), a précisé que le nombre d’audiences qui peuvent être planifiées pour s’actualiser dépend de vos droits Customer Journey Analytics et est compris entre 75 et 150. |
| **Juillet 2026** | |
| Visibilité de la marque | Documentation pour l’intégration entrante [Brand Visibility](/help/integrations/bv/bv.md#inbound-integration). |
| Interface Utilisation | Mises à jour de la documentation de l’[interface d’utilisation](/help/connections/manage-connections.md#usage) pour les connexions. |
| Analyse des sous-événements | Documentation pour l’[analyse des sous-événements](/help/components/segments/sub-event.md) et les [conteneurs personnalisés](/help/data-views/create-dataview.md#custom-containers). |
| Classifications intégrées | Documentation pour les [classifications intégrées](/help/analysis-workspace/visualizations/freeform-table/column-row-settings/table-settings.md#inline-classifications). |
| **Juin 2026** | |
| Nouveau guide GA4 | Ajout de [Transition de Google Analytics 4 vers Customer Journey Analytics](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/compare-aa-cja/ga-to-cja/home). |
| **Mai 2026** | |
| Bibliothèque JavaScript pour Content Analytics | Documentation sur la mise en œuvre de Content Analytics pour le canal web à l’aide de la [bibliothèque JavaScript Content Analytics](/help/content-analytics/config/tags-agnostic.md) sans nécessiter de balises de collecte de données Experience Platform. |
| Considérations relatives à Data Mirror | [Documentation](/help/data-mirror/considerations.md) qui décrit les facteurs à prendre en compte lors de la configuration de [jeux de données Data Mirror](/help/data-mirror/data-mirror.md). |
| Canal mobile Content Analytics | Mises à jour de la [documentation Content Analytics](/help/content-analytics/content-analytics.md) pour décrire les fonctionnalités et la configuration du canal mobile Content Analytics. |
| **Avril 2026** | |
| Directives relatives aux champs dérivés | Ajout d’un article avec des [directives](/help/use-cases/data-views/derived-fields/guidelines.md) (bonnes pratiques, mécanismes de sécurisation et pièges courants) pour l’utilisation des champs dérivés. |
| Ajout d’une documentation manquante pour deux jeux de données qui peuvent être inclus lors de l’intégration de Journey Optimizer | [Deux jeux de données supplémentaires non liés aux profils et générés par le système](/help/integrations/ajo.md#high-throughput-add-on-datasets) sont inclus dans la connexion lorsque le module complémentaire de messagerie transactionnelle à haut débit est activé pour votre organisation IMS. |
| Mise à jour des cas d’utilisation de l’analyse des cohortes | Sur la base des commentaires, des exemples Analysis Workspace ont été ajoutés aux cas d’utilisation de l’analyse des cohortes. |
| **Mars 2026** | |
| Ventilation d’un panneau | Restructuration de la documentation autour de la [zone de dépôt pour un panneau](/help/analysis-workspace/c-panels/panels.md#drop-zone) afin de prendre en charge la nouvelle fonctionnalité de [ventilation](/help/analysis-workspace/c-panels/panels.md#break-down-a-panel). |
| Note technique sur les ID incorrects (BAVID) | Nouvelle note technique [sur les ID incorrects](/help/technotes/badids.md). La note technique explique la définition d’un ID incorrect, où sont utilisés les ID incorrects dans l’interface de Customer Journey Analytics et comment rechercher des ID incorrects dans les données de votre connexion. |
| Aperçu de la reconception des jeux de données dans Connexions | Mise à jour de la documentation pour une expérience d’aperçu des données améliorée lorsque vous [ajoutez](/help/connections/create-connection.md#add-datasets) ou [modifiez](/help/connections/create-connection.md#edit-a-dataset) des jeux de données dans des connexions basées sur une personne, y compris la documentation sur les [informations d’aperçu de groupement](/help/stitching/use-stitching-ui.md#datasets-preview) supplémentaires pour les jeux de données activés pour le groupement. |
| Miniatures et aperçus Content Analytics | Documentation sur les [miniatures](/help/content-analytics/report/report.md#thumbnails) et [aperçus](/help/content-analytics/report/report.md#previews) pour des visualisations supplémentaires dans Content Analytics. |
| **Février 2026** | |
| Remplacements d’en-têtes | Documentation sur la configuration supplémentaire des [remplacements d’en-tête](/help/content-analytics/config/guided.md#header-overrides) pour Content Analytics. |
| Mécanisme de sécurisation des mesures calculées | Mise à jour du [mécanisme de sécurisation pour le nombre maximal de mesures calculées d’une organisation](/help/technotes/guardrails.md#segments-and-calculated-metrics). Le maximum est maintenant de 50 000. |
| Content Analytics autonome | Ajout de la documentation relative à une [configuration autonome de Content Analytics](/help/content-analytics/config/standalone.md). |
| **Janvier 2026** | |
| Concevoir un schéma | Ajout d’informations et de contexte détaillés dans [Concevoir le schéma à utiliser avec Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-schema-architect.md). |


## 2025

| Fonctionnalité | Description |
| --- | --- |
| **Décembre 2025** | |
| Implications des modifications apportées aux sandbox | Ajout des implications d’une suppression ou d’une réinitialisation de sandbox à l’article [Implications de la suppression et de la réinitialisation](/help/technotes/deletion.md). |
| **Novembre 2025** | |
| Mécanisme de sécurisation pour les lignes par jour dans une connexion | Ajout d’[informations sur le mécanisme de sécurisation pour les limites de transfert de données](/help/technotes/guardrails.md) concernant le nombre moyen maximal de lignes par jour dans une connexion. |
| **Octobre 2025** | |
| Gérer l’accès à l’agent Data Insights | Les [exigences d’autorisation et le processus d’activation des vues de données](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-overview/cja-b2c-overview/data-analysis-ai) ont été mis à jour. |
| Configuration de l’attribution | Mises à jour supplémentaires pour refléter les nouvelles options de configuration de l’attribution pour le modèle, le conteneur et l’intervalle de recherche en amont. |
| Ingérer et utiliser des audiences Experience Platform | Mise à jour de l’article sur les cas d’utilisation relatif à [l’ingestion et l’utilisation d’audiences Experience Platform](/help/use-cases/data-ingestion/ingest-aep-segments.md). |
| Préparer votre organisation à la mise à niveau vers Customer Journey Analytics | Ajout d’informations sur la manière de [préparer une organisation à la mise à niveau vers Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-org-readiness.md). |
| Créer un rapport sur le trafic généré par LLM et IA | Ajout d’un [article de cas d’utilisation](/help/use-cases/data-views/derived-fields/ai-traffic.md) sur la création de rapports sur le trafic généré par LLM et IA à l’aide de champs dérivés comme base. Cet article s’appuie sur l’article de blog [Suivi et analyse du trafic généré par LLM et par IA dans Adobe Customer Journey Analytics](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/tracking-and-analyzing-llm-and-ai-generated-traffic-in-adobe/ba-p/771967?profile.language=fr). |
| **Septembre 2025** | |
| Dates antérieures à 1900 | Ajout d’une [note](/help/connections/create-connection.md#datasets) sur la manière dont les dates antérieures à 1900 sont gérées par Customer Journey Analytics. |
| Créer des rapports en temps réel | Ajout de la documentation sur la [création de rapports en temps réel](/help/components/real-time/real-time.md) dans Customer Journey Analytics. |
| Interface Utilisation | Ajout de la documentation relative à la mise à jour de l’[interface Utilisation](/help/connections/manage-connections.md#usage) dans Connexions. |
| Assemblage de jeux de données Journey Optimizer | [liste documentée de jeux de données Journey Optimizer générés automatiquement](/help/stitching/overview.md#journey-optimizer-datasets) pouvant être utilisés dans le groupement. |
| Étiquettes de contexte | Ajout d’informations générales supplémentaires sur l’utilisation et l’objectif des [étiquettes de contexte](/help/data-views/component-settings/overview.md#context-labels) dans les composants de vue de données. |
| **Août 2025** | |
| Nouvelle intégration à Adobe Advertising | Ajout d’informations sur l’[intégration à Adobe Advertising](/help/integrations/advertising.md). |
| Nouvelles fonctions de champs dérivés | Documentation sur les nouvelles fonctions de champs dérivés : [Mathématiques de date](/help/data-views/derived-fields/derived-fields.md#date-math), [Profondeur](/help/data-views/derived-fields/derived-fields.md#depth) et [Typecast](/help/data-views/derived-fields/derived-fields.md#typecast). |
| **Juillet 2025** | |
| Débogueur | Nouvel article sur l’activation, l’utilisation et la désactivation du débogueur de projet dans Analysis Workspace. |
| Recommandation de performances pour la visualisation de flux | Ajout d’informations indiquant que le fait de laisser plus de 10 nœuds développés dans une seule visualisation de flux peut affecter le temps de création de rapports. |
| Autre méthode pour accorder à l’application Adobe Azure l’accès à votre clé | Ajout d’informations sur l’octroi d’autorisations via le consentement lors de la [configuration de clés gérées par le client ou la cliente](/help/privacy/cmk.md#set-up-customer-managed-keys-for-customer-journey-analytics-on-azure) pour Customer Journey Analytics sur Azure. |
| **Juin 2025** | |
| Nouvelles actions de raccourci | Les nouveaux raccourcis clavier d’Analysis Workspace permettent désormais de [déplacer les panneaux Workspace](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#move-panel-actions) vers le haut et vers le bas dans un projet. |
| **Mai 2025** | |
| Customer Journey Analytics [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} | Brouillon de documentation sur Customer Journey Analytics B2B Edition, bientôt disponible, avec notamment : <ul><li>de nouveaux articles relatifs aux [vues d’ensemble](/help/getting-started/cja-b2b-edition.md), aux [concepts et fonctionnalités](/help/getting-started/cja-b2b-concepts-features.md), aux [guides de démarrage rapide](/help/getting-started/cja-b2b-quick-start-guide.md), aux [guides de transition](/help/getting-started/cja-b2b-transition.md) et aux [cas d’utilisation](/help/use-cases/b2b/b2b-edition/use-cases-overview.md), et</li><li>de nombreuses mises à jour de la documentation existante.</li></ul>La documentation, les articles et les fonctionnalités de Customer Journey B2B Edition sont marqués avec le badge [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}. |
| Valider le groupement | Ajout d’une documentation pour [valider](/help/stitching/validate.md) comment le groupement d’identités affecte les taux de succès de l’authentification et les performances globales d’identification de la personne. |
| Dimension Profondeur de l’événement | Documentation pour la nouvelle dimension Profondeur de l’événement, dans le cadre des [dimensions standard](/help/components/dimensions/overview.md#standard-dimensions) d’une vue de données. |
| **Avril 2025** | |
| Augmentation des limites d’export de tableaux complets | Modification du [nombre de colonnes](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-workspace/export/export-cloud#comparison-of-full-table-export-in-customer-journey-analytics-to-data-warehouse-in-adobe-analytics) que les clients et clientes peuvent utiliser avec l’export de tableaux complets, de 5 dimensions et 5 mesures à 10 dimensions et 10 mesures. |
| Connexions | Révision et mise à jour de la documentation de Customer Journey Connections en vue de la prochaine version de Customer Journey B2B Edition. |
| Cas d’utilisation de l’analyse de produit | Ajout de la section [Analyse de produit dans Customer Journey Analytics](/help/use-cases/product-analysis.md). |
| Mesures et dimensions partagées | Ajout d’une documentation sur la fonctionnalité [Mesures et dimensions partagées](/help/data-views/shared-metrics-dimensions/smd-overview.md). |
| Report Builder | Révision et mise à jour de la documentation sur [Report Builder](/help/report-builder/rb-overview.md). |
| Afficher et gérer l’utilisation | Modification de la documentation concernant l’[affichage](/help/connections/manage-connections.md#usage) et la [gestion](/help/technotes/estimate-usage.md) de l’utilisation de Customer Journey Analytics |
| Adobe Content Analytics | [Content Analytics](/help/content-analytics/content-analytics.md) vous permet d’examiner rapidement et facilement de grands volumes de données de contenu pour repérer des tendances, détecter des anomalies, identifier la lassitude liée au contenu et obtenir des informations issues de l’exposition du contenu. |
| Mise à jour des champs XDM pour la collecte des données des médias en streaming dans Adobe Experience Platform | Lors de la collecte de données des médias en streaming dans Adobe Experience Platform, les chemins d’accès aux champs XDM affichés dans la section « Chemin d’accès au champ XDM » de la documentation des paramètres des médias de streaming ne doivent plus être utilisés. Ces chemins d’accès aux champs se trouvent sur les pages suivantes et sont marqués comme « Obsolètes » : [Paramètres audio et vidéo](https://experienceleague.adobe.com/fr/docs/media-analytics/using/implementation/variables/audio-video-parameters), [Paramètres d’annonce publicitaire](https://experienceleague.adobe.com/fr/docs/media-analytics/using/implementation/variables/ad-parameters), [Paramètres de chapitre](https://experienceleague.adobe.com/fr/docs/media-analytics/using/implementation/variables/chapter-parameters), [Paramètres d’état du lecteur](https://experienceleague.adobe.com/fr/docs/media-analytics/using/implementation/variables/player-state-parameters) et [Paramètres de qualité](https://experienceleague.adobe.com/fr/docs/media-analytics/using/implementation/variables/quality-parameters). |
| Collecte de médias : mises à jour du connecteur source Adobe pour le nouveau XDM de reporting des médias | Le connecteur source Analytics mappe automatiquement les données de médias en streaming dans Adobe Analytics aux mêmes champs utilisés par le SDK web. Auparavant, les données étaient mappées à la fois à l’ancien et au nouvel emplacement, mais seul le nouvel emplacement sera utilisé à l’avenir. [En savoir plus](https://experienceleague.adobe.com/fr/docs/analytics/implementation/aep-edge/xdm-var-mapping) |
| Modification de terminologie : « filtres » devient « segments » | Auparavant, Adobe Customer Journey Analytics appelait les segments « filtres ». Cette terminologie est désormais conforme à celle d’Adobe Analytics. Les « filtres » sont désormais appelés « segments ». (Bien entendu, les filtres de recherche sont toujours appelés « filtres ».) L’interface d’utilisation et la documentation ont été mises à jour. |
| **Mars 2025** | |
| Cas d’utilisation de Quantum Metric | Ajout de cas d’utilisation pour la collecte de données à partir de [Quantum Metric](/help/use-cases/third-party/quantum-metric/qm-overview.md). |
| Modèle d’utilisation du produit | Un nouveau modèle d’espace de travail vous permet de voir comment le produit Customer Journey Analytics est utilisé au sein de votre organisation. [En savoir plus](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-workspace/templates/use-templates). |
| Guide de mise à niveau de Customer Journey Analytics | Permet de générer un guide détaillé pour la mise à niveau d’Adobe Analytics vers Customer Journey Analytics. Pour commencer à générer votre guide personnalisé, connectez-vous à [!DNL Customer Journey Analytics], puis sélectionnez **[!UICONTROL Mettre à niveau vers Customer Journey Analytics]** dans l’onglet **[!UICONTROL Espace de travail]**. [En savoir plus](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/compare-aa-cja/upgrade-to-cja/cja-upgrade-recommendations#upgrade-process) |
| Mises à jour de l’élément de ligne « Aucune valeur » sur les dimensions numériques | Pour les dimensions numériques, cette mise à jour vous permet d’utiliser l’élément de dimension « Aucune valeur » dans un segment et d’effectuer une répartition dans un rapport sur l’élément de ligne « Aucune valeur ». [En savoir plus](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-dataviews/component-settings/no-value-options#numeric) |
| Collecte de médias : mises à jour du connecteur source Adobe pour le nouveau XDM de reporting des médias | Le connecteur source Analytics mappe automatiquement les données de médias en streaming dans Adobe Analytics aux mêmes champs utilisés par le SDK web. Auparavant, les données étaient mappées à la fois à l’ancien et au nouvel emplacement, mais seul le nouvel emplacement sera utilisé à l’avenir. [En savoir plus](https://experienceleague.adobe.com/fr/docs/analytics/implementation/aep-edge/xdm-var-mapping) |
| **Février 2025** |  |
| Collecte de médias : mises à jour du connecteur source Adobe pour le nouveau XDM de reporting des médias | Le connecteur source Analytics [mappe automatiquement les données de médias en streaming dans Adobe Analytics](https://experienceleague.adobe.com/fr/docs/analytics/implementation/aep-edge/xdm-var-mapping?lang=en) aux mêmes champs utilisés par le SDK web. Auparavant, les données étaient mappées à la fois à l’ancien et au nouvel emplacement, mais seul le nouvel emplacement sera utilisé à l’avenir. |
| Extension BI - prise en charge étendue | L’extension BI de Customer Journey Analytics prend désormais en charge [Looker, Jupyter Notebook et R Studio](/help/use-cases/data-views/bi-extension-usecases.md). |
| **Janvier 2025** |  |
| Expérience d’utilisation des connexions mise à jour | L’onglet [Utilisation](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-connections/manage-connections?lang=en#connections-usage) dans Connexion fournit désormais des visualisations améliorées pour ces types de lignes à signaler : données de base, ingérées et historiques. Vous pouvez également afficher et ventiler les données d’utilisation par connexion, jeu de données, sandbox ou balise. |
| Mesures d’utilisation | Mise à jour de la documentation concernant l’interface améliorée des [mesures d’utilisation](/help/connections/manage-connections.md#usage). |
| Utilisation du produit | [Utilisation du produit](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/tools/product-usage/usage-overview) indique comment votre entreprise utilise Customer Journey Analytics. |
| Analyse guidée | Mise à jour de la documentation avec la disponibilité de l’[analyse guidée](/help/guided-analysis/overview.md) dans Analyse guidée. |
| Documentation sur l’utilisation de modèles personnalisés dans Customer Journey Analytics sur la page Rapports de Journey Optimizer | Vous pouvez désormais personnaliser la nouvelle interface de création de rapports d’Adobe Journey Optimizer en [créant ou en modifiant un modèle dans Customer Journey Analytics](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-workspace/templates/create-templates?lang=fr), puis en enregistrant le modèle à utiliser sur la page Rapports dans Journey Optimizer. Auparavant, la nouvelle interface de création de rapports d’Adobe Journey Optimizer ne pouvait pas être personnalisée. |
| Modèles dans Analysis Workspace | Les [modèles préconfigurés](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-workspace/templates/use-templates) et [modèles d’entreprise](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-workspace/templates/create-templates) sont désormais disponibles dans Customer Journey Analytics. |
| Légendes intelligentes v2 | Les [légendes intelligentes](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-workspace/visualizations/intelligent-captions?lang=en) sont désormais prises en charge pour les visualisations suivantes : Multiligne, Barre, Barre horizontale, Anneau, Zone, Flux et Abandons. Vous pouvez choisir d’afficher toutes les légendes intelligentes en même temps dans une vue développée ou d’afficher des légendes intelligentes individuelles dans une vue détaillée. |

## 2024

| Fonctionnalité | Description |
| --- | --- |
| **Novembre 2024** | |
| Cas d’utilisation de l’extension BI | Documentation de plusieurs [cas d’utilisation de l’extension BI](/help/use-cases/data-views/bi-extension-usecases.md) pour les outils de BI tels que Power BI Desktop et Tableau Desktop. |
| Assemblage et demandes de confidentialité | Ajout d’une remarque sur les [modifications à venir du processus de désassemblage](/help/stitching/faq.md#frequently-asked-questions) qui résultent de demandes de confidentialité. |
| **Octobre 2024** | |
| Visualisation de la zone de travail du parcours | La [zone de travail du parcours](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-workspace/visualizations/journey-canvas/journey-canvas?lang=fr) est une visualisation dans Analysis Workspace qui vous permet d’analyser la manière dont les personnes poursuivent ou abandonnent un parcours défini. |
| Transfert de ressources | Permet de [transférer la propriété](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/tools/asset-transfer/transfer-assets) des composants tels que les projets, les segments et les mesures calculées à d’autres personnes afin d’assurer la continuité et un accès approprié. |
| Interface d’utilisation améliorée | Mise à jour de l’article sur l’interface améliorée afin d’afficher votre [utilisation des lignes ingérées et pouvant faire l’objet de rapports, pour toutes les connexions](/help/connections/manage-connections.md#usage). |
| Périphériques partagés | Ajout d’un [article de cas d’utilisation](/help/use-cases/stitching/shared-devices.md) qui fournit du contexte sur les périphériques partagés, la façon de gérer et d’atténuer les données issues de périphériques partagés à l’aide de l’assemblage et la compréhension de l’exposition des périphériques partagés dans vos données à l’aide du service de requête. |
| Nouvelles informations sur les facteurs de requête dans les performances Analysis Workspace | Une nouvelle section [Facteurs de requête](/help/technotes/optimizing-performance.md#request-factors) de l’article [Optimiser les performances d’Analysis Workspace](/help/technotes/optimizing-performance.md) explique comment les requêtes sont traitées et les différents facteurs qui influencent les temps de traitement. |
| Workspace et composants | Actualisation de la documentation sur les projets Analysis Workspace (projets, visualisations et panneaux) et les composants (annotations, dimensions, mesures (calculées), segments, périodes, alertes, projets planifiés et audiences). |
| Analyse guidée | Mise à jour de la documentation avec la disponibilité de l’[analyse guidée](/help/guided-analysis/overview.md) dans Analysis Workspace. |
| Mise à jour de la documentation sur les audiences | Lors de la [création d’une audience](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-components/audiences/publish?lang=fr) à partir d’une visualisation dans Analysis Workspace, les segments de panneau et de colonne sont désormais inclus comme critères supplémentaires. |
| **Septembre 2024** | |
| Mise à jour des données récapitulatives | Mise à jour des articles de données récapitulatives avec des informations sur l’utilisation correcte des [données de recherche](/help/data-views/summary-data.md#lookup-data) lors de la création de rapports sur les données récapitulatives. |
| Mise à jour de l’extension BI | Ajout de la section [valeurs par défaut et limitation](/help/data-views/bi-extension.md#defaults-and-limitations) à la documentation de l’extension BI. |
| Alertes | Ajout de la documentation pour la fonctionnalité [Alertes](/help/components/c-intelligent-alerts/intelligent-alerts.md) désormais disponible dans Customer Journey Analytics. |
| Informations supplémentaires dans la colonne « Utilisation dans » du gestionnaire de mesures calculées et du gestionnaire de segments. | La colonne « Utilisation dans » du [gestionnaire de mesures calculées](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-components/cja-calcmetrics/cm-workflow/cm-manager?lang=fr) et du [gestionnaire de segments](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-components/cja-filters/manage-filters?lang=fr) contient les nouvelles zones de rapports suivantes : Report Builder et Composants ad hoc. |
| **Août 2024** | |
| Exemple de projet B2B | Ajout d’un [cas d’utilisation](/help/use-cases/b2b/example.md) expliquant comment paramétrer, configurer et générer des rapports sur les données B2B au niveau du profil (personne) dans Customer Journey Analytics, à l’aide de la nouvelle fonctionnalité [Transformer les jeux de données pour les recherches B2B](/help/connections/transform-datasets-b2b-lookups.md). |
| Mise à jour des cas d’utilisation d’export de données | Ajout d’exemples de requêtes plus détaillés au [service de requête (Data Distiller) et Exporter des jeux de données](/help/use-cases/data-export/queryservice-export-datasets.md) pour illustrer comment appliquer correctement l’attribution entre les sessions à l’aide d’un intervalle de recherche en amont. |
| Données de résumé | Ajout d’une documentation sur les [données récapitulatives](/help/data-views/summary-data.md) et les [&#x200B; paramètres du composant de groupe de données récapitulatives](/help/data-views/component-settings/summary-data-group.md) et d’un [cas d’utilisation de données récapitulatives](/help/use-cases/data-views/summary-data.md). |
| **Juillet 2024** | |
| Ajout d’informations à propos des mesures calculées rapides | Mise à jour des informations dans [Mesures](/help/components/apply-create-metrics.md) afin de clarifier la différence entre les [mesures calculées créées dans le créateur de mesures calculées](/help/components/apply-create-metrics.md#create-calculated-metrics-for-all-projects) et [celles créées sous forme de mesures calculées rapides dans un seul projet](/help/components/apply-create-metrics.md#create-calculated-metrics-for-a-single-project). Ajout également d’informations supplémentaires sur les mesures calculées rapides.<p>Les mesures calculées créées dans le créateur de mesures calculées sont disponibles dans la liste des composants et peuvent être appliquées aux projets dans l’ensemble de l’organisation, tandis que les mesures calculées qui sont créées sous forme de mesures calculées rapides ne sont disponibles que dans le projet dans lequel elles ont été créées.</p><p>Mise à jour des informations dans [Créer des mesures](/help/components/calc-metrics/cm-workflow/cm-build-metrics.md) pour effectuer des clarifications similaires.</p> |
| Fonction de déduplication des champs dérivés | Ajout d’une documentation sur la fonction de [Déduplication](/help/data-views/derived-fields/derived-fields.md#deduplicate) des champs dérivés. |
| Mise à jour des messages d’erreur courants | Des mises à jour mineures ont été apportées aux [messages d’erreur courants](/help/analysis-workspace/workspace-faq/error-messages.md). |
| **Juin 2024** | |
| Mise à jour du nom du produit faisant référence aux fonctionnalités de médias en streaming. | Remplacement des instances de « Media Analytics » et « Streaming Media » par le nom « Module complémentaire Streaming Media Collection » et « Streaming Media Collection » lorsqu’elles font référence à l’ensemble de fonctionnalités de médias en streaming qui collectent les données de médias en streaming et les font apparaître dans Analysis Workspace. <p>Ces mises à jour sont disponibles dans l’ensemble de la documentation Customer Journey Analytics, ainsi que dans la [documentation du module complémentaire Streaming Media Collection](https://experienceleague.adobe.com/fr/docs/media-analytics/using/media-overview).</p> |
| Rapprochement basé sur les graphiques | Mise à jour et restructuration de la [documentation sur le groupement](/help/stitching/overview.md) avec l’introduction du groupement basé sur les graphiques. |
| Assistant IA | Ajout de la [documentation](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-overview/cja-b2c-overview/ai-assistant) sur l’assistant IA pour Customer Journey Analytics. |
| Transformer les jeux de données pour les recherches B2B | Ajout d’une documentation sur la prise en charge des [recherches basées sur les personnes sur les données B2B](/help/connections//transform-datasets-b2b-lookups.md) (y compris les comptes, les opportunités, les listes marketing et les campagnes) à l’aide de la transformation des jeux de données de recherche B2B. |
| Fonctions de champs dérivés et modèles de fonction | Ajout d’une documentation sur les autres fonctions de champs dérivés ([Math](/help/data-views/derived-fields/derived-fields.md#math), [Suivant ou Précédent](/help/data-views/derived-fields/derived-fields.md#next-or-previous) et [Résumé](/help/data-views/derived-fields/derived-fields.md#summarize)) et [modèles de fonction](/help/data-views/derived-fields/derived-fields.md#function-templates). |
| **Mai 2024** | |
| Intégration de Target | Ajout [d’un article à la section d’intégration d’Adobe](/help/integrations/at.md) sur la manière d’intégrer Target à Customer Journey Analytics. |
| Informations requises lors de l’export de rapports Customer Journey Analytics vers Google Cloud Platform en utilisant des contraintes de politique d’entreprise | Ajout de l’ID d’organisation Google Cloud Platform détenu par Adobe à la documentation [Configurer les emplacements d’export dans le cloud](/help/components/exports/cloud-export-locations.md) pour l’export de rapports de Customer Journey Analytics vers Google Cloud Platform. <p>Ces informations sont requises uniquement pour les organisations qui utilisent les [Contraintes applicables aux politiques des organisations](https://cloud.google.com/storage/docs/org-policy-constraints?hl=fr) dans Google Cloud Platform.</p> |
| Documentation sur l’ajout de composants aux projets | Ajout d’informations générales sur la manière d’[ajouter les différents types de composants aux projets dans Analysis Workspace](/help/components/use-components-in-workspace.md). |
| Cas dʼutilisation des exports de données | Ensemble de nouveaux articles décrivant les [cas d’utilisation des exports de données](/help/use-cases/data-export/overview.md) et comment utiliser les fonctionnalités d’Experience Platform et de Customer Journey Analytics pour implémenter ces cas d’utilisation |
| Nouvelle documentation pour la mise à niveau d’Adobe Analytics vers Customer Journey Analytics | Pour les entreprises qui passent d’Adobe Analytics à Customer Journey Analytics, il existe plusieurs options de mise à niveau et de nombreux points à prendre en compte en fonction de la mise en œuvre actuelle d’Adobe Analytics et des objectifs à long terme de l’entreprise.<p>De nouvelles ressources documentaires sont désormais disponibles pour vous aider à mieux comprendre ce qui suit :</p><ul><li>Les différentes voies de mise à niveau existantes</li><li>Les voies de mise à niveau disponibles selon l’implémentation actuelle d’Adobe Analytics au sein d’une organisation</li><li>Les avantages et les inconvénients de chaque voie de mise à niveau</li><li>Un guide étape par étape pour chaque voie de mise à niveau</li><li>Considérations relatives au traitement des données historiques</li><li>Et bien plus encore.</li></ul><p>[Commencez avec la mise à niveau vers Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-getstarted.md).</p> |
| Mise à jour de la documentation sur les périodes personnalisées | Mise à jour des captures d’écran et des procédures relatives aux [exemples de périodes](/help/components/date-ranges/custom-date-ranges.md), afin de correspondre aux fonctionnalités et à la conception actuelles du produit. |
| Informations de vue d’ensemble des dimensions | Ajout d’informations relatives aux [dimensions](/help/components/dimensions/overview.md). |
| Exemples de connecteurs source | Ajout d’exemples de connecteurs source disponibles pour décrire comment [utiliser un connecteur source](/help/data-ingestion/sources.md#use-a-source-connector) pour ingérer des données. |
| **Avril 2024** | |
| Techniques statistiques des prévisions | Ajout d’un article décrivant les [techniques statistiques utilisées dans le service de prévisions](../analysis-workspace/c-forecast/statistics-forecasting.md). |
| Ajout d’informations recommandant un export de tableau complet pour les dimensions à cardinalité élevée | Ajout d’une puce dans les [Bonnes pratiques pour les dimensions à cardinalité élevée](/help/components/dimensions/high-cardinality.md) afin de recommander l’utilisation de l’export de tableau complet pour les dimensions à cardinalité élevée. |
| Ajout d’une documentation sur les légendes intelligentes dans les cartes de performance mobiles | Les [légendes intelligentes](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-dashboards/manage-scorecard#captions) aident les personnes n’étant pas spécialisées dans l’analyse à mieux comprendre leurs données sans l’aide des analystes. |
| Nouvelle documentation pour les fonctionnalités d’Adobe Product Analytics | <ul><li>[Matrice des fonctionnalités](/help/guided-analysis/types/funnel.md)</li><li>Amélioration de la [rétention](/help/guided-analysis/types/retention.md)</li><li>[Informations améliorées dans l’entonnoir](/help/guided-analysis/types/funnel.md)</li><li>Comparer des événements dans une seule étape du funnel</li></ul> |
| **Mars 2024** | |
| Les informations d’utilisation relatives à la colonne « Utilisation dans » ne sont disponibles qu’à partir de septembre 2023. | Clarification que ces informations d’utilisation relatives à la colonne **Utilisation dans** sur la [page de destinations des projets](/help/getting-started/landing.md) remontent seulement à septembre 2023. |
| Ajout d’une documentation sur l’amélioration des autorisations pour les composants Workspace de projet uniquement | Si vous partagez un projet avec d’autres personnes, elles peuvent modifier les [filtres rapides](/help/components/segments/seg-quick.md) et d’autres composants propres au projet qui sont incorporés dans le projet partagé. |
| **Février 2024** | |
| Mises à jour de la documentation sur le partage de projet | Ajout d’informations sur la façon d’[afficher les projets qui sont partagés avec vous](/help/analysis-workspace/curate-share/share-projects.md#view-projects-shared-with-you).<p>Simplification également des informations sur le [partage de projets individuels ou multiples](/help/analysis-workspace/curate-share/share-projects.md#share-a-specific-project-role).</p> |
| Ajout d’exigences d’autorisation pour le chargement de fichiers vers Azure SAS et Azure RBAC lors de la configuration des emplacements d’export dans le cloud | Ajout d’exigences d’autorisation exactes pour le chargement de fichiers vers Azure SAS et Azure RBAC lors de la [configuration des comptes d’export dans le cloud](/help/components/exports/cloud-export-accounts.md) et de la [configuration des emplacements d’export dans le cloud](/help/components/exports/cloud-export-locations.md). |
| Ajout d’exigences d’autorisation pour le chargement de fichiers vers les compartiments Amazon S3 Role ARN et GCP lors de la configuration des emplacements d’export dans le cloud. | Ajout d’exigences d’autorisation exactes pour le chargement de fichiers vers les compartiments Amazon S3 Role ARN et GCP lors de la [configuration des emplacements d’export dans le cloud](/help/components/exports/cloud-export-locations.md). |
| Clarification selon laquelle les administrateurs et administratrices de produit ont toujours accès à l’export des tableaux complets. | Les modifications suivantes ont été apportées afin de préciser que les utilisateurs auxquels le rôle d’administrateur de produit est attribué peuvent, par défaut, exporter des tableaux complets depuis Analysis Workspace : <ul><li>Ajout d’une nouvelle puce aux [autorisations par défaut de l’administrateur ou administratrice de produit](/help/technotes/access-control.md#product-admin-default-permissions).</li><li>Ajout d’une note sous la [configuration minimale requise pour exporter des tableaux complets vers le cloud](/help/analysis-workspace/export/export-cloud.md#minimum-requirements).</li></ul> |
| Clarification selon laquelle les segments sont recréés lors de la migration des composants depuis Adobe Analytics. | Dans le [Guide d’utilisation pour les utilisateurs et utilisatrices d’Adobe Analytics](/help/getting-started/aa-to-cja-user.md), clarification selon laquelle les segments sont automatiquement recréés dans Adobe Analytics dans le cadre du processus de migration des composants et n’ont pas besoin d’être recréés manuellement. |
| Détails des enregistrements ignorés | Ajout d’une documentation sur la fonctionnalité de détails des enregistrements ignorés dans Connexions. Voir [Détails de connexion](../connections/manage-connections.md#connection-details) pour en savoir plus. |
| **Janvier 2024** | |
| Prévisions | Ajout de documentation sur les [prévisions](../analysis-workspace/c-forecast/forecasting.md), la nouvelle fonction d’Analysis Workspace qui permet de prévoir une mesure standard ou calculée avec toutes les granularités temporelles prises en charge (horaire, quotidienne, hebdomadaire, mensuelle et annuelle) pour les tableaux à structure libre et les graphiques linéaires. |
| Mise à jour de la documentation pour l’ajout de comptes et d’emplacements lors de l’export de tableaux complets | Mise à jour de la documentation pour prendre en compte les mises à jour mineures de l’interface lors de la configuration d’un nouveau compte ou d’un nouvel emplacement lors de l’[export de tableaux complets depuis Analysis Workspace](/help/analysis-workspace/export/export-cloud.md#export-full-tables-from-analysis-workspace).<p>Une nouvelle option [!UICONTROL **Ajouter un compte**] est désormais disponible dans le menu déroulant [!UICONTROL **Compte**]. L’option [!UICONTROL **Ajouter un emplacement**] qui était auparavant disponible en tant que bouton en regard du menu déroulant [!UICONTROL **Nom de l’emplacement**] est désormais disponible dans le menu lui-même. |
| Nouvelles informations de migration des composants lors de la migration depuis Adobe Analytics | Ajout d’informations à la section [Évolution à partir d’Adobe Analytics](/help/getting-started/aa-to-cja.md) qui font référence aux nouvelles fonctionnalités de [migration des composants](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/component-migration/prepare-component-migration.html?lang=fr) documentées dans le guide d’administration d’Adobe Analytics. |
| Clarification de la disponibilité de certaines informations uniquement pour les administrateurs et administratrices | Ajout d’informations indiquant que les colonnes « Dernière utilisation » et « Utilisation dans » qui sont décrites dans le [gestionnaire de mesures calculées](/help/components/calc-metrics/cm-workflow/cm-manager.md) et le [gestionnaire de segments](/help/components/segments/seg-manage.md) sont disponibles uniquement pour les administrateurs et administratrices système. |
| Autorisations requises pour exporter des jeux de données | Ajout d’informations expliquant les [autorisations requises](/help/technotes/access-control.md) pour exporter des jeux de données vers des destinations cloud. |
| Gérer des connexions | Mise à jour de l’article [Gérer les connexions](../connections/manage-connections.md) en fonction des commentaires des clientes et clients. |
| Champs dérivés | Ajout d’un résumé de la fonction [limitations](/help/data-views/derived-fields/derived-fields.md#limitations) et d’une explication sur la manière de déterminer le nombre d’[opérateurs](/help/data-views/derived-fields/derived-fields.md#operators) utilisés dans une fonction. |

{style="table-layout:auto"}


## 2023

| Fonctionnalité | Description |
| --- | --- |
| **Décembre 2023** | |
| Centres de données | Ajout d’un article sur les [emplacements d’hébergement](../technotes/data-centers.md) de Customer Journey Analytics. |
| Mécanismes de sécurisation | Ajout d’un article répertoriant les [mécanismes de sécurisation](../technotes/guardrails.md) de Customer Journey Analytics. |
| Mises à jour de la conversion des devises | Clarification de la documentation sur la façon de [configurer la conversion des devises](/help/data-views/component-settings/format.md). |
| Mises à jour de la documentation sur la détection des anomalies | La documentation relative à la détection des anomalies se trouvait auparavant dans une section sur Virtual Analyst. Les modifications suivantes ont été apportées : <ul><li>Le terme Virtual Analyst a été supprimé de la documentation.</li><li>La section sur la [Détection des anomalies](/help/analysis-workspace/c-anomaly-detection/anomaly-detection.md) a été déplacée directement sous la section Analysis Workspace.</li></ul> |
| **Octobre 2023** | |
| Utilisation d’un champ dérivé pour définir des objectifs/cibles | Ajout d’un article sur les [cas d’utilisation](/help/use-cases/data-views/derived-fields/goals-using-derived-fields.md) illustrant comment utiliser des champs dérivés pour définir des objectifs/cibles et créer des rapports à leur sujet. |
| Exporter des tableaux complets dans le cloud | Ajout d’une documentation sur l’export de tableaux complets avec des millions de lignes Workspace vers des destinations cloud. <p>L’export de tableaux complets permet une diffusion unique ou planifiée de tableaux de données conçus dans Workspace avec une prise en charge allant jusqu’à cinq répartitions, cinq mesures, segments et mesures calculées, le tout dans un tableau concaténé. Il s’agit de l’évolution des rapports des entrepôts de données dans Adobe Analytics, avec de nombreuses nouvelles fonctionnalités souvent demandées et qui ne sont pas disponibles dans les entrepôts de données aujourd’hui.</p><p>Pour plus d’informations, consultez [Export des rapports Customer Journey Analytics dans le cloud](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/export/export-cloud.html?lang=fr). |
| Gestionnaire des activités de rapport | Ajout de documentation pour le Gestionnaire des activités de rapports. <p>Le Gestionnaire des activités de rapport vous permet d’afficher la capacité de création de rapports pour chaque connexion de votre organisation. Il offre aux administrateurs et administratrices une visibilité détaillée sur la consommation de rapports et permet de diagnostiquer et de résoudre facilement les problèmes de capacité pendant les heures de pointe de création de rapports.</p> <p>Les nouveaux articles suivants ont été ajoutés :<ul><li>[Vue d’ensemble du Gestionnaire des activités de rapport](/help/reporting-activity-manager/reporting-activity-overview.md)</li><li>[Afficher l’activité de rapports dans le Gestionnaire d’activités de rapports](/help/reporting-activity-manager/reporting-activity.md)</li><li>[Annuler les requêtes dans le Gestionnaire d’activités de rapports](/help/reporting-activity-manager/reporting-activity-cancel-requests.md)</ul> |
| Nouvelles colonnes sur les pages de gestion | Documentation sur de nouvelles colonnes désormais disponibles dans le [gestionnaire de mesures calculées](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/cja-calcmetrics/cm-workflow/cm-manager.html?lang=fr) et le [gestionnaire de segments](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/cja-filters/manage-filters.html?lang=fr). |
| Comparaison avec Adobe Analytics | Ajout d’une [page de vue d’ensemble](../getting-started/aa-vs-cja/overview.md) qui présente la comparaison et la compréhension des différences entre Customer Journey Analytics et Adobe Analytics. |
| Fonctionnalité de champs dérivés supplémentaires | Mise à jour de la documentation pour la nouvelle fonctionnalité [`Lookup`](/help/data-views/derived-fields/derived-fields.md#lookup). |
| **Septembre 2023** | |
| Mise à jour de la structure des articles du panneau Temps de lecture de média | Suppression du dossier Temps de lecture de média et association du contenu du dossier en un seul article : [Panneau Temps de lecture de média](/help/analysis-workspace/c-panels/media-playback-time-spent.md). <p>Cette modification est davantage conforme à la documentation des autres panneaux.</p> |
| Fonctionnalité de champs dérivés supplémentaires | Mise à jour de la documentation pour les nouvelles fonctions [`Lowercase`](/help/data-views/derived-fields/derived-fields.md#lowercase) et [`Trim`](/help/data-views/derived-fields/derived-fields.md#trim) et pour les fonctionnalités CSV supplémentaires ajoutées à la fonction [`Classify`](/help/data-views/derived-fields/derived-fields.md#classify). |
| Collecte de données régionale | [Questions fréquentes](../getting-started/cja-faq.md#12-regional-data-collection) mises à jour avec des informations sur la collecte de données régionale lors de l’utilisation de Customer Journey Analytics. |
| **Août 2023** | |
| Panneau Temps de lecture de média | Mise à jour du contenu de la section [Panneau Temps de lecture de média](/help/analysis-workspace/c-panels/media-playback-time-spent.md) afin d’améliorer la lisibilité. |
| Améliorations apportées à Report Builder | Mise à jour du contenu de la section [Planifier les classeurs](/help/report-builder/schedule-reportbuilder.md) avec des informations sur le téléchargement des tâches planifiées. Mise à jour du contenu de la section  [Créer un bloc de données](/help/report-builder/create-a-data-block.md) avec des informations sur l’utilisation de la date de début en tant que dimension. |
| Déplacement du contenu sur la gestion des projets planifiés | Création de l’article [Projets planifiés](/help/components/scheduled-projects-manager.md) dans le guide des composants Analytics. Ce contenu se trouvait auparavant dans l’article [Planification de projets](/help/analysis-workspace/export/t-schedule-report.md) dans le guide des outils Analytics. |
| Prise en charge des fonctionnalités d’Adobe Customer Journey Analytics | Ajout d’informations supplémentaires dans le tableau *Nouvelle prise en charge* des fonctionnalités de mise en session de Customer Journey Analytics par rapport à Adobe Analytics. [En savoir plus](../getting-started/aa-vs-cja/cja-aa.md#supported-in-a-new-way) |
| Évolution à partir d’Adobe Analytics | Mise à jour de la section *(Re)configuration des canaux marketing* avec une référence au modèle de fonction Canaux marketing des champs dérivés. [En savoir plus](../getting-started/aa-to-cja.md#3-reconfigure-your-marketing-channels) |
| Guides de démarrage rapide de l’ingestion de données pour les applications mobiles et d’autres plateformes | Ajout de guides supplémentaires de démarrage rapide de l’ingestion de données décrivant comment ingérer et utiliser des données provenant d’applications mobiles ou d’autres plateformes (comme les applications de bureau, les jeux sur consoles, les applications sur des décodeurs et les appareils IoT) dans Customer Journey Analytics. [En savoir plus](../data-ingestion/data-ingestion.md) |
| **Juillet 2023** | |
| Paramètres de session | Ajout d’une rubrique pour ce paramètre de vue de données. [En savoir plus](/help/data-views/session-settings.md) |
| Adobe Product Analytics | Adobe Product Analytics est une nouvelle façon d’interagir avec les données et les informations cross-canal dans Customer Journey Analytics. Grâce à ces nouvelles fonctionnalités, les équipes produit peuvent mettre en libre-service des données et des informations sur leur expérience de produit au moyen de workflows [d’analyse guidée](/help/guided-analysis/overview.md). |
| Champs dérivés | Un [champ dérivé](/help/data-views/derived-fields/derived-fields.md) vous permet de définir à la volée des manipulations de données (souvent complexes) par le biais d’un créateur de règles personnalisable. |
| Prise en charge étendue de la recherche de données de profil et de recherche | Permet d’ajouter des jeux de données en tant que recherches de champs dans les jeux de données Profil ou Recherche. Auparavant, seuls les jeux de données Événement étaient pris en charge. [En savoir plus](/help/connections/create-connection.md) |
| Améliorations apportées à Report Builder | <ul><li>[Filtrer à partir de la cellule pour plusieurs blocs de données](/help/report-builder/select-data-view.md)</li><li>[Afficher et masquer les en-têtes de lignes et de colonnes](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-reportbuilder/create-a-data-block#build-the-data-block)</li></ul> |
| Recherches géographiques Edge Network | Les [paramètres des trains de données](https://experienceleague.adobe.com/docs/experience-platform/edge/datastreams/configure.html?lang=fr) disposent désormais d’un service de recherche géographique qui fournit des données géographiques unifiées. |
| **Juin 2023** | |
| Analyse cross-canal et groupement | En vue des modifications qui permettront le groupement et clarifieront la façon dont il facilite l’analyse cross-canal, la documentation relative à la fonctionnalité Analyse cross-canal désigne désormais l’[analyse cross-canal](../use-cases/cross-channel/cross-channel.md) comme une fonctionnalité et cas d’utilisation de Customer Journey Analytics, et le [Groupement](../stitching/overview.md) comme fonctionnalité essentielle pour y parvenir. |
| Accès PowerBI et Tableau aux vues de données de Customer Journey Analytics | L’extension BI Customer Journey Analytics permet l’accès SQL aux vues de données que vous avez définies dans Customer Journey Analytics. [En savoir plus](/help/data-views/bi-extension.md) |
| Vues de données Adobe Journey Optimizer | L’administration Customer Journey Analytics a accès à certaines vues de données supplémentaires dans Customer Journey Analytics, intitulées « Vue de données AJO (nom du sandbox) ». [En savoir plus](https://experienceleague.adobe.com/fr/docs/journey-optimizer/using/reporting/channel-report/reporting-configuration). |
| Conversion des devises | Mise à jour de la documentation pour la prise en charge de la [conversion des devises](../data-views/component-settings/format.md#currency). |
| Mises à jour des mesures calculées | Les mises à jour suivantes ont été apportées à la documentation des mesures calculées afin de l’aligner sur les fonctionnalités actuelles de Customer Journey Analytics : <ul><li>Mise à jour de la liste des [mesures calculées par défaut](/help/components/calc-metrics/default-calcmetrics.md) disponibles dans Customer Journey Analytics</li><li>mise à jour des captures d’écran et des procédures dans différents articles sur les mesures calculées </li></ul> |
| **Mai 2023** | |
| Documentation des liens profonds (application mobile) | Permet aux utilisateurs et utilisatrices d’envoyer des liens vers des cartes de performance qui les dirigeront directement vers le projet de cartes de performance dans l’application. [En savoir plus](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/create-scorecard.html?lang=fr#share-scorecards-using-a-shareable-link) |
| Documentation sur la fonctionnalité « Sélectionner la vue de données à partir de la cellule » dans Report Builder | Cette fonctionnalité permet aux utilisateurs et utilisatrices de sélectionner la vue de données d’un bloc de données à partir d’une cellule. [En savoir plus](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/select-data-view.html?lang=fr) |
| Documentation concernant la mise à jour de l’écran d’accueil pour l’application de tableaux de bord Analytics (application mobile) | Le nouvel écran d’accueil mis à jour vous permet d’afficher toutes vos cartes de performances dans une seule liste consolidée. [En savoir plus](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/executive.html?lang=fr#use-dashboards) |
| Mise à jour de l’optimisation | Mise à jour de l’article sur l’[Optimisation des performances de Customer Journey Analytics](/help/technotes/optimizing-performance.md) |
| Vue d’ensemble d’Analysis Workspace | Mise à jour de la [vue d’ensemble d’Analysis Workspace](/help/analysis-workspace/home.md) pour inclure des informations d’aperçu plus générales et des liens vers le contenu approprié. |
| Créer des projets | Création d’un article qui explique en détail comment [créer des projets](/help/analysis-workspace/build-workspace-project/create-projects.md) dans Analysis Workspace. |
| Tri des composants dans le rail de gauche | Ajout d’informations sur le tri de la liste des composants dans le rail de gauche.Voir la section « Recherche, filtrage et tri de la liste des composants » dans [Vue d’ensemble des composants](/help/components/overview.md). |
| Suppression de lignes contenant des dimensions dynamiques d’un tableau à structure libre | Ajout d’informations sur la suppression rapide de lignes spécifiques contenant des dimensions dynamiques à l’aide de l’icône x. Consultez la section « Exclure rapidement des lignes spécifiques d’un tableau » dans l’article [Filtrer et trier les tableaux](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md). |
| Bouton permettant d’ajouter une visualisation dans un panneau | Ajout d’informations sur un nouveau bouton au bas de chaque panneau d’Analysis Workspace, qui vous permet d’ajouter rapidement une visualisation. Consultez la section « Ajouter des visualisations à un panneau » dans la [Vue d’ensemble des visualisations](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md). |
| Documentation sur les légendes intelligentes | Enrichissez la mise en récit pour les utilisateurs et utilisatrices avec des [résumés en langage naturel](/help/analysis-workspace/visualizations/intelligent-captions.md) d’une visualisation Ligne. |
| Champs dérivés | Ajout de la documentation pour la fonctionnalité [Champs dérivés](../data-views/derived-fields/derived-fields.md). |
| **Avril 2023** |  |
| Vidéo sur l’utilisation des segments comme dimensions | Mise à jour de la vidéo sur l’utilisation des segments comme dimension. <p>Cette vidéo est liée à la page [Créer des segments](/help/components/segments/seg-create.md).</p> <p>Voici un lien direct vers la vidéo : [Utiliser des segments comme dimensions dans Analysis Workspace](https://experienceleague.adobe.com/docs/customer-journey-analytics-learn/tutorials/components/filters/use-filters-as-dimensions.html?lang=fr).</p> |
| Documentation sur les segments | Ajout d’un article sur l’utilisation du [Créateur de segments](/help/components/segments/seg-builder.md). <p>Documentation rationalisée dans [Créer des segments](/help/components/segments/seg-create.md) et [Vue d’ensemble de la segmentation](/help/components/segments/seg-overview.md).</p> |
| Mise à jour de la documentation du panneau Expérimentation | Ajout d’une section sur l’[interprétation des dimensions non randomisées](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-workspace/panels/experimentation#non-randomized). |
| Segments de projet (segments ad hoc et rapides) | Documentation rationalisée sur les segments de projet et suppression des informations en double. Les étapes de création de segments ad hoc sont désormais combinées avec les étapes pour [création de segments rapides](/help/components/segments/seg-quick.md). |
| **Mars 2023** | |
| Intégration des données de gestion des décisions | Ajout d’un contenu expliquant comment [intégrer des données de gestion des décisions Adobe Journey Optimizer dans Customer Journey Analytics](/help/integrations/ajo-od.md). |
| Créer des histoires de données dans les cartes de performance mobiles | Une [histoire de données](/help/mobile-app/create-scorecard.md#create-data-stories) consiste en un ensemble de points de données complémentaires, de contexte commercial et de mesures associées construit autour d’un thème centre ou d’une mesure commune. |
| Mise à jour de la prise en charge des fonctionnalités | Mise à jour de la [prise en charge des fonctionnalités de Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md) avec un tableau des fonctionnalités disponibles dans Customer Journey Analytics, mais non disponible ni pris en charge dans AA. |
| Mesures calculées par défaut | Ajout de contenu expliquant les [mesures calculées par défaut fournies par Adobe](/help/components/calc-metrics/default-calcmetrics.md). |
| Dictionnaire de données | <p>Ajout d’une nouvelle documentation consacrée au dictionnaire de données, qui comprend la [Présentation](/help/components/data-dictionary/data-dictionary-overview.md), l’[Affichage](/help/components/data-dictionary/view-data-dictionary.md), la [Modification](/help/components/data-dictionary/edit-entries-data-dictionary.md) et la [Surveillance](/help/components/data-dictionary/monitor-data-dictionary-health.md) du dictionnaire de données.</p><p>Mise à jour des informations présentées dans la section [Ajouter des descriptions de composant](/help/components/add-component-descriptions.md) afin d’inclure la fonctionnalité de dictionnaire de données.</p> |
| Partage de liens pour les projets (aucune connexion requise) | <p>Mise à jour de la documentation existante pour expliquer comment partager un lien en lecture seule d’un projet avec des personnes qui n’ont pas accès à Analysis Workspace.</p> <p>Mise à jour de la documentation d’utilisation avec les sections [Partager des projets](/help/analysis-workspace/curate-share/share-projects.md) et [Créer des liens partageables](/help/analysis-workspace/curate-share/shareable-links.md).</p> <p>Ajout d’options d’administration dans les [Préférences](/help/analysis-workspace/user-preferences.md).</p> |
| **Février 2023** | |
| Comparer Customer Journey Analytics aux solutions BI | Nouveau document sur une [comparaison](../getting-started/cja-vs-bi.md) de Customer Journey Analytics à des solutions de BI standard. |
| Mettre à jour la documentation Audiences | Nouvelle section sur les [considérations relatives à la latence](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-components/audiences/publish#latency). |
| Mettre à jour la documentation Audiences | Après avoir créé une audience, Adobe crée un [segment de streaming Experience Platform pour chaque nouvelle audience Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/publish.html?lang=fr#after-audience-created). |
| Calendriers et périodes de Workspace | Mise à jour du contenu pour décrire les périodes relatives, les mises à jour du calcul des formules et les modifications apportées à l’interface utilisateur du calendrier. Voir [À propos des périodes relatives du panneau](/help/components/date-ranges/overview.md#custom-date-ranges). |
| Cartes de performance mobiles | Nouvelle section de documentation pour décrire comment afficher et masquer les périodes de comparaison. Voir [Afficher les plages de dates de comparaison](/help/mobile-app/create-scorecard.md#show-comparison-dates) dans Customer Journey Analytics. |
| **Janvier 2023** | |
| Filtrer et trier des tableaux | Contenu mis à jour (y compris l’ajout de procédures et l’explication des options disponibles) dans l’article [Filtrer et trier des tableaux](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md). Cet article a été renommé « Pagination, filtrer et trier des tableaux ». |
| Guides de démarrage rapide de l’ingestion de données | Nouvelle section de documentation sur la procédure à suivre pour [ingérer et utiliser des données](/help/data-ingestion/data-ingestion.md) dans Customer Journey Analytics. |
| Dossiers Workspace | Pages dédiées à la [Gestion des dossiers](/help/analysis-workspace/build-workspace-project/workspace-folders/about-folders.md). |
| Préférences utilisateur de Workspace | De nombreuses préférences utilisateur supplémentaires sont désormais disponibles dans [Préférences](/help/analysis-workspace/user-preferences.md). |
| Enregistrement automatique des projets Workspace | Contenu mis à jour afin d’inclure la fonctionnalité d’enregistrement automatique dans [Enregistrer les projets](/help/analysis-workspace/build-workspace-project/save-projects.md). |
| Page de destination | Nouvelles mises à jour des pages de destination [Page de destination](/help/getting-started/landing.md). |
| Planifier les classeurs | Page dédiée pour décrire comment [planifier des classeurs](/help/report-builder/schedule-reportbuilder.md) dans Report Builder. |
| Prise en charge des tableaux d’objets pour les jeux de données de profil et de recherche | Mise à jour de l’[Utilisation des tableaux d’objets](/help/use-cases/object-arrays.md) et de l’[Ingestion d’audiences Adobe Experience Platform](/help/use-cases/data-ingestion/ingest-aep-segments.md) pour refléter la prise en charge des tableaux d’objets pour les jeux de données de profil et de recherche. |

{style="table-layout:auto"}

## 2022

| Date | Description de la mise à jour |
| --- | --- |
| **Décembre 2022** |  |
| 16 décembre 2022 | Nouvelle rubrique sur la [gestion de l’utilisation de vos données Customer Journey Analytics](/help/technotes/estimate-usage.md). |
| **Octobre 2022** | |
| Octobre 2022 | Nouvelle rubrique sur la [protection par mot de passe des projets planifiés](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/export/t-schedule-report.html?lang=fr#password). Cette fonctionnalité prend en charge la [Préparation du HIPAA](https://www.adobe.com/trust/compliance/hipaa-ready.html). |
| Octobre 2022 | Nouvelle rubrique sur les [Clés gérées par le client](/help/privacy/cmk.md). Cette fonctionnalité prend en charge la [Préparation du HIPAA](https://www.adobe.com/trust/compliance/hipaa-ready.html). |
| Octobre 2022 | Nouvelle rubrique sur le [Journal d’audit de Customer Journey Analytics](/help/privacy/audit-log.md). |
| Octobre 2022 | Nouvelle rubrique sur la visualisation [Résumé des mesures clés](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/visualizations/key-metric.html?lang=fr). |
| Octobre 2022 | Nouvelle section sur la [fonctionnalité Date et Date-heure dans les vues de données](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-usecases/data-views/data-views-usecases#date) |
| Octobre 2022 | Application mobile : nouvelle rubrique sur les [vues détaillées personnalisées](https://experienceleague.adobe.com/fr/docs/analytics/analyze/mobapp/create-scorecard#view-detail-slides). |
| Octobre 2022 | Mises à jour de la rubrique [Prise en charge des fonctionnalités de Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md). |
| **Septembre 2022** | |
| Septembre 2022 | Nouveau cas d’utilisation sur la [Migration de données Google Analytics vers Customer Journey Analytics](/help/use-cases/third-party/ga/overview.md). |
| Septembre 2022 | Nouvelle rubrique sur les [Graphiques combinés](/help/analysis-workspace/visualizations/combo-charts.md) dans Workspace. |
| Septembre 2022 | Nouvelle rubrique sur le [Panneau Expérimentation](/help/analysis-workspace/c-panels/experimentation.md) dans Workspace. |
| **Août 2022** | |
| Août 2022 | Article d’Adobe Experience Platform sur la [prise en charge inter-régions du connecteur source Analytics](https://experienceleague.adobe.com/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics.html?lang=fr). |
| Août 2022 | Article largement mis à jour sur le [Contrôle d’accès Customer Journey Analytics](/help/technotes/access-control.md). |
| Août 2022 | Nouvel article sur la [Prise en charge Customer Journey Analytics des étiquettes et des politiques de gouvernance des données](/help/data-views/data-governance.md). |
| Août 2022 | Nouvel article sur la [Comparaison de la terminologie pour les données Analytics transmises par le biais du connecteur source Analytics](/help/getting-started/aa-vs-cja/terminology.md). |
| Août 2022 | Nouvelle documentation sur la [publication d’audiences dans le profil client en temps réel](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/audiences-overview.html?lang=fr). |
| **Juillet 2022** | |
| Juillet 2022 | Documentation du [panneau Temps de lecture de média](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/media-playback-timespent/media-playback-time-spent.html?lang=fr). |
| Juillet 2022 | Documentation du [panneau Observateurs simultanés de médias](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/media-concurrent-viewers.html?lang=fr). |
| Juillet 2022 | Documentation sur les rapports de la [première session](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/data-views-usecases.html?lang=fr#new-repeat). |
| **Juin 2022** | |
| Juin 2022 | Nouvel article sur les [AAID, ECID, AACUSTOMID et le connecteur source Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/compare-aa-cja/cja-aa-comparison/aaid-ecid-adc.html?lang=fr) |
| Juin 2022 | Nouvel article sur les [Règles de traitement Adobe Analytics, VISTA et les classifications par rapport à la préparation des données pour le connecteur source Analytics](/help/getting-started/aa-vs-cja/pr-vista-dataprep.md). |
| Juin 2022 | Nouvel article sur les [environnements de création de rapports virtuels et les environnements sandbox](/help/getting-started/aa-vs-cja/vrs-dataview-sandbox-adc.md). |
| Juin 2022 | Nouvel article sur la [Comparaison du traitement des données dans les fonctionnalités de création de rapports d’Adobe Analytics et de Customer Journey Analytics](/help/getting-started/aa-vs-cja/data-processing-comparisons.md). |
| Juin 2022 | Nouvel article sur la [combinaison de suites de rapports avec différents schémas](/help/use-cases/aa-data/combine-report-suites.md). |
| Juin 2022 | Nouvel article sur le [partage d’annotations dans les cartes de performance mobiles](/help/components/annotations/mobile-annotations.md). |
| Juin 2022 | Nouvel article sur [Analytics Labs dans Customer Journey Analytics](/help/labs/labs.md). |
| Juin 2022 | Nouvelle section sur la [prise en charge des champs numériques en tant que clés et valeurs de recherche](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=fr#numeric). |
| Juin 2022 | Mises à jour du [workflow de visualisation de flux](/help/analysis-workspace/visualizations/c-flow/create-flow.md). |
| **Mai 2022** | |
| Mai 2022 | Mise à jour importante de l’article sur la [Création de connexions](/help/connections/create-connection.md) dans Customer Journey Analytics. |
| Mai 2022 | Nouvel article sur comment [gérer les blocs de données dans Customer Journey Analytics Report Builder](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/manage-reportbuilder.html?lang=fr). |
| Mai 2022 | Nouvel article sur l’[Ingestion d’audiences Adobe Experience Platform dans Customer Journey Analytics](/help/use-cases/data-ingestion/ingest-aep-segments.md). |
| **Avril 2022** | |
| Avril 2022 | Documentation sur les [sous-chaînes de dimension](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/substring.html?lang=fr). |
| Avril 2022 | Nouveau [guide de l’utilisateur de Customer Journey Analytics pour les utilisateurs et utilisatrices d’Adobe Analytics](/help/getting-started/aa-to-cja-user.md). |
| **Mars 2022** | |
| Mars 2022 | Nouvelle [documentation sur l’API Customer Journey Analytics Annotations](https://developer.adobe.com/cja-apis/docs/endpoints/annotations/). |
| Mars 2022 | Nouvelle documentation sur [les annotations dans Workspace](/help/components/annotations/overview.md). |
| Mars 2022 | Mise à jour majeure du contenu sur l’[estimation de la taille de connexion](/help/getting-started/cja-faq.md). |
| **Février 2022** | |
| Février 2022 | Nouveau guide destiné à l’administration qui passe d’Adobe Analytics à Customer Journey Analytics : [passage d’Adobe Analytics à Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/compare-aa-cja/aa-to-cja.html?lang=fr) |
| **Janvier 2022** | |
| Janvier 2022 | Nouveau cas dʼutilisation relatif à lʼ[Utilisation des dimensions et des mesures de liaison dans Customer Journey Analytics](/help/use-cases/data-views/binding-dimensions-metrics.md) |
| Janvier 2022 | Ajout dʼune nouvelle documentation sur les fonctionnalités [Dimensions de liaison et Mesures de liaison](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/persistence.html?lang=fr#binding-dimension) et sur les nouveaux paramètres dʼattribution [[!UICONTROL Première valeur connue] et [!UICONTROL Dernière valeur connue]](/help/data-views/component-settings/persistence.md#allocation-settings). |
| Janvier 2022 | Nouvel article sur la [Comparaison entre vos données Adobe Analytics et vos données Analytics dans Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/troubleshooting/compare.html?lang=fr) |

{style="table-layout:auto"}

## 2021

| Date | Description de la mise à jour |
| --- | --- |
| **Novembre 2021** | |
| Novembre 2021 | Mise à jour de la documentation pour les [[!UICONTROL Enregistrements ignorés]](/help/connections/manage-connections.md) sur la page Détails de la connexion. |
| **Octobre 2021** | |
| Octobre 2021 | Documentation pour [Report Builder](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-reportbuilder/rb-overview.html#) dans Customer Journey Analytics. |
| Octobre 2021 | Documentation des API [Journal d’audit](https://adobe.io/cja-apis/docs/endpoints/auditlogs/) Customer Journey Analytics |
| Octobre 2021 | [Visualisations pour les tableaux de bord Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/create-scorecard.html?lang=fr#apply-visualizations) documenté |
| Octobre 2021 | Document pour le créneau variable pour la [Rétention des données](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/manage-connections.html?lang=fr#set-rolling-window-for-connection-data-retention) de [!UICONTROL connexion]. |
| **Septembre 2021** | |
| Septembre 2021 | Document [Déduplication des mesures](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/metric-deduplication.html?lang=fr) |
| Septembre 2021 | [Prise en charge de l’heure d’été pour les comptes rendus de performances](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=fr#calendar) |
| Septembre 2021 | Documentation [Calendriers client](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=fr#calendar) |
| Septembre 2021 | Documentation [Champs booléens](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/behavior.html?lang=fr) |
| Septembre 2021 | Répartition des paramètres des composants dans les vues de données dans des fichiers individuels :<ul><li>Présentation des paramètres des [[!UICONTROL Composants]](/help/data-views/component-settings/overview.md)</li><li>Paramètres des composants : [[!UICONTROL attribution]](/help/data-views/component-settings/attribution.md)</li><li>Paramètres des composants : [[!UICONTROL comportement]](/help/data-views/component-settings/behavior.md)</li><li>Paramètres des composants : [[!UICONTROL mise en page]](/help/data-views/component-settings/format.md)</li><li>Paramètres des composants : [[!UICONTROL inclusion/exclusion]](/help/data-views/component-settings/include-exclude-values.md)</li><li>Paramètres des composants : [[!UICONTROL déduplication des mesures]](/help/data-views/component-settings/metric-deduplication.md)</li><li>Paramètres des composants : [[!UICONTROL aucune valeur]](/help/data-views/component-settings/no-value-options.md)</li><li>Paramètres des composants : [[!UICONTROL persistance]](/help/data-views/component-settings/persistence.md)</li><li>Paramètres des composants : [[!UICONTROL groupement des valeurs]](/help/data-views/component-settings/value-bucketing.md)</li></ul> |
| Septembre 2021 | Nouvelle section sur les [implications de la fusion de suites de rapports](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-overview/cja-faq.html#6.-considerations-when-merging-report-suites-in-cja) dans Customer Journey Analytics. |
| **Août 2021** | |
| Août 2021 | Nouvelle section sur l’amélioration de l’expérience des [Connexions](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/manage-connections.html?lang=fr) dans Customer Journey Analytics. |
| Août 2021 | Nouvelle section sur la [sensibilité à la casse dans les dimensions de vues de données](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=fr#configure-behavior-settings). |
| **Juin 2021** | |
| Juin 2021 | Nouvelle documentation sur les [versions de projets précédentes](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/build-workspace-project/save-projects.html?lang=fr#previous-version) dans Espace de travail. |
| **Avril 2021** | |
| Avril 2021 | Nouvelle section sur la [persistance](/help/data-views/component-settings/persistence.md). |
| Avril 2021 | Nouvelle documentation relative à la prise en charge des projets planifiés dans Espace de travail. |
| Avril 2021 | Nouvelles rubriques sur lʼ[expérience améliorée des vues de données](/help/data-views/data-views.md). |
| Avril 2021 | Nouvelles rubriques sur lʼ[ingestion de données Google Analytics](/help/use-cases/third-party/ga/overview.md) et sur lʼ[analyse de ces données](/help/use-cases/third-party/ga/report.md). |
| Avril 2021 | Ajout dʼune rubrique sur les [rapports planifiés](/help/analysis-workspace/export/t-schedule-report.md) dans Espace de travail. |
| Avril 2021 | Nouvelle rubrique sur les [Dimensions à cardinalité élevée dans Customer Journey Analytics](/help/components/dimensions/high-cardinality.md). |
| **Mars 2021** | |
| Mars 2021 | Ajout dʼune rubrique sur la prise en charge des [tableaux de bord Analytics](/help/mobile-app/home.md) (application mobile). |
| Mars 2021 | Nouvelle rubrique sur les [préférences utilisateur](/help/analysis-workspace/user-preferences.md) dans Espace de travail. |
| **Février 2021** | |
| Février 2021 | Nouvelle rubrique sur lʼutilisation des [dimensions Canal marketing dans Adobe Experience Platform](/help/use-cases/aa-data/marketing-channels.md). |
| Février 2021 | Publication de la nouvelle documentation sur l’[API Customer Journey Analytics](https://www.adobe.io/cja-apis/docs/). |
| **Janvier 2021** | |
| Janvier 2021 | Nouvelle rubrique concernant lʼ[ajout de recherches standard à votre jeu de données](/help/connections/standard-lookups.md). |

{style="table-layout:auto"}

## 2020

| Date | Description de la mise à jour |
| --- | --- |
| 13 novembre 2020 | Nouvelles rubriques sur la fonctionnalité dʼ[analyse cross-canal](/help/stitching/overview.md), qui vous permet de recomposer lʼID de personne dʼun jeu de données et de combiner en toute facilité plusieurs jeux de données. |
| 13 novembre 2020 | Ajout dʼun nouveau cas dʼutilisation sur lʼ[importation des données du centre dʼappel et du Web](/help/use-cases/cross-channel/call-center.md). |
| 10 novembre 2020 | Ajout dʼune section sur les implications liées à la suppression de composants de données dans la [FAQ](/help/getting-started/cja-faq.md). |
| 2 novembre 2020 | Mise à jour de la page [Prise en charge des fonctionnalités de Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md). |
| Novembre 2020 | Ajout de contenu sur la [suppression de la limite de renvoi](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=fr#backfill-historical-data) pour les connexions. |
| 7 octobre 2020 | Ajout dʼune rubrique sur les [jeux de données dʼévénement combinés](/help/connections/combined-dataset.md). |
| 15 septembre 2020 | Ajout dʼune rubrique concernant lʼ[ingestion de données](/help/data-ingestion/data-ingestion.md). |
| 2 septembre 2020 | Mise à jour de la section sur les [autorisations utilisateur](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-overview.html?lang=fr). |
| Juillet 2020 | Ajout dʼinformations sur lʼ[option Carte dʼidentité pour lʼID de personne](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=fr). |
| Juillet 2020 | Ajout dʼune nouvelle rubrique sur les [tableaux dʼobjets](/help/use-cases/object-arrays.md), ou « hiérarchies de données ». |
| 14 avril 2020 | Mises à jour de la dernière interface utilisateur dans la rubrique [Création de connexions](/help/connections/create-connection.md). |
| 27 février 2020 | Mise à jour de la [Prise en charge des fonctionnalités de Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md). |
| Décembre 2019 | Première version de la documentation de Customer Journey Analytics |

{style="table-layout:auto"}
