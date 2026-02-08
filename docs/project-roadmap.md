# Project Reference — Planning Engine (System Design Rails)

Ce repo est un **projet de référence** pour progresser “senior-like” :
- poser les bonnes questions
- documenter des hypothèses
- prendre des décisions et assumer des trade-offs
- construire un système **évolutif**, sans se disperser

Le but n’est pas de faire un produit “sexy”.
Le but est de produire un système **compréhensible, testable, justifiable**,
avec une progression par paliers.

---

## 0. Résumé

**Objet :** un **moteur de planification** (planning engine) qui prend des tâches + contraintes + règles,
et retourne un planning + des explications (et les raisons des échecs).

**Approche :**
- Palier 1 : **System design uniquement** (zéro code)
- Palier 2 : MVP **implémenté**, règles hardcodées, fenêtre de disponibilité **fixe**
- Palier 3 : extension réaliste (config, conflits, observabilité, etc.), sans exploser le scope

---

## 1. Pourquoi ce projet existe

Ce projet sert à passer d’un apprentissage “concepts isolés” à :
- des décisions réelles
- des contraintes explicites
- une architecture qui évolue
- des compromis assumés

Ce projet est volontairement :
- **vertical** (un seul système central)
- **progressif** (3 paliers)
- **documenté** (décisions + limites)

---

## 2. Définition — Qu’est-ce qu’un moteur de planification ?

Un moteur de planification fait 3 choses :

1) **Prend des inputs**
- des items planifiables (tâches)
- des contraintes (fenêtre de disponibilité, durées)
- des règles (limites, interdictions, buffers)

2) **Calcule une sortie**
- un planning (slots [start,end] associés à des tâches)
- une liste des tâches non planifiées

3) **Explique ses décisions**
- pourquoi une tâche a été placée à tel moment
- pourquoi une tâche a été rejetée (raison standardisée)

Le cœur du système n’est pas le CRUD.
Le cœur du système est la **logique de décision** et la gestion des **contraintes**.

---

## 3. Scope global & Non-goals (anti-dispersion)

### Scope (ce projet fait)
- Planification “jour” (day plan)
- Contraintes temporelles (fenêtre, collisions, buffers)
- Règles métier (limites, interdictions)
- Sortie explicable (raison des refus)

### Non-goals (ce projet ne fait pas)
- UI avancée / app mobile
- collaboration temps réel
- IA / optimisation globale complexe dès le début
- microservices “par principe”
- multi-plateforme

---

## 4. Rails — checklist “senior” (référence)

La checklist complète est dans :
- `docs/questions-senior.md`

Règle importante :
> Si une réponse n’est pas connue, on écrit une hypothèse explicite, un risque, et un plan d’évolution.

---

## 5. Paliers (Plan complet)

## Palier 1 — System Design (Design Only / Zéro code)

### Objectifs
- Définir le problème, le scope et les non-goals
- Formaliser FR + NFR
- Chiffrer des ordres de grandeur (même approximatifs)
- Définir modèle de données conceptuel
- Proposer API / contrats et erreurs
- Écrire décisions + trade-offs + limites

### Livrables
- `docs/palier-1-system-design.md`
- `docs/decisions/` (ADR légers)
- diagrammes (optionnel) : flux / modèle / architecture

### “Définition of done”
- Le doc répond aux sections : objectifs, FR/NFR, estimations, API, data model, flows, consistency, perf, resilience, security, observability
- Chaque grande décision a un **pourquoi** et un **quand ça casse**
- Les hypothèses sont explicitement listées

### Interdictions (anti-dérapage)
- Pas de code
- Pas d’optimisation avancée
- Pas de règles configurables

---

## Palier 2 — MVP Implémenté (Simple, déterministe, testable)

### Scope Palier 2 (fixé)
- Fenêtre de disponibilité : **fixe** (ex: 18:00–22:00)
- Règles : **hardcodées** (communes à tous)
- Planification : heuristique simple (greedy)
- Sortie : planning + unscheduled + reasons

