# Spec 007 : README final

Statut : brouillon
Date : 2026-12-06
Design : sans objet (Markdown rendu par GitHub)

## Besoin

En tant que consultant ou PO qui découvre le kit, je veux comprendre en 2 minutes, depuis la page du dépôt, à quoi il sert, ce qu'il couvre et par où commencer, afin de m'en servir sur mon projet.

Le dépôt est public depuis sa création (décision de Yanis, 2026-12-06) : ce lot ne le publie pas, il finalise son point d'entrée et vérifie l'historique.

## Contenu

- **README final**, dans cet ordre :
  1. une phrase : ce que c'est et pour qui (base : « Un kit pour cadrer un projet d'IA générative avant d'écrire une ligne de code : décider s'il faut de l'IA, écrire des critères d'acceptance mesurables, préparer l'évaluation et traiter les risques. Avec un exemple complet sur un cas fictif. ») ;
  2. le parcours en un schéma Mermaid (étapes et modèles), cohérent avec celui du mode d'emploi ;
  3. « Par où commencer » : trois liens (mode d'emploi, user stories IA, exemple rempli) ;
  4. ce que le kit couvre et ne couvre pas (repris du cahier des charges, sans le recopier en entier) ;
  5. sources officielles : renvoi vers la liste du modèle 07, avec sa date de consultation ;
  6. limites connues et prochaines étapes : modèles du lot 005, seuils à valider, pas d'avis juridique, version PDF ou site reportés, skill Claude Code de remplissage envisagé ;
  7. « Comment ce dépôt a été construit » : specs validées, agent de code, revue IA puis revue humaine, merge par l'auteur, avec la chaîne `agentic-dev-workflow` en Spec-Driven Development ; liens vers `docs/specs/`, `docs/adr/` et une PR représentative.
  - Licence en pied de page, selon l'ADR-003.
- **Page GitHub** : description courte et sujets (topics) du dépôt, proposés par l'agent, appliqués avec l'accord de Yanis.
- **Contrôle de l'historique** : `scripts/verifier-avant-public.sh` et `scripts/verifier-noms-exclus.sh --all` sur tout l'historique ; relecture des journaux, des messages de commit et des descriptions de PR à la recherche de contexte personnel.

## Critères d'acceptation

- CA1 : Étant donné le README, alors il contient les sept sections dans l'ordre, et aucune ligne « à venir » du squelette.
- CA2 : Étant donné le README, alors ses trois liens « Par où commencer » pointent vers des fichiers existants (job « Liens internes » vert).
- CA3 : Étant donné le README, alors il tient en 2 minutes de lecture : Yanis le fait lire à une personne extérieure ou le lit lui-même chronométré, et consigne le résultat dans la PR (test humain).
- CA4 : Étant donné tout l'historique, quand les deux scripts de contrôle s'exécutent, alors ils ne signalent rien ; le journal le consigne sans citer les noms cherchés.
- CA5 : Étant donné les fichiers suivis, les journaux et les messages de commit, alors aucun ne contient de contexte personnel ni de nom d'entreprise réelle (revue).
- CA6 : Étant donné le README, alors il ne présente aucun chiffre comme un résultat mesuré.
- CA7 : Étant donné la page GitHub du dépôt, alors la description et les sujets sont renseignés.

## Cas limites et erreurs

- Un contrôle de l'historique trouve un problème : la PR s'arrête, l'agent décrit le problème à Yanis sans le recopier, et Yanis décide (réécriture d'historique ou non) ; l'agent ne réécrit jamais l'historique seul.
- Le schéma Mermaid ne s'affiche pas sur GitHub : simplifier jusqu'à ce qu'il s'affiche ; vérifié par Yanis sur la page du dépôt.

## Hors périmètre

- Skill `wf-cadrage-ia` dans `workflow-tools` (remplir les modèles en conversation), renvoi depuis le README de `fieldops` : étapes après le MVP.
- Version PDF ou site web.

## Questions ouvertes

- Aucune.
