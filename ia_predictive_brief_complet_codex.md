# Brief Codex — Comprendre l’IA prédictive

## 1. Objectif et public

Créer une présentation HTML autonome en français professionnel, destinée à des débutants complets, sans prérequis en programmation ni en mathématiques. Durée cible : **15 minutes**, en complément de la formation sur les agents IA (30 minutes). Il s’agit d’une introduction conceptuelle, non d’un cours exhaustif de data science.

À la fin, le participant doit savoir expliquer ce qu’est l’IA prédictive, comment un modèle apprend à partir des données, distinguer classification et régression, comprendre entraînement et inférence, interpréter une prédiction avec prudence et différencier IA prédictive, générative et agentique.

### Direction pédagogique

- Présenter le principe général avant les exemples ; ne pas spécialiser la formation dans un seul métier.
- Utiliser des exemples quotidiens : prix d’un logement, spam, ventes, météo, maintenance.
- Introduire chaque terme avant de l’utiliser ; privilégier les explications visuelles.
- Distinguer les données, le modèle, ses paramètres, sa prédiction et la décision humaine ou logicielle.
- Les exemples numériques sont fictifs, sauf source réelle explicitement citée.
- Ne pas assimiler toute IA prédictive à une prévision du futur : une classification peut porter sur un état actuel inconnu.

## 2. Programme (15 minutes)

| Slide | Titre | Durée |
|---|---|---:|
| 01 | Comprendre l’IA prédictive | 30 s |
| 02 | Qu’est-ce que l’IA prédictive ? | 1 min |
| 03 | Les données : la matière première | 1 min |
| 04 | Comment une machine apprend | 1 min 30 |
| 05 | Les types de Machine Learning | 1 min |
| 06 | Régression : prédire une valeur | 1 min 30 |
| 07 | Classification : prédire une catégorie | 1 min 30 |
| 08 | Entraînement, test et inférence | 1 min 30 |
| 09 | Architecture et cycle de vie | 1 min |
| 10 | Fiabilité, risques et limites | 1 min 30 |
| 11 | Cas réels et comparaison des trois IA | 1 min |
| 12 | Quiz et conclusion | 1 min 30 |

## 3. Contenu complet des diapositives

### Slide 01 — Comprendre l’IA prédictive

**Texte écran**

> Apprendre du passé pour estimer l’inconnu.

IA prédictive — Les fondamentaux • 15 minutes • Concepts + démonstration interactive

**Notes orateur** : « Comment une application peut-elle estimer le prix d’une maison qu’elle n’a jamais vue, ou reconnaître un email indésirable ? Elle s’appuie sur des régularités apprises à partir de données. Nous allons comprendre ce mécanisme, sans écrire de code. »

**Visuel** : points de données qui convergent vers un modèle, puis une estimation ; animation légère. Pas de robot décoratif.

### Slide 02 — Qu’est-ce que l’IA prédictive ?

**Texte écran**

L’IA prédictive utilise des modèles pour estimer une valeur, une catégorie ou une probabilité à partir de données disponibles.

- Valeur : prix estimé d’un logement.
- Catégorie : email normal ou spam.
- Probabilité : risque de panne.

**Message clé** : prédire ne signifie pas connaître avec certitude.

**Notes orateur** : L’IA prédictive apprend souvent à partir de données historiques via le Machine Learning. Elle peut prévoir un résultat futur (ventes de demain) ou estimer une information actuelle inconnue (un email est-il frauduleux ?). Une prédiction peut être fausse. Des méthodes statistiques classiques peuvent également servir à prédire ; toute prévision n’est pas nécessairement de l’IA.

**Schéma** : nouvelles données → modèle prédictif entraîné → estimation. Montrer trois sorties possibles en parallèle.

### Slide 03 — Les données : la matière première

**Texte écran**

| Surface (m²) | Chambres | Prix observé (DH) |
|---:|---:|---:|
| 50 | 1 | 400 000 |
| 70 | 2 | 560 000 |
| 90 | 3 | 720 000 |
| 110 | 3 | 880 000 |

- **Features (variables d’entrée)** : surface, chambres.
- **Target (cible)** : prix observé à apprendre.
- Une donnée de mauvaise qualité peut entraîner une mauvaise prédiction.

