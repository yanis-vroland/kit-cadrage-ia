# Spec 003 : spécifier (user stories IA, plan d'évaluation)

Statut : validée
Date : 2026-12-06
Design : sans objet (Markdown rendu par GitHub)

## Besoin

En tant que PO d'une fonctionnalité d'IA générative, je veux un modèle de user story IA et un plan d'évaluation, afin d'écrire des critères d'acceptance mesurables pour un comportement non déterministe, et de savoir avant de livrer si la fonctionnalité est assez bonne.

C'est le cœur du kit. Ce lot livre aussi les fichiers 05 et 06 de l'exemple FieldOps (écart au plan accepté par Yanis le 2026-12-06).

## Contenu

### `kit/05-user-stories-ia.md`

- **Modèle de user story IA** : rôle, besoin, bénéfice ; **comportement attendu** ; **comportement en cas de doute** (refus, « je ne sais pas », escalade vers un humain) ; garde-fous (confirmation humaine avant toute écriture, traçabilité de la réponse et de ses sources).
- **Règle** : sur un comportement non déterministe, un critère d'acceptance est un **seuil sur un jeu d'évaluation**, pas un cas unique. Forme : « Sur le jeu d'évaluation <nom>, catégorie <catégorie>, <métrique> ≥ <seuil à fixer avec le métier> ».
- **Critères déterministes** qui restent des cas classiques (Étant donné, quand, alors) : droits d'accès, refus hors périmètre, format de sortie, latence, coût par requête.
- **Exemples rédigés pour trois types** :
  - assistant documentaire (RAG) ;
  - extraction ou classification de documents ;
  - agent qui propose une action (avec confirmation humaine avant exécution).
- **Anti-exemples**, chacun réécrit : « l'IA répond correctement », « l'IA est pertinente », un critère validé sur une seule question de démo, un seuil sans jeu d'évaluation.
- Les seuils des exemples sont des valeurs illustratives suivies de « exemple, à valider avec le métier » (RM3).

### `kit/06-plan-evaluation.md`

- **Jeu d'évaluation construit avec le métier** :
  - catégories : questions nominales, hors périmètre, pièges, ambiguës, droits d'accès ;
  - format d'une ligne : identifiant, question, réponse de référence, sources attendues, catégorie, qui l'a validée ;
  - **taille** : pas de repère chiffré (RM3). Le modèle dit comment la fixer : chaque catégorie représentée, assez de questions par catégorie pour qu'un écart d'une question ne fasse pas basculer la décision, accord du métier sur la représentativité ;
  - qui le valide, et comment il évolue (questions remontées de la production ajoutées, jamais retirées sans trace).
- **Métriques**, avec une ligne « ce que ça mesure » et « comment » pour chacune :
  - récupération : le bon passage est-il remonté ;
  - génération : fidélité aux sources, pertinence, citation correcte ;
  - métier : temps gagné, taux de réponses utiles ;
  - techniques : latence, coût par question.
- **LLM-as-a-judge** : quand l'utiliser (volume, critères qualitatifs), comment le calibrer sur un échantillon noté par un humain (taux d'accord mesuré avant de lui faire confiance), ses biais connus (position, longueur, auto-préférence), et la règle : le juge ne remplace pas la validation métier du jeu.
- **Seuils de passage** POC → pilote → production : tableau à remplir par métrique et par phase.
- **Quality gate** : évaluation rejouée en CI à chaque changement de prompt, de modèle, de découpage ou de données ; une régression bloque.
- **Suivi en production** : dérive, retours utilisateurs, questions sans réponse, réinjection dans le jeu.

### Exemple : `exemples/fieldops-assistant-documentation/05-user-stories-ia.md` et `06-plan-evaluation.md`

- 05 : les user stories de l'assistant documentaire FieldOps (technicien qui interroge la notice d'une machine) ; critères sur jeu d'évaluation et critères déterministes (refus sans source, citation de la notice et de la page, filtre sur le code de machine).
- 06 : un extrait du jeu d'évaluation (quelques lignes par catégorie, fictives, au format du modèle), les métriques retenues, les seuils par phase marqués « exemple, à valider avec le métier ».
- La catégorie « droits d'accès » applique l'hypothèse de l'exemple : un technicien ne reçoit que la documentation des machines de son site (RM9). Elle contient au moins une question d'un technicien sur une machine d'un autre site, dont la réponse attendue est un refus qui ne divulgue rien du document.
- Renvoi vers la phase 3 de FieldOps (`services/rag`) comme implémentation prévue, sans prétendre qu'elle existe.

## Critères d'acceptation

- CA1 : Étant donné les deux modèles, quand `verifier-kit.sh` s'exécute, alors il ne signale aucun écart, et les exemples 05 et 06 existent sans `[À REMPLIR]`.
- CA2 : Étant donné `05-user-stories-ia.md`, alors le modèle de user story contient les rubriques « Comportement attendu », « Comportement en cas de doute » et « Garde-fous ».
- CA3 : Étant donné `05-user-stories-ia.md`, alors il contient un exemple pour chacun des trois types (RAG, extraction ou classification, agent qui propose une action), et chaque exemple a au moins un critère sur jeu d'évaluation et un critère déterministe.
- CA4 : Étant donné `05-user-stories-ia.md`, alors il contient au moins les deux anti-exemples « l'IA répond correctement » et « l'IA est pertinente », chacun avec sa réécriture.
- CA5 : Étant donné `06-plan-evaluation.md`, alors il contient les cinq catégories du jeu d'évaluation, le format d'une ligne, et les quatre familles de métriques.
- CA6 : Étant donné `06-plan-evaluation.md`, alors la section LLM-as-a-judge décrit la calibration sur un échantillon noté par un humain et nomme au moins trois biais.
- CA7 : Étant donné `06-plan-evaluation.md`, alors il ne donne aucune taille chiffrée de jeu d'évaluation, et dit comment la fixer.
- CA8 : Étant donné l'exemple 06, alors chaque catégorie y a au moins une ligne au format du modèle, et chaque seuil est suivi de « exemple, à valider avec le métier ».
- CA9 : Étant donné l'agent qui propose une action (05), alors son critère exige une confirmation humaine avant toute écriture.

## Cas limites et erreurs

- Fonctionnalité en partie déterministe (format de sortie imposé) : le modèle sépare explicitement ce qui se teste par cas et ce qui se teste par seuil.
- Pas de réponse de référence possible (question ouverte) : le plan prévoit une grille de notation humaine plutôt qu'une réponse attendue.
- Désaccord entre le juge et l'humain sur l'échantillon de calibration : le juge n'est pas utilisé pour cette métrique tant que l'accord n'est pas suffisant (seuil à fixer).

## Hors périmètre

- Choix d'un outil d'évaluation ou d'observabilité : options citées sans recommandation (RM5), arbitrées dans le modèle 08 (lot 005).
- Implémentation de l'évaluation : c'est la phase 3 de FieldOps.

## Questions ouvertes

- Aucune. Droits d'accès de l'exemple tranchés par Yanis le 2026-12-06 (RM9).
