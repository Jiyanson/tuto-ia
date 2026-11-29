# Refonte pédagogique — Comprendre les agents IA

**Public :** débutants complets · **Langue :** français professionnel · **Durée :** 30 minutes · **Support :** présentation HTML interactive

## 1. Objectif et diagnostic

La présentation doit enseigner les principes généraux des agents IA, indépendamment du domaine d'application. Les réservations de vols et les réunions doivent rester des illustrations courtes, et non structurer tout le cours.

Pour chaque notion : définition, utilité, fonctionnement, place dans l'architecture, exemple court. Privilégier les schémas génériques et diversifier les exemples (commerce, recherche, documents, organisation, service client).

### Modifications prioritaires

| Notion | Amélioration |
|---|---|
| IA et ML | Simplifier les prérequis |
| LLM | Distinguer entraînement, paramètres et inférence |
| Agent IA | Définition générique et capacités |
| Function Calling | Expliquer qui demande et qui exécute la fonction |
| Architecture | Schéma générique des composants et flux |
| Tools | Distinguer outil, fonction, API et MCP |
| Memory | Stockage, récupération, contexte et état |
| Orchestration | Coordination et conditions d'arrêt |
| Guardrails | Contrôles explicites et supervision humaine |
| Runtime et triggers | Environnement d'exécution et déclenchement |
| Multi-agents | Agent simple, subagent, routeur/orchestrateur |
| Choix de solution | Comparer API, LLM, automatisation et agent |
| Démonstration | Simulation interactive et quiz conceptuel |

## 2. Contenu pédagogique à intégrer

### A. Fondamentaux de l'IA

- **IA :** systèmes capables d'effectuer des tâches associées à l'intelligence humaine.
- **Machine Learning :** apprentissage de régularités à partir de données.
- **Deep Learning :** apprentissage reposant sur des réseaux de neurones à plusieurs couches.
- **IA générative :** génération de nouveaux contenus (texte, image, audio, etc.).
- **LLM :** grand modèle de langage capable de traiter et générer du langage.

Schéma : familles technologiques modernes, en précisant que leur représentation imbriquée est une simplification. GPT, Gemini et Claude sont des familles de modèles ; ChatGPT est une application.

**Entraînement :** données → prédictions → mesure des erreurs → ajustement des paramètres → modèle entraîné.

**Inférence :** prompt + contexte → modèle entraîné → réponse. Les paramètres ne sont normalement pas modifiés pendant cette utilisation.

Message clé : retenir une information ou adapter une action ne signifie pas réentraîner le modèle.

### B. De la réponse à l'action

| Système | Principe |
|---|---|
| Chatbot traditionnel | Question → règles fixes → réponse |
| LLM seul | Prompt → modèle → contenu généré |
| LLM avec Function Calling | Le modèle demande une fonction ; l'application l'exécute et retourne son résultat |
| Agent IA | Objectif → décisions et actions adaptatives → résultat ou arrêt |

Un chatbot moderne peut intégrer un agent : le chatbot peut désigner une interface, pas nécessairement une architecture. Un appel d'outil isolé ne suffit pas à caractériser un système agentique.

**Définition :** un agent IA est un système logiciel qui utilise un modèle d'intelligence artificielle pour poursuivre un objectif, prendre des décisions, interagir avec son environnement et adapter ses actions dans un cadre défini.

Cinq capacités présentées dans le cours Google : autonomie, raisonnement et planification, perception de l'environnement, utilisation d'outils, apprentissage et adaptation. Cette dernière capacité ne signifie pas nécessairement une modification des paramètres du modèle.

### C. Architecture générale

Les trois piliers du cours Google sont **Model, Tools et Orchestration**. Memory/Context, Runtime et Guardrails complètent la représentation ; ce n'est pas une classification universelle obligatoire.

```mermaid
flowchart TD
    U[Objectif utilisateur] --> O
    subgraph R[Runtime — environnement d'exécution]
      O[Orchestration] <--> M[Model — décisions]
      O <--> T[Tools — actions]
      O <--> C[Memory / Context — état et informations]
      G[Guardrails — contrôles] -.-> O
      G -.-> T
      H[Validation humaine] -.-> O
    end
    T <--> E[Systèmes externes]
    O --> S[Résultat ou arrêt]
```

