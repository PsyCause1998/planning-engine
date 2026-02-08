# Palier 1 — System Design (Planning Engine)

## Design Brief (contexte + hypothèses)

### Objectif
Construire un moteur de planification “jour” qui transforme une liste de tâches en planning,
en respectant des contraintes simples et en expliquant les refus.

### Public cible (MVP)
Petit usage personnel **multi-user minimal** (ex: 10 utilisateurs), non critique.
Chaque utilisateur gère **ses propres tâches** (ownership strict).
Objectif principal : apprentissage “system design”.


### Scope MVP (Palier 2)
- Auth simple (login/token) + isolation des données par utilisateur (owner-only)
- Planification sur **une journée**
- Fenêtre de disponibilité **fixe** : 18:00–22:00
- Tâches avec : duration, difficulty (L/M/H), priority
- Règles hardcodées :
  1) max 1 HEAVY / jour
  2) aucune HEAVY après 21:00 (end <= 21:00)
  3) buffer 15 min entre tâches
- Sortie : slots planifiés + tâches non planifiées + raisons standardisées

### Non-goals
- Pas d’UI avancée
- Pas d’optimisation globale complexe
- Pas de règles éditables (DSL)
- Pas de collaboration (partage, permissions avancées, temps réel)
- Pas de multi-tenant (workspaces, organisations, billing)
- Pas de microservices

### Contraintes NFR (MVP)
- Déterminisme : même input => même output
- Testabilité : moteur testable sans framework
- Explainability : reasons stables (`HEAVY_LIMIT_REACHED`, `HEAVY_AFTER_21_NOT_ALLOWED`, `BUFFER_CONSTRAINT_BLOCKS`, `NO_AVAILABLE_SLOT`)

### Palier 3 (prévu)
- Disponibilité configurable (par utilisateur)
- Paramètres des règles en DB (mais règles toujours codées)
- Observabilité (logs structurés, métriques)
- Replan incrémental (optionnel)


## 1. Requirements

### 1.1 Functional Requirements (FR)

Le système doit permettre :

FR-0. Authentifier un utilisateur et scoper toutes les actions à son identité (owner-only)

FR-1. Soumettre une liste de tâches pour une journée donnée, avec :
- identifiant
- durée (minutes)
- difficulté : LIGHT / MEDIUM / HEAVY
- priorité (1..5)

FR-2. Générer un planning journalier respectant :
- la fenêtre de disponibilité définie (MVP : fixe 18:00–22:00)
- les règles métier du moteur (cf. section règles)

FR-3. Retourner pour chaque tâche :
- soit un slot planifié (start, end)
- soit un statut “non planifiée” avec une **raison standardisée**

FR-4. Garantir un comportement **déterministe** :
- mêmes entrées → même planning

FR-5. Exposer une sortie explicable :
- raisons d’échec explicites et stables
- utilisables par un client (UI / debug)

FR-6. Garantir l’isolation des données :
- un utilisateur ne peut planifier que ses propres tâches

---

### 1.2 Non-Functional Requirements (NFR)

NFR-1. Simplicité & testabilité
- Le moteur doit être testable sans framework
- La logique de planification doit être isolée du transport (HTTP, UI)

NFR-2. Performance (MVP)
- Temps de calcul acceptable < 100 ms pour une journée (ordre de grandeur)
- Pas d’optimisation prématurée (pas de cache, pas de pré-calcul)

NFR-3. Fiabilité & robustesse
- Une entrée invalide ne doit jamais produire un planning partiellement incohérent
- Les erreurs doivent être explicites (input invalide vs règle violée)

NFR-4. Observabilité (MVP minimal)
- Possibilité de tracer les décisions prises (au moins en logs)
- Les raisons de refus doivent être mesurables (comptables)

NFR-5. Évolutivité (design-level)
- Le design doit permettre :
  - ajout de nouvelles règles
  - paramétrage des règles (palier 3)
  - changement de fenêtre de disponibilité (palier 3)
sans refonte majeure du moteur

## 2. Estimations d’usage & charge (hypothèses)

> Objectif : fournir un contexte suffisant pour justifier les choix (simplicité, monolith, pas de cache).
> Les chiffres ci-dessous sont volontairement **conservateurs et MVP-friendly**.

### 2.1 Profil d’utilisation (MVP)

- Utilisation typique : petit groupe (≈ 10 utilisateurs)
- Chaque utilisateur :
  - 1 à 5 générations de planning / jour
  - 10 à 30 tâches / jour (max 50)
- Fenêtre planifiable (MVP) : 18:00–22:00 (fixe)
- Durée moyenne d’une tâche : 30 à 90 min

**Justification**
- On ajoute le multi-user uniquement pour rendre le modèle réaliste (auth, ownership, isolation).
- Le volume reste faible : l’objectif est la correction, la testabilité et l’explicabilité du moteur.

---

### 2.2 Charge attendue (ordre de grandeur)

