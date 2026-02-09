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

---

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

---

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

---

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
- status: OPEN | DONE
- scheduled_date: YYYY-MM-DD (nullable)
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

---

## 4. API & contrats

> Objectif : définir des contrats API clairs, stables et justifiés,
> servant d’adaptateurs autour d’un moteur de planification framework-agnostic.

---

### 4.1 Auth & identité (multi-user minimal)

- Toutes les routes (hors login/signup) nécessitent un utilisateur authentifié.
- Chaque requête est **scopée à l’utilisateur courant** (owner-only).
- Aucune donnée cross-user n’est accessible.

> Le mécanisme précis (JWT, session, etc.) est hors scope Palier 1.
> La contrainte architecturale retenue est : **auth obligatoire + isolation stricte**.

---

### 4.2 Contrat principal — Génération d’un planning journalier

#### Endpoint
`POST /plan/day?date=YYYY-MM-DD`

#### Auth
Requis.

---

#### Sélection des tâches (MVP)

Le serveur sélectionne automatiquement :
- les tâches avec `status = OPEN`
- appartenant à l’utilisateur courant
- avec `scheduled_date = date`

> Le moteur ne décide pas quelles tâches planifier.
> La sélection est explicite et contrôlée par l’utilisateur via `scheduled_date`.

---

#### Request body (MVP)

Aucun body requis.

Les données d’entrée sont récupérées côté serveur depuis la base,
puis adaptées vers le moteur de planification.

> Évolution possible (palier 3) :
> permettre des overrides temporaires dans le body
> (ex : ignorer une tâche, ajuster une durée pour un run).

---

#### Response — 200 OK (PlanResult)

```json
{
  "date": "2026-02-09",
  "availabilityWindow": {
    "start": "18:00",
    "end": "22:00"
  },
  "rules": {
    "maxHeavyPerDay": 1,
    "heavyCutoffTime": "21:00",
    "bufferMinutes": 15
  },
  "scheduled": [
    { "taskId": "t1", "start": "18:00", "end": "19:30" },
    { "taskId": "t2", "start": "19:45", "end": "20:30" }
  ],
  "unscheduled": [
    { "taskId": "t3", "reason": "HEAVY_LIMIT_REACHED" }
  ],
  "explanations": [
    {
      "taskId": "t3",
      "message": "Skipped: heavy limit reached for the day."
    }
  ]
}
```

---

#### Notes de contrat

- Les slots planifiés sont **non chevauchants**.
- Les `ReasonCode` sont **stables** (contrat client).
- `explanations` est optionnel au MVP.
- Le champ `rules` reflète l’état effectif du moteur pour explicabilité et debug.

---

#### ReasonCode (contrat stable)

- `HEAVY_LIMIT_REACHED`
- `HEAVY_AFTER_21_NOT_ALLOWED`
- `BUFFER_CONSTRAINT_BLOCKS`
- `NO_AVAILABLE_SLOT`

---

### 4.3 Gestion des erreurs

#### 400 — Bad Request
- date invalide
- format incorrect
- paramètres incohérents

```json
{
  "error": "INVALID_DATE",
  "message": "date must be YYYY-MM-DD"
}
```

---

#### 401 — Unauthorized
- utilisateur non authentifié

---

#### 403 — Forbidden
- tentative d’accès à une ressource appartenant à un autre utilisateur

---

#### 422 — Unprocessable Entity (optionnel, rare)
- entrée valide mais impossible à traiter pour des raisons métier globales

> Décision MVP :
> privilégier un `200 OK` avec tâches `unscheduled`
> plutôt qu’une erreur bloquante.

---

#### 500 — Internal Server Error
- erreur inattendue

---

### 4.4 Idempotence & déterminisme

- `POST /plan/day` est **déterministe** :
  - même état (tasks + règles + fenêtre) ⇒ même résultat
- Aucune écriture côté serveur au MVP (compute only)

> Évolution palier 3 :
> séparation claire entre :
> - `POST /plan/day` → calcul
> - `POST /plan/day/validate` → persistance d’un snapshot validé

---

## 5. API & contrats — Task

> Objectif : définir un CRUD Task minimal, cohérent avec le moteur de planification,
> sans introduire de logique métier inutile côté API.

---

### 5.1 Modèle Task (rappel)

```json
{
  "id": "uuid",
  "ownerUserId": "uuid",
  "title": "string",
  "durationMinutes": 60,
  "difficulty": "LIGHT | MEDIUM | HEAVY",
  "priority": 1,
  "status": "OPEN | DONE",
  "scheduledDate": "YYYY-MM-DD",
  "createdAt": "timestamp",
  "updatedAt": "timestamp"
}
```

---

### 5.2 Créer une tâche

#### Endpoint
`POST /tasks`

#### Auth
Requis.

