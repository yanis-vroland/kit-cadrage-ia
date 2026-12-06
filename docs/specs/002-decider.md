# Spec 002 : décider (mode d'emploi, fiche cas d'usage, faut-il de l'IA ?)

Statut : brouillon
Date : 2026-12-06
Design : sans objet (Markdown rendu par GitHub)

## Besoin

En tant que consultant ou PO au début d'un projet, je veux un mode d'emploi du kit, une fiche pour décrire le cas d'usage et une grille pour décider s'il faut de l'IA et laquelle, afin de ne pas lancer un projet d'IA générative là où une règle, un formulaire ou une automatisation suffit.

Ce lot livre aussi les fichiers 01 et 02 de l'exemple FieldOps (écart au plan proposé le 2026-12-06 ; s'il est refusé, ils passent à la spec 006).

## Contenu

### En-tête et fin communs à tous les modèles

Chaque modèle commence par « À quoi il sert », « Quand l'utiliser », « Qui le remplit » (rôles, pas de noms), et finit par « Sortie » : ce qui doit être décidé ou écrit, et le modèle suivant. Aucune durée chiffrée (RM3) : « Quand l'utiliser » situe le modèle dans le parcours.

### `kit/00-mode-emploi.md`

- Le parcours en un schéma Mermaid : les modèles 00 à 10 en étapes (décider, explorer, spécifier, sécuriser, piloter, restituer), avec les points de décision (« pas d'IA », « go / no go »).
- Les modèles indispensables pour un petit projet (01, 02, 05, 06, 07, 10) et ceux qui s'ajoutent pour un gros (03, 04, 08, 09), avec le critère qui fait basculer (plusieurs sources de données, données personnelles, action sur un système, plusieurs équipes).
- Comment remplir : copier le dossier `kit/`, remplacer chaque `[À REMPLIR]`, garder les questions sans réponse visibles plutôt que de les supprimer.
- Les modèles pas encore publiés (lot 005) sont listés comme « à venir », sans lien cassé.

### `kit/01-fiche-cas-usage.md`

Champs à remplir : problème métier en une phrase ; utilisateurs ; situation actuelle (comment on fait aujourd'hui, temps passé, erreurs constatées, chacun avec sa source : mesure, estimation du métier, inconnu) ; gain attendu ; **indicateur de succès métier** mesurable (quoi, comment on le mesure, valeur actuelle, cible à fixer avec le sponsor) ; sponsor ; contraintes (délai, budget, hébergement, données) ; données pressenties. Un encadré « Signes d'un cas d'usage mal posé » (solution avant problème, pas d'indicateur, pas de sponsor).

### `kit/02-faut-il-de-l-ia.md`

- Critères, chacun avec sa question et ses réponses possibles : variabilité des entrées, tolérance à l'erreur, besoin d'explicabilité, volume, données disponibles, coût d'une erreur.
- La question « Que se passe-t-il quand l'IA se trompe ? » : qui s'en aperçoit, quand, ce que ça coûte, comment on corrige.
- Les sept issues : ne rien faire, règle ou formulaire, automatisation classique, ML classique, IA générative simple (prompt), RAG, agent avec outils. Pour chacune : **un signe qu'elle convient** et **un signe qu'elle ne convient pas**.
- Règle de lecture : retenir l'issue la plus simple qui couvre le besoin ; un besoin peut se découper, et chaque partie reçoit sa propre issue.
- Sortie : l'issue retenue par partie du besoin, les issues écartées et pourquoi.

### Exemple : `exemples/fieldops-assistant-documentation/01-fiche-cas-usage.md` et `02-faut-il-de-l-ia.md`

- Cas : les techniciens de maintenance de FieldOps perdent du temps à chercher dans les notices des machines ; on cadre un assistant qui répond avec la source, dans l'app mobile existante. Vocabulaire du [cahier des charges de FieldOps](https://github.com/yanis-vroland/fieldops/blob/main/docs/cahier-des-charges-fonctionnel.md) (site, machine, code de machine, technicien, responsable).
- 01 : chaque valeur chiffrée est suivie de « exemple, à valider avec le métier » ; la situation actuelle dit d'où viendrait chaque chiffre.
- 02 : le besoin est **découpé**, et une partie se règle **sans IA** (par exemple, retrouver la bonne notice d'une machine : un lien vers ses documents depuis sa fiche, issue « règle ou formulaire »). Le RAG ne garde que les questions sur le contenu des notices. L'agent avec outils est écarté pour ce besoin, avec la raison (pas d'action à faire, risque d'action excessive). Décision finale : « RAG, avec citations et refus sans source, filtré par site et par machine, évalué sur un jeu validé par le métier ».

## Critères d'acceptation

- CA1 : Étant donné les trois modèles, quand `verifier-kit.sh` s'exécute, alors il ne signale aucune section manquante.
- CA2 : Étant donné `00-mode-emploi.md`, alors il contient un schéma Mermaid qui nomme les modèles 00 à 10, et la liste des modèles d'un petit projet est exactement 01, 02, 05, 06, 07, 10.
- CA3 : Étant donné `02-faut-il-de-l-ia.md`, alors il contient les sept issues, et chacune a une ligne « convient si » et une ligne « ne convient pas si » non vides.
- CA4 : Étant donné `02-faut-il-de-l-ia.md`, alors il contient les six critères et la question « Que se passe-t-il quand l'IA se trompe ? ».
- CA5 : Étant donné `01-fiche-cas-usage.md`, alors il contient un champ « Indicateur de succès métier » qui demande comment l'indicateur est mesuré et sa valeur actuelle.
- CA6 : Étant donné l'exemple 02, alors au moins une partie du besoin y reçoit une issue sans IA, et la décision finale cite le RAG avec citations, refus sans source et filtre par site et par machine.
- CA7 : Étant donné les exemples 01 et 02, alors chaque nombre qui n'est ni un numéro de modèle ni une date est suivi de « exemple, à valider avec le métier » (vérifié en revue).
- CA8 : Étant donné le mode d'emploi, alors aucun lien ne pointe vers un modèle absent du dépôt (job « Liens internes » vert).
- CA9 : Étant donné chaque modèle, alors il tient en deux pages imprimées au plus (revue) et ne contient aucune durée chiffrée.

## Cas limites et erreurs

- Besoin pour lequel aucune issue ne convient : la grille prévoit l'issue « ne rien faire » et dit comment la restituer au sponsor.
- Deux issues aussi plausibles : la grille renvoie au POC (lot 005) pour départager, avec le critère mesuré.
- Contrainte de souveraineté ou d'hébergement : signalée dans 01 et reprise par 02 comme critère d'exclusion de certaines options, sans nommer de fournisseur (RM5).

## Hors périmètre

- Les modèles 03, 04, 08, 09, 10 (lot 005).
- Un calcul de retour sur investissement : la fiche demande le gain attendu et sa mesure, pas un business case.

## Questions ouvertes

- Aucune.