### Règles MVP (3)
1) **Max heavy/day = 1**
2) **No heavy after 21:00** (donc `end <= 21:00`)
3) **Buffer 15 minutes** entre tâches (donc `start(next) >= end(prev)+15m`)

### Concepts techniques ciblés (objectif apprentissage)
- représentation du temps (intervals)
- validation de contraintes
- invariants métier
- tests unitaires du moteur (déterministes)
- API stable + erreurs standardisées

### Livrables
- Module “engine” (domaine pur, sans framework)
- API simple (optionnel si tu veux) : endpoint `POST /plan/day`
- Tests unitaires : cas nominal + cas d’échec (raisons)
- Documentation “how it works” + exemples

### Définition of done
- On peut donner une liste de tâches → obtenir un plan reproductible
- Les tâches non planifiées ont une **raison**
- Les tests couvrent :
  - heavy limit reached
  - heavy after 21
  - buffer blocks
  - no available slot

### Interdictions Palier 2
- Fenêtre configurable
- Éditeur de règles
- Optimisation globale / algos complexes
- Persistences sophistiquées (si stockage, minimal)

---

## Palier 3 — Évolution réaliste (config, conflits, observabilité, robustesse)

Objectif : simuler des contraintes “réelles” sans transformer le projet en usine.

### Ajouts Palier 3 (prévus à l’avance)

#### 3.1 Disponibilité configurable (exigé)
- Fenêtre de disponibilité configurable **par utilisateur**
- Choix : stockage en DB + validation
- Impact : recalcul, conflits, API contracts

#### 3.2 Règles paramétrables (sans DSL)
- Les règles restent des classes codées
- Les paramètres viennent de la DB (par user / profil)
  - ex: `maxHeavyPerDay = 1|2`
  - ex: `heavyCutoffTime = 21:00`
  - ex: `bufferMinutes = 10|15|20`

> Important : pas de DSL, pas de rule engine interprété au palier 3.

#### 3.3 “Explainability” améliorée
- Ajouter une trace de décision :
  - “placed because…”
  - “rejected because…”
- Format stable pour le client

#### 3.4 Replan incrémental (optionnel)
- Au lieu de recalculer tout, recalcul “partiel”
- But : apprendre les trade-offs simplicité vs perf

#### 3.5 Observabilité & robustesse
- logs structurés (request_id, user_id, latency)
- métriques p95, taux d’échec, raisons dominantes
- timeouts, validation stricte, erreurs cohérentes

### Définition of done Palier 3
- Un utilisateur peut configurer sa disponibilité
- Un utilisateur peut configurer les paramètres des 3 règles
- Le moteur explique mieux ses décisions
- Le système est observable (logs + métriques)

### Interdictions Palier 3
- Règles créées librement par l’utilisateur (DSL)
- Collaboration temps réel
- Microservices
- IA / optimisation globale

---

## 6. Format des raisons (standard)

Toute tâche non planifiée doit retourner un code de raison :

- `HEAVY_LIMIT_REACHED`
- `HEAVY_AFTER_21_NOT_ALLOWED`
- `BUFFER_CONSTRAINT_BLOCKS`
- `NO_AVAILABLE_SLOT`

Ces raisons sont des **contrats** : elles doivent rester stables.

---

## 7. Décisions (ADR light)

Toutes les décisions importantes doivent être enregistrées comme :
- contexte
- options
- choix
- risques
- quand ça casse
- plan d’évolution

Dossier recommandé :
- `docs/decisions/0001-<title>.md`

---

## 8. Rythme de travail recommandé

- Palier 1 : doc en 1–3 sessions (focus)
- Palier 2 : implémentation du moteur + tests
- Palier 3 : config + robustesse + observabilité

Règle anti-dispersion :
> Si une idée ne rentre pas dans le palier actuel, elle va dans “Later / Parking lot”.

Parking lot :
- `docs/parking-lot.md`

---

## 9. Parking lot (idées futures possibles, NON planifiées)
Exemples :
- optimisation globale (knapsack / ILP)
- merge de conflits sophistiqué
- “soft constraints” (pénalités plutôt que blocages)
- multi-day planning
- multi-user / workspace rules