#### Request body
```json
{
  "title": "Feature X",
  "durationMinutes": 90,
  "difficulty": "HEAVY",
  "priority": 4,
  "scheduledDate": "2026-02-09"
}
```

#### Response — 201 Created
```json
{
  "id": "t1",
  "status": "OPEN",
  "createdAt": "2026-02-08T18:42:00Z"
}
```

---

### 5.3 Lister les tâches

#### Endpoint
`GET /tasks`

#### Query params (MVP)
- `date=YYYY-MM-DD` (optionnel)
- `status=OPEN|DONE` (optionnel)

Exemple :
`GET /tasks?date=2026-02-09&status=OPEN`

#### Response — 200 OK
```json
[
  {
    "id": "t1",
    "title": "Feature X",
    "durationMinutes": 90,
    "difficulty": "HEAVY",
    "priority": 4,
    "status": "OPEN",
    "scheduledDate": "2026-02-09"
  }
]
```

---

### 5.4 Mettre à jour une tâche

#### Endpoint
`PATCH /tasks/{taskId}`

#### Règles
- Seuls les champs modifiables peuvent être patchés
- Toute modification impactera le prochain calcul de planning

#### Request body (exemple)
```json
{
  "status": "DONE"
}
```

#### Response — 200 OK
```json
{
  "id": "t1",
  "status": "DONE",
  "updatedAt": "2026-02-09T21:30:00Z"
}
```

---

### 5.5 Supprimer une tâche

#### Endpoint
`DELETE /tasks/{taskId}`

#### Response — 204 No Content

---

### 5.6 Règles métier & invariants

- Une tâche appartient toujours à un seul utilisateur (owner-only)
- Une tâche DONE n’est jamais planifiée
- Le moteur ne modifie jamais directement une tâche
- Le CRUD Task ne contient aucune logique de planification

---

### 5.7 Erreurs

- 400 : payload invalide
- 401 : non authentifié
- 403 : accès à une tâche d’un autre utilisateur
- 404 : tâche inexistante
- 500 : erreur interne

---

### 5.8 Décisions explicites

- Pas de versioning de Task au MVP
- Pas de pagination (volume faible)
- Pas de soft delete (suppression réelle)

> Ces décisions pourront être réévaluées en palier 3 si le contexte change.

---
> **Note naming (cohérence)**
> - Modèle/persistance : `scheduled_date` (snake_case, type DATE)
> - API JSON : `scheduledDate` (camelCase, type YYYY-MM-DD)
> - `scheduled_at` (DATETIME) est volontairement **hors MVP** (voir parking-lot : replan “now” / plan snapshot).

---

## 6. Flows & séquences (Planning Engine)

> Objectif : décrire les interactions clés entre API, moteur de planification
> et modèle de données, afin de rendre le system design concret et compréhensible.

---

### 6.1 Flow — Création de tâches puis génération du planning

**Contexte**
- L’utilisateur prépare son planning pour une journée donnée.

**Étapes**
1. L’utilisateur crée une ou plusieurs tâches via `POST /tasks`
2. Chaque tâche est enregistrée avec :
   - `status = OPEN`
   - `scheduled_date = date`
3. L’utilisateur appelle `POST /plan/day?date=YYYY-MM-DD`
4. Le serveur :
   - authentifie l’utilisateur
   - charge les tâches OPEN du jour
   - appelle le moteur de planification
5. Le moteur :
   - applique les règles
   - produit un `PlanResult`
6. L’API retourne :
   - les slots planifiés
   - les tâches non planifiées avec raisons

**Résultat**
- Le planning du jour est généré de manière déterministe.

---

### 6.2 Flow — Modification d’une tâche et recalcul du planning

**Contexte**
- Une tâche change (durée, priorité, difficulté).

**Étapes**
1. L’utilisateur modifie une tâche via `PATCH /tasks/{id}`
2. La tâche est mise à jour en base
3. Le planning existant (s’il existe côté client) est considéré comme obsolète
4. L’utilisateur appelle à nouveau `POST /plan/day?date=YYYY-MM-DD`
5. Le moteur recalcule l’intégralité du planning

**Décision MVP**
- Pas de recalcul automatique
- Pas de recalcul incrémental

**Justification**
- Simplicité
- Déterminisme
- Évite les effets de bord cachés

---

### 6.3 Flow — Tâche marquée DONE

**Contexte**
- Une tâche planifiée est terminée.

**Étapes**
1. L’utilisateur appelle `PATCH /tasks/{id}` avec `status = DONE`
2. La tâche DONE n’est plus éligible à la planification
3. Un appel ultérieur à `POST /plan/day` :
   - ignore la tâche
   - génère un nouveau plan si nécessaire

**Invariant**
- Une tâche DONE n’est jamais planifiée.

---

### 6.4 Flow — Aucun planning possible

**Contexte**
- Les tâches ne peuvent pas être insérées (contraintes violées).

