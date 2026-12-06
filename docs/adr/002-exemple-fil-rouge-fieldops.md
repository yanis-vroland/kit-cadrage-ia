# ADR-002 : Exemple fil rouge : FieldOps

Statut : proposé
Date : 2026-12-06

Contexte : des modèles vides ne disent pas à quoi ressemble une réponse attendue, ni si la méthode tient sur un cas réel. Il faut un exemple entièrement rempli, qui sert de référence quand on remplit les modèles et qui éprouve chaque modèle. Contraintes :
- tout est fictif ou public : aucun client, employeur ou projet réel ;
- l'exemple doit être assez riche pour exercer chaque modèle (données, droits, risques, évaluation) ;
- il doit rester cohérent dans le temps, sans inventer un univers de plus à entretenir.

Options envisagées :
- Cas générique abstrait (« une entreprise veut un chatbot ») : rapide, mais trop vague pour écrire des critères mesurables ou des droits d'accès.
- Plusieurs mini-cas sectoriels : couvrent plus de situations, mais aucun n'est poussé jusqu'à la décision, et chaque cas multiplie le travail de cohérence.
- Nouveau cas fictif indépendant : libre, mais un univers de plus à inventer et à entretenir.
- FieldOps, le produit fictif de maintenance industrielle déjà public (dépôt `fieldops`) : vocabulaire, acteurs, droits et données déjà définis ; sa phase 3 (RAG sur la documentation des machines) est exactement un cas d'IA générative à cadrer.

Décision : FieldOps, avec le cas « assistant sur la documentation des machines pour les techniciens ». L'exemple reprend le vocabulaire et les droits du cahier des charges de FieldOps, et toute hypothèse nouvelle est marquée « hypothèse du cadrage, à valider avec le métier ».

Conséquences :
- Le cadrage aboutit à la phase 3 de FieldOps : le kit couvre le « avant le code », FieldOps contiendra le code. Le lien entre les deux dépôts se fait par des liens, jamais par du contenu copié.
- Risque de paraître avoir fixé la conclusion avant le cadrage : l'exemple découpe le besoin, règle une partie sans IA et justifie chaque option écartée (spec 002).
- Une évolution de FieldOps peut rendre l'exemple incohérent : l'exemple cite la version de FieldOps qu'il reprend (spec 006).