**Notes orateur** : Ces quatre lignes sont une illustration fictive, pas un jeu de données suffisant pour entraîner un modèle immobilier fiable. Chaque ligne est une observation. Les entrées sont les informations fournies au modèle et la cible est le résultat connu lors de l’apprentissage supervisé. La localisation, l’état du logement et d’autres variables pourraient aussi être importants. Les données doivent être pertinentes, représentatives et correctement préparées.

**Visuel** : tableau avec accolades et annotations distinctes pour entrées et cible ; apparition progressive.

### Slide 04 — Comment une machine apprend

**Texte écran**

1. Le modèle produit une estimation.
2. On compare l’estimation à la réponse connue.
3. L’algorithme ajuste les paramètres pour réduire l’erreur.
4. Le processus se répète pendant l’entraînement.

**Exemple simplifié** : prix = surface × coefficient appris.

**Notes orateur** : Imaginez une maison de 50 m² vendue à 400 000 DH. Avec un coefficient initial de 6 000 DH/m², le modèle estime 300 000 DH. L’écart est de 100 000 DH. L’algorithme peut ajuster le coefficient en utilisant les erreurs de nombreuses observations. Ce n’est pas un humain qui corrige chaque réponse en production. Les paramètres sont des valeurs numériques apprises, pas une liste de réponses enregistrées. Cet exemple décrit un entraînement supervisé simplifié, pas tous les algorithmes possibles.

**Schéma Mermaid de référence (à transformer en SVG lisible)**

```mermaid
flowchart LR
 A[Données avec réponses connues] --> B[Modèle]
 B --> C[Prédiction]
 C --> D[Calcul de l’erreur]
 A --> D
 D --> E[Ajustement des paramètres]
 E --> B
```

**Animation** : afficher estimation initiale, valeur réelle, erreur, puis coefficient révisé. Préciser que les valeurs intermédiaires sont illustratives et que le modèle final ne garantit pas une erreur nulle.

### Slide 05 — Les types de Machine Learning

**Texte écran**

| Approche | Comment apprend-elle ? | Exemple |
|---|---|---|
| Supervisé | Avec des réponses connues | Estimer un prix |
| Non supervisé | Sans cible connue, découvrir des structures | Regrouper des clients |
| Par renforcement | À partir de récompenses liées aux actions | Apprendre à jouer |

**À retenir** : l’apprentissage supervisé est particulièrement courant pour les tâches prédictives de classification et de régression.

**Notes orateur** : Le supervisé apprend à relier entrées et réponses. Le non supervisé découvre des groupes ou structures sans étiquettes fournies. Le renforcement apprend une stratégie d’action à travers des récompenses. Ne pas présenter les trois comme trois méthodes obligatoires de l’IA prédictive. Ne pas confondre apprentissage par renforcement et boucle d’exécution d’un agent utilisant un LLM.

**Visuel** : trois illustrations : points étiquetés, groupes de points sans étiquettes, action/récompense. Pas de mathématiques avancées.

### Slide 06 — Régression : prédire une valeur numérique

**Texte écran**

Objectif : estimer une quantité numérique.

Exemples : prix, ventes, consommation électrique.

**Démonstration** : pour une surface de 80 m², le modèle illustratif estime 640 000 DH.

**Notes orateur** : La régression apprend une relation entre les entrées et une valeur numérique. La droite d’un modèle linéaire résume une tendance ; les observations réelles peuvent se trouver au-dessus ou au-dessous. Le modèle cherche une relation utile, pas nécessairement une droite passant par tous les points. D’autres modèles utilisent des relations non linéaires. Une maison peut coûter plus ou moins cher que l’estimation.

**Visuel interactif obligatoire** : graphique SVG avec axe X « Surface (m²) » et axe Y « Prix (DH) », points observés fictifs (50, 410000), (70, 535000), (90, 750000), (110, 865000), droite illustrative y = 8000x. Ne pas prétendre que cette droite a été ajustée sur ces points ; c’est un modèle prédéfini pour la démonstration. Curseur 50–110 m², pas de 5, estimation actualisée et projection verticale/horizontale. Valeur initiale 80 m². Afficher « Simulation — données et modèle illustratifs ». Afficher éventuellement un point réel hors droite et l’écart entre valeur réelle et estimation.

### Slide 07 — Classification : prédire une catégorie

**Texte écran**

Objectif : attribuer une catégorie à une observation.

Exemple : email normal ou spam.

Email → Modèle → Probabilité estimée de spam → Catégorie

