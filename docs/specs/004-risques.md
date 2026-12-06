# Spec 004 : risques et IA responsable, glossaire

Statut : validée
Date : 2026-12-06
Design : sans objet (Markdown rendu par GitHub)

## Besoin

En tant que consultant qui cadre un projet d'IA générative, je veux une grille de risques reliée aux textes et référentiels officiels, et un glossaire court, afin de traiter la réglementation, la sécurité, la qualité, la frugalité et la souveraineté par des mesures concrètes, sans rien affirmer de mémoire.

Ce lot livre aussi le fichier 07 de l'exemple FieldOps (écart au plan accepté par Yanis le 2026-12-06).

## Contenu

### `kit/07-risques-et-ia-responsable.md`

- **Grille de risques** : risque, probabilité, impact, mesure, responsable, source. Les échelles de probabilité et d'impact sont qualitatives (faible, moyen, fort), définies en une ligne chacune.
- **Réglementation** :
  - niveau de risque AI Act du cas d'usage, sous forme de questions (pratique interdite ? système à haut risque au sens de l'article 6 et de l'annexe III ? obligation de transparence de l'article 50 ?), avec le renvoi au texte et la mention « à faire confirmer par un juriste » ;
  - obligation de dire à l'utilisateur qu'il échange avec une IA (article 50) ;
  - maîtrise de l'IA (article 4) ;
  - RGPD : finalité, base légale, minimisation, durée de conservation, information des personnes, d'après la CNIL.
- **Sécurité**, d'après l'OWASP Top 10 LLM et l'ANSSI : injection de prompt directe et indirecte (via les documents), divulgation d'informations sensibles, actions excessives d'un agent, faiblesses des vecteurs et embeddings, consommation non bornée. Chaque risque cite son identifiant OWASP.
- **Qualité** : hallucination, biais, dérive ; mesure renvoyée au plan d'évaluation (modèle 06).
- **Frugalité** : plus petit modèle suffisant, cache, coût et empreinte estimés (méthode, pas de chiffre), d'après le référentiel AFNOR Spec 2314.
- **Souveraineté** : où sont les données, où tourne le modèle, quel droit s'applique ; options à arbitrer, sans fournisseur nommé (RM5).
- **Humain dans la boucle** : tableau des actions qui exigent une confirmation, et de ce qui est tracé.
- **Calendrier de l'AI Act** : tableau daté des échéances, avec la date de consultation des sources et l'avertissement « vérifier sur EUR-Lex à la date d'usage du kit ».

### Sources officielles

Chaque affirmation réglementaire ou de sécurité renvoie à l'une de ces sources (RM4), avec lien et date de consultation. Liste vérifiée le 2026-12-06, à revérifier en ouvrant chaque page au moment de rédiger :

