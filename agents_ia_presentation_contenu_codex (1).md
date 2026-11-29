# CONTENU COMPLET POUR UNE PRÉSENTATION HTML

## Comprendre les agents IA : de zéro à l'action

**Public :** personnes sans prérequis technique  
**Durée cible :** 30 minutes exactement, incluant une courte interaction finale  
**Langue :** français accessible et professionnel  
**Format souhaité :** 20 diapositives HTML 16:9, graphiques et schémas simples, très peu de texte à l'écran, notes orateur complètes  
**Fil rouge :** « Organiser une réunion avec Sarah »  
**Source principale :** support fourni par l'utilisateur, cours Google « Agent Fundamentals » et « Introduction to AI Agents ».  
**Adaptation pédagogique :** les bases IA/ML/LLM, les précisions sur l'apprentissage et les règles de sécurité sont ajoutées pour rendre le contenu compréhensible aux vrais débutants. Ne pas présenter ces ajouts comme des citations textuelles du cours Google.

### Objectifs de la formation

À la fin, chaque participant doit pouvoir :

1. Expliquer simplement ce qu'est l'IA et ce qu'est un modèle de langage.
2. Distinguer un chatbot, un modèle de langage utilisant des outils et un agent IA.
3. Identifier les trois piliers d'un agent : **modèle, outils, orchestration**.
4. Expliquer la boucle **percevoir → réfléchir → agir → vérifier**.
5. Reconnaître les situations où un agent est utile et celles où une automatisation classique suffit.
6. Comprendre que l'autonomie dépend des **permissions, des contrôles et de la supervision humaine**.

### Règles de rédaction de l'écran

- Chaque diapositive contient : **titre, phrase clé, 2–4 points maximum ou schéma**, jamais les notes de présentation.
- Les **notes orateur** sont conservées dans le code HTML mais masquées en mode diaporama, accessibles en mode présentateur (par exemple touche `N`).
- Une seule idée centrale par diapositive. Éviter de commencer par des termes comme « MCP », « ReAct » ou « API » avant d'expliquer les bases.
- Les exemples illustrent des capacités *possibles si l'agent dispose des outils et permissions nécessaires*, et ne décrivent pas des opérations réellement exécutées.

---

# DIAPOSITIVES ET SCRIPT ORAL

## DIAPOSITIVE 01 — Titre et accroche

**Durée : 1 min**

**Titre à afficher :** Comprendre les agents IA  
**Sous-titre :** De l'intelligence qui répond à l'intelligence qui agit  
**Phrase à afficher :** « Et si une IA pouvait non seulement vous conseiller, mais aussi accomplir une tâche pour vous ? »

**Schéma demandé :** visuel en deux temps : à gauche, une bulle « Voici comment organiser votre réunion » ; à droite, un petit flux d'actions « Vérifier l'agenda → Proposer une heure → Préparer l'invitation ». Aucun robot humanoïde indispensable.

**Notes orateur :**
« Bonjour à toutes et à tous. Aujourd'hui, nous allons découvrir une nouvelle façon d'utiliser l'intelligence artificielle. Beaucoup connaissent déjà les outils qui répondent à des questions ou rédigent des textes. Mais imaginez un assistant capable de recevoir un objectif, de trouver les informations utiles, puis de réaliser plusieurs actions pour vous aider à atteindre cet objectif. C'est l'idée des agents IA. Nous allons l'expliquer sans programmation, à travers des situations de tous les jours. »

**Message à retenir :** L'enjeu n'est pas seulement de produire une réponse, mais de progresser vers un résultat.

---

## DIAPOSITIVE 02 — Ce que vous allez apprendre

**Durée : 30 s**

**Titre à afficher :** Notre parcours en 30 minutes  
**Contenu à afficher :**

1. Comprendre les bases de l'IA
2. Découvrir ce qui rend un agent différent
3. Voir son fonctionnement à travers un exemple
4. Savoir quand l'utiliser et comment garder le contrôle

**Schéma demandé :** frise de quatre étapes avec icônes simples « Ampoule → Conversation → Engrenages → Coche ».

**Notes orateur :**
« Notre objectif n'est pas de devenir développeur en trente minutes. Nous allons surtout acquérir une bonne intuition : ce que l'agent sait faire, comment il y arrive, et ce qu'il faut vérifier avant de lui confier une tâche. »

