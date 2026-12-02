---
title: Présentation des informations de conversation
description: Découvrez la valeur et la terminologie des informations sur la conversation, ainsi que le fonctionnement de ces informations.
solution: Customer Journey Analytics
feature: AI Tools
role: Admin, User
autotag-review: '2026-10-02T07:02:10.598Z'
TQID: 'https://experienceleague.adobe.com/5PahkoK4v7-PemV3onXn-CWL66hqVGuNauDBDlAeoeo'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: ae3aff40-b2f6-4df1-8c01-0b0720d1510f
    internal-label: AI Tools
  - id: d7a261eb-f9ac-4dd6-bd60-1637efcd3d36
    internal-label: Conversation Insights (CJA)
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
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: b8df7948f34976921078790fe74b57bf4489173b
workflow-type: tm+mt
source-wordcount: '1179'
ht-degree: 1%
---
# Statistiques de conversation

{{release-limited-testing}}

Conversation Insights vous permet d’analyser les conversations à partir des expériences d’agent que vous proposez à vos clients. Ces expériences d’agent peuvent être basées sur des modèles de langage étendus (LLM) ou sur des conversations humaines. Par exemple, un bot conversationnel interagissant avec les transcriptions d’un client ou d’un centre d’appel.

Conversation Insights analyse les conversations à grande échelle et fournit un contexte pour ces conversations dans le parcours client complet. Grâce à Conversation Insights, vous pouvez comprendre l’impact des agents sur les résultats réels des utilisateurs et utilisatrices.

Les informations de conversation abordent les problèmes que vous pouvez rencontrer. Par exemple :

* Vous ne disposez pas d’insight pour savoir ce qui se passe lorsque les clients interagissent avec des agents (LLM ou humains) dans le cadre du parcours.
* Vous ne pouvez pas comprendre :
  * ce que les agents disent aux clients à grande échelle.
  * comment les clients interagissent avec les agents à grande échelle.
  * quel est l’impact global sur les indicateurs de performance clés suite à ces interactions ?
* Vous créez des expériences agentiques pour s’adapter aux préférences changeantes des utilisateurs et utilisatrices.

Avec les informations de conversation, vous pouvez comprendre :

* Ce que les agents disent aux utilisateurs.
* Ce que les utilisateurs demandent aux agents.
* comment les conversations affectent vos indicateurs de performance clés ;

Vous pouvez déterminer les performances de vos agents par rapport aux directives, le degré de respect des directives de la marque par les agents et si les résultats justifient le coût de fonctionnement des agents.

>[!IMPORTANT]
>
>Il vous incombe de vous assurer que les données de conversation que vous fournissez à Adobe sont conformes à vos obligations en matière de confidentialité et de protection des données applicables, y compris la suppression ou le traitement des informations d’identification personnelle (PII) si nécessaire. Adobe n’analyse pas les données de conversation à la recherche d’informations d’identification personnelles ou d’autres informations sensibles et n’assainit pas, ne supprime pas ou ne supprime pas automatiquement ces informations des données que vous fournissez.



## Concepts