**Notes orateur** : Le modèle peut estimer une probabilité ou un score à partir des caractéristiques du message. Le système applique un seuil pour choisir la catégorie. Un email légitime classé comme spam est un faux positif ; un spam classé comme normal est un faux négatif. Modifier le seuil peut changer le compromis entre ces deux erreurs.

**Visuel interactif obligatoire** : deux emails fictifs sélectionnables, scores prédéfinis 85 % et 30 %, seuil réglable de 0 à 100 %, initialement 50 %. Si score ≥ seuil, afficher « Spam », sinon « Normal ». Label explicite : scores simulés, aucun vrai modèle de classification n’est exécuté. Exemple 1 : « Gagnez un cadeau, cliquez ici ! » ; exemple 2 : « Voici le compte rendu de notre réunion. » Les scores ne constituent pas une analyse réelle des messages.

### Slide 08 — Entraînement, test et inférence

**Texte écran**

- **Entraînement (Training)** : apprendre les paramètres à partir des données.
- **Test (Evaluation)** : mesurer les performances sur des données non utilisées pour apprendre.
- **Inférence (Inference)** : utiliser le modèle entraîné sur une nouvelle donnée.

**Message clé** : utiliser un modèle ne signifie pas le réentraîner.

**Notes orateur** : On sépare les données d’apprentissage des données de test pour vérifier si le modèle fonctionne aussi sur des cas nouveaux. En pratique on peut aussi utiliser un ensemble de validation pour sélectionner le modèle avant le test final. Une fois entraîné, il peut estimer le prix d’un nouveau logement sans modifier ses paramètres. Si la prédiction est fausse, on peut corriger le résultat dans l’application sans modifier le modèle. Pour améliorer le modèle, il faut un processus dédié de collecte, évaluation et éventuellement réentraînement.

**Schéma** : deux voies : données d’entraînement → apprentissage → modèle entraîné ; données de test → modèle entraîné → mesure d’erreur ; nouvelle donnée → même modèle → prédiction. Animer les paramètres qui changent uniquement pendant l’entraînement.

### Slide 09 — Architecture et cycle de vie d’un système prédictif

**Texte écran**

Données → Préparation → Modèle → Prédiction → Décision / action

En production : surveiller les résultats et réentraîner si nécessaire.

**Notes orateur** : Le modèle est une partie du système, pas toute l’application. Un service peut recevoir des données, les préparer, appeler un modèle et afficher une estimation. Une règle métier ou un humain décide ensuite quoi faire. Un modèle prédictif ne devient pas agentique simplement parce qu’un programme exécute une action à partir de sa sortie. Le suivi des performances et la mise à jour des modèles font partie du cycle de vie souvent appelé MLOps. Ne pas approfondir le déploiement, le cloud ou les frameworks pendant cette initiation.

**Schéma** : pipeline générique en deux bandes : entraînement hors ligne ; utilisation en production. Relier surveillance → collecte de nouvelles données → réentraînement éventuel via une flèche pointillée. Expliquer que les mises à jour ne sont pas automatiques par défaut.

### Slide 10 — Fiabilité, risques et limites

**Texte écran**

- Erreur de prédiction : écart entre estimation et réalité.
- Biais : données non représentatives ou inégalités reproduites par le modèle.
- Surapprentissage (Overfitting) : bon sur les exemples appris, mauvais sur de nouveaux exemples.
- Dérive (Drift) : les données ou leurs relations changent avec le temps.

**Comment vérifier ?** Régression : erreur moyenne absolue (MAE). Classification : proportion de prédictions correctes (accuracy), complétée si nécessaire par d’autres mesures.

**Notes orateur** : Exemple de MAE : trois erreurs absolues de 10 000, 20 000 et 30 000 DH donnent une erreur moyenne de 20 000 DH. Une accuracy de 90 % signifie 90 réponses correctes sur 100 exemples testés, et non 90 % de certitude pour chaque nouvelle prédiction. Sur des classes très déséquilibrées, cette mesure peut être trompeuse : si 99 emails sur 100 sont normaux, un modèle disant toujours « normal » atteint 99 % mais ne détecte aucun spam. Utiliser des données de test représentatives, surveiller les erreurs et garder une supervision humaine pour les décisions sensibles. Une hallucination est surtout un terme employé pour l’IA générative ; ici parler d’erreur de prédiction, de biais et d’incertitude.