---

## DIAPOSITIVE 03 — IA, Machine Learning et IA générative

**Durée : 2 min**

**Titre à afficher :** Commençons par les bases : qu'est-ce que l'IA ?  
**Phrase à afficher :** L'IA est un ensemble de techniques permettant à des systèmes d'effectuer des tâches associées à l'intelligence humaine.

**Cartes à afficher :**

- **Intelligence artificielle (IA)** — Analyser, reconnaître, prédire ou aider à décider.
- **Machine Learning (ML)** — Apprendre des régularités à partir de données.
- **IA générative** — Produire du nouveau contenu : texte, image, audio, code.
- **LLM (grand modèle de langage)** — Modèle d'IA générative spécialisé dans le langage.

**Schéma demandé :** cercles ou rectangles imbriqués montrant « IA » englobant « Machine Learning », puis « IA générative », puis « LLM » comme exemple de modèle génératif. Ne pas faire apparaître « agents IA » comme une sous-classe d'entraînement : montrer leur relation sur une autre diapositive.

**Notes orateur :**
« Le mot IA regroupe beaucoup de technologies. Par exemple, détecter du spam ou reconnaître un visage peut faire appel à de l'IA. Le Machine Learning, ou apprentissage automatique, permet à un système de découvrir des motifs à partir d'exemples. L'IA générative, elle, crée du contenu : une explication, une image ou un brouillon d'e-mail. Un LLM, pour *Large Language Model*, est une catégorie de modèle génératif entraîné sur de très grandes quantités de textes et d'autres données. ChatGPT, Gemini ou Claude sont des produits qui donnent accès à des modèles de ce type. Les agents IA peuvent utiliser un tel modèle comme moteur de décision, mais ils ajoutent une organisation et des possibilités d'action. »

**Précision pédagogique :** Tous les systèmes d'IA ne sont pas génératifs, et tous les agents n'utilisent pas obligatoirement un LLM.

---

## DIAPOSITIVE 04 — Un LLM, comment cela fonctionne ?

**Durée : 1 min 30**

**Titre à afficher :** Comment une IA conversationnelle produit-elle une réponse ?  
**Phrase à afficher :** Un modèle de langage apprend des motifs durant son entraînement, puis génère une réponse à partir du contexte reçu.

**Trois blocs à afficher :**

1. **Entraînement** — Le modèle apprend des régularités à partir de données.
2. **Question** — Vous donnez une demande et un contexte.
3. **Réponse** — Le modèle prédit progressivement la suite la plus appropriée.

**Schéma demandé :** « Données d'entraînement → Modèle entraîné → Question : “Explique la météo” → Réponse ». Séparer l'entraînement de l'utilisation quotidienne par une ligne verticale.

**Notes orateur :**
« Avant que nous utilisions un LLM, il a suivi une phase d'entraînement. Ses paramètres numériques ont été ajustés pour apprendre des régularités présentes dans de nombreux exemples. Quand vous posez une question, il utilise ces paramètres et le contexte de la conversation pour produire une réponse morceau par morceau. Il ne consulte pas automatiquement tous les sites web et ne modifie pas normalement ses paramètres à chaque message. C'est important : le fait qu'un agent se souvienne d'une information ou corrige son plan ne veut pas dire qu'il réentraîne le modèle. »

**Message à retenir :** Répondre avec intelligence n'est pas la même chose qu'agir dans le monde.

---

## DIAPOSITIVE 05 — Chatbot, LLM et agent IA

**Durée : 2 min**

**Titre à afficher :** Trois expériences, trois niveaux d'action  
**Contenu à afficher sous forme de comparaison :**

| Système | Ce qu'il fait principalement | Exemple |
|---|---|---|
| Chatbot à règles | Suit des réponses et parcours prédéfinis | « Tapez 1 pour connaître les horaires. » |
| Assistant IA conversationnel | Comprend une demande et propose une réponse | « Voici comment organiser une réunion. » |
| Agent IA | Poursuit un objectif avec des étapes et des outils | « Je recherche des créneaux et prépare l'invitation. » |

**Phrase clé :** Répondre ≠ Exécuter une tâche.