Les garde-fous sont transversaux : ils encadrent les entrées, les actions et les sorties. Le runtime fournit l'environnement d'exécution, et l'orchestration coordonne les étapes.

### D. Model — moteur de décision

Le modèle interprète l'intention, propose un plan ou une prochaine action, sélectionne éventuellement un outil et analyse les résultats. Il reçoit l'objectif, les instructions, le contexte et les descriptions des outils disponibles. Il peut produire une réponse ou une demande d'action structurée.

Le modèle propose ; le système valide et exécute. Un LLM ne réalise pas une action externe simplement en générant du texte.

Schéma : objectif + contexte + outils disponibles → modèle → décision/action proposée.

### E. Tools — moyens d'action

Un outil est une fonctionnalité disponible pour obtenir une information ou réaliser une opération. Exemples : recherche Web, calculatrice, lecture de documents, consultation de base de données, messagerie, calendrier.

Distinguer les outils de lecture et les outils qui modifient un état externe (envoi, création, suppression, paiement). Ces derniers nécessitent des permissions adaptées.

### F. Function Calling

Mécanisme permettant au modèle de demander l'exécution d'une fonction avec des arguments structurés. L'application vérifie la demande, exécute la fonction et retourne le résultat au modèle.

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant M as Modèle
    participant A as Application
    participant T as Outil
    U->>M: Quelle est la météo à Rabat ?
    M->>A: get_weather(city=Rabat)
    A->>T: Exécuter après contrôle
    T-->>A: 22 °C (exemple fictif)
    A-->>M: Résultat structuré
    M-->>U: Il fait 22 °C
```

Un LLM avec Function Calling n'est pas automatiquement un agent : l'autonomie orientée vers un objectif et l'adaptation des étapes font la différence.

### G. API et MCP

| Terme | Rôle |
|---|---|
| Tool | Fonctionnalité utilisable par l'agent |
| Function Calling | Demande structurée d'exécution d'une fonction |
| API | Interface de communication entre logiciels |
| MCP | Model Context Protocol : protocole standardisant notamment la découverte et l'utilisation des outils |
| Serveur MCP | Programme exposant des outils et éventuellement d'autres capacités |
| Client MCP | Composant de l'application communiquant avec un serveur MCP |

```mermaid
flowchart LR
    A[Application agentique] --> I[Intégration directe] --> P[API externe]
    A --> C[Client MCP] <-->|Protocole MCP| S[Serveur MCP]
    S --> T[Outils exposés]
    T --> P
    T --> D[Fichiers / base de données / fonctions locales]
```

Exemple : un serveur MCP de messagerie peut exposer des outils rechercher, lire et envoyer. MCP n'est pas un outil en lui-même, ne remplace pas nécessairement les API et n'est pas obligatoire pour construire un agent.

Un **appel simple d'API** signifie une opération prédéfinie, par exemple récupérer le prix d'un produit. Il ne désigne pas MCP. Si aucune décision adaptative n'est nécessaire, un agent peut être inutile.

### H. Memory et Context

| Notion | Rôle | Exemple |
|---|---|---|
| Context Window | Informations actuellement fournies au modèle | Instructions, messages, résultats d'outils |
| Short-term Memory | État utile pendant une tâche | Étapes déjà effectuées |
| Long-term Memory | Informations conservées entre tâches, si configurée | Préférences utilisateur |

Le système peut stocker des informations dans un historique, des fichiers, une base de données ou une base vectorielle. Il sélectionne les informations pertinentes et les ajoute au contexte du modèle. Le stockage et la récupération sont deux opérations distinctes ; la mémoire persistante n'est pas systématique.

```mermaid
flowchart LR
    U[Nouvelle demande] --> R[Récupération pertinente]
    D[(Mémoire)] --> R
    R --> C[Contexte enrichi]
    C --> M[Modèle]
    M --> A[Décision / action]
    A --> W[Enregistrement si pertinent et autorisé]
    W --> D
