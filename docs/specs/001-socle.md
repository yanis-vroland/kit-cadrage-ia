# Spec 001 : socle du dépôt

Statut : brouillon
Date : 2026-12-06
Design : sans objet (dépôt de documentation, aucune interface)

## Besoin

En tant que mainteneur du kit, je veux un dépôt structuré, sous licence, avec un README squelette et une CI qui contrôle le Markdown, les liens et la structure des modèles, afin que chaque lot suivant ajoute du contenu sans pouvoir casser les règles de rédaction vérifiables (RM1, RM2).

## Contenu

- **Arborescence** : `kit/`, `exemples/fieldops-assistant-documentation/`, `scripts/`, `tests/`, avec un `.gitkeep` dans les dossiers encore vides ; voir [architecture technique](../architecture-technique.md#vue-densemble).
- **Licence** : `LICENSE` selon l'[ADR-003](../adr/003-licence-cc-by-et-mit.md) (proposé) : CC BY 4.0 pour tout le dépôt sauf `scripts/` et `tests/`, sous MIT ; texte intégral des deux licences ou lien vers le texte officiel, et une phrase qui dit ce qui relève de chacune.
- **README squelette** : les sept sections du README cible (spec 007), dans l'ordre, chacune avec une ligne « à venir » sauf l'accroche et « Comment ce dépôt a été construit ».
- **`CLAUDE.md`** : sections « À ADAPTER » remplies pour un dépôt de documentation (projet, commandes, architecture), et ce que valent ici le test-first et le test humain (voir « Méthode » ci-dessous).
- **`.claude/quality.json`** : `lint` lance markdownlint sur le fichier modifié (et ignore les autres extensions) ; `test` lance `bash tests/verifier-kit.sh`.
- **`scripts/verifier-kit.sh`** (bash, comme les scripts du template) : contrôle de structure, sortie 0 si tout est conforme, 1 sinon, avec un message par écart (fichier et règle).
  - R1 : chaque `kit/NN-*.md` contient les sections de niveau 2 « À quoi il sert », « Quand l'utiliser », « Qui le remplit » et « Sortie » ; `kit/glossaire.md` en est exempté.
  - R2 : chaque `kit/NN-*.md` avec `NN` de 01 à 10 a son fichier de même nom dans `exemples/fieldops-assistant-documentation/` ; `00-mode-emploi.md` n'en a pas besoin.
  - R3 : aucun fichier de `exemples/` ne contient `[À REMPLIR]`.
  - R4 : tout fichier `NN-*.md` de l'exemple correspond à un modèle de `kit/` (pas d'exemple orphelin).
  - Sur un kit vide, le script sort en 0 et le dit.
- **`tests/verifier-kit.sh`** : tests du script sur des arborescences temporaires, un cas conforme et un cas par règle violée.
- **CI `kit.yml`** :
  - « Lint Markdown » (markdownlint-cli2, configuration versionnée ; longueur de ligne désactivée pour la prose française) : bloquant ;
  - « Liens internes » (lychee hors ligne, ancres comprises) : bloquant ;
  - « Structure du kit » (`tests/verifier-kit.sh` puis `scripts/verifier-kit.sh`, et shellcheck des deux) : bloquant ;
  - « Liens externes » (lychee en ligne) : non bloquant, sur les PR et une fois par semaine, parce que certains sites officiels refusent parfois les robots ; un échec est signalé sans rendre la PR rouge.
  - Actions épinglées par version, comme dans `garde-fous.yml`.

## Méthode

- Test-first pour `scripts/verifier-kit.sh` : tests écrits et committés rouges avant le script.
- Contrôle par mutation (garde-fou de CI) : désactiver chaque règle R1 à R4 une fois et vérifier qu'au moins un test échoue.
- Test humain : Yanis ouvre le dépôt sur GitHub et vérifie le rendu du README et de la licence.

## Critères d'acceptation

- CA1 : Étant donné la branche de la spec, quand on liste le dépôt, alors `kit/`, `exemples/fieldops-assistant-documentation/`, `scripts/verifier-kit.sh`, `tests/verifier-kit.sh`, `LICENSE`, `README.md` et `.github/workflows/kit.yml` existent.
- CA2 : Étant donné un modèle `kit/01-x.md` auquel manque la section « Sortie », quand `verifier-kit.sh` s'exécute, alors il sort en 1 et nomme le fichier et la section manquante.
- CA3 : Étant donné `kit/glossaire.md` sans section obligatoire, quand le script s'exécute, alors il ne signale rien pour ce fichier.
- CA4 : Étant donné `kit/05-x.md` sans `exemples/fieldops-assistant-documentation/05-x.md`, quand le script s'exécute, alors il sort en 1 et nomme l'exemple manquant ; `kit/00-mode-emploi.md` seul ne déclenche rien.
- CA5 : Étant donné un fichier de l'exemple qui contient `[À REMPLIR]`, quand le script s'exécute, alors il sort en 1 et nomme le fichier et la ligne.
- CA6 : Étant donné `exemples/fieldops-assistant-documentation/03-x.md` sans `kit/03-x.md`, quand le script s'exécute, alors il sort en 1 et signale l'exemple orphelin.
- CA7 : Étant donné un kit et un exemple vides, quand le script s'exécute, alors il sort en 0 et le dit en une ligne.
- CA8 : Étant donné plusieurs écarts à la fois, quand le script s'exécute, alors il les liste tous avant de sortir en 1.
- CA9 : Étant donné un lien relatif cassé dans un fichier Markdown, quand la CI tourne, alors le job « Liens internes » échoue.
- CA10 : Étant donné un lien externe injoignable, quand la CI tourne, alors le job « Liens externes » le signale et la PR n'est pas bloquée.
- CA11 : Étant donné la PR de la spec, quand la CI tourne, alors tous les jobs bloquants sont verts, et `CLAUDE.md` ne contient plus « À ADAPTER ».
- CA12 : `LICENSE` dit en une phrase que `scripts/` et `tests/` sont sous MIT et le reste sous CC BY 4.0.

## Cas limites et erreurs

- Section obligatoire écrite à un autre niveau de titre (`###`) ou avec une autre casse : signalée comme manquante ; le message dit le titre attendu.
- Nom de fichier hors convention dans `kit/` (sans numéro) autre que `glossaire.md` : signalé.
- Lancement hors de la racine du dépôt : le script se place à la racine (`git rev-parse --show-toplevel`) ou sort en 2 avec un message.
- `[À REMPLIR]` dans un bloc de code de l'exemple : signalé quand même (règle simple, pas d'exception).

## Hors périmètre

- Vérifier le contenu des sections (qualité, longueur) : relève de la revue.
- Vérifier la présence de « exemple, à valider avec le métier » après chaque chiffre (RM3) : non automatisable sans faux positifs, relève de la revue.
- Site, PDF, génération de documents.

## Questions ouvertes

- Aucune.