**Schéma demandé :** trois colonnes grand format avec « Script », « Conseils », « Actions ». La troisième montre calendrier et e-mail reliés à l'agent.

**Notes orateur :**
« Un chatbot traditionnel peut être très utile, mais il suit souvent un parcours de réponses prévu à l'avance. Un assistant conversationnel moderne est beaucoup plus souple : il explique, rédige et propose un plan. L'agent va plus loin : il peut décider de consulter un calendrier, vérifier des disponibilités, proposer un créneau et préparer une invitation. Attention à une nuance : certains chatbots modernes utilisent déjà un LLM et des outils. La vraie différence n'est donc pas l'interface de chat, mais le degré d'autonomie et la capacité à mener un objectif à travers plusieurs étapes. »

---

## DIAPOSITIVE 06 — Définition d'un agent IA

**Durée : 1 min 30**

**Titre à afficher :** Alors, qu'est-ce qu'un agent IA ?  
**Définition à afficher en grand :** Un agent IA est un système capable de poursuivre un objectif, de décider des prochaines étapes et d'utiliser des outils pour agir, dans des limites définies.

**Quatre mots-clés à afficher :**

- **Objectif** — Ce qu'on souhaite obtenir.
- **Autonomie** — Choisir certaines étapes sans nouvelle instruction à chaque fois.
- **Outils** — Accéder à des informations ou exécuter des actions.
- **Adaptation** — Ajuster le plan si la situation change.

**Schéma demandé :** « Objectif utilisateur → Agent IA → Résultat », avec « outils » et « environnement » connectés au centre.

**Notes orateur :**
« Vous ne dites plus nécessairement à la machine : clique ici, puis ouvre ce menu, puis copie cette information. Vous lui donnez un objectif et elle choisit certaines étapes, dans les limites que vous avez autorisées. C'est le sens de l'autonomie. Cela ne signifie pas que l'agent est indépendant de tout contrôle ou qu'il doit tout faire sans validation. Il reste un logiciel configuré pour une mission précise. »

---

## DIAPOSITIVE 07 — Notre exemple fil rouge : organiser une réunion

**Durée : 1 min 30**

**Titre à afficher :** Un exemple que tout le monde connaît  
**Demande utilisateur en bulle :** « Organise une réunion de 30 minutes avec Sarah la semaine prochaine. »

**Étapes visibles :**

1. Identifier Sarah.
2. Consulter les disponibilités autorisées.
3. Trouver un créneau commun.
4. Préparer ou envoyer l'invitation selon les permissions.
5. Confirmer le résultat.

**Schéma demandé :** ligne horizontale de cinq cartes avec icônes « Contact → Calendrier → Horloge → Invitation → Confirmation ». Badge discret « Simulation ».

**Notes orateur :**
« Si je demande à un chatbot de m'aider à organiser une réunion, il peut me conseiller d'ouvrir mon agenda, de chercher une plage libre et d'écrire un e-mail. Si je demande la même chose à un agent relié à mon calendrier et à mes contacts, il peut effectuer ces recherches lui-même. Il peut ensuite préparer l'invitation et, si la permission existe, l'envoyer. Nous utilisons cet exemple pendant toute la présentation, car il montre simplement ce que signifient objectif, outils et autonomie. »

---

## DIAPOSITIVE 08 — Les capacités d'un agent IA

**Durée : 1 min 30**

**Titre à afficher :** Les cinq capacités importantes  
**Contenu à afficher en cinq cartes :**

1. **Autonomie** — Avancer vers un objectif.
2. **Raisonnement et planification** — Choisir les étapes utiles.
3. **Utilisation d'outils** — Consulter et agir dans des applications.
4. **Compréhension du contexte** — Tenir compte des informations disponibles.
5. **Adaptation** — Corriger le plan grâce aux résultats observés.

**Schéma demandé :** cinq cartes autour d'un centre « Agent IA ». La carte « Adaptation » peut afficher une petite flèche de retour.

**Notes orateur :**
« Le cours de Google présente l'autonomie, la planification, l'apprentissage continu, la perception de l'environnement et l'usage d'outils comme des caractéristiques essentielles. Pour un public débutant, retenons que l'agent est capable d'avancer, de comprendre les informations qu'il reçoit, d'agir et de réajuster sa méthode. Dans le contexte de cette formation, “apprendre” signifie souvent utiliser le retour d'une action ou conserver du contexte ; ce n'est pas nécessairement une modification du modèle lui-même. »

