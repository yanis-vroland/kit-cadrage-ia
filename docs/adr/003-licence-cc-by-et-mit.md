# ADR-003 : Licence : CC BY 4.0 pour le contenu, MIT pour les scripts

Statut : proposé
Date : 2026-12-06

Contexte : le standard des dépôts de l'auteur prévoit la licence MIT. Ce dépôt est d'abord un contenu documentaire (modèles, exemple), avec quelques scripts de contrôle. Objectifs : que le kit soit librement réutilisable, y compris en mission commerciale, et que l'auteur soit cité quand il l'est.

Options envisagées :
- MIT pour tout : cohérent avec les autres dépôts, mais conçue pour du logiciel ; l'obligation de garder la notice est mal adaptée à un modèle copié par morceaux dans un document client.
- CC BY 4.0 pour tout : licence de référence pour un contenu ; réutilisation libre, y compris commerciale, avec attribution. Creative Commons déconseille ses licences pour du logiciel.
- CC BY-SA 4.0 : impose de repartager les modifications sous la même licence, ce qui freine l'usage en mission (documents clients non publics).
- CC BY 4.0 pour le contenu, MIT pour `scripts/` et `tests/` : chaque partie sous la licence faite pour elle.

Décision : CC BY 4.0 pour tout le dépôt sauf `scripts/` et `tests/`, sous MIT. `LICENSE` le dit en une phrase et donne les deux textes (spec 001).

Conséquences :
- Écart assumé au standard « licence MIT » des dépôts de l'auteur, justifié par la nature du contenu.
- Un réutilisateur doit citer le kit (auteur, lien, licence), ce que le README rappelle.
- Les contributions éventuelles sont acceptées sous les mêmes licences.
