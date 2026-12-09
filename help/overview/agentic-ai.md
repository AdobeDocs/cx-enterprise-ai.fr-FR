---
title: IA dédiée aux agences dans les applications CX Enterprise
description: Découvrez dans quelles applications CX Enterprise l’IA agentique est disponible.
solution: Experience Cloud
landing-page-name: ai
landing-page-breadcrumb-title: AI Documentation
topic: Artificial Intelligence
feature: Agentic AI, AI Tools
role: Admin, User
level: Intermediate
last-update: '2026-05-21T00:00:00.000Z'
exl-id: c1a8f9a7-4752-4040-b5f0-dc775417f536
feature_v2:
  - id: f84b2906-3ce9-4ef0-86f6-cda249273937
    internal-label: AI Tools
source-git-commit: 4d94fdf16646e0f79084447c53448358b788d461
workflow-type: tm+mt
source-wordcount: '1142'
ht-degree: 10%
---
# À propos de l’IA dédiée aux agents dans Adobe CX Enterprise

Adobe [Experience Platform Agent Orchestrator](../agents/agent-orchestrator.md) alimente les fonctionnalités d’IA agentic dans les applications CX Enterprise.

Les agents automatisent les tâches, fournissent plus rapidement des informations et rationalisent les workflows. Ainsi, les équipes peuvent travailler plus efficacement et tirer le meilleur parti de CX Enterprise.

Les agents d’IA CX Enterprise sont disponibles dans :