---

## DIAPOSITIVE 09 — L'architecture : trois piliers

**Durée : 2 min**

**Titre à afficher :** De quoi un agent IA est-il constitué ?  
**Phrase à afficher :** Modèle + Outils + Orchestration = la base d'un système agentique.

**Trois grandes cartes :**

- **Le modèle : le cerveau** — Comprend, raisonne et choisit.
- **Les outils : les mains** — Récupèrent des données et réalisent des actions.
- **L'orchestration : le chef d'orchestre** — Organise les étapes et vérifie leur enchaînement.

**Sous-texte discret :** Le contexte et la mémoire fournissent les informations utiles aux trois éléments.

**Schéma demandé :** diagramme triangulaire : Modèle ↔ Orchestration ↔ Outils, objectif entrant en haut, résultat en bas ; « contexte / mémoire » sous forme de bande transversale.

**Notes orateur :**
« Pour comprendre l'agent, il suffit de retenir trois briques. Le modèle aide à comprendre la demande et à décider quoi faire. Les outils lui permettent de lire un agenda, d'interroger un service ou de préparer un e-mail. L'orchestration supervise le processus : quelle étape d'abord, quelle action ensuite, comment vérifier la réponse et que faire si quelque chose échoue. Le cours Google insiste sur ces trois piliers. Il aborde également la mémoire et le contexte, indispensables pour que le système sache où il en est. »

---

## DIAPOSITIVE 10 — Le modèle : le cerveau

**Durée : 1 min 30**

**Titre à afficher :** 1. Le modèle comprend et propose un plan  
**Contenu à afficher :**

**Demande :** « Trouve une heure pour ma réunion avec Sarah. »

**Ce que le modèle peut déterminer :**

- « Je dois chercher les disponibilités. »
- « Je dois comparer les agendas. »
- « Je dois proposer un créneau compatible. »

**Schéma demandé :** grande bulle de demande à gauche ; carte « Modèle » au centre ; trois mini cartes de décisions à droite. Mettre un petit éclairage visuel sur l'idée « Comprendre ≠ avoir déjà accès à l'agenda ».

**Notes orateur :**
« Le modèle ressemble au cerveau dans notre analogie. Il comprend que “organiser une réunion” implique plusieurs opérations. Il peut décider que la première information utile est la disponibilité des participants. Mais il ne possède pas magiquement votre calendrier. S'il n'est pas connecté à un outil prévu pour cela, il peut seulement vous expliquer la démarche. Le raisonnement du modèle et les actions du système sont deux choses différentes. »

---

## DIAPOSITIVE 11 — Les outils : les mains

**Durée : 1 min 30**

**Titre à afficher :** 2. Les outils permettent d'agir  
**Contenu à afficher :**

| Outil | Action possible |
|---|---|
| Calendrier | Lire les créneaux libres, créer un événement |
| Messagerie | Préparer ou envoyer une invitation |
| Recherche | Trouver une information récente |
| Base de données | Consulter une fiche autorisée |

**Micro-définition :** Une **API** permet à des logiciels de communiquer ; **MCP** est un protocole qui peut faciliter l'accès de modèles à des outils et à leur description.

**Schéma demandé :** agent central avec quatre prises ou connexions vers « Calendrier », « E-mail », « Web », « Données ». Les liens symbolisent des intégrations autorisées et non un accès universel.

**Notes orateur :**
« Dans le monde réel, l'agent a besoin d'outils. Un outil peut lire des données, exécuter une recherche ou déclencher une action dans une application. Une API est une interface qui permet à deux logiciels de communiquer. Le cours Google évoque aussi MCP, *Model Context Protocol*, un standard qui aide les applications d'IA à découvrir et utiliser des outils via des interfaces structurées. Pas besoin de mémoriser cet acronyme aujourd'hui : l'essentiel est de comprendre qu'un agent n'agit que lorsqu'une intégration existe et qu'il dispose des permissions nécessaires. »

---

## DIAPOSITIVE 12 — L'orchestration et la boucle agentique

**Durée : 2 min**

