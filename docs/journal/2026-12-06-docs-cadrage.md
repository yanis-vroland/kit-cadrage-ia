# Journal : cadrage du kit, specs du MVP et ADR

Branche `docs/cadrage`.

## 2026-12-06 11:05

### Fait

- Dépôt initialisé avec `scripts/init.sh` du template (commit initial sur `main`), dépôt GitHub public créé.
- Sources lues : dossier de démarrage du kit (local, non copié), vision et cahier des charges de FieldOps, README et spec 008 du template.
- Cadrage : `docs/cahier-des-charges-fonctionnel.md`, `docs/architecture-technique.md`, `docs/plan.md` remplis.
- Specs au statut brouillon : 001 socle, 002 décider, 003 spécifier, 004 risques, 006 exemple, 007 README final. Spec 005 non rédigée (après le MVP).
- ADR au statut proposé : 001 Markdown sans outil, 002 exemple fil rouge FieldOps, 003 licence CC BY 4.0 et MIT.
- Sources officielles de la spec 004 vérifiées en ligne le 2026-12-06 (EUR-Lex, Commission, CNIL, OWASP, ANSSI, AFNOR), liens dans la spec.
- Recherche des noms de `EXCLUDED_NAMES` dans les fichiers suivis : 0 occurrence.

### Décisions

- Yanis : nom `kit-cadrage-ia` ; dépôt séparé de `workflow-tools` ; dépôt public dès la création ; CC BY 4.0 pour le contenu et MIT pour les scripts, avec un ADR ; aucun chiffre repère que l'auteur ne sait pas justifier ; spec 005 après le MVP ; l'exemple règle une partie du besoin sans IA ; CI : liens internes bloquants, liens externes non bloquants, `verifier-kit` en bash ; pas de version PDF ni de site pour le MVP.
- Yanis : specs du MVP rédigées toutes au cadrage (écart au principe 4 de la spec 008 du template), consigné dans « Écarts au plan ».
- Yanis : le dossier de démarrage n'est pas copié dans `docs/sources/` (notes personnelles, dépôt public) ; le cahier des charges en reprend la substance.
- Yanis : le kit est présenté comme sa boîte à outils de cadrage, partagée avec d'autres consultants et PO.
- Agent, à valider : chaque lot de modèles livre son exemple rempli, ordre 002 → 003 → 004 (écart proposé dans le plan).

### Corrections et limites

- Le champ « durée indicative » des modèles du dossier de démarrage est retiré (aucun chiffre repère justifiable).
- Les reports de l'AI Act par le règlement 2026/1744 sont vérifiés sur EUR-Lex et la page de la Commission ; les dates de vote au Parlement et au Conseil ne l'ont été que par des sources secondaires et ne sont pas reprises.
- Question ouverte : droits d'accès dans l'exemple (FieldOps donne à un technicien l'accès à tous les sites).

### Prochaine étape

- Yanis valide le cadrage, les specs et les ADR dans la PR, tranche l'écart au plan proposé et la question ouverte. Ensuite : lot B, implémentation de la spec 001 sur `feat/001-socle`.