À un niveau élevé dans les informations sur la conversation, une [conversation](#conversation) est une séquence de [tours](#turn) corrélés. Chaque tour peut avoir indépendamment diffusé [invite](#prompt), [réponse](#response) et [commentaires](#feedback) événements. [Les signaux](#signal) sont des observations structurées dérivées de la conversation, tandis que le jeu de données combiné rassemble les événements et signaux sources pour la création de rapports.

Conversation Insights analyse les interactions des agents à deux niveaux :

* [Niveau de conversation](#conversation) : interaction complète entre un utilisateur et un agent, qui comporte plusieurs tours.
* [Tourner](#turn) niveau : un cycle d’interaction dans cette conversation, composé d’une invite utilisateur et d’une réponse de l’agent.

L’application ou le service de l’agent émet des événements d’expérience liés à la conversation dans Experience Platform. Les données d’événement d’invite, de réponse et de retour peuvent arriver indépendamment. Les services Platform corrélent et fusionnent ces événements dans un enregistrement au niveau du tour, enrichissent éventuellement les données avec les signaux extraits et rendent les données obtenues disponibles pour la création de rapports Customer Journey Analytics.

### Conversation

Une conversation est l’interaction complète entre un utilisateur et un agent. Il peut contenir une ou plusieurs spires.

Une conversation est le niveau de conteneur ou de regroupement. Ce conteneur est utile pour des questions telles que :

* Combien de conversations ont eu lieu ?
* Quel était le sujet général d&#39;une conversation ?
* Comment le sentiment a-t-il changé au cours d’une conversation ?
* Quelles conversations ont finalement abouti à une conversion ?

Pour plus d’informations sur l’implémentation, reportez-vous à l’objet [conversation](./implement.md#conversation) dans la documentation [Implémenter les informations de conversation](./implement.md).

### Tourner

Un virage est un cycle d’interaction au sein d’une conversation.

Un virage typique consiste à :

* Invite utilisateur
* Réponse de l’agent
* (facultatif) Commentaires de l’utilisateur

Le tour est l’objet analytique principal à des fins de création de rapports. Le service de mélangeur de conversation combine les informations disponibles sur les invites, les réponses, les retours et les signaux dans des enregistrements au niveau du tour.

Pour plus d’informations sur l’implémentation, reportez-vous à l’objet [turn](./implement.md#turn) dans la documentation [Implémenter les informations de conversation](./implement.md).

### Invite

Une invite correspond à l’entrée envoyée à l’agent. Dans la plupart des scénarios client, cette entrée correspond à la question, à la requête, à l’instruction ou au message de l’utilisateur ou de l’utilisatrice.

Une invite peut contenir plusieurs segments bruts. Par exemple, un utilisateur ou une utilisatrice saisit du texte et inclut une URL.

* `Prompt`
  * `"What is the capital of France"`
  * `"https://example.com/france"`

L’invite est l’entrée principale à partir de laquelle les informations de conversation peuvent obtenir des informations analytiques telles que :

* Intention de l’utilisateur
* Objet ou sujet
* Ton de l&#39;utilisateur
* Sentiment de l’utilisateur
* Autres signaux pris en charge

Pour plus d’informations sur l’implémentation, reportez-vous à l’objet [prompt](./implement.md#prompt) dans la documentation [Implémenter les informations de conversation](./implement.md).

### Réponse

Une réponse correspond au contenu renvoyé par l’agent ou une autre partie répondant.

Une réponse contient souvent différents types de contenu. Par exemple :

* Réponse principale
* Citation ou référence
* Lien
* Image
* Contenu promotionnel

Cette distinction est utile, car l’analyse doit séparer la réponse principale des liens, citations, publicités ou autres composants de réponse annexes.

Pour plus d’informations sur l’implémentation, reportez-vous à l’objet [response](./implement.md#response) dans la documentation [Implémenter des informations sur la conversation](./implement.md).

### Commentaires

Le retour d’informations est l’évaluation ou la réaction explicite de l’utilisateur ou de l’utilisatrice à l’interaction.

Le retour d’informations peut contenir :

* Texte de commentaires de forme libre
* Une évaluation numérique
* Une classification de classification
* Une ou plusieurs raisons de l’évaluation

Les commentaires ne sont pas nécessairement disponibles en même temps que l’invite ou la réponse. Vous pouvez envoyer le retour d’informations ultérieurement à partir de l’application ou du service de l’agent, une fois que l’utilisateur a évalué la réponse.

Pour plus d’informations sur l’implémentation, reportez-vous à l’objet [feedback](./implement.md#feedback) dans la documentation [Implémenter les informations de conversation](./implement.md).

### Signal

Un signal est une observation analytique structurée du contenu de la conversation. Le service d&#39;extraction de signaux extrait des signaux.

Pour plus d’informations sur l’implémentation, reportez-vous à l’objet [signal](./implement.md#signal) dans la documentation [Implémenter les informations de conversation](./implement.md).


### Agent

Pour identifier l’application ou le service de l’agent, des informations sur l’agent sont requises pour chaque événement de Conversation Insights (invite, réponse, retour d’informations, signal).

#### Appels de compétences

Si votre application d’expérience de l’agent prend en charge l’appel des compétences qui représentent les fonctionnalités invoquées pendant le traitement, vous pouvez ajouter ces appels de compétences au sein du groupe de champs informations sur l’agent .

Pour plus d’informations sur l’implémentation, reportez-vous au groupe de champs [informations agentiques](./implement.md#agentic-information-field-group) dans la documentation [Implémenter les informations de conversation](./implement.md).


## Fonctionnement

Conversation Insights repose sur trois fonctionnalités principales :

* **Collecte de données** : permet aux utilisateurs de comprendre dans quelle mesure LLM et les agents effectuent leurs tâches. La collecte de données est nécessaire pour collecter tous les points de données nécessaires.
* **Extraction des signaux et fusion des conversations** : transforme les invites et les réponses non structurées (également appelées conversions) en points de données à signaler, comme l’intention et le sentiment. Pour que les utilisateurs puissent créer des rapports sur ces points de données à grande échelle.
* **Reporting** : pour déterminer l’efficacité et le retour sur investissement d’un agent, analysez les conversations à grande échelle dans le cadre du parcours client.

Le processus global de collecte de données, d&#39;extraction de signaux et de mixage de conversations est décrit dans la section suivante.

![Illustration De La Fonctionnement De Conversation Insights](assets/conversation-insights.png){zoomable="yes"}

| | Description |
|---|---|
| 1 | Vous instrumentez votre application ou service d’agent pour créer des événements contenant des jeux de données d’invites ![CommentText](/help/assets/icons2/CommentText.svg), de réponses ![CommentReply](/help/assets/icons2/CommentReply.svg) et de commentaires ![Commentaires](/help/assets/icons2/Feedback.svg).<br/>Pour plus d&#39;informations sur la manière d&#39;instrumenter votre application ou service agent, consultez la [documentation d&#39;implémentation](./implement.md). |
| 2 | Le service d’extraction de signal extrait les signaux des invites ![CommentText](/help/assets/icons2/CommentText.svg), des réponses ![CommentReply](/help/assets/icons2/CommentReply.svg) et des jeux de données de retour ![Feedback](/help/assets/icons2/Feedback.svg) en tant qu’événements de signal ![OnAir](/help/assets/icons/OnAir.svg) et stocke ces événements de signal dans un nouveau jeu de données.<br>Cette étape est implémentée dans le cadre de la définition d’une [configuration des informations de conversation](./configure.md). |
| 3 | Le service de mélangeur de conversations fusionne les événements des invites ![CommentText](/help/assets/icons2/CommentText.svg), des réponses ![CommentReply](/help/assets/icons2/CommentReply.svg), des commentaires ![Feedback](/help/assets/icons2/Feedback.svg) et des signaux des jeux de données d’événement ![OnAir](/help/assets/icons/OnAir.svg) et génère les événements ![Merge](/help/assets/icons/Merge.svg) fusionnés dans un nouveau jeu de données.<br>Cette étape est implémentée dans le cadre de la définition d’une [configuration des informations de conversation](./configure.md). |
| 4 | Le jeu de données ![Fusionner](/help/assets/icons/Merge.svg) fusionné fait partie de la connexion et les composants définis dans le schéma utilisé pour le jeu de données fusionné font partie de la vue de données.<br>Cette étape est implémentée dans le cadre de la définition d’une [configuration des informations de conversation](./configure.md). |