**Visuel** : comparer une courbe qui suit la tendance des points à une courbe excessivement sinueuse qui colle aux points d’apprentissage mais prédit mal de nouveaux points. Annoter « entraînement » et « test ». Afficher seulement les quatre risques et une mesure simple à l’écran ; conserver les détails de métriques dans les notes pour respecter le temps.

### Slide 11 — Cas réels et comparaison des trois IA

**Texte écran**

| IA prédictive | IA générative | IA agentique |
|---|---|---|
| Estime un résultat | Produit du contenu | Poursuit un objectif et adapte ses actions |
| Prévoir les ventes | Rédiger un rapport | Analyser les ventes, rechercher des causes et proposer des actions |

Autres cas d’utilisation prédictive : filtrage des spams, estimation de prix, risque de panne, détection de fraude.

**Notes orateur** : Ces approches sont complémentaires, pas une hiérarchie universelle. Un agent de gestion des stocks peut appeler un modèle de prévision des ventes comme outil, utiliser un modèle génératif pour produire un rapport et demander l’approbation d’un responsable avant une commande. Le modèle prédictif fournit une estimation, pas nécessairement une décision. Les LLM génèrent également du texte en prédisant des tokens ; la comparaison porte ici sur la finalité des applications, non sur une séparation absolue des techniques.

**Visuel** : trois cartes avec des icônes cohérentes, puis un mini-flux « Agent → outil de prévision → résultat → décision ». Si une capture réelle est disponible, illustrer par une interface de filtrage de spam ou une démonstration documentée de modèle prédictif. Ne pas inventer d’interface réelle ni utiliser d’image générée comme capture authentique. Une illustration générique bien étiquetée est acceptable si aucune capture vérifiable n’est disponible.

### Slide 12 — Quiz et conclusion

**Texte écran** : « Prédire, c’est estimer à partir de données, pas connaître l’avenir. »

**Quiz interactif** (réponse et explication après clic) :

1. Estimer le prix d’une maison est une tâche de : A. Classification ; B. Régression ; C. Génération de texte. **B** — la sortie est numérique.
2. Détecter un email spam est une tâche de : A. Classification ; B. Régression ; C. Réentraînement. **A** — on attribue une catégorie.
3. Quand un modèle entraîné prédit un nouveau résultat, est-il automatiquement réentraîné ? A. Oui ; B. Non. **B** — c’est l’inférence.
4. Si un modèle prédit une panne, la panne est-elle certaine ? A. Oui ; B. Non. **B** — une prédiction reste incertaine.

**Notes orateur** : Faire répondre le public avant d’afficher les solutions. Si le temps est limité, poser oralement les deux premières questions et laisser les deux autres en accès libre. Conclure avec trois idées : données de qualité, modèle entraîné, prédiction à vérifier. Transition vers l’IA générative et l’IA agentique.

## 4. Glossaire (notes ou annexe facultative, hors minutage)

- IA : ensemble de techniques permettant à des systèmes de réaliser des tâches associées à l’intelligence.
- Machine Learning : méthodes permettant à un modèle d’apprendre des régularités à partir de données ou d’expérience.
- Dataset : ensemble de données.
- Feature : variable d’entrée.
- Target / label : résultat connu que le modèle doit apprendre à estimer en apprentissage supervisé.
- Paramètres : valeurs internes apprises par le modèle.
- Training : phase d’apprentissage.
- Inference : phase d’utilisation du modèle.
- Régression : estimation d’une valeur numérique.
- Classification : attribution d’une catégorie.
- Overfitting : surapprentissage.
- Drift : changement dans les données ou les relations apprises.
- MLOps : pratiques pour mettre en production, surveiller et maintenir les systèmes de Machine Learning.

## 5. Cahier des charges HTML et identité visuelle

Conserver **la même identité orange que la présentation actuelle sur les agents IA**. Si le projet contient déjà une palette orange, réutiliser ses valeurs CSS exactes ; ne pas la remplacer par du turquoise, du violet ou une nouvelle identité. À défaut de fichier de référence orange accessible, utiliser provisoirement #EA7800 comme accent, avec texte anthracite et fonds blancs ou gris très clairs ; vérifier le contraste, notamment pour les petits textes (utiliser un orange plus foncé si nécessaire).