```

Message clé : mémoire ≠ entraînement. Les données récupérées enrichissent le contexte sans modifier automatiquement les paramètres du LLM.

### I. Orchestration et boucle agentique

L'orchestration coordonne le modèle, les outils, l'état, les contrôles et les étapes de la tâche.

```mermaid
flowchart TD
    G[Objectif] --> P[Percevoir : recueillir les informations]
    P --> T[Réfléchir : choisir la prochaine action]
    T --> A[Agir : exécuter une action autorisée]
    A --> C[Vérifier : évaluer le résultat]
    C --> Q{Objectif atteint ?}
    Q -->|Oui| R[Retourner le résultat]
    Q -->|Non| L{Continuation autorisée et utile ?}
    L -->|Oui| P
    L -->|Non| S[Arrêt / signalement / validation humaine]
```

Conditions d'arrêt : objectif atteint, objectif impossible, erreur non récupérable, limite de temps/coût/itérations atteinte, ou intervention humaine nécessaire. Un agent ne doit pas boucler indéfiniment. L'adaptation consiste notamment à changer d'approche selon les résultats des outils.

### J. Guardrails et Human-in-the-loop

Les garde-fous sont des mécanismes de contrôle qui encadrent le comportement d'un agent. L'autonomie n'est pas une liberté totale.

| Contrôle | Exemple |
|---|---|
| Input Guardrails | Détecter une entrée malveillante |
| Tool / Action Guardrails | Limiter les permissions ou opérations |
| Output Guardrails | Limiter la divulgation de données sensibles |
| Execution Guardrails | Limiter budget, durée, itérations |
| Human-in-the-loop | Exiger une approbation avant une action sensible |

Expliquer les hallucinations, les erreurs d'exécution, les permissions minimales et le prompt injection (instructions malveillantes trouvées dans des contenus externes). Les contrôles critiques doivent être imposés par le système et pas seulement par un prompt.

Exemple fictif : remboursement supérieur à 1 000 DH → validation humaine obligatoire ; en dessous, exécution uniquement si les autres règles sont satisfaites.

Schéma : contrôles avant la demande, pendant chaque appel d'outil et avant la restitution. Montrer aussi les branches blocage et validation humaine.

### K. Architectures agentiques

```mermaid
flowchart LR
    U[Objectif] --> A[Agent simple] --> T[Outils]
```

```mermaid
flowchart TD
    A[Agent principal] --> T[Outils directs]
    A --> S[Subagent spécialisé]
    S --> ST[Ses outils]
    S -. Résultat .-> A
```

```mermaid
flowchart TD
    O[Routeur / Orchestrateur] --> A[Agent recherche]
    O --> B[Agent rédaction]
    O --> C[Agent vérification]
```

L'agent simple réalise la mission ; le subagent reçoit une mission spécialisée ; le routeur sélectionne un agent adapté et un orchestrateur peut coordonner plusieurs missions. Les agents peuvent travailler en séquence ou en parallèle selon leurs dépendances. Ils ne nécessitent pas forcément des modèles différents.

| Tool | Subagent |
|---|---|
| Reçoit des arguments | Reçoit une mission |
| Réalise une opération définie | Peut choisir plusieurs opérations |
| Fonctionnalité spécifique | Peut posséder ses instructions, son contexte et ses outils |

Exemple : recherche, rédaction et vérification d'un rapport. Codex peut servir d'illustration de délégation lorsque cette fonctionnalité est disponible dans l'environnement utilisé.

### L. Runtime et déclencheurs

Le runtime est l'environnement logiciel où l'agent s'exécute : gestion des appels, de l'état et des ressources selon l'implémentation.

- **Chat-triggered :** demande utilisateur, par exemple préparer une synthèse.
- **Event-triggered :** événement, par exemple réception d'une réclamation.
- **Time-triggered :** horaire programmé, par exemple analyse quotidienne des ventes.

Un déclencheur ne rend pas un système agentique à lui seul. Une automatisation classique peut également être déclenchée par un événement ou un horaire.

### M. Quand utiliser un agent ?

| Besoin | Solution simple à envisager |
|---|---|
| Récupérer le prix d'un produit | API / fonction |
| Afficher des horaires fixes | FAQ / chatbot traditionnel |
| Rédiger un texte | LLM |
| Envoyer le même rapport quotidien | Automatisation classique |
| Traiter une réclamation complexe et variable | Agent IA |
| Rechercher, rédiger et vérifier un dossier complexe | Agent IA ou multi-agents |

```mermaid
flowchart TD
    B[Besoin] --> Q{Une opération prédéfinie ?}
    Q -->|Oui| A[API / fonction]
    Q -->|Non| W{Uniquement générer du contenu ?}
    W -->|Oui| M[LLM]
    W -->|Non| E{Étapes fixes et prévisibles ?}
    E -->|Oui| F[Automatisation]
    E -->|Non| G[Envisager un agent si raisonnement et adaptation utiles]
