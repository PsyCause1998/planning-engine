# ADR-0001 — Multi-user minimal (pas multi-tenant)

## Contexte
On veut un modèle réaliste (auth, ownership, isolation), sans bruit produit (workspaces, RBAC, partage).

## Options
1) Single-user (pas d’auth)
2) Multi-user minimal (auth + owner-only)
3) Multi-tenant (workspaces + permissions avancées)

## Choix
Option 2 — Multi-user minimal.

## Pourquoi maintenant
- Rend le data model crédible
- Force les bons réflexes sécurité/ownership
- Prépare la config user au palier 3

## Risques
- Ajoute un peu de surface API (auth) et de validation

## Quand ça casse
- Si on veut collaboration/partage → nécessite un vrai modèle de permissions

## Plan d’évolution
- Palier 3 : settings par user
- Parking-lot : collaboration/workspaces si un jour nécessaire