- Format 16:9 (1280 × 720 logique), mise à l’échelle responsive, lisibilité vidéoprojecteur.
- Même langage graphique que la présentation agentique : typographie, navigation, numérotation, pied de page, notes orateur.
- Créativité dans les compositions : graphiques, tableaux annotés, diagrammes, transitions progressives, sans multiplier les couleurs décoratives.
- Couleur orange pour accent, données mises en évidence, flux actifs ; gris et anthracite pour les éléments secondaires. Utiliser d’autres couleurs uniquement si leur sens est nécessaire (erreur/succès), avec labels explicites et contraste suffisant.
- Une idée principale par slide ; peu de texte visible, explications détaillées dans les notes.
- HTML/CSS/JavaScript/SVG, fonctionnement local sans backend ni connexion internet pour les démonstrations.
- Navigation clavier (flèches, espace), boutons précédent/suivant, plein écran, vue d’ensemble, notes orateur, progression, impression PDF avec une page par slide.
- Animations au service du raisonnement, compatibles avec prefers-reduced-motion.
- Graphiques avec titres, axes, unités, légendes et données lisibles. Pas de chiffres fictifs présentés comme mesures réelles.
- Quiz accessible au clavier, feedback immédiat, bouton de réinitialisation ; aucun envoi de données.
- Les démonstrations de régression et de classification doivent réagir réellement aux contrôles, sans prétendre exécuter un modèle appris en direct.

## 6. Mission de Codex — orchestration multi-agents

Tu es l’orchestrateur principal. Ton objectif est de livrer une présentation complète, exacte, créative et testée, et non seulement un plan ou une maquette. Utilise réellement les subagents si cette fonctionnalité est disponible. Ne simule pas leur utilisation et ne prétends pas avoir exécuté un test non réalisé. Si les subagents ne sont pas accessibles, applique les phases séquentiellement et signale cette limite dans le rapport final.

### 6.1 Entrées et livrables

- Ce Markdown : référence pédagogique et critères d’acceptation.
- La présentation agentique HTML/CSS existante : référence visuelle. Identifier le fichier orange réellement utilisé dans le projet ; si plusieurs versions existent, privilégier celle que l’utilisateur a désignée. Ne pas modifier les fichiers de référence.
- Livrer `ia-predictive.html`, ses éventuelles ressources locales, un README de lancement et `validation-ia-predictive.md` (résultats des tests, corrections, limites restantes).

### 6.2 Architecture de délégation

```mermaid
flowchart TD
 U[Brief Markdown et référence graphique] --> O[Codex orchestrateur]
 O --> P[Subagent 1 : expert IA et pédagogie]
 O --> D[Subagent 2 : designer UX/UI]
 P --> I[Orchestrateur : arbitrage et spécifications]
 D --> I
 I --> F[Subagent 3 : développeur frontend]
 F --> Q[Subagent 4 : reviewer QA indépendant]
 Q --> C[Orchestrateur : corrections]
 C --> V[Revalidation]
 V --> L[Livraison]
```

### 6.3 Phase 1 — Analyse parallèle (lecture seule)

Lancer les deux premiers subagents en parallèle et attendre leurs résultats avant l’implémentation.

**Subagent 1 — Expert IA et formateur**

- Lire le Markdown entier et vérifier les définitions, la progression et le niveau débutant.
- Vérifier les distinctions : données / paramètres / prédiction, training / test / inference, régression / classification, prédictif / génératif / agentique.
- Contrôler les formules, les valeurs des démonstrations, les axes et unités, les exemples de métriques et les conditions limites des interactions.
- Identifier le jargon, les erreurs scientifiques, les répétitions et les contenus trop longs pour 15 minutes.
- Livrer un rapport de recommandations par slide, avec priorité et correction proposée. Ne pas modifier le HTML.

**Subagent 2 — Designer UX/UI**

- Lire la référence visuelle existante et relever les couleurs CSS exactes, typographies, proportions et navigation.
- Conserver la même identité orange ; ne pas reprendre automatiquement une ancienne palette turquoise si la version orange est disponible.
- Proposer une composition visuelle distincte pour chacune des 12 slides : couverture, diagramme, tableau annoté, boucle d’apprentissage, graphique, comparaison, quiz.
- Définir une hiérarchie typographique, les marges, les couleurs sémantiques, les animations et les règles de lisibilité.
- Livrer une spécification visuelle par slide. Ne pas modifier le HTML.

### 6.4 Phase 2 — Arbitrage et développement

L’orchestrateur fusionne les recommandations, résout les contradictions et fixe le contenu et la palette avant de lancer le développement. Les modifications pédagogiques doivent préserver l’objectif, le niveau débutant et la durée. Les détails avancés restent dans les notes orateur.

