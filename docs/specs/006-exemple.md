# Spec 006 : exemple fil rouge FieldOps (présentation et cohérence)

Statut : brouillon
Date : 2026-12-06
Design : sans objet (Markdown rendu par GitHub)

## Besoin

En tant que consultant ou PO qui remplit les modèles, je veux un exemple rempli qui se lise comme un cadrage complet et cohérent, de la fiche cas d'usage à la décision, afin d'avoir une référence concrète de ce qu'on attend dans chaque modèle, et de comprendre comment elle mène à la phase 3 de FieldOps.

Si l'écart au plan du 2026-12-06 est accepté, les fichiers 01, 02, 05, 06 et 07 sont livrés par les specs 002 à 004, et ce lot ne porte que la présentation et la cohérence. S'il est refusé, ce lot livre aussi ces cinq fichiers, avec les exigences décrites pour chacun dans les specs 002 à 004.

## Contenu

- **`exemples/fieldops-assistant-documentation/README.md`** :
  - le cas en trois phrases, avec un lien vers le dépôt `fieldops` et l'avertissement « entreprise, sites, machines et personnes fictifs » ;
  - le fil de la décision en un schéma Mermaid : besoin découpé, partie réglée sans IA, partie RAG, garde-fous, évaluation ;
  - la table des fichiers de l'exemple, avec ce que chacun décide ;
  - ce qui reste à faire pour un vrai projet : seuils à valider par le métier, qualification juridique, modèles du lot 005 pas encore remplis ;
  - le lien vers la phase 3 de FieldOps (`services/rag`), présentée comme la suite prévue, sans prétendre qu'elle existe.
- **Relecture de cohérence** entre les fichiers 01, 02, 05, 06 et 07 : mêmes acteurs, mêmes termes que le glossaire de FieldOps, mêmes seuils d'un fichier à l'autre, décision de 02 reprise par 05, 06 et 07.
- **Cohérence avec FieldOps** : aucun fait de l'exemple ne contredit la vision ou le cahier des charges de FieldOps (rôles, droits, code de machine). Une hypothèse nouvelle (par exemple des documents réservés) est marquée « hypothèse du cadrage, à valider avec le métier ».

## Critères d'acceptation

- CA1 : Étant donné l'exemple, quand `verifier-kit.sh` s'exécute, alors il ne signale aucun écart.
- CA2 : Étant donné le README de l'exemple, alors il contient un schéma Mermaid, la table des fichiers, et un lien vers le dépôt `fieldops`.
- CA3 : Étant donné les fichiers 01, 02, 05, 06 et 07, alors un même seuil ou un même volume a la même valeur partout où il apparaît (revue).
- CA4 : Étant donné les termes de l'exemple, alors ceux de FieldOps (site, machine, code de machine, technicien, responsable) sont employés au sens de son glossaire, sans synonyme (revue).
- CA5 : Étant donné l'exemple, alors aucun fait ne contredit la matrice des droits de FieldOps ; toute règle nouvelle porte la mention « hypothèse du cadrage, à valider avec le métier ».
- CA6 : Étant donné le README de l'exemple, alors il dit que la phase 3 de FieldOps n'est pas encore construite.
- CA7 : Étant donné l'exemple, alors il ne contient aucun nom réel (garde-fou des noms exclus vert).

## Cas limites et erreurs

- FieldOps évolue après la rédaction (nouveau rôle, nouvelle règle) : l'exemple cite la date de la version de FieldOps qu'il reprend.
- Seuil différent entre deux fichiers : corrigé dans le fichier qui n'est pas la source (06 fait foi pour les seuils).

## Hors périmètre

- Les fichiers 03, 04, 08, 09, 10 de l'exemple : livrés avec leurs modèles (lot 005).
- Modifier le dépôt `fieldops` : le renvoi de son README vers l'exemple est une étape après le MVP.

## Questions ouvertes

- Aucune, hors l'écart au plan et la question ouverte sur les droits d'accès.
