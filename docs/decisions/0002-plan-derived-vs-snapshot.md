# ADR-0002 — Plan dérivé au MVP, snapshot validé au palier 3

## Contexte
Le plan peut être calculé à partir des tasks + règles. Le persister ajoute migrations + cohérence + versioning.

## Options
1) Plan toujours dérivé (compute only)
2) Plan persisté et autoritaire
3) Plan dérivé + snapshot “validé” (artefact)

## Choix
Option 1 au MVP, Option 3 en palier 3.

## Pourquoi maintenant
- Simplifie énormément le MVP
- Évite les plans “stale” et les problèmes de cohérence

## Risques
- Pas d’historique ni de “plan validé” au MVP

## Quand ça casse
- Si on veut audit, diff, suivi réel, ou “verrouiller” un plan

## Plan d’évolution
- Palier 3 : `PlanSnapshot` persistant + endpoint validate
