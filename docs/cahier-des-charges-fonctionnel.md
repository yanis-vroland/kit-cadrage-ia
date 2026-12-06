# Cahier des charges fonctionnel

Ce que contient le kit, pour qui, et selon quelles règles. Ce document est la référence pour les utilisateurs, le glossaire et les règles de rédaction. Chaque spec de `docs/specs/` détaille un lot ; ce document le résume et renvoie vers elle.

Il est mis à jour dans la PR qui change ce qu'il décrit : nouveau modèle, nouvel utilisateur, terme ou règle de rédaction, changement de statut d'une spec. Une section sans objet reste, avec « Sans objet » et une phrase d'explication.

## Objectif et périmètre

Ma boîte à outils pour cadrer un projet d'IA générative avant d'écrire une ligne de code : décider s'il faut de l'IA, écrire des critères d'acceptance mesurables pour une fonctionnalité non déterministe, préparer l'évaluation et traiter les risques. Je m'en sers pendant les premières semaines d'un projet, en tant que consultant ou Product Owner, et je la partage pour que d'autres puissent la réutiliser. Elle comprend un exemple entièrement rempli sur un cas fictif (FieldOps), qui sert de référence quand on remplit les modèles, y compris pour reconnaître là où l'IA n'est pas la réponse.

Hors périmètre :

- un cours sur l'IA : les notions tiennent dans un glossaire court ;
- un outil logiciel ou un framework propriétaire : le kit se lit et se remplit dans un éditeur de texte ;
- une recommandation commerciale de modèle, de cloud ou d'éditeur : ce sont des options à arbitrer ;
- un avis juridique : le kit renvoie aux textes et aux autorités, il ne qualifie pas un cas à la place d'un juriste ;
- une version PDF ou un site web : reportés aux prochaines étapes (décision de Yanis, 2026-12-06).

## Sources

Le dossier de démarrage contient des notes personnelles : il n'est pas copié dans ce dépôt public. Ce cahier des charges en reprend la substance (décision de Yanis, 2026-12-06).