**Titre à afficher :** 3. L'orchestration : observer, décider, agir, vérifier  
**Schéma central à afficher :**

```text
                 ┌──────────────┐
                 │ 1. PERCEVOIR │
                 └──────┬───────┘
                        ↓
                 ┌──────────────┐
                 │ 2. RÉFLÉCHIR │
                 └──────┬───────┘
                        ↓
                 ┌──────────────┐
                 │   3. AGIR    │ ──→ Outil
                 └──────┬───────┘
                        ↓
                 ┌──────────────┐
                 │ 4. VÉRIFIER  │
                 └──────┬───────┘
                        ↓
                 Objectif atteint ?
                    ↙         ↘
                  Non         Oui
                   ↖          ↓
                 Recommencer  Résultat
```

**Quatre petites légendes :**

- **Percevoir** : recueillir les informations.
- **Réfléchir** : choisir une prochaine étape.
- **Agir** : utiliser l'outil approprié.
- **Vérifier** : observer le résultat, corriger ou terminer.

**Notes orateur :**
« Voici le principe le plus important de la formation : la boucle agentique. D'abord, l'agent perçoit les informations nécessaires. Ensuite, il réfléchit à l'étape la plus appropriée. Puis il agit avec un outil, par exemple en consultant un agenda. Enfin, il vérifie si l'action a réussi et si le but est atteint. Si Sarah n'est pas libre au créneau choisi, l'agent peut chercher une autre possibilité. Cette boucle continue jusqu'à la réussite, une limite fixée, une erreur ou une demande de validation humaine. La capacité à vérifier et à adapter la suite fait une grande différence. »

---

## DIAPOSITIVE 13 — Exemple complet : une réunion qui se complique

**Durée : 2 min**

**Titre à afficher :** Que fait l'agent quand le premier plan échoue ?  
**Contenu à afficher, animé étape par étape :**

1. **Objectif** — « Réunion de 30 minutes avec Sarah. »
2. **Recherche** — Lundi à 10 h semble possible.
3. **Vérification** — Sarah n'est pas disponible.
4. **Adaptation** — Chercher un autre créneau.
5. **Résultat** — Mardi à 14 h est proposé.
6. **Validation** — Une invitation peut être préparée ou envoyée selon les droits accordés.

**Schéma demandé :** mini scénario animé : rendez-vous initial « indisponible » barré, flèche de retour vers recherche, puis rendez-vous alternatif en surbrillance. Mention visible « Données fictives pour la démonstration ».

**Notes orateur :**
« Imaginons que le premier créneau choisi ne convienne pas à Sarah. Une automatisation très rigide pourrait simplement s'arrêter en affichant une erreur. Un agent peut interpréter la réponse de l'outil, comprendre que le premier choix ne fonctionne pas, et continuer sa recherche. Il peut explorer les autres jours, comparer les options puis proposer un résultat. Ce petit exemple réunit presque tout ce que nous avons appris : un objectif, un modèle qui décide, des outils, une boucle d'orchestration et une adaptation. Notez que trouver une heure n'autorise pas forcément à envoyer une invitation : l'action finale dépend des permissions. »

---

## DIAPOSITIVE 14 — Le contexte et la mémoire

**Durée : 1 min 30**

**Titre à afficher :** Comment l'agent sait-il où il en est ?  
**Phrase clé :** La mémoire conserve des informations utiles à la tâche ; elle ne correspond pas nécessairement à un nouvel entraînement du modèle.

**Trois cartes :**

- **Contexte immédiat** — « Nous organisons une réunion avec Sarah. »
- **Mémoire de travail** — « Lundi 10 h a déjà été refusé. »
- **Mémoire persistante (si configurée)** — « L'utilisateur préfère les réunions l'après-midi. »

**Schéma demandé :** dossier « Contexte » alimentant la boucle agentique ; trois petites fiches avec les exemples. Mettre une petite note « Selon la configuration et les autorisations ».

**Notes orateur :**
« Pour garder une suite logique, l'agent a besoin de contexte. Pendant notre exemple, il doit se souvenir du nom de Sarah, de la durée prévue et du créneau déjà refusé. Certains systèmes ont également une mémoire persistante, configurée pour retenir des préférences utiles entre plusieurs sessions. Cela peut éviter de répéter les mêmes informations. Mais gardons la distinction essentielle : conserver une préférence n'est pas équivalent à entraîner un modèle et à changer ses paramètres internes. La mémoire doit aussi être gérée avec soin pour protéger les données personnelles. »