```

Critères : plusieurs étapes dépendantes, besoin de raisonnement, adaptation aux résultats et actions externes. Considérer coût, latence, fiabilité, complexité et supervision. Commencer par la solution la plus simple qui satisfait le besoin.

## 3. Démonstration interactive

Créer un simulateur HTML à données fictives avec trois scénarios sélectionnables. Afficher l'objectif, le contexte, l'action choisie, l'outil appelé, le résultat, la vérification et la décision de continuer ou d'arrêter. Prévoir précédent, suivant et recommencer. Montrer une véritable branche de retour dans la boucle et une validation humaine.

| Phase | Service client | Recherche | Organisation |
|---|---|---|---|
| Objectif | Traiter une réclamation | Préparer une synthèse | Organiser une réunion |
| Percevoir | Commande et règles | Sujet et sources | Participants et contraintes |
| Réfléchir | Évaluer l'éligibilité | Sélectionner les sources | Choisir un créneau |
| Agir | Consulter les commandes | Analyser les documents | Interroger les calendriers |
| Vérifier | Montant trop élevé | Sources contradictoires | Créneau indisponible |
| Adapter | Demander une approbation | Consulter une autre source | Chercher une alternative |
| Résultat | Dossier en attente de validation | Synthèse sourcée | Invitation préparée |

Ne pas présenter la simulation comme un véritable agent connecté à des services.

## 4. Plan des 20 diapositives — 30 minutes

| N° | Titre | Durée |
|---:|---|---:|
| 1 | Introduction : de la réponse à l'action | 1 min |
| 2 | IA, ML, Deep Learning et IA générative | 1 min |
| 3 | LLM : entraînement et inférence | 1 min |
| 4 | Chatbot, LLM, Function Calling et agent | 2 min |
| 5 | Définition d'un agent IA | 1 min |
| 6 | Les cinq capacités fondamentales | 1 min |
| 7 | Architecture générale | 2 min |
| 8 | Model | 1 min |
| 9 | Tools | 1 min |
| 10 | Function Calling | 1 min 30 |
| 11 | API et MCP | 2 min |
| 12 | Memory et Context | 2 min |
| 13 | Orchestration et boucle agentique | 2 min |
| 14 | Runtime et déclencheurs | 1 min |
| 15 | Guardrails et contrôle humain | 2 min |
| 16 | Agent simple, subagents et orchestrateur | 2 min |
| 17 | Cas d'utilisation | 1 min |
| 18 | Quand utiliser un agent ? | 1 min 30 |
| 19 | Démonstration interactive | 3 min |
| 20 | Quiz et conclusion | 1 min |
| | **Total** | **30 min** |

Le programme est dense : garder les détails dans les notes orateur et prévoir des questions supplémentaires en annexe si nécessaire.

## 5. Quiz de compréhension

1. Pourquoi un LLM avec un outil n'est-il pas nécessairement un agent ? — Un agent poursuit un objectif et peut adapter ses actions.
2. Quels sont les trois piliers du cours Google ? — Model, Tools, Orchestration.
3. Qui exécute une fonction demandée par le modèle ? — L'application ou le runtime, après contrôles.
4. MCP est-il un outil obligatoire ? — Non, c'est un protocole d'intégration.
5. Mémoriser une préférence modifie-t-il automatiquement les paramètres du LLM ? — Non.
6. Quelles sont les étapes de la boucle ? — Percevoir, réfléchir, agir, vérifier.
7. À quoi servent les guardrails ? — Encadrer et contrôler le comportement et les actions.
8. Quand une API simple suffit-elle ? — Lorsque l'opération est connue et ne nécessite pas de décision adaptative.
9. Quelle différence entre un outil et un subagent ? — Le premier fournit une opération, le second reçoit une mission et peut choisir ses actions.

Pour le quiz en direct, sélectionner deux ou trois questions ; conserver les autres pour la révision.

## 6. Exigences de design HTML

- HTML, CSS, JavaScript et SVG ; format 16:9 ; fonctionnement local.
- Identité visuelle moderne, sobre, professionnelle ; contraste élevé et typographie lisible sur vidéoprojecteur.
- Une idée principale par diapositive, sans longs paragraphes ; détails dans les notes orateur.
- Schémas génériques avant les exemples ; flux directionnels et légendes explicites.
- Animations pédagogiques progressives : appel d'outil, retour de résultat, récupération de mémoire, boucle, validation, délégation.
- Navigation clavier, plein écran, indicateur de progression, notes orateur et quiz interactif.
- Aucun débordement ; vérifier toutes les diapositives à différentes dimensions.

Palette indicative : Model `#6366F1`, Tools `#0D9488`, Memory `#3B82F6`, Guardrails `#D97706`, Orchestration `#475569`, Résultat `#16A34A`. Adapter le contraste des textes ; ne pas utiliser uniquement les couleurs pour communiquer les rôles.

