# Journal : validation du cadrage, des specs et des ADR

Branche `docs/validation-cadrage`.

## 2026-12-06 20:01

### Fait

- Specs 001, 002, 003, 004, 006 et 007 passées à « validée » ; ADR 001, 002 et 003 passés à « accepté » ; cahier des charges, architecture technique et plan mis à jour en conséquence.
- Plan : cases du lot A cochées, tâche humaine « droits d'accès » cochée, écart au plan consigné comme décidé par Yanis.
- Règle RM9 ajoutée (droits par site dans l'exemple) ; specs 003, 004 et 006 alignées dessus ; question ouverte retirée du cahier des charges.

### Décisions

- Yanis, après le merge de la PR #1 : specs validées et ADR acceptés ; écart au plan accepté (chaque lot de modèles livre son exemple, ordre 002 → 003 → 004) ; droits par site dans l'exemple.
- Agent, par délégation : l'écart entre les droits par site et la matrice de FieldOps (renfort sur tous les sites) est écrit dans l'exemple comme hypothèse, et le cas du renfort comme point à trancher par le métier, sans réponse inventée.

### Corrections et limites

- Les statuts n'ont pas été changés dans la PR #1 avant son merge : cette PR les rattrape.

### Prochaine étape

- Après le merge : lot B, implémentation de la spec 001 sur `feat/001-socle`.