| Source | Ce qu'on en tire | Lien |
| --- | --- | --- |
| Règlement (UE) 2024/1689 (AI Act), EUR-Lex, version consolidée la plus récente | Articles 4, 5, 6, 50, annexe III, calendrier (article 113) | https://eur-lex.europa.eu/legal-content/FR/TXT/?uri=CELEX:32024R1689 |
| Règlement (UE) 2026/1744 (Digital Omnibus sur l'IA), EUR-Lex | Reports des obligations haut risque, nouvelle rédaction de l'article 4 | https://eur-lex.europa.eu/eli/reg/2026/1744/oj/fra |
| Commission européenne, cadre réglementaire de l'IA | Calendrier d'application en vigueur | https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai |
| CNIL, fiches pratiques IA et recommandations sur le développement | RGPD appliqué aux systèmes d'IA | https://cnil.fr/fr/les-fiches-pratiques-ia |
| CNIL, « Comment déployer une IA générative ? » et questions-réponses | RGPD au déploiement | https://www.cnil.fr/fr/comment-deployer-une-ia-generative-la-cnil-apporte-de-premieres-precisions |
| OWASP Top 10 for LLM Applications 2025 | Identifiants LLM01 à LLM10 | https://genai.owasp.org/llm-top-10/ |
| ANSSI, « Recommandations de sécurité pour un système d'IA générative » (2024) | Mesures de sécurité générales | https://cyber.gouv.fr/publications/recommandations-de-securite-pour-un-systeme-dia-generative |
| ANSSI, recommandations de sécurité pour un système d'IA générative à enrichissement contextuel (RAG), 2026 | Mesures propres au RAG, utiles à l'exemple | https://messervices.cyber.gouv.fr/guides/recommandations-securite-systeme-IA-generative-rag |
| ANSSI, « Sécuriser un système IA agentique » (2026) | Agent qui propose une action | https://messervices.cyber.gouv.fr/guides/essentiels-ia-agentique |
| AFNOR Spec 2314, référentiel général pour l'IA frugale | Frugalité | https://www.ecologie.gouv.fr/presse/publication-du-referentiel-general-lia-frugale-sattaquer-limpact-environnemental-lia |

Points vérifiés à ne pas contredire : le Digital Omnibus (règlement 2026/1744) est en vigueur depuis le 2026-07-27 et reporte les obligations haut risque ; l'article 4 y devient une obligation de moyens. Toute date du calendrier est relue sur EUR-Lex au moment de l'écrire ; une date non retrouvée sur une source officielle n'est pas écrite.

### `kit/glossaire.md`

LLM, token, embedding, base vectorielle, RAG, recherche hybride, reranking, LLM-as-a-judge, hallucination, agent, MCP, fine-tuning. Une ou deux phrases chacun, sans jargon, triés par ordre alphabétique. Pas de sections obligatoires (exempté, RM1).

### Exemple : `exemples/fieldops-assistant-documentation/07-risques-et-ia-responsable.md`

La grille remplie pour l'assistant documentaire FieldOps : qualification AI Act argumentée sous forme de questions et réponses, avec « à faire confirmer par un juriste » ; injection indirecte via une notice piégée ; divulgation de la documentation d'une machine d'un autre site (RM9), avec le filtre appliqué à la recherche et pas seulement à l'affichage ; hallucination sur une valeur de sécurité (couple de serrage, procédure de consignation) avec refus sans source ; pas d'action en écriture, donc pas de confirmation requise, ce qui est dit explicitement.

## Critères d'acceptation

- CA1 : Étant donné le modèle 07 et son exemple, quand `verifier-kit.sh` s'exécute, alors il ne signale aucun écart.
- CA2 : Étant donné le modèle 07, alors chaque ligne de la grille des risques types a une colonne « Source » renseignée par un lien vers une source du tableau ci-dessus.
- CA3 : Étant donné le modèle 07, alors il contient un calendrier de l'AI Act daté, avec la date de consultation et un lien EUR-Lex, et il mentionne le règlement (UE) 2026/1744.
- CA4 : Étant donné le modèle 07, alors les risques de sécurité citent leurs identifiants OWASP de la version 2025 (au moins LLM01, LLM02, LLM06, LLM08 et LLM10).
- CA5 : Étant donné le modèle 07, alors il contient les six rubriques : réglementation, sécurité, qualité, frugalité, souveraineté, humain dans la boucle.
- CA6 : Étant donné le modèle et l'exemple 07, alors ils ne nomment aucun fournisseur de modèle ou de cloud.
- CA7 : Étant donné `glossaire.md`, alors il contient les douze termes listés, chacun en deux phrases au plus.
- CA8 : Étant donné l'exemple 07, alors la qualification AI Act y est formulée en questions et réponses et porte la mention « à faire confirmer par un juriste ».
- CA9 : Étant donné l'ensemble du lot, alors le job « Liens externes » ne signale aucun lien mort vers une source officielle, ou chaque échec est expliqué dans la PR (site qui refuse les robots, vérifié à la main).

## Cas limites et erreurs

- Source officielle déplacée ou introuvable : le lien est remplacé par la nouvelle adresse vérifiée ; sinon l'affirmation qui en dépend est retirée.
- Nouvelle modification de l'AI Act après la date de consultation : le kit ne la prévoit pas ; l'avertissement du calendrier y répond.
- Cas d'usage potentiellement à haut risque : le modèle ne conclut pas, il liste les conséquences à vérifier et renvoie au juriste.

## Hors périmètre

- Un avis juridique ou une qualification définitive d'un cas.
- Les normes payantes (ISO/IEC 42001…) : citées au plus comme pistes, sans contenu.
- L'analyse d'impact (AIPD) complète : le modèle dit quand elle est requise et renvoie à la CNIL.

## Questions ouvertes

- Aucune.
