# Architecture technique

Comment le kit est construit : fichiers, conventions, contrôles et publication. Ce document décrit l'état actuel. Le pourquoi de chaque choix est dans un ADR de `docs/adr/`, et les règles de rédaction sont dans [`cahier-des-charges-fonctionnel.md`](cahier-des-charges-fonctionnel.md).

Il est mis à jour dans la PR qui change ce qu'il décrit : structure des fichiers, format d'un modèle, contrôle de CI, ou ADR accepté. Une section sans objet reste, avec « Sans objet » et une phrase d'explication.

## Vue d'ensemble

Un dépôt de documentation en Markdown, lu directement sur GitHub, qui affiche le Markdown et les schémas Mermaid sans outil ([ADR-001](adr/001-documentation-markdown-sans-outil.md), proposé). Seuls les contrôles de CI sont du code.

```mermaid
flowchart LR
  kit["kit/ : modèles à remplir (00 à 10, glossaire)"] -->|"un fichier rempli par modèle"| ex["exemples/fieldops-assistant-documentation/"]
  kit --> ci["CI : lint, liens, verifier-kit, garde-fous"]
  ex --> ci
  readme["README : parcours et entrée"] --> kit
  readme --> ex
```

Arborescence cible :

```text
kit-cadrage-ia/
├── README.md
├── CLAUDE.md
├── LICENSE                      # CC BY 4.0 pour le contenu, MIT pour scripts/ (ADR-003, proposé)
├── kit/                         # 00-mode-emploi.md à 10-synthese-decideur.md, glossaire.md
├── exemples/
│   └── fieldops-assistant-documentation/
├── docs/                        # specs/, adr/, journal/, learnings/, documents de référence
├── scripts/                     # verifier-kit.sh, garde-fous du template
├── tests/                       # tests des scripts (bash)
└── .github/workflows/           # garde-fous.yml, ai-review.yml (template), kit.yml
```

## Modèle de données

Pas de base de données. Le « modèle de données » est le format d'un fichier de modèle, que `scripts/verifier-kit.sh` contrôle.

| Élément | Contraintes et invariants | Règle |
| --- | --- | --- |
| Modèle `kit/NN-<nom>.md` | `NN` de 00 à 10 ; un titre de niveau 1 ; les sections de niveau 2 « À quoi il sert », « Quand l'utiliser », « Qui le remplit », puis le contenu, et « Sortie » en dernier | RM1 |
| Glossaire `kit/glossaire.md` | Exempté des sections obligatoires | RM1 |
| Champ à remplir | Marqué `[À REMPLIR]` dans un modèle | RM2 |
| Exemple `exemples/fieldops-assistant-documentation/NN-<nom>.md` | Un fichier par modèle de 01 à 10 présent dans `kit/`, de même nom ; aucun `[À REMPLIR]` | RM2 |
| Seuil d'exemple | Suivi de « exemple, à valider avec le métier » | RM3 |

## Contrats entre composants

| Contrat | Producteur | Consommateurs | Format | Fichier |
| --- | --- | --- | --- | --- |
| Sections obligatoires et correspondance modèle / exemple | `kit/`, `exemples/` | `scripts/verifier-kit.sh`, la CI | Markdown, titres de niveau 2 | Ce document, « Modèle de données » ; [spec 001](specs/001-socle.md) |
| Lien de l'exemple vers FieldOps | `exemples/` | Utilisateurs du kit | Liens vers le dépôt public `fieldops` | [ADR-002](adr/002-exemple-fil-rouge-fieldops.md), proposé |

## Conventions d'API

Sans objet : le kit n'expose pas d'API. Conventions de rédaction : français, phrases courtes, un modèle sur une ou deux pages, liens relatifs entre fichiers du dépôt.

## Sécurité

- **Identification** : sans objet, pas d'utilisateurs connectés.
- **Droits** : seul Yanis merge sur `main` (ruleset GitHub, PR obligatoire).
- **Audit** : historique Git, journal par branche (`docs/journal/`), revue IA publiée en commentaire de PR.
- **Secrets** : `CLAUDE_CODE_OAUTH_TOKEN` (revue IA) et `EXCLUDED_NAMES` (noms exclus) dans les secrets du dépôt GitHub ; jamais dans le dépôt. Aucun `.env` : le kit n'a pas de configuration.

## Infrastructure

- **Lancement local** : sans objet. Le kit se lit sur GitHub ou dans un éditeur Markdown. Les contrôles se lancent avec `bash scripts/verifier-kit.sh` et `bash tests/verifier-kit.sh`.
- **Environnements** : un seul, la branche `main` du dépôt public.
- **CI** : `garde-fous.yml` et `ai-review.yml` (template) ; `kit.yml` (lint Markdown, liens internes, `verifier-kit`, bloquants ; liens externes, non bloquant), détaillé dans la [spec 001](specs/001-socle.md).
- **Déploiement** : sans objet. Le dépôt est public dès sa création (décision de Yanis, 2026-12-06) ; GitHub affiche les fichiers.

## Décisions d'architecture

| ADR | Titre | Statut |
| --- | --- | --- |
| [001](adr/001-documentation-markdown-sans-outil.md) | Documentation en Markdown, sans outil | proposé |
| [002](adr/002-exemple-fil-rouge-fieldops.md) | Exemple fil rouge : FieldOps | proposé |
| [003](adr/003-licence-cc-by-et-mit.md) | Licence : CC BY 4.0 pour le contenu, MIT pour les scripts | proposé |