- Requêtes “plan day” : 10 users × (1–5 / jour) = 10–50 / jour → faible
- Complexité du calcul (MVP) : heuristique greedy
  - worst-case approximatif : O(n * s)
  - n = nb tâches (≤ 50)
  - s = nb de slots explorés sur la timeline (fenêtre 4h)

**Conséquence**
- Le calcul doit tenir largement sous 100 ms sur une machine standard.
- On optimise la clarté / testabilité plutôt que la micro-perf.

---

### 2.3 Implications sur l’architecture (choix justifiés)

#### Choix A — Architecture simple (modular monolith / monolith)
**Raison**
- Pas de besoins de scaling horizontal (charge faible), mais besoin d’isolation des données par utilisateur
- Un seul domaine central (planning engine)
- Réduction du coût mental (focus apprentissage)

**Quand ça casse**
- si on passe à du multi-tenant / collaboration / ou un volume nettement supérieur
- Si on passe à des planifications multi-jours avec contraintes complexes

**Plan d’évolution**
- À discuter au palier 3, mais pas de microservices “par principe”

---

#### Choix B — Pas de cache (MVP)
**Raison**
- Charge faible
- Résultats sensibles aux entrées (cache invalidation = complexité inutile)
- L’objectif est la correction/déterminisme, pas la latence extrême

**Quand ça casse**
- Si les mêmes inputs sont recalculés très souvent
- Si on ajoute un replan incrémental coûteux

**Plan d’évolution**
- Palier 3 : éventuellement cache court (si besoin réel), ou memoization locale dans le moteur

---

#### Choix C — Stockage minimal / pas de base obligatoire (MVP)
**Raison**
- Le moteur peut fonctionner “pure function” (input → output)
- La persistance ajoute des décisions et des risques (migrations, cohérence) non nécessaires au MVP

**Quand ça casse**
- Si on veut historiser, comparer des plans, ou versionner les tâches

**Plan d’évolution**
- Palier 2/3 : introduction progressive d’un stockage simple (SQL) si besoin (historique, audit, config user)

---

#### Choix D — Priorité à la testabilité et au déterminisme
**Raison**
- C’est l’objectif d’apprentissage principal
- Permet un moteur indépendant de la technique (pas de Spring dans le core)

**Quand ça casse**
- Si les règles deviennent “soft” et nécessitent un scoring probabiliste / heuristique non déterministe

**Plan d’évolution**
- Introduire “soft constraints” (pénalités) uniquement si un besoin clair apparaît (parking lot)

---

### 2.4 Hypothèses explicites (à revoir plus tard)

- Hyp-1 : un planning “jour” suffit pour MVP
- Hyp-2 : 10–50 tâches max / jour
- Hyp-3 : 1–5 recalculs / jour
- Hyp-4 : multi-user minimal (≈ 10 users), sans collaboration

> Si une hypothèse devient fausse, on l’enregistre dans un ADR et on ajuste le design.


## 3. Modèle conceptuel (domain model)

### 3.1 Entités principales

#### User
- id
- email
- password_hash (ou external auth ref)
- created_at

#### Task
- id
- owner_user_id (FK User)
- title (optionnel au MVP)
- duration_minutes
- difficulty: LIGHT | MEDIUM | HEAVY
- priority: 1..5
- created_at, updated_at

> Note: au MVP, les tâches sont suffisantes pour produire un plan.
> Le plan peut être dérivé sans être persisté.

---

### 3.2 Concepts du moteur (pas forcément persistés)

#### AvailabilityWindow (MVP)
- start_time = 18:00
- end_time = 22:00
> Palier 3 : configurable par user

#### RuleSet (MVP)
Règles hardcodées (communes) :
1) max 1 HEAVY / day
2) no HEAVY after 21:00 (end <= 21:00)
3) buffer 15 min entre tâches

> Palier 3 : paramètres en DB (par user), mais règles toujours codées.

#### TimeInterval
- start_time
- end_time
- duration = end - start

#### PlannedSlot
- task_id
- start_time
- end_time

#### PlanResult
- date
- scheduled_slots: List<PlannedSlot>
- unscheduled_tasks: List<UnscheduledTask>

#### UnscheduledTask
- task_id
- reason_code

#### ReasonCode (contract)
- HEAVY_LIMIT_REACHED
- HEAVY_AFTER_21_NOT_ALLOWED
- BUFFER_CONSTRAINT_BLOCKS
- NO_AVAILABLE_SLOT

---

### 3.3 Option Palier 3 — PlanSnapshot (persisted artifact)

> Optionnel et prévu palier 3 : persister un plan "validé" comme snapshot.

#### PlanSnapshot (Palier 3)
- id
- owner_user_id
- date
- input_hash (hash des tasks+rules+availability utilisées)
- scheduled_slots (JSON ou table normalisée)
- created_at
- status: DRAFT | VALIDATED (optionnel)