**Subagent 3 — Développeur frontend**

- Construire les 12 diapositives à partir de la spécification validée, avec HTML/CSS/JS/SVG et ressources locales.
- Implémenter les deux démonstrations interactives, l’animation d’apprentissage, le quiz, les notes, la navigation, le plein écran, la vue d’ensemble et l’impression.
- Maintenir des calculs cohérents entre les résultats numériques et les graphiques (la droite, les projections et le point sélectionné doivent employer la même transformation des axes).
- Ne pas écraser la présentation agentique ; ne modifier que les fichiers attribués à cette mission.
- Livrer les fichiers et signaler les décisions, approximations et difficultés.

### 6.5 Phase 3 — Validation indépendante

**Subagent 4 — QA Reviewer** (ne pas lui confier la rédaction initiale du HTML)

- Ouvrir le résultat dans un navigateur si disponible, capturer les 12 diapositives et examiner chaque capture.
- Vérifier au format 16:9 et à une taille de fenêtre réduite : débordements, chevauchements, contrastes, lisibilité et cohérence orange.
- Tester la navigation clavier et boutons, la vue d’ensemble, les notes, le plein écran, le quiz, sa réinitialisation, les deux démonstrations et le mode impression.
- Tester la régression aux surfaces 50, 80 et 110 m² : 400 000, 640 000 et 880 000 DH. Vérifier l’alignement graphique des points et projections.
- Tester les scores de classification à des seuils inférieurs, égaux et supérieurs aux scores (30 % et 85 %) ; vérifier le changement de catégorie et les extrémités 0 % et 100 %.
- Vérifier la console JavaScript et l’absence de dépendances réseau nécessaires au lancement local.
- Vérifier la fidélité pédagogique et l’étiquetage des données fictives ; ne pas confondre une simulation interactive et une véritable inférence ML.
- Livrer une liste de défauts par slide, avec preuves, gravité (bloquant / majeur / mineur), étapes de reproduction et correction recommandée. Ne pas modifier les fichiers pendant la revue.

### 6.6 Phase 4 — Corrections et livraison

L’orchestrateur attribue les corrections à un seul éditeur par fichier, puis demande une nouvelle validation des éléments concernés et des fonctionnalités principales. Éviter les écritures concurrentes ; privilégier les missions indépendantes en parallèle et les étapes dépendantes en séquence.

Le rapport final doit indiquer les agents réellement utilisés, les fichiers livrés, les tests passés ou échoués, les captures réellement examinées, les choix effectués sans instruction explicite et les éventuels blocages. Ne pas déclarer une validation visuelle si aucun navigateur n’était disponible. Ne pas laisser un défaut bloquant sans le corriger ou le signaler explicitement.

Le niveau de raisonnement High peut être choisi pour les missions complexes si la configuration Codex le permet ; il ne constitue pas une exigence technique ni une garantie de qualité. La qualité et la clarté priment sur le nombre d’agents.

## 7. Checklist d’acceptation

- [ ] Le support est en français et autonome par rapport au cours agentique.
- [ ] Les 12 diapositives suivent une progression adaptée aux débutants.
- [ ] Les 15 minutes sont respectées (les approfondissements restent dans les notes).
- [ ] Les données, variables, cible et paramètres sont distingués.
- [ ] L’entraînement, le test et l’inférence sont correctement séparés.
- [ ] Classification et régression sont illustrées avec des exemples différents.
- [ ] Les limites et les métriques sont expliquées sans promesse de certitude.
- [ ] Le lien avec IA générative et agentique est exact et non exclusif.
- [ ] Les démonstrations sont fonctionnelles et identifiées comme simulations.
- [ ] Les captures réelles éventuelles sont authentiques et sourcées.
- [ ] L’identité orange du projet existant est conservée.
- [ ] Le quiz, les notes, la navigation et l’impression fonctionnent.
- [ ] Aucune diapositive ne déborde du cadre et les textes sont lisibles.

## 8. Périmètre et références

Ce support est une proposition pédagogique originale fondée sur les notions générales de Machine Learning et sur la continuité avec la formation agentique du projet. Aucun cours spécifique d’IA prédictive n’a été fourni pour établir un programme officiel. Les exemples chiffrés sont construits pour l’enseignement. Ne pas attribuer ce contenu à Google ni à AWS comme s’il s’agissait d’un support officiel. Si des ressources ou captures externes sont ajoutées, indiquer leur provenance et vérifier leur exactitude.