## 7. Prompt prêt à transmettre à Codex

> Agis comme une équipe composée d'un expert IA, d'un formateur pour débutants, d'un UX/UI designer et d'un développeur frontend. Analyse la présentation HTML existante, le cours Google Agent Fundamentals et ce document. Refonde le contenu en suivant les sections 2 à 5 et les exigences visuelles de la section 6. Conserve une durée de 30 minutes et environ 20 diapositives, en français professionnel. Explique les concepts génériques avant leurs exemples et ne privilégie pas systématiquement les vols ou les réunions. Intègre les schémas sous forme de SVG lisibles et animés lorsque pertinent. Respecte les distinctions Model/Tools/Orchestration, Memory/Training, Tool/API/MCP/Function Calling, Tool/Subagent, autonomie/permissions. Intègre Guardrails, Human-in-the-loop, conditions d'arrêt, runtime et déclencheurs. Prépare une simulation fictive avec branche d'adaptation et un quiz conceptuel. Si les subagents sont disponibles, délègue la vérification pédagogique, l'exactitude technique, le design, l'implémentation et la revue finale à des agents spécialisés. Coordonne leurs modifications pour éviter les conflits. Vérifie le rendu de chaque diapositive, les interactions, le contraste et l'absence de débordement. Corrige les problèmes et fournis une synthèse des changements. Ne modifie pas uniquement le design : le contenu et la progression pédagogique sont prioritaires.

## 8. Checklist de validation

- [ ] Concepts expliqués indépendamment des exemples.
- [ ] Différences entre chatbot, LLM, Function Calling et agent claires.
- [ ] Architecture générique et rôles des composants corrects.
- [ ] Distinction API, Tool et MCP explicite.
- [ ] Stockage, récupération et contexte de mémoire expliqués.
- [ ] Mémoire distinguée de l'entraînement.
- [ ] Boucle avec retours, erreurs et conditions d'arrêt.
- [ ] Guardrails et validation humaine explicites.
- [ ] Architectures agentiques et déclencheurs présentés.
- [ ] Choix entre API, LLM, automatisation et agent expliqué.
- [ ] Exemples diversifiés et simulation fictive interactive.
- [ ] Quiz évaluant les principes plutôt qu'un scénario.
- [ ] Durée vérifiée et notes orateur disponibles.
- [ ] Lisibilité sur vidéoprojecteur et absence de débordement.

## 9. Sources et périmètre

Source principale : cours Google **Agent Fundamentals**, fourni dans `Pasted markdown.md` : capacités (lignes 236–252), architectures (324–334), distinction LLM/agents (374–437), architecture et boucle (438–624), choix de solution (665–812). Les garde-fous, les précisions de sécurité et les schémas constituent des compléments pédagogiques proposés. Le rendu HTML existant n'a pas été inspecté ici ; Codex devra vérifier les diapositives réelles. Le minutage a été ajusté par rapport à la proposition précédente pour totaliser effectivement 30 minutes. Les diagrammes Mermaid servent de spécifications à convertir en SVG dans le HTML.