| Source | Date ou version | Ce qui en est tiré |
| --- | --- | --- |
| Dossier de démarrage du kit (local, non versionné) | 2026-12-06 | Objectif, utilisateurs, principes, contenu des modèles, arborescence, contrôles de CI, découpage en lots |
| [Vision de FieldOps](https://github.com/yanis-vroland/fieldops/blob/main/docs/vision.md) | dépôt `fieldops`, 2026-10-19 | Cas fictif de l'exemple : utilisateurs, phase 3 (RAG sur la documentation des machines) |
| [Cahier des charges de FieldOps](https://github.com/yanis-vroland/fieldops/blob/main/docs/cahier-des-charges-fonctionnel.md) | dépôt `fieldops`, 2026-10-19 | Vocabulaire de l'exemple (site, machine, code de machine, technicien, responsable) et matrice des droits |
| Réponses de Yanis aux questions du cadrage | 2026-12-06 | Nom, licence, visibilité, chiffres repères, découpage du MVP |

## Acteurs et droits

Le kit n'a pas d'utilisateurs connectés : ses « acteurs » sont ceux qui s'en servent et ceux qui le font évoluer.

| Acteur | Rôle | Peut | Ne peut pas |
| --- | --- | --- | --- |
| Yanis | Auteur, premier utilisateur et mainteneur | Se servir du kit sur ses projets, valider les specs et les ADR, relire, merger | — |
| Consultant ou Product Owner | Utilisateur qui découvre le kit | Comprendre depuis le README à quoi sert le kit, copier les modèles, les remplir sur son projet, s'inspirer de l'exemple | — |
| Agent de code | Rédacteur | Rédiger les modèles, l'exemple et les scripts à partir d'une spec validée ; ouvrir une PR | Merger, inventer un chiffre ou une source, citer un nom réel |

## Glossaire

Termes propres au kit. Les notions d'IA (RAG, embedding, LLM-as-a-judge…) sont dans `kit/glossaire.md`.

| Terme | Nom dans le dépôt | Définition |
| --- | --- | --- |
| Modèle | `kit/NN-<nom>.md` | Fiche à remplir pour une étape du cadrage, numérotée de 00 à 10 |
| Exemple fil rouge | `exemples/fieldops-assistant-documentation/` | Les modèles remplis sur le cas fictif FieldOps, un fichier par modèle, de même nom |
| Section obligatoire | — | Section que chaque modèle doit contenir : « À quoi il sert », « Quand l'utiliser », « Qui le remplit », « Sortie » |
| Sortie | section « Sortie » | Ce qui doit être décidé ou écrit à la fin du modèle, et le modèle suivant |
| Champ à remplir | `[À REMPLIR]` | Marque d'un champ vide dans un modèle ; interdite dans l'exemple |
| Seuil d'exemple | — | Valeur chiffrée de l'exemple, toujours suivie de « exemple, à valider avec le métier » |
| Issue | — | Une des sept réponses possibles de la grille « Faut-il de l'IA ? » : ne rien faire, règle ou formulaire, automatisation classique, ML classique, IA générative simple, RAG, agent avec outils |
| Source officielle | — | Texte ou publication d'une autorité ou d'un organisme de référence (EUR-Lex, CNIL, ANSSI, OWASP), cité avec son lien et sa date de consultation |

## Règles métier

Règles de rédaction, vérifiées par la CI quand c'est possible (`scripts/verifier-kit.sh`), sinon par la revue.

### Statuts et transitions

Sans objet : le kit n'a pas d'objet à cycle de vie.

### Autres règles

- RM1 : chaque modèle de `kit/`, sauf le glossaire, contient les quatre sections obligatoires (spec : [001](specs/001-socle.md)).
- RM2 : chaque modèle de `kit/` numéroté de 01 à 10 a son fichier rempli, de même nom, dans l'exemple ; l'exemple ne contient aucun `[À REMPLIR]` (spec : [001](specs/001-socle.md)).
- RM3 : aucun chiffre inventé. Un seuil ou un volume de l'exemple est suivi de « exemple, à valider avec le métier ». Les modèles ne donnent aucun repère chiffré de durée ou de taille que l'auteur ne sait pas justifier : ils disent comment le fixer (réponse de Yanis, 2026-12-06).
- RM4 : toute affirmation réglementaire ou de sécurité renvoie à une source officielle, avec son lien et sa date de consultation ; rien n'est affirmé de mémoire (spec : [004](specs/004-risques.md)).
- RM5 : neutralité vis-à-vis des fournisseurs : aucun modèle, cloud ou éditeur n'est recommandé ; les options sont présentées avec leurs critères d'arbitrage.
- RM6 : tout est fictif ou public. Aucun nom de client, d'employeur ou de projet réel ; aucune entreprise réelle citée (garde-fou : `scripts/verifier-noms-exclus.sh`).
- RM7 : pratique avant théorie. Un modèle tient sur une ou deux pages, en questions précises et cases à remplir, sans paragraphe de définitions.
- RM8 : l'IA responsable est écrite en mesures concrètes : humain dans la boucle sur toute action, traçabilité, évaluation avant production, minimisation des données, plus petit modèle suffisant, souveraineté quand elle est un enjeu.

## Parcours utilisateur

### Consultant ou Product Owner (dont Yanis sur ses projets)

1. Découvre le kit par le README : la phrase d'accroche, le schéma du parcours et les trois liens « Par où commencer » ([spec 007](specs/007-readme.md)).
2. Lit le mode d'emploi pour savoir quels modèles remplir selon la taille du projet ([spec 002](specs/002-decider.md)).
3. Remplit la fiche cas d'usage, puis la grille « Faut-il de l'IA ? ».
4. Si l'IA est retenue : rédige les user stories IA et le plan d'évaluation, puis la grille des risques.
5. Pour un projet plus gros : atelier de discovery, données et faisabilité, questions d'architecture, passage POC, pilote, production (lot 005).
6. Restitue la décision au sponsor avec la synthèse décideur (lot 005).

## Fonctionnalités

Statuts : à spécifier, spec brouillon, spec validée, livrée.

| Phase | Fonctionnalité | Spec | Statut |
| --- | --- | --- | --- |
| MVP | Socle : structure, licence, README squelette, CI, `verifier-kit` | [001](specs/001-socle.md) | spec brouillon |
| MVP | Décider : modèles 00, 01, 02, avec l'exemple de 01 et 02 | [002](specs/002-decider.md) | spec brouillon |
| MVP | Spécifier : modèles 05, 06, avec leur exemple | [003](specs/003-specifier.md) | spec brouillon |
| MVP | Risques : modèle 07 avec son exemple, glossaire | [004](specs/004-risques.md) | spec brouillon |
| MVP | Exemple fil rouge : présentation, cohérence avec FieldOps, décision RAG retracée | [006](specs/006-exemple.md) | spec brouillon |
| MVP | README final : parcours, par où commencer, limites, contrôle de l'historique | [007](specs/007-readme.md) | spec brouillon |
| Après le MVP | Compléter : modèles 03, 04, 08, 09, 10, avec leur exemple | — | à spécifier |

## Questions ouvertes

- **Droits d'accès dans l'exemple** (2026-12-06, Yanis) : dans FieldOps, un technicien consulte les machines de tous les sites (matrice des droits). Le dossier de démarrage demande un assistant « filtré par site et par machine » et une catégorie « droits d'accès » dans le jeu d'évaluation. Proposition : le filtre par site et par machine sert la pertinence, et l'exemple pose comme hypothèse fictive, à faire trancher par le métier, que certains documents sont réservés aux responsables (procédures internes, contrats fournisseurs). Ce serait une règle nouvelle, absente de FieldOps : à valider ou à remplacer.
