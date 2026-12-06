# ADR-001 : Documentation en Markdown, sans outil

Statut : accepté
Date : 2026-12-06

Contexte : le kit est ma boîte à outils de cadrage : des modèles que je copie et remplis sur chaque projet d'IA générative, et un exemple rempli qui me sert de référence. Je la partage pour que d'autres consultants ou PO puissent s'en servir. Contraintes :
- lisible tout de suite, sans installation ni lien externe à suivre, par moi comme par quelqu'un qui découvre le dépôt ;
- modèles faciles à copier et à remplir dans n'importe quel éditeur, y compris par un assistant IA ;
- historique et revue des changements par PR, comme les autres dépôts ;
- un seul mainteneur : chaque outil en plus a un coût d'entretien ;
- MVP attendu sous quelques jours.

Options envisagées :
- Markdown lu directement sur GitHub : GitHub affiche le Markdown, les tableaux et les schémas Mermaid ; rien à construire ni à héberger. Moins de mise en page qu'un site, pas de recherche plein texte dédiée.
- Site statique généré (MkDocs, Docusaurus) : navigation et recherche meilleures, mais une chaîne de build, un hébergement et un thème à entretenir, et une étape de plus entre le contenu et celui qui veut le copier.
- Outil de documentation collaboratif (wiki, outil de notes en ligne) : édition confortable, mais hors du dépôt, sans revue par PR, et dépendant d'un éditeur.
- Documents bureautiques ou PDF : familiers des clients, mais difficiles à versionner, à relire en diff et à copier par morceaux.

Décision : Markdown lu directement sur GitHub, sans générateur. Les schémas sont en Mermaid. Seuls les contrôles de CI sont du code (bash, et les actions de lint et de liens).

Conséquences :
- La structure des modèles se contrôle par un script simple (`scripts/verifier-kit.sh`, spec 001).
- La mise en page reste celle de GitHub : les modèles doivent rester courts et bien titrés pour être lisibles.
- Une version PDF ou un site pourront être générés plus tard à partir des mêmes fichiers, sans changer la source (prochaines étapes).
