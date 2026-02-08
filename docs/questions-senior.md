# Questions “senior” — Checklist de design (à utiliser comme rails)

> Objectif : te forcer à poser les bonnes questions, expliciter tes hypothèses,
> et prendre des décisions justifiées (même imparfaites).

---

## Comment utiliser cette checklist

- Cette checklist est **générique** et sert de “rails”.
- Le **contexte du projet** (hypothèses, scope, contraintes, paliers) est défini dans :
  - `docs/palier-1-system-design.md` (section “Design Brief”)
- Pendant le Palier 1, on répond aux sections **en citant** les hypothèses du Design Brief.
- Si une réponse est inconnue : écrire une **hypothèse**, un **risque**, et un **plan d’évolution**.


---

## A) Problème & périmètre

- Quel est le **problème principal** que je résous ?
- Pour qui (persona) ? Qui souffre si ça marche mal ?
- Quel est le **MVP** (le strict nécessaire) ?
- Quels sont les **non-goals** (ce que je refuse de faire) ?
- Qu’est-ce qui peut rester manuel / simplifié au début ?
- Qu’est-ce qui est “nice-to-have” et qui va me faire déborder ?

---

## B) Requirements (FR / NFR)

### Fonctionnels (FR)
- Quelles sont les **3 actions** les plus importantes ?
- Quels sont les **workflows critiques** (happy path) ?
- Quels sont les workflows d’échec réalistes (conflicts, permissions, offline…) ?

### Non-fonctionnels (NFR)
- Latence cible (p95) pour les endpoints critiques ?
- Disponibilité attendue (MVP vs plus tard) ?
- Sécurité (auth, permissions, données sensibles) ?
- Cohérence : où je veux du strong vs eventual ?
- Observabilité : comment je verrai que ça casse ?

---

## C) Utilisation & volumétrie

- Combien d’utilisateurs (ordre de grandeur) ?
- DAU/MAU ? pics (heure/jour) ?
- Read-heavy ou write-heavy ?
- Quelles sont les **top queries** (les 3 requêtes les plus fréquentes) ?
- Quelle partie va grossir **sans limite** ?

---

## D) Données & modèle

- Quelles sont les entités centrales ? quelles relations ?
- Quelles données sont :
  - immuables ?
  - mutables ?
  - dérivées (recalculables) ?
- Qu’est-ce qui ne doit **jamais** être perdu ?
- Quelle est l’unité de cohérence (transaction) ?
- Quelles sont les invariants métier (toujours vrais) ?
- Quelles contraintes métier doivent être enforce côté serveur (pas juste UI) ?

---

## E) API & contrats

- Quels endpoints sont critiques ? lesquels peuvent attendre ?
- Pagination : offset vs cursor ? (et pourquoi)
- Idempotence : quelles opérations peuvent être rejouées ?
- Erreurs importantes (401/403/409/429/5xx) : comment on les gère ?
- Versioning : comment je casse le moins possible les clients ?

---

## F) Cohérence, concurrence, transactions

- Que se passe-t-il si la même requête arrive 2 fois (double click, retry) ?
- Que se passe-t-il si une requête échoue au milieu ?
- Comment je détecte un conflit (version, etag, base_version…) ?
- Où j’accepte l’eventual consistency ? où je ne l’accepte pas ?
- Quelles opérations doivent être atomiques (une transaction) ?

---

## G) Offline & sync (si concerné)

- Quel est le modèle de sync (ops log, state-based, hybrid) ?
- Comment je gère :
  - reconnexion tardive ?
  - conflits ?
  - ordre des opérations ?
- Idempotence côté serveur : op_id ? déduplication ?
- Stratégie “server wins” vs merge : c’est quoi le MVP ?

---

## H) Performance

- Quelles requêtes doivent être rapides (p95) ?
- Quels index sont nécessaires dès le MVP ?
- Quelle est la stratégie de pagination ?
- Quand j’introduis cache (et où) ?
- Qu’est-ce qui est recalculé vs pré-calculé (materialized view, denormalization) ?

---

## I) Résilience & défaillances

- Quelles dépendances peuvent tomber (DB, réseau, service externe) ?
- Timeouts : où, combien ?
- Retry : où, combien, et avec quelle idempotence ?
- Rate limiting : quoi protéger en priorité (login, sync, endpoints coûteux) ?
- Quels mécanismes plus tard (queue, worker, circuit breaker) ?

---

## J) Sécurité & conformité

- Auth : session/JWT/refresh ? où stocker (httpOnly cookie) ?
- Permissions : comment garantir “no permission leak” ?
- Données sensibles : logs, monitoring, dumps, backups (à éviter) ?
- Chiffrement : TLS, secrets management ?
- Audit : actions importantes à tracer (share, accept, delete) ?

---

## K) Observabilité & debug

- Logs structurés : quels champs minimum (request_id, user_id, endpoint, latency_ms) ?
- Métriques : p95 latence, taux d’erreur 4xx/5xx, saturation DB ?
- Tracing : utile ou pas au MVP ?
- Quelles alertes seraient pertinentes plus tard ?

---

## L) Évolution & dette (le “senior move”)

- Quelle hypothèse est la plus fragile ?
- Qu’est-ce qui va casser en premier à ×10 ? ×100 ?
- Qu’est-ce que je repousse consciemment (et comment je le documente) ?
- Quels points je veux rendre faciles à changer (rules, permissions, scheduling) ?
- Quelle est la roadmap logique (palier 2, palier 3) ?

---

## M) Décisions (format recommandé)

Pour chaque décision importante, écrire :

- Contexte :
- Options :
- Choix :
- Pourquoi maintenant :
- Risques :
- Quand ça casse :
- Comment je le verrai (metrics/logs) :
- Plan d’évolution :

---

## N) “Anti-overengineering” (à relire quand tu t’emballes)

- Est-ce que j’ajoute cette complexité parce que j’en ai besoin **maintenant** ?
- Est-ce que je peux la repousser et garder un design évolutif ?
- Est-ce que ça rend le debug plus difficile ?
- Est-ce que ça augmente le nombre de concepts à expliquer en entretien ?
