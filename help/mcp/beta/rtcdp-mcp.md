---
solution: Real-Time Customer Data Platform
title: Real-Time CDP MCP (Beta)
description: Découvrez comment connecter Adobe Real-Time CDP aux clients MCP à l’aide du serveur MCP.
feature: Integrations
topic: Content Management, Artificial Intelligence
badge: label="Beta" type="Informative"
role: User, Developer
level: Beginner, Intermediate
hide: true
hidefromtoc: yes
index: false
source-git-commit: 34af113a5405888db1aa17642cc3771dc3faed90
workflow-type: tm+mt
source-wordcount: '2288'
ht-degree: 15%
---
# Real-Time CDP MCP (Beta) {#rtcdp-mcp}

Vous pouvez utiliser l’intégration Adobe Real-Time CDP MCP pour interroger les audiences, les destinations et l’intégrité de l’activation à l’aide d’invites en langage clair, sans écrire d’appels API ni parcourir les écrans du produit. Cette intégration est destinée aux clients Adobe Real-Time CDP et Adobe Real-Time CDP B2B edition et permet d’examiner, par la conversation, les données et les workflows Real-Time CDP pris en charge à partir de clients compatibles avec MCP. Lisez ce guide pour découvrir comment fonctionne l’intégration, ce que vous pouvez en faire et comment commencer.