* [Applications CX Enterprise existantes](#existing-apps)
* [Applications CX Enterprise primées sur l’IA](#ai-first-apps)

Les sections suivantes décrivent ces deux manières d’activer l’IA dédiée aux agents dans CX Enterprise.

## Applications CX Enterprise existantes {#existing-apps}

Dans les applications existantes, vous pouvez utiliser le langage naturel pour enseigner aux agents Adobe Experience Platform via l&#39;interface de conversation dans l&#39;[Assistant AI](../ai-assistant/ai-assistant-ui.md). L’assistant AI est disponible en mode plein écran et dans le rail droit.

Les agents peuvent être activés dans les applications CX Enterprise existantes pour les clients appartenant à l’une des catégories suivantes :

* Vous avez acheté une licence Adobe Experience Platform Agents AI Credits
* Vous êtes inclus dans une version d’évaluation liée à l’utilisation (crédits AI limités fournis)
* Vous avez transféré le SKU Agent Orchestrator Promo (licence d’évaluation limitée dans le temps).

L’utilisation d’agents AI pour effectuer _les tâches d’agent_ consomme des crédits AI. En savoir plus sur les tâches d’agent et les crédits AI dans _[Tâches d’agent et consommation de crédits AI](ai-credit-consumption.md)_.

Les agents d’IA suivent _vos_ entrées et supervision et respectent les contrôles d’accès au niveau des produits. Vous pouvez uniquement effectuer des tâches ou accéder à des données que vous êtes autorisé à utiliser dans l’application CX Enterprise sous-jacente.

### Agents d’IA dans les applications CX Enterprise existantes {#existing-apps-table}

Le tableau suivant répertorie les agents Experience Platform disponibles dans les applications CX Enterprise existantes.

| Nom de l’agent | Fonctionnalités | Applications prises en charge | Données de santé/conformes à la loi HIPAA |
|---|----------|----------|----------|
| [Audience Agent](../agents/audience.md) | Donnez à vos équipes les moyens de gérer et d’optimiser les audiences à l’aide d’invites en langage naturel pour une mise sur le marché plus facile, plus efficace et plus rapide. | <ul><li>Real-Time CDP (éditions B2B, B2C et B2P)</li><li>Adobe Journey Optimizer (éditions B2B et B2C)</li></ul> | |
| [Agent Content Advisor](https://experienceleague.adobe.com/fr/docs/experience-manager-cloud-service/content/ai-in-aem/agents/content-advisor/overview) | <ul><li>Permet aux équipes de trouver rapidement le contenu le plus pertinent à l’échelle de l’entreprise en utilisant le langage naturel, ce qui réduit le temps de recherche et accélère les décisions et l’exécution.</li><li>Simplifiez la création de variantes de contenu visuel à partir des ressources sources à l’aide d’invites en langage naturel.</li></ul> | <ul><li>Adobe Experience Manager Assets</li></ul><ul><li>Dynamic Media (Cloud Services)</li></ul> | |
| [Data Insights Agent](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-overview/cja-b2c-overview/data-analysis-ai) | Répond rapidement aux questions sur vos données. Il crée des visualisations pertinentes dans Analysis Workspace en utilisant les composants de votre vue de données et vos données réelles. | <ul><li>Customer Journey Analytics (éditions B2B et B2C)</li></ul> | Oui |
| [Agent Brand Experience](https://experienceleague.adobe.com/fr/docs/experience-manager-cloud-service/content/ai-in-aem/agents/brand-experience/overview) | <ul><li>Accélère la migration et la modernisation des expériences digitales en restructurant, enrichissant et validant automatiquement les sites existants afin que les équipes puissent passer plus rapidement à des expériences modernes et prêtes pour l’IA avec moins de risques et d’efforts manuels.</li><li>Prend en charge la création et les mises à jour d’expériences à volume élevé, ce qui réduit considérablement les efforts manuels et le temps de cycle afin que les équipes puissent se déplacer plus rapidement sans sacrifier la qualité ou la cohérence.</li><li>Accélère la création de formulaires de marque optimisés en générant, structurant et validant automatiquement les expériences de formulaire, ce qui permet aux équipes de lancer plus rapidement des tâches et de capturer des données de meilleure qualité avec un effort manuel minimal.</li><li>Aide les développeurs et les administrateurs techniques d’AEM CS à résoudre les problèmes liés aux étapes de création dans le pipeline Cloud Manager en analysant la cause première et en suggérant des correctifs.</li></ul> | <ul><li>Services cloud Adobe Experience Manager Sites (modernisation de l’expérience)</li></ul><ul><li>Adobe Experience Manager Sites (production d’expérience)</li></ul><ul><li>Adobe Experience Manager Forms (création de formulaire)</li></ul><ul><li>Toutes les applications Adobe Experience Manager basées sur le cloud (assistance au développement)</li></ul> | |
| [Agent De Gouvernance De Marque](https://experienceleague.adobe.com/fr/docs/experience-manager-cloud-service/content/ai-in-aem/agents/governance/overview) | Protégez l’intégrité et la conformité des marques grâce à des contrôles automatisés des politiques de marque, des autorisations et des informations pour prendre en charge la gestion des droits numériques avec une gouvernance en temps réel. | <ul><li>Adobe Experience Manager Assets</li><li>Adobe Experience Manager Sites (politique de marque)</li></ul> | |
| [Journey Agent](../agents/ajo-agent.md) | Permettez à vos équipes d’analyser et d’optimiser rapidement les parcours clients multipoint à grande échelle. | <ul><li>Adobe Journey Optimizer (éditions B2B et B2C)</li></ul> | |
| [Agent Du Support Technique](../agents/product-support.md) | Résolvez les problèmes d’assistance sans quitter vos workflows, créez des tickets d’assistance clientèle et suivez la progression des cas à l’aide de l’assistant AI. | <ul><li>Real-Time CDP (éditions B2B, B2C et B2P)</li><li>Adobe Journey Optimizer (éditions B2B et B2C)</li><li>Customer Journey Analytics (éditions B2B et B2C)</li><li>Adobe Experience Manager</li></ul> | |
| [Adobe Marketing Agent pour Microsoft 365 Copilot](../agents/ama-ms.md) | Connecte Experience Platform directement à Microsoft 365 Copilot. Vous pouvez poser des questions en langage naturel dans les applications Microsoft 365, telles que Teams, Word, Powerpoint et Excel, pour récupérer instantanément des informations marketing d’Experience Platform sans interrompre votre workflow. | <ul><li> Adobe Agent Orchestrator avec prise en charge d’Audience Agent, Journey Agent, Customer Journey Analytics Data Insights et Experience Platform Operational Insights</li></ul> | |

## Applications CX Enterprise primées sur l’IA {#ai-first-apps}

Les applications axées sur l’IA sont créées principalement à l’aide d’une IA générative ou agentique. Ils utilisent l’IA générative ou agentique pour des tâches clés, et les fonctionnalités agentiques sont déjà incluses dans la licence de l’application AI-first. Par conséquent, ils ne nécessitent pas de licence Experience Platform Agent Orchestrator.

Le tableau suivant répertorie les agents Experience Platform disponibles en tant qu’applications IA-first. Elles sont activées en attribuant une licence à ces applications IA-first :

| Nom de l’agent | Fonctionnalités | Applications prises en charge |
|---|----------|----------|
| [CX Enterprise Coworker](https://experienceleague.adobe.com/fr/docs/coworker/content/home) | Agit comme un collègue de l’agence : planifie le travail en plusieurs étapes à partir d’un objectif en langage naturel, l’exécute sur Adobe et dans les systèmes connectés, valide les résultats et renvoie le travail terminé pour approbation, ce qui réduit la nécessité de coordonner manuellement les tâches. | <ul><li>CX Enterprise Coworker (chat)</li><li>CX Enterprise Coworker (Campagnes)</li></ul> |
| [Experimentation Agent](https://experienceleague.adobe.com/fr/docs/journey-optimizer/using/content-management/content-experiment/experiment/experiment-accelerator-security) | Automatisez, analysez et synthétisez les informations afin d’identifier rapidement les expériences à fort impact et les opportunités de croissance à partir d’un espace de travail centralisé, tout en réduisant les processus manuels. | <ul><li>AJO Experimentation Accelerator</li></ul> |
| [Visibilité des marques](https://experienceleague.adobe.com/fr/docs/brand-visibility/using/home) | Dynamisez votre marque avec Adobe Brand Visibility (anciennement LLM Optimizer). Suivez les mentions, découvrez des informations et gagnez des recherches pilotées par l’IA. Commencez l’optimisation dès aujourd’hui. | <ul><li>Adobe Brand Visibility</li></ul> |
| [Site Optimization Agent](https://experienceleague.adobe.com/fr/docs/experience-manager-sites-optimizer/content/home) | Optimisez l’impact commercial en détectant et en déployant automatiquement les améliorations du site web. Grâce à l’IA générative et à plusieurs technologies de surveillance, vous pouvez augmenter l’acquisition du trafic sur le site, l’engagement, etc | <ul><li>AEM Sites Optimizer</li></ul> |
| [Product Advisor Agent](https://experienceleague.adobe.com/fr/docs/brand-concierge/content/documentation/overview) | Améliorez la conversion et l’engagement grâce à une découverte intelligente et contextuelle des produits, adaptée aux préférences et aux comportements individuels. | <ul><li>Adobe Brand Concierge</li></ul> |

## Plus d’aide sur cette rubrique

* [Adobe CX Enterprise Coworker pour les plateformes d’IA](https://experienceleague.adobe.com/fr/docs/coworker/content/ai-platforms)
* [Outils CX Enterprise Agentic](https://experienceleague.adobe.com/fr/docs/cx-enterprise-agentic-tools/using/overview#adobe-cx-enterprise-agentic-tools)
* [Tâches de l’agent et consommation du crédit de l’IA](ai-credit-consumption.md)
* Accueil de la documentation [AI](https://experienceleague.adobe.com/fr/docs/ai) Accueil de la documentation
* [Présentation des agents dans Experience Manager as a Cloud Service](https://experienceleague.adobe.com/fr/docs/experience-manager-cloud-service/content/ai-in-aem/agents/overview)

[!BADGE Obtenir de l&#39;aide sur CX Enterprise Coworker]{type=Informative url="https://experienceleague.adobe.com/fr/docs/coworker/content/home" tooltip="Accéder à l’aide d’un collègue"}
