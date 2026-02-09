## Parking lot — idées / évolutions futures (non planifiées)

> Tout ce qui est ici est volontairement **hors scope** des paliers actuels.
> On garde ces idées pour éviter de perdre le focus.

### Replan à partir de l’heure actuelle (now)
- Problème : recalculer un planning “jour” depuis le début de la fenêtre (ex: 18:00) n’a pas de sens une fois la journée entamée.
- Idée : ajouter un mode **replan explicite** à partir de `now`.
- Option API :
  - `POST /plan/day?date=YYYY-MM-DD&now=HH:mm`
  - ou `POST /plan/day/replan?date=YYYY-MM-DD&now=HH:mm`
- Comportement :
  - fenêtre effective = `[max(window.start, now), window.end]`
  - ne planifier que les tâches `status=OPEN`
- Évolutions possibles :
  - ajouter `done_at` pour un tracking plus réaliste
  - “freeze/lock” de certaines tâches déjà commencées