>[!IMPORTANT]
>
>Le Beta MCP [!DNL Real-Time CDP] prend fin le 31 janvier 2027. Passée cette date, vous ne pouvez plus connecter les clients MCP au serveur Beta.
>
>Pour continuer à travailler avec [!DNL Real-Time CDP], utilisez [Adobe CX Enterprise Coworker pour les plateformes d’IA](https://experienceleague.adobe.com/fr/docs/coworker/content/ai-platforms){target="_blank"}.
>Consultez les conditions préalables et les instructions de configuration pour [!DNL Claude], [!DNL ChatGPT] ou [!DNL Microsoft Copilot].

>[!AVAILABILITY]
>
>[!DNL Real-Time CDP] MCP est disponible dans Beta jusqu’au 31 janvier 2027. La fonctionnalité et la documentation peuvent changer. Utilisez ces instructions uniquement si vous avez déjà accès au serveur Beta. Vous vous connectez par le biais du transport HTTP distant et vous vous connectez à l’aide de vos informations d’identification Adobe dans votre navigateur.

## Beta, sécurité et mentions légales {#mcp-notices}

**Remarque sur la documentation de Beta :** cette documentation couvre une fonctionnalité de Beta et ne constitue pas la documentation finale. Le contenu décrit ici se rapporte à une version Beta et peut être modifié avant sa disponibilité générale. Adobe ne fait aucune déclaration quant à l’exhaustivité ou l’exactitude de cette documentation.

En utilisant le serveur Adobe Real-Time CDP MCP (Beta) (« Beta »), vous reconnaissez que le Beta est fourni **« en l’état » sans garantie d’aucune sorte**. Adobe n’a aucune obligation de tenir à jour, corriger, mettre à jour, modifier, remplacer ou prendre en charge cette version Beta. Il est recommandé de faire preuve de prudence et de ne pas se fier, de quelque manière que ce soit, au bon fonctionnement ou aux performances de cette version Beta et/ou des éléments qui l’accompagnent. La version Beta est considérée comme étant une information confidentielle dʼAdobe. Tout « commentaire » (informations relatives à la version Beta, y compris, mais sans s’y limiter, les problèmes ou défauts rencontrés lors de son utilisation, les suggestions, les améliorations et les recommandations) que vous fournissez à Adobe est par la présente cédé à Adobe. Cela inclut tous les droits, titres et intérêts relatifs à ces commentaires.

>[!WARNING]
>
>Le protocole MCP (Model Context Protocol) est une norme open source émergente qui peut présenter des risques en matière de sécurité ou de fiabilité. Les intégrations du serveur Adobe MCP et la documentation associée sont fournies « en l’état », sans garantie d’aucune sorte.
>
>La connexion de clients ou de serveurs MCP aux produits Adobe relève d’un choix de configuration du client ou de la cliente. Les clientes et clients sont chargés d’évaluer la sécurité et la pertinence de toute intégration MCP. Adobe n’est pas responsable des problèmes résultant d’une mauvaise configuration, d’une utilisation abusive de MCP, de vulnérabilités dans les mises en œuvre tierces ou d’actions involontaires effectuées par le biais de workflows compatibles avec le serveur MCP.
>
>Pour réduire les risques, Adobe encourage à tester les intégrations dans un environnement sandbox avant une utilisation productive, et à examiner et valider soigneusement toutes les actions et réponses initiées par MCP avant de les confirmer ou de s’y fier.

## Qu’est-ce que le protocole MCP ? {#mcp-overview}

Les équipes de marketing, de données et d’expérience client s’appuient de plus en plus sur des applications de chat et des outils de développement tels qu’Anthropic Claude, OpenAI ChatGPT, Cursor et Microsoft Copilot Studio pour rationaliser leur travail quotidien. Ces applications prennent en charge le protocole **MCP (Model Context Protocol)**, une norme ouverte qui permet aux applications d’exposer de manière uniforme les outils back-end à des grands modèles de langage (LLM).

Real-Time CDP fournit désormais un serveur MCP qui surface les opérations d’audience, de destination et d’activation directement dans toute application compatible MCP. Grâce à l’intégration de Real-Time CDP MCP, différentes personnes peuvent collaborer autour des mêmes données de segmentation et d’activation, sans avoir à écrire de requêtes sur les API REST de Adobe Experience Platform ni à parcourir plusieurs écrans d’interface utilisateur. Les clientes et clients peuvent décrire leur intention par la conversation et laisser LLM appeler les outils MCP appropriés.

## Fonctionnalités principales {#mcp-capabilities}

Le serveur MCP Real-Time CDP est une surface de surveillance et de triage **en lecture seule**. Il expose les API de récupération sur les audiences, les destinations, les sources, les identités et la résolution de profil comme des réponses en langage clair dans votre assistant d’IA, sans écrire de requêtes ni parcourir les écrans de produits. Aucune donnée ne peut être créée, modifiée ou supprimée via le serveur MCP.

>[!IMPORTANT]
>
>Tous les outils du Beta actuel sont en **lecture seule**. Les opérations d’écriture, notamment la création, l’activation, la mise à jour ou la suppression d’audiences, de destinations ou de flux de données, ne sont pas prises en charge.

## Cas d’utilisation {#mcp-use-cases}

Le serveur MCP Real-Time CDP est conçu pour la **surveillance et le triage**. Étant donné que le serveur fonctionne avec des identifiants plutôt que des noms, un workflow type commence par une liste : demandez à Claude de vous montrer les éléments disponibles, choisissez l’élément souhaité, puis posez des questions de suivi à l’aide de l’identifiant qu’il renvoie.

| Objectif | Exemple de prompt |
| --- | --- |
| **Répertorier vos audiences** | « Répertorier mes audiences dans le sandbox `prod`. » |
| **Inspecter une audience spécifique** | « Affichez-moi les détails et l’état du cycle de vie de l’ID d’audience `abc123`. » |
| **Diagnostiquer un échec d’évaluation** | « Affichez les traitements d’évaluation les plus récents et signalez les échecs. » |
| **Vérifier une tâche d&#39;exportation** | « Répertoriez les tâches d’exportation d’audience récentes et affichez le statut de chacune d’elles. » |
| **Estimer la taille de l’audience** | « Estimez la taille de cette expression PQL avant de l’enregistrer : `homeAddress.country = 'US'`. » |
| **Liste des types de connecteurs de destination** | « Quels types de connecteur de destination sont disponibles dans mon sandbox ? » |
| **Répertorier les comptes de destination configurés** | « Répertorier mes comptes de destination et leur état de connexion. » |
| **Liste des flux de destination** | « Répertorier mes flux d’activation de destination et afficher ceux qui sont activés ou désactivés. » |
| **Inspecter un flux de destination** | « Afficher la configuration complète pour l’identifiant de flux de destination `xyz789`. » |
| **Vérifier l&#39;intégrité du compte de destination** | « Répertoriez mes comptes de destination et signalez ceux qui sont en état d’erreur. » |
| **Surveiller les exécutions d’activation récentes** | « Afficher les exécutions de flux des dernières 24 heures et signaler les échecs. » |
| **Enquête sur une exécution ayant échoué** | « Affichez-moi l’historique d’exécution de l’ID de flux `xyz789` et résumez les erreurs. » |
| **Répertorier les flux sources** | « Répertoriez mes flux d’ingestion sources et affichez leur état actuel. » |
| **Inspecter un flux source** | « Afficher la configuration de l’ID de flux source `src456` - Qu’ingère-t-il et où se trouve-t-il ? » |
| **Vérifier l’intégrité de l’exécution d’ingestion** | « Afficher l’historique des exécutions récentes pour l’ID de flux source `src456` et signaler les échecs. » |
| **Répertorier les espaces de noms d’identité** | « Quels espaces de noms d’identité sont configurés dans mon sandbox ? » |
| **Liste des politiques de fusion** | « Répertoriez mes politiques de fusion et indiquez laquelle est la valeur par défaut. » |
| **Trouver l’ID de votre organisation** | « Répertoriez les organisations Adobe auxquelles j’ai accès. » |

## Disponibilité de Beta {#mcp-access}

Le Beta MCP [!DNL Real-Time CDP] prend fin le 31 janvier 2027. Ces instructions de connexion s’appliquent aux organisations qui ont déjà accès à Beta.

Pour continuer à travailler avec [!DNL Real-Time CDP], consultez les [conditions préalables et les instructions de configuration de votre collègue](https://experienceleague.adobe.com/fr/docs/coworker/content/ai-platforms){target="_blank"}.

## Conditions préalables {#mcp-prerequisites}

Avant de connecter le serveur Real-Time CDP MCP à votre client MCP, vérifiez les points suivants :

* Vous disposez d’une licence Real-Time CDP active.
* Vous avez déjà accès au Beta MCP [!DNL Real-Time CDP] (voir [Disponibilité de Beta](#mcp-access)).
* Vous avez accès à un client MCP pris en charge, tel que [!DNL Claude], [!DNL ChatGPT], [!DNL Claude Code], [!DNL Codex], [!DNL Cursor] ou [!DNL VS Code].
* Vous disposez de votre identifiant d’organisation et du nom du sandbox sur lequel vous souhaitez effectuer une requête.
* Vous disposez des autorisations nécessaires dans Adobe Experience Platform pour afficher les audiences, les destinations et les entités de service de flux.

## Connexion au serveur MCP Real-Time CDP {#mcp-connect}

Le point d’entrée du serveur MCP Real-Time CDP est le suivant :

```
https://rtcdp-mcp.adobe.io/mcp
```

Le serveur utilise un **transport HTTP distant (HTTP diffusable)** avec un **flux de connexion à Adobe basé sur un navigateur**. Pour chaque client, le modèle de configuration est le même :

1. Ajoutez l&#39;URL du serveur : `https://rtcdp-mcp.adobe.io/mcp`
2. Enregistrez ou activez la connexion.
3. Effectuez la **connexion à Adobe à partir du navigateur** la première fois que le client appelle un outil.
4. Fournissez `imsOrgId` et `sandboxName` au début de chaque session.

### Configuration JSON générale {#mcp-connect-json}

Pour les clients qui acceptent une configuration de serveur MCP basée sur JSON, comme Claude Desktop (`claude_desktop_config.json`), VS Code ou tout client qui lit un fichier `mcp.json`, utilisez l’un des formats suivants selon que votre client prend en charge le protocole HTTP distant natif ou nécessite un pont local :

**Via un pont `mcp-remote` (Claude Desktop et d&#39;autres clients qui nécessitent un pont local)**

```json
{
  "mcpServers": {
    "rtcdp": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://rtcdp-mcp.adobe.io/mcp"
      ]
    }
  }
}
```

**HTTP distant natif (clients qui le prennent directement en charge)**

```json
{
  "mcpServers": {
    "rtcdp": {
      "url": "https://rtcdp-mcp.adobe.io/mcp",
      "transport": "http"
    }
  }
}
```

>[!NOTE]
>
>Aucune clé API, aucun jeton porteur ou aucun en-tête supplémentaire n’est requis dans la configuration. L’authentification est entièrement gérée via le flux de connexion Adobe basé sur le navigateur lors de la première utilisation.

### Installation sur des clients basés sur l’interface utilisateur {#mcp-connect-ui}

#### Claude

Pour `claude.ai` et Claude Desktop, ajoutez le serveur MCP Real-Time CDP en tant que **connecteur personnalisé** à l’aide de l’URL du serveur `https://rtcdp-mcp.adobe.io/mcp`.

* **Plans individuels** — Dans Claude, accédez à **Personnaliser les connecteurs →**, sélectionnez **Ajouter un connecteur**, puis saisissez l’URL du serveur.
* **Plans d’équipe et d’entreprise** — Un espace de travail **Propriétaire** ou **Propriétaire de Principal** ajoute le connecteur sous **Paramètres d’organisation → Connecteurs**. Une fois ajouté, chaque utilisateur l’active dans ses propres paramètres Claude.

Une fois le connecteur ajouté, activez-le dans une conversation et terminez la connexion au navigateur Adobe lors de la première utilisation. Claude découvre automatiquement le serveur d’autorisation d’Adobe ; aucun identifiant ou secret client n’est requis.

#### ChatGPT

Dans [!DNL ChatGPT], ajoutez le serveur MCP Real-Time CDP en tant que **connecteur personnalisé** :

1. Accédez à **Paramètres → Connecteurs** (ou **Paramètres → Applications et connecteurs**, en fonction de votre formule).
2. Select **Ajoutez un connecteur** et saisissez `https://rtcdp-mcp.adobe.io/mcp` comme URL du serveur.
3. Enregistrez le connecteur. Selon votre plan [!DNL ChatGPT], cette étape peut nécessiter l&#39;approbation de **mode Développeur** ou de l&#39;administrateur de l&#39;espace de travail.
4. Une fois le connecteur activé, authentifiez-vous via la connexion au navigateur Adobe lorsque vous y êtes invité lors de la première utilisation.

#### Curseur

Dans Cursor, ajoutez le serveur MCP Real-Time CDP en tant que serveur MCP distant :

1. Ouvrez **Paramètres → MCP**.
2. Select **Ajoutez un nouveau serveur** et saisissez `https://rtcdp-mcp.adobe.io/mcp` comme URL du serveur.
3. Select **connect** pour déclencher la connexion et l’authentification Adobe à partir du navigateur.

Une fois connectés, les outils Real-Time CDP sont disponibles dans les modes Compositeur et Agent du curseur.

#### Autres clients basés sur l’interface utilisateur

Pour les clients tels que VS Code ou d’autres applications de bureau et web avec prise en charge de MCP à distance, ajoutez le serveur MCP Real-Time CDP en tant que serveur HTTP **à distance** à l’aide de `https://rtcdp-mcp.adobe.io/mcp`. Si le client prend en charge des en-têtes ou des jetons du porteur facultatifs, laissez-les vides ; l’authentification est gérée via le flux de connexion Adobe basé sur le navigateur lors de la première utilisation.

### Installation dans les clients techniques {#mcp-connect-technical}

#### Claude Code

Ajoutez le serveur à partir du terminal :

```bash
claude mcp add --transport http rtcdp https://rtcdp-mcp.adobe.io/mcp
```

Démarrez ensuite Claude Code et exécutez :

```text
/mcp
```

Select du serveur `rtcdp` et terminer le flux de connexion Adobe dans votre navigateur. Si vous avez déjà ajouté le serveur dans `claude.ai`, il peut apparaître automatiquement dans le code Claude lorsque les deux sont connectés au même compte.

#### Codex

Ajoutez le serveur à partir du terminal :

```bash
codex mcp add rtcdp --url https://rtcdp-mcp.adobe.io/mcp
```

Authentifiez le serveur :

```bash
codex mcp login rtcdp
```

Vérifiez la configuration :

```bash
codex mcp list
```

Vous pouvez également ajouter le serveur directement à `~/.codex/config.toml` :

```toml
[mcp_servers.rtcdp]
url = "https://rtcdp-mcp.adobe.io/mcp"
```

### Paramètres de requête requis {#mcp-connect-params}

Chaque appel d’outil nécessite deux paramètres qui définissent la portée de la requête à votre client Adobe Experience Platform :

* `imsOrgId` - Votre ID d’organisation, mappé à l’en-tête `x-gw-ims-org-id` sur les appels API Experience Platform en aval.
* `sandboxName` - nom du sandbox Experience Platform, mappé à l’en-tête `x-sandbox-name`.

Fournissez-les au début de chaque session. Par exemple :

> « Utilisez l’organisation `1234ABCD@AdobeOrg` et le sandbox `prod` pour cette session. »

Si vous ne connaissez pas votre identifiant d’organisation, demandez à votre assistant d’IA d’appeler `search_organizations`. Il renverra chaque organisation à laquelle vos informations d’identification Adobe peuvent accéder.

## Limites connues (Beta) {#mcp-limitations}

Les restrictions suivantes s’appliquent à la version Beta actuelle du serveur MCP [!DNL Adobe Real-Time CDP] :

| Limite | Description | Solution de contournement |
| --- | --- | --- |
| **Surface en lecture seule** | Le serveur MCP n’expose que les API de récupération. Vous ne pouvez pas créer, mettre à jour, activer ou supprimer des audiences, des destinations ou des flux de données. | Utilisez l’interface utilisateur de Real-Time CDP ou les API REST Experience Platform pour les opérations d’écriture. |
| **Aucune mesure d’engagement ou de diffusion** | Le serveur MCP ne renvoie pas les statistiques de diffusion, d’engagement ou de conversion en aval des plateformes de destination. | Utilisez les propres rapports de la plateforme de destination, Customer Journey Analytics MCP ou Adobe Analytics MCP pour les données d’engagement et de conversion. |
| **La requête de segment doit être créée en externe** | `Preview Audience Membership` nécessite une expression PQL ou SDD valide en entrée ; le serveur MCP ne compose pas la requête pour vous. | Créez l’expression PQL/SDD dans l’interface utilisateur du créateur de segments ou via l’API Segmentation Service, puis collez-la dans l’invite MCP. |
| **Pagination via des jetons de continuation** | Les outils de liste renvoient des résultats paginés. L’énumération complète sur de très grands sandbox nécessite le chaînage de `continuationToken` appels. | Requêtes étroites à l’aide de filtres (nom, état, spécification de connexion, période) plutôt que d’énumérer la liste complète. |
| **Le filtrage des exécutions d’activation est basé sur le temps uniquement** | `Inspect Activation Runs` prend en charge le filtrage par statut et date et heure d&#39;achèvement (epoch ms UTC), mais pas directement par type d&#39;erreur ou plateforme de destination. | Filtrer d’abord par `flowId` (obtenu à partir de `List Configured Destinations`) pour que la portée s’exécute vers une destination spécifique. |
| **Identifiant d’organisation requis au début de la session** | Chaque appel d’outil (sauf `search_organizations`) nécessite `imsOrgId` et `sandboxName` en tant que paramètres explicites. Si elles ne sont pas fournies, les appels d’outils échouent. | Au début de chaque session, indiquez à votre assistant IA : « Utilisez l’organisation `<YOUR_ORG_ID>` et le sandbox `<SANDBOX_NAME>` pour cette session ». Si vous ne connaissez pas votre identifiant d’organisation, appelez d’abord `search_organizations`. Il renverra les organisations auxquelles vos informations d’identification peuvent accéder. |

## Questions fréquentes {#mcp-faq}

+++Quels clients MCP sont pris en charge ?

Le serveur MCP Real-Time CDP fonctionne avec tout client qui prend en charge les serveurs MCP distants ou les connecteurs personnalisés, notamment [!DNL Claude], [!DNL ChatGPT], [!DNL Claude Code], [!DNL Codex], [!DNL Cursor] et [!DNL VS Code]. Le flux de configuration dépend du client : les clients basés sur l’interface utilisateur ajoutent généralement le serveur à partir d’un panneau de paramètres ou de connecteurs, tandis que les clients techniques tels que Claude Code et Codex peuvent l’ajouter à partir de la ligne de commande ou des fichiers de configuration.
+++

+++Comment puis-je y accéder ?

Pour continuer à travailler avec [!DNL Real-Time CDP], utilisez [Adobe CX Enterprise Coworker pour les plateformes d’IA](https://experienceleague.adobe.com/fr/docs/coworker/content/ai-platforms){target="_blank"}. Passez en revue ses conditions préalables et ses instructions de configuration. Le Beta MCP prend fin le 31 janvier 2027.
+++

+++Comment fonctionne l’authentification ?

L&#39;authentification est gérée via une **connexion par navigateur**. Lorsque votre client MCP appelle un outil pour la première fois, il ouvre votre navigateur par défaut à une page de connexion à Adobe. Une fois que vous avez authentifié et autorisé le client, la session est établie et les appels d’outil suivants la réutilisent. Aucune clé d’API ou information d’identification de longue durée ne doit être stockée dans votre configuration client.
+++

+++À quels objets Real-Time CDP puis-je accéder via MCP ?

Vous pouvez accéder aux audiences, aux types de destination, aux comptes de destination configurés, aux flux de données de destination, aux connexions source et cible et à l’historique d’exécution de l’activation. Les opérations sont en lecture seule (récupération des API) ; les opérations d’écriture ne sont pas prises en charge dans la version actuelle.
+++

+++Ai-je besoin d’un accès développeur pour utiliser le serveur MCP Real-Time CDP ?

Non. Le serveur MCP est conçu à la fois pour les responsables marketing et techniques. Les marketeurs peuvent interagir avec celui-ci à l’aide d’invites en langage naturel dans tout client MCP pris en charge, tandis que les ingénieurs de données et les développeurs peuvent l’utiliser dans les outils de développement qui prennent en charge MCP.
+++
