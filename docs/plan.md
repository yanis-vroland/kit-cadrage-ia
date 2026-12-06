# Plan

Ordre des travaux du projet, de la première à la dernière PR. Il est rempli par le cadrage (skill `cadrage`), puis tenu à jour par chaque PR. Le statut de chaque fonctionnalité est dans le [cahier des charges](cahier-des-charges-fonctionnel.md#fonctionnalités) : ce plan y renvoie sans le recopier ([spec 008](https://github.com/yanis-vroland/agentic-dev-workflow/blob/main/docs/specs/008-cadrage-et-plan-global.md)).

## Objectif

Publier un kit de cadrage d'un projet d'IA générative, avec un exemple rempli sur FieldOps. Le détail est dans [« Objectif et périmètre »](cahier-des-charges-fonctionnel.md#objectif-et-périmètre) du cahier des charges.

## Règles de mise à jour

- Une PR coche, dans le même commit que son travail, les cases des tâches qu'elle termine, et seulement celles-là. Un lot de fonctionnalité est coché quand elle passe « livrée » dans le cahier des charges.
- Ajouter, retirer ou réordonner un lot est une proposition de l'agent : elle est consignée dans « Écarts au plan » et validée par l'humain dans la PR.
- Au début de chaque session, l'agent propose la première tâche non cochée et la lance après l'accord de l'humain.

## Lots

| Lot | Contenu | Dépend de | Branche prévue |
| --- | --- | --- | --- |
| A | Cadrage : cahier des charges, architecture technique, plan ; specs du MVP et ADR 001 à 003 au statut proposé | — | `docs/cadrage` |
| B | [Socle](cahier-des-charges-fonctionnel.md#fonctionnalités) (spec 001) | A | `feat/001-socle` |
| C | [Décider](cahier-des-charges-fonctionnel.md#fonctionnalités) (spec 002) | B | `feat/002-decider` |
| D | [Spécifier](cahier-des-charges-fonctionnel.md#fonctionnalités) (spec 003) | C | `feat/003-specifier` |
| E | [Risques](cahier-des-charges-fonctionnel.md#fonctionnalités) (spec 004) | C | `feat/004-risques` |
| F | [Exemple fil rouge](cahier-des-charges-fonctionnel.md#fonctionnalités) (spec 006) | C, D, E | `feat/006-exemple` |
| G | [README final](cahier-des-charges-fonctionnel.md#fonctionnalités) (spec 007) | F | `feat/007-readme` |
| H | [Compléter](cahier-des-charges-fonctionnel.md#fonctionnalités) (spec 005, à rédiger) | G | `feat/005-completer` |

## Tâches

### Lot A : cadrage

- [ ] Cadrage validé : cahier des charges, architecture technique et plan.
- [ ] Specs 001, 002, 003, 004, 006 et 007 validées.
- [ ] ADR 001, 002 et 003 acceptés.

### Lot B : socle

- [ ] [Socle](cahier-des-charges-fonctionnel.md#fonctionnalités) livré (spec 001).

### Lot C : décider

- [ ] [Décider](cahier-des-charges-fonctionnel.md#fonctionnalités) livré (spec 002).

### Lot D : spécifier

- [ ] [Spécifier](cahier-des-charges-fonctionnel.md#fonctionnalités) livré (spec 003).

### Lot E : risques

- [ ] [Risques](cahier-des-charges-fonctionnel.md#fonctionnalités) livré (spec 004).

### Lot F : exemple fil rouge

- [ ] [Exemple fil rouge](cahier-des-charges-fonctionnel.md#fonctionnalités) livré (spec 006).

### Lot G : README final

- [ ] [README final](cahier-des-charges-fonctionnel.md#fonctionnalités) livré (spec 007).

### Lot H : compléter

- [ ] Spec 005 rédigée et validée.
- [ ] [Compléter](cahier-des-charges-fonctionnel.md#fonctionnalités) livré (spec 005).

## Tâches de l'humain

- [ ] **[Humain]** Secret `CLAUDE_CODE_OAUTH_TOKEN` (revue IA) et application GitHub Claude (`/install-github-app`, sans ses workflows de revue).
- [ ] **[Humain]** Secret `EXCLUDED_NAMES` (un nom par ligne).
- [ ] **[Humain]** Ruleset sur `main` : PR obligatoire, suppression et force-push interdits, vérifications requises « Tests des garde-fous », « Détection de secrets », « Journal », puis celles de `kit.yml` une fois la spec 001 mergée.
- [ ] **[Humain]** Label `agent-corrigé`.
- [ ] **[Humain]** Trancher la question ouverte « Droits d'accès dans l'exemple » du cahier des charges, avant le lot D.
- [ ] **[Humain]** Relire le README final (spec 007).
- [ ] **[Humain]** Mettre à jour les documents du dossier de travail local (ligne du dépôt, fiche d'état) : proposés par l'agent après le lot G.

## Jalons

| Date | Jalon ou décision |
| --- | --- |
| 2026-12-09 | MVP (lots A à G) mergé sur `main` |

## Écarts au plan

| Date | Écart | Raison | Décidé par |
| --- | --- | --- | --- |
| 2026-12-06 | Specs du MVP rédigées toutes au cadrage, au lieu d'une spec juste avant son lot (spec 008 du template, principe 4) | Échéance courte : une seule validation groupée | Yanis |
| 2026-12-06 | Spec 005 reportée après le MVP | Hors MVP ; une spec de moins à valider avant l'échéance | Yanis |
| 2026-12-06 | **Proposé** : chaque lot de modèles livre aussi leur exemple rempli (002 : 01 et 02 ; 003 : 05 et 06 ; 004 : 07) ; la spec 006 ne porte plus que la présentation et la cohérence de l'exemple. Ordre naturel 002 → 003 → 004, au lieu de 003 → 002 → 004 | Un modèle se valide en le remplissant ; la CI exige la paire modèle / exemple et reste verte à chaque merge ; les exemples 05 et 06 s'appuient sur la décision de l'exemple 02 | à valider par Yanis |
