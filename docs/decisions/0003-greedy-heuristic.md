# ADR-0003 — Heuristique greedy pour le moteur (vs optimisation globale)

## Contexte
Le but est un moteur clair, déterministe, testable. La charge est faible.

## Options
1) Heuristique greedy (simple insertion)
2) Algo d’optimisation globale (ILP, knapsack-like, etc.)
3) Soft constraints avec scoring

## Choix
Option 1 — Greedy.

## Pourquoi maintenant
- Simple à implémenter
- Déterministe
- Facile à tester
- Aligné avec le scope (3 règles dures)

## Risques
- Plan pas optimal

## Quand ça casse
- Si on veut optimiser globalement (objectif “meilleur plan” sous contraintes)

## Plan d’évolution
- Parking-lot : scoring / soft constraints / optimisation globale si besoin réel