---

## DIAPOSITIVE 15 — Un agent ou plusieurs agents ?

**Durée : 1 min 30**

**Titre à afficher :** Plusieurs agents peuvent se répartir le travail  
**Exemple à afficher :** « Traiter une demande de remboursement »

**Schéma demandé :**

```text
Client demande un remboursement
                ↓
        Agent coordinateur
          /           \
         ↓             ↓
Agent vérification   Agent exécution
(Commande, règles)  (Remboursement autorisé)
          \           /
           ↓         ↓
       Confirmation au client
```

**Trois rôles à afficher :**

- **Coordinateur** : découpe et distribue les tâches.
- **Vérificateur** : contrôle le dossier et la politique de remboursement.
- **Exécutant** : agit uniquement si les conditions et autorisations sont réunies.

**Notes orateur :**
« Un seul agent suffit à beaucoup de petites missions. Pour une tâche plus complexe, il peut faire appel à des agents spécialisés. Le cours Google prend l'exemple d'un remboursement : un agent coordonne, un autre vérifie les règles et les informations de commande, puis un autre peut effectuer l'action autorisée et préparer une confirmation. Cela s'appelle une collaboration multi-agents. Ce n'est pas toujours préférable : multiplier les agents ajoute aussi de la complexité, du coût et des risques d'erreur. »

---

## DIAPOSITIVE 16 — Des applications dans la vie quotidienne et au travail

**Durée : 1 min**

**Titre à afficher :** À quoi les agents IA peuvent-ils servir ?  
**Quatre cartes à afficher :**

- **Service client** — Rechercher une commande, vérifier une politique de retour, préparer une réponse.
- **Organisation** — Rechercher des créneaux, coordonner des invitations.
- **Recherche** — Consulter plusieurs sources, organiser des résultats, préparer un résumé.
- **Activités d'entreprise** — Consolider des données autorisées et préparer un rapport récurrent.

**Schéma demandé :** quatre scénettes ou pictogrammes : colis, calendrier, loupe, graphique. Présenter les actions comme exemples possibles, pas comme promesses automatiques.

**Notes orateur :**
« Le principal avantage apparaît dans les missions à plusieurs étapes. Un agent peut faciliter le suivi d'un dossier client, aider à planifier une réunion ou assembler des informations venant de plusieurs sources pour produire une synthèse. Chaque cas dépend toutefois des outils connectés, de la qualité des données, des autorisations et de la capacité à vérifier le résultat. Ce ne sont pas des capacités universelles ou garanties pour tous les agents. »

---

## DIAPOSITIVE 17 — Quand utiliser un agent IA ?

**Durée : 2 min**

**Titre à afficher :** Un agent n'est pas toujours la meilleure solution  
**Comparaison à afficher :**

| Situation | Solution souvent suffisante |
|---|---|
| Afficher les horaires d'ouverture | FAQ ou chatbot simple |
| Envoyer chaque lundi le même message | Automatisation classique |
| Répondre à une question de culture générale | Assistant IA / LLM |
| Traiter un retour client dont le contexte varie | Agent IA avec outils et contrôles |

**Arbre de décision demandé :**

```text
La tâche suit-elle toujours exactement les mêmes étapes ?
          ├─ Oui → Automatisation classique
          └─ Non
              ↓
Faut-il comprendre la situation et adapter le plan ?
          ├─ Non → Procédure ou outil simple
          └─ Oui
              ↓
Faut-il agir en plusieurs étapes avec des outils ?
          ├─ Non → Assistant IA / LLM
          └─ Oui → Agent IA à envisager
```

**Notes orateur :**
« Un principe important du cours Google : il ne faut pas créer un agent pour tout. Si nous devons simplement afficher les horaires d'ouverture, une page FAQ fonctionne très bien. Si nous devons envoyer le même message tous les lundis, une automatisation classique sera généralement plus simple et plus fiable. En revanche, si la tâche est imprévisible, nécessite plusieurs décisions et implique des actions dans différents outils, l'approche agentique peut apporter de la valeur. Il faut toujours comparer les bénéfices au coût, à la rapidité, à la complexité et aux risques. »