**Étapes**
1. L’utilisateur appelle `POST /plan/day`
2. Le moteur tente d’insérer chaque tâche
3. Pour chaque échec :
   - la tâche est ajoutée à `unscheduled`
   - une `ReasonCode` est associée

**Résultat**
- Réponse 200 OK avec :
  - `scheduled` partiellement rempli ou vide
  - `unscheduled` expliquant les refus

**Décision MVP**
- Pas d’erreur bloquante
- Le système explique, il ne juge pas

---

### 6.5 Flow — Cas sans tâche

**Contexte**
- Aucune tâche OPEN pour la date demandée.

**Comportement**
- Le moteur retourne un planning vide
- Aucune erreur n’est levée

**Justification**
- Cas valide
- Comportement prévisible côté client

---

## 6.6 Résumé des décisions clés

- Le planning est **toujours recalculé à la demande**
- Aucun état “planning courant” n’est stocké au MVP
- Le moteur est déterministe et sans effet de bord
- Les flows restent simples et explicites

---

## 6.7 Évolutions prévues (Palier 3)

- Recalcul incrémental
- Validation d’un planning (PlanSnapshot)
- Diff entre deux plans
- Observabilité par flow (durée, raisons dominantes)

---

## 7. Architecture HL (vue d’ensemble)

> Objectif : garder une architecture simple, lisible, testable, et évolutive.

### 7.1 Vue logique

- **API layer (transport)** :
  - controllers HTTP
  - validation d’entrée
  - mapping DTO ↔ domaine
- **Application layer** :
  - orchestration des cas d’usage (load tasks → call engine → return result)
  - règles “non métier” : auth context, sélection des tâches du jour
- **Domain (Planning Engine)** :
  - logique pure (planification, contraintes, reasons)
  - aucun framework
- **Persistence** :
  - repositories (Task, User)
  - DB (optionnelle au MVP, mais réaliste palier 2/3)

### 7.2 Diagramme simple

Client
  → API (controllers)
    → Application service (use case)
      → Domain engine (pure)
    → Repositories (Task/User) → DB

---

## 8. Invariants & validation

> Objectif : centraliser ce qui doit rester **toujours vrai**.
> Ces invariants guideront les tests au Palier 2.

### 8.1 Invariants “sécurité / ownership”

- INV-SEC-1 : une Task appartient à **un seul** utilisateur (`owner_user_id`)
- INV-SEC-2 : un utilisateur ne peut lire/modifier que ses tasks (owner-only)

### 8.2 Invariants “Task eligibility”

- INV-TASK-1 : une Task `DONE` n’est jamais éligible à la planification
- INV-TASK-2 : seules les tasks `OPEN` avec `scheduled_date = date` sont candidates au plan

### 8.3 Invariants “planning output”

- INV-PLAN-1 : les slots planifiés ne se chevauchent pas
- INV-PLAN-2 : tous les slots respectent la fenêtre `[18:00, 22:00]` (MVP)
- INV-PLAN-3 : **buffer 15 min** entre deux slots consécutifs
- INV-PLAN-4 : au maximum **1 tâche HEAVY** dans la journée
- INV-PLAN-5 : toute tâche HEAVY finit **avant 21:00** (`end <= 21:00`)

### 8.4 Validation d’entrée (MVP)

Pour chaque Task candidate :
- `duration_minutes > 0`
- `difficulty ∈ {LIGHT, MEDIUM, HEAVY}`
- `priority ∈ [1..5]` (ou un range fixé)
- `scheduled_date` (si présent) au format valide

> Décision : si une task est invalide, elle est soit rejetée par le CRUD (400),
> soit exclue du plan avec une reason dédiée (optionnel). MVP recommandé : validation stricte au CRUD.

---
## 9. Risques & limites (assumées)

> Objectif : expliciter ce qui est volontairement simplifié,
> et comment on le ferait évoluer.

### 9.1 Limites MVP

- Le plan est “template” : recalcul depuis le début de la fenêtre (18:00)
- Pas de notion de “now” (replan à partir de l’heure actuelle) → parking-lot
- Pas de collaboration / partage
- Pas de règles “soft constraints” (score/penalties)
- Pas d’historique planifié (PlanSnapshot repoussé palier 3)

### 9.2 Hypothèses fragiles (à surveiller)

- Hypothèse : max 50 tasks / jour / user
- Hypothèse : plan “jour” suffit (pas multi-jours)
- Hypothèse : règles simples suffisent (pas d’objectifs, dépendances)

### 9.3 Ce qui cassera en premier si le scope grandit

- Besoin “now” + tracking réel en journée
- Besoin de persister des plans validés
- Besoin de plus de règles configurables
- Besoin de pagination / filtrage avancé sur tasks

### 9.4 Liens vers décisions futures

- Replan “now” : `docs/parking-lot.md`
- PlanSnapshot : section 3.3 (palier 3)