---

## DIAPOSITIVE 18 — Les limites et la sécurité

**Durée : 1 min 30**

**Titre à afficher :** Autonome ne veut pas dire sans contrôle  
**Quatre règles à afficher :**

1. **Vérifier** — Un modèle peut se tromper ou mal interpréter une situation.
2. **Limiter les accès** — Ne donner que les permissions nécessaires.
3. **Demander l'accord** — Faire valider les actions sensibles : paiement, suppression, envoi important.
4. **Garder une trace** — Pouvoir comprendre ce qui a été fait et arrêter l'exécution.

**Schéma demandé :** « Agent → Action envisagée → Autorisation / Validation → Exécution → Contrôle », avec un cadenas et une personne à l'étape de validation.

**Notes orateur :**
« L'autonomie d'un agent doit être encadrée. Un modèle peut produire une mauvaise interprétation et un outil peut échouer. Nous ne devons donc pas donner à un agent des accès inutiles. Une action à enjeu, comme réaliser un paiement ou supprimer une donnée, doit être protégée par des autorisations et, selon le risque, une validation humaine. Il est également important de garder des traces, de fixer des limites de coût et de permettre l'arrêt de l'agent. L'objectif est de déléguer intelligemment, pas de perdre le contrôle. »

**Précision :** Ces bonnes pratiques de sécurité sont un complément pédagogique au contenu du cours.

---

## DIAPOSITIVE 19 — Quiz express

**Durée : 1 min 30**

**Titre à afficher :** Avez-vous compris le principe des agents IA ?  
**Questions interactives à afficher une par une :**

**Q1.** Un système qui rédige un e-mail est-il automatiquement un agent IA ?  
A. Oui · **B. Non**

**Q2.** Quelle partie permet à un agent de consulter un calendrier ?  
A. Les paramètres du modèle · **B. Un outil connecté** · C. Le titre de la demande

**Q3.** Sarah n'est pas libre au premier créneau. Que peut faire l'agent ?  
A. Inventer une disponibilité · **B. Vérifier d'autres créneaux** · C. Envoyer l'invitation quand même

**Schéma demandé :** trois mini QCM interactifs avec affichage de la bonne réponse après clic. Utiliser une réponse explicative courte pour chaque question.

**Explications à révéler :**

- Q1 : Rédiger un texte n'implique pas la gestion autonome d'un objectif ni une action externe.
- Q2 : L'accès au calendrier vient d'un outil et d'une autorisation.
- Q3 : L'agent peut adapter son plan d'après le retour de l'outil.

**Notes orateur :**
« Vérifions trois idées. Une réponse bien rédigée ne suffit pas à parler d'agent. Les outils sont les connexions qui rendent l'action possible. Et l'adaptation après un obstacle est une capacité centrale. »

---

## DIAPOSITIVE 20 — Conclusion

**Durée : 30 s**

**Titre à afficher :** Retenez cette formule  
**Texte central en grand :** **Agent IA = Modèle + Outils + Orchestration**  
**Sous-texte :** Soutenus par le contexte, la mémoire et les contrôles adaptés.

**Phrase finale :** « Une IA peut vous expliquer comment faire. Un agent IA peut aussi vous aider à le faire. »

**Schéma demandé :** reprise du diagramme à trois piliers du slide 09, simplifié et lumineux, avec « Objectif → Actions contrôlées → Résultat ».

**Notes orateur :**
« Retenez surtout la différence entre répondre et agir. L'intelligence du modèle, les connexions des outils et l'organisation des étapes peuvent permettre à un système de poursuivre un objectif. Et pour un bon usage, on commence simple et on conserve le contrôle humain là où il est nécessaire. Merci ! »

---

# SYNTHÈSE DES DURÉES

| Diapositive | Durée |
|---|---:|
| 01 Accroche | 1:00 |
| 02 Parcours | 0:30 |
| 03 Bases IA | 2:00 |
| 04 LLM | 1:30 |
| 05 Comparaison | 2:00 |
| 06 Définition | 1:30 |
| 07 Réunion | 1:30 |
| 08 Capacités | 1:30 |
| 09 Architecture | 2:00 |
| 10 Modèle | 1:30 |
| 11 Outils | 1:30 |
| 12 Boucle | 2:00 |
| 13 Scénario | 2:00 |
| 14 Mémoire | 1:30 |
| 15 Multi-agents | 1:30 |
| 16 Applications | 1:00 |
| 17 Choix de solution | 2:00 |
| 18 Sécurité | 1:30 |
| 19 Quiz | 1:30 |
| 20 Conclusion | 0:30 |
| **TOTAL** | **30:00** |

---

# INSTRUCTIONS À DONNER À CODEX POUR CRÉER LE HTML

Construis une **présentation HTML complète et autonome** à partir des 20 diapositives ci-dessus. Le texte des sections « Titre à afficher », « Contenu à afficher » et « Schéma demandé » est la source de la partie projetée ; les sections « Notes orateur » constituent les **speaker notes**, invisibles au public.

## Direction artistique

- Style : professionnel, moderne, clair, adapté à des personnes qui n'ont jamais étudié l'IA.
- Format : diaporama 16:9 responsive, adapté au vidéoprojecteur et à l'écran d'ordinateur.
- Palette proposée : bleu nuit `#0B1220`, blanc cassé `#F8FAFC`, turquoise `#2DD4BF`, accent ambre `#F59E0B` ; utiliser les accents avec parcimonie. Possible variante fond clair.
- Typographie : hiérarchie nette ; titres larges, corps suffisamment gros (en général >= 25 px sur un écran desktop plein format).
- Dessiner les schémas avec **HTML/CSS/SVG**, pas avec des images aléatoires ni des captures de texte.
- Garder le même langage visuel pour le modèle, les outils, l'orchestration, la mémoire et l'humain dans toutes les diapositives.
- Bannir les murs de texte, la surcharge d'icônes et les illustrations purement décoratives.

## Comportement

- Navigation au clavier avec flèches gauche/droite, espace, et boutons discrets précédent/suivant.
- Barre de progression et numéro de diapositive.
- Mode plein écran au besoin.
- Mode notes présentateur activable avec `N`, distinct de la diapositive projetée.
- Animations progressives uniquement là où elles enseignent réellement : diapositive 12 pour la boucle, 13 pour l'échec et l'adaptation, 19 pour révéler les réponses.
- Les interactions du quiz doivent fonctionner sans serveur.
- Prévoir un mode impression/PDF lisible si possible.
- Ne pas utiliser de fausses données présentées comme réelles, ni faire croire qu'un calendrier ou une messagerie est connecté.
- Tout doit fonctionner **localement**, sans internet, dans `index.html`, `styles.css` et `script.js` ou un unique `index.html` si plus pratique.

## Vérification finale obligatoire

Après génération, passe en revue **chaque diapositive** et corrige les débordements, superpositions et textes trop petits. Vérifie que le contenu projeté reste fidèle aux formulations de ce document, que le quiz fonctionne, que le slide 12 montre une vraie boucle et non une simple ligne, que les scripts orateur sont accessibles, et que la présentation reste compréhensible sans vocabulaire technique.

## Mention de source

Dans la dernière diapositive ou dans les crédits : **« Contenu adapté du cours Google Agent Fundamentals, avec simplifications et compléments pédagogiques pour débutants. »** Ne pas laisser entendre qu'il s'agit d'une présentation officielle de Google.

---

# POINTS DE VIGILANCE POUR LE FORMATEUR

- **Ne pas confondre amélioration en cours de tâche et réentraînement.** Un agent peut changer de plan après un résultat ; cela ne signifie pas que les paramètres du LLM ont changé.
- **Ne pas dire que les agents agissent sans restriction.** Ils dépendent de leurs outils, droits, conditions et validations.
- **Ne pas affirmer que tous les chatbots sont à règles.** Certains assistants conversationnels modernes utilisent des modèles et des outils ; le critère distinctif d'un agent est surtout la poursuite autonome d'un objectif.
- **Ne pas faire de MCP un prérequis.** C'est une notion secondaire, citée seulement pour expliquer l'existence de connecteurs standards.
- **Ne pas présenter les exemples comme des actions réelles.** Les horaires et résultats de réunion sont fictifs et servent à l'apprentissage.
