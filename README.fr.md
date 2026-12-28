<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="multi-lesson-path"></p>

[English](README.md) · **Français** · [Español](README.es.md) · [Deutsch](README.de.md) · [Türkçe](README.tr.md)

<p align="center"><img src="docs/assets/banner.svg" alt="multi-lesson-path : des leçons qui viennent à vous." width="100%"></p>

<p align="center">
  <a href="https://github.com/blgymtr/multi-lesson-path/actions/workflows/ci.yml"><img src="https://github.com/blgymtr/multi-lesson-path/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="Licence : MIT">
  <img src="https://img.shields.io/badge/node-%3E%3D18-brightgreen" alt="Node.js 18 ou plus récent">
  <img src="https://img.shields.io/badge/dependencies-zero-success" alt="Zéro dépendance">
  <img src="https://img.shields.io/badge/Claude%20Code-hooks-8A2BE2" alt="Hooks Claude Code">
</p>

# multi-lesson-path

Des leçons qui viennent à vous : une mémoire inter-projets pour Claude Code, diffusée par des hooks.

multi-lesson-path conserve de courtes leçons relues issues de travaux passés (ce qui a échoué, pourquoi, et ce qui a corrigé le problème) et injecte les plus pertinentes dans Claude Code quand une situation correspondante commence : un prompt qui mentionne le problème, la modification d'un fichier lié, ou une commande dont la sortie ressemble à l'échec connu. L'agent n'a pas à penser à aller chercher.

## Le problème

Les agents de code oublient d'une session à l'autre. Un correctif qui a pris une heure à trouver la semaine dernière est redécouvert aujourd'hui, dans le même projet ou dans un autre, et l'agent repasse souvent par les mêmes approches qui avaient déjà échoué.

Le contournement habituel est un fichier de mémoire ou un dossier de notes, avec une ligne du type « consulte d'abord tes notes ». Deux choses tournent mal :

- Le fichier grossit jusqu'à ce que plus personne, humain ou agent, ne le lise en entier. Tout est chargé à chaque session, pertinent ou non.
- La consigne de consulter les notes est elle-même du contexte, et elle se perd dans les longues sessions, lors d'une compaction, ou dans un nouveau projet qui n'a jamais eu cette ligne.

multi-lesson-path retire la lecture des mains de l'agent. Les leçons sont de petits fichiers avec des déclencheurs explicites. Les hooks, que Claude Code exécute de façon déterministe sur des événements fixes, décident quand une leçon est pertinente et l'ajoutent au contexte à ce moment-là.

## À quoi cela ressemble

Quand Claude s'apprête à modifier un fichier couvert par une leçon, la leçon arrive avant la modification :

<p align="center"><img src="docs/assets/demo-edit-hook.svg" alt="Claude s'apprête à modifier viewmodel.gd ; la leçon correspondante est injectée comme contexte" width="100%"></p>

Quand une commande échoue avec une erreur connue, la leçon arrive juste après l'échec :

<p align="center"><img src="docs/assets/demo-failing-command.svg" alt="Une commande python en échec déclenche une leçon injectée" width="100%"></p>

## Comment ça marche

<p align="center"><img src="docs/assets/how-it-works.svg" alt="Les événements de hook passent par le matcher ; les leçons correspondantes sont injectées comme contexte" width="100%"></p>

Propriétés principales :

- **Déterministe.** La correspondance repose sur des mots-clés, des motifs de chemin (glob) et des sous-chaînes d'erreur. La même entrée donne les mêmes leçons. Aucun appel à un modèle sur le chemin du hook.
- **Borné.** Au plus 3 leçons par injection, 600 caractères par corps de leçon, 2000 caractères pour l'ensemble du contexte. Chaque leçon n'est affichée qu'une fois par session.
- **Silencieux quand rien n'est pertinent.** Si rien ne correspond, le hook n'affiche rien et se termine avec le code 0. Un échec de hook ne bloque jamais l'action en cours de Claude.
- **Local.** Les hooks n'envoient rien nulle part. Toutes les données vivent dans un seul dossier, `MLP_HOME`.

## À quoi ça sert

- Développeurs qui utilisent Claude Code sur plusieurs projets et retombent sans cesse sur les mêmes pièges d'environnement ou d'outils.
- Équipes qui veulent un ensemble partagé et relisable de courtes leçons plutôt qu'un fichier de notes toujours plus gros.
- Personnes qui veulent garder la trace de corrections issues de vraies sessions : `mlp harvest` et `mlp distill` transforment d'anciennes transcriptions en brouillons à relire.
- Garder un contexte d'agent réduit : quelques courtes leçons ne sont injectées que lorsqu'un prompt, un fichier modifié ou une sortie de commande correspond.
- Toute personne qui veut une mémoire sans serveur, sans base de données et sans appel de modèle dans la chaîne de récupération.

## Pistes d'amélioration

- Ajouter une correspondance sémantique, par exemple des synonymes ou des embeddings, comme couche optionnelle à côté de la correspondance actuelle par mots-clés, motifs de chemin et sous-chaînes d'erreur.
- Prendre en charge d'autres agents de code dotés de hooks ; aujourd'hui le projet dépend des cinq événements de hook de Claude Code et de leurs formats JSON.
- Rendre l'analyse des transcriptions pour harvest plus tolérante aux changements de format, avec des jeux de test versionnés pour chaque format connu.
- Refaire le benchmark de tokens avec plus de tâches, plus de répétitions et d'autres modèles ; l'actuel est petit et n'utilise qu'un modèle.
- Proposer une petite interface de relecture des brouillons et des retours, en plus des commandes `review`, `accept` et `reject` en ligne de commande.
- Traduire les documents de `docs/` ; seule la page de résultats existe pour l'instant dans une deuxième langue.

## Démarrage rapide

Prérequis : Node.js 18 ou plus récent. Il n'y a aucune dépendance npm.

```bash
git clone <repo-url> multi-lesson-path
cd multi-lesson-path
node bin/mlp.js install
```

`install` copie le programme dans `MLP_HOME/app` (par défaut `~/.claude/multi-lesson-path`), crée les dossiers de données, sauvegarde votre fichier de réglages Claude Code vers `settings.json.bak-mlp-<timestamp>` et ajoute cinq entrées de hook à `~/.claude/settings.json`. Relancer la commande ne remplace que ses propres entrées. Les hooks s'exécutent depuis la copie dans `MLP_HOME/app` ; relancez donc `install` après avoir récupéré des mises à jour de ce dépôt. `mlp doctor` indique quand la copie est obsolète.

Les exemples ci-dessous écrivent `mlp` pour `node bin/mlp.js` depuis le dépôt. Ajoutez le dossier `bin` du dépôt à votre PATH, ou utilisez la commande complète, à votre convenance.

Vérifiez que la recherche fonctionne avec un essai à blanc. Il montre les correspondances, les scores et les raisons, sans modifier aucun état :

```bash
mlp check --prompt "python was not found after install"
```

Exemples d'essais à blanc avec les leçons d'exemple fournies :

<p align="center"><img src="docs/assets/demo-check.svg" alt="mlp check montre quelles leçons correspondent, avec scores et raisons" width="100%"></p>

Créez votre première leçon :

```bash
mlp new my-first-lesson --title "Short description of the problem"
```

Cela écrit un modèle dans `MLP_HOME/lessons/my-first-lesson.md` et affiche son chemin. Modifiez-le, puis validez :

```bash
mlp lint
mlp check --prompt "a sentence a future you would type when this problem appears"
```

Pour voir des exemples fonctionnels, copiez-les dans votre dossier de leçons. Les fichiers de `examples/lessons/` sont génériques et peuvent servir de modèle :

```bash
cp examples/lessons/*.md ~/.claude/multi-lesson-path/lessons/
```

Démarrez une nouvelle session Claude Code et posez une question liée. Le texte injecté apparaît dans le contexte de la session sous la forme `[multi-lesson-path] ...`.

## Écrire une leçon

Une leçon est un fichier Markdown avec un petit bloc de front matter :

```markdown
---
id: windows-python-store-alias
title: "python" opens the Microsoft Store instead of running Python
keywords: python was not found, python command, microsoft store, python3, py launcher
strong: python was not found, app execution alias
min_match: 2
engines: python
errors: python was not found, run without arguments to install
---
**Didn't work:** reinstalling Python with the default options.

**Root cause:** the Windows App Execution Alias stub for python.exe comes before the real interpreter in PATH.

**Fix:** turn off the python.exe and python3.exe aliases in Settings, or use `py -3`.
```

Le corps est du Markdown libre. La convention de trois parties étiquetées (**Didn't work:**, **Root cause:**, **Fix:**) garde les leçons courtes et rend explicites les tentatives qui ont échoué, pour que l'agent suivant ne les répète pas.

Référence complète des champs, règles de correspondance et classement : [docs/lesson-format.md](docs/lesson-format.md). Exemples de leçons : [examples/lessons/](examples/lessons/).

## Capture : transformer les sessions passées en leçons

<p align="center"><img src="docs/assets/capture-pipeline.svg" alt="Pipeline de capture : archive, harvest, distill, relecture humaine, leçons" width="100%"></p>

Écrire les leçons à la main fonctionne, mais la plupart des leçons utiles se trouvent déjà dans les sessions passées. Le pipeline de capture aide à les retrouver :

1. **archive** : Claude Code supprime les anciennes transcriptions après `cleanupPeriodDays` (30 jours par défaut). Un hook `SessionEnd` lance `mlp archive` en arrière-plan, qui stocke une copie condensée et compressée en gzip de chaque session sous `MLP_HOME/archive/`. Vous pouvez aussi lancer `mlp archive --all` une fois pour les transcriptions existantes.
2. **harvest** : parcourt l'archive à la recherche d'épisodes échec puis correction : résultats d'outils en échec, sorties shell en échec et corrections de l'utilisateur, suivis d'une étape qui résout le problème. Chaque épisode devient un condensé candidat dans `MLP_HOME/candidates/`.
3. **distill** : `mlp distill` envoie un condensé candidat à votre propre CLI `claude` (`claude -p`, sans outils) et demande une leçon généralisable, ou `null` pour une anecdote ponctuelle. Le résultat est un brouillon dans `MLP_HOME/drafts/`. Aucun modèle n'est appelé tant que vous ne lancez pas cette commande.
4. **accept ou reject** : vous lisez le brouillon. `mlp accept <draft-id> --edit` le vérifie avec lint et le déplace dans `lessons/`. `mlp reject <id>` marque le candidat pour qu'il ne soit plus jamais récolté.

Détails, limites et options : [docs/capture.md](docs/capture.md).

## Commandes

Options globales : `--home <dir>` remplace `MLP_HOME` pour une exécution ; `--json` affiche une sortie lisible par machine là où c'est pris en charge. Lancez `mlp help <command>` pour l'usage.

| Commande | Rôle |
|---|---|
| `mlp install [--settings <file>] [--no-copy]` | Copie le programme dans `MLP_HOME/app`, crée les dossiers, sauvegarde et fusionne les cinq entrées de hook dans les réglages de Claude Code (par défaut `~/.claude/settings.json`). Idempotent. |
| `mlp uninstall [--settings <file>]` | Retire uniquement les entrées de hook de multi-lesson-path. Conserve vos données. |
| `mlp check (--prompt <text> \| --file <path> \| --error <text>) [--cwd <dir>]` | Essai à blanc : affiche quelles leçons correspondraient, avec leurs scores et leurs raisons. N'écrit ni état ni journal. |
| `mlp list` | Liste les leçons avec id, statut, engines, hits (depuis toujours et sur 30 jours) et dernier hit. |
| `mlp show <id>` | Affiche une leçon. |
| `mlp search <text>` | Recherche de sous-chaîne dans l'id, le titre, les mots-clés et le corps. |
| `mlp new <id> [--title …]` | Écrit un modèle de leçon dans `lessons/` et affiche son chemin. |
| `mlp lint` | Signale les ids en double, les champs manquants, les slugs invalides, les globs invalides, les corps vides et les clés inconnues. Se termine avec le code 1 en cas d'erreur. |
| `mlp stats [--days 30]` | Hits par leçon et par événement de hook. |
| `mlp review [--days 60]` | Leçons jamais utilisées, non utilisées récemment, ou avec un retour `wrong`. Inclut les avertissements de lint. |
| `mlp feedback <id> helpful\|wrong [--note …]` | Enregistre un retour. Les leçons avec des retours `wrong` répétés sont déclassées puis écartées. |
| `mlp retire <id>` | Passe `status: retired`. Les leçons retirées ne correspondent jamais. |
| `mlp doctor` | Vérifie la version de Node, `MLP_HOME`, la fraîcheur de la copie installée, les entrées de hook dans les réglages, le résumé de lint et la taille de l'archive. |
| `mlp privacy-check [paths…]` | Lance le scanner de confidentialité sur les fichiers donnés (ou les fichiers indexés). Voir [docs/privacy.md](docs/privacy.md). |
| `mlp archive [--transcript <file>] [--all] [--full] [--roots <dir,…>]` | Archive gzip condensée des transcriptions de sessions. `--all` archive toutes les transcriptions pas encore archivées ou modifiées depuis. |
| `mlp harvest [--since <date>] [--project <substr>] [--limit N]` | Trouve les épisodes échec-puis-correction dans l'archive et écrit des condensés candidats. Idempotent. |
| `mlp candidates [--json]` | Liste les candidats avec leur statut : new, distilled ou rejected. |
| `mlp distill [<candidate-id>\|--all] [--model haiku] [--limit N] [--dry-run]` | Transforme les candidats en leçons brouillon via votre CLI `claude`. `--dry-run` n'affiche que le prompt. |
| `mlp drafts` | Liste les brouillons en attente de relecture. |
| `mlp accept <draft-id> [--edit]` | Vérifie un brouillon avec lint et le déplace dans `lessons/`. |
| `mlp reject <id>` | Marque un candidat ou un brouillon comme rejeté. Il n'est plus récolté. |
| `mlp hook <kind>` | Point d'entrée des hooks (`prompt`, `edit`, `post-tool`, `session-start`, `session-end`). Utilisé par Claude Code, pas par les humains. |
| `mlp help [command]` | Usage de toutes les commandes ou d'une seule. |

Les commandes inconnues affichent l'usage et se terminent avec le code 1.

## Configuration

Les valeurs par défaut fonctionnent sans configuration. Pour les remplacer, créez `MLP_HOME/config.json`. Toute clé omise garde sa valeur par défaut :

```json
{
  "maxLessons": 3,
  "maxChars": 2000,
  "bodyChars": 600,
  "transcriptRoots": ["~/.claude/projects"],
  "claudeBin": "claude",
  "distillModel": "haiku",
  "failureRegex": null,
  "extraCorrectionWords": []
}
```

| Clé | Défaut | Signification |
|---|---|---|
| `maxLessons` | 3 | Nombre maximal de leçons injectées par appel de hook. |
| `maxChars` | 2000 | Nombre maximal de caractères dans un contexte injecté. |
| `bodyChars` | 600 | Nombre maximal de caractères injectés pour chaque corps de leçon. |
| `transcriptRoots` | `["~/.claude/projects"]` | Où `archive` cherche les transcriptions de Claude Code. |
| `claudeBin` | `"claude"` | Commande utilisée par `distill`. Indiquez un chemin complet si `claude` n'est pas dans le PATH. |
| `distillModel` | `"haiku"` | Modèle passé à `claude -p --model`. |
| `failureRegex` | `null` | Remplace le motif intégré de sortie en échec utilisé par `harvest` et le hook post-tool. |
| `extraCorrectionWords` | `[]` | Mots supplémentaires comptant comme une correction de l'utilisateur pendant `harvest`. |

Autres variables d'environnement : `MLP_HOME` définit le dossier de données. `MLP_DISABLE=1` rend chaque hook inactif pour un shell. Créer un fichier vide nommé `disabled` dans `MLP_HOME` fait de même pour toutes les sessions.

## Confidentialité

- Les hooks n'envoient jamais de données nulle part. Ils lisent le JSON de hook de Claude Code, lisent les fichiers de leçons et écrivent des journaux locaux.
- La seule activité réseau vient de `mlp distill`, qui exécute votre propre CLI `claude`, et uniquement quand vous le lancez.
- Toutes les données utilisateur vivent sous `MLP_HOME`. Rien n'est écrit dans le dépôt.
- Le dépôt ne contient que des jeux de test synthétiques et des leçons d'exemple génériques. Une vérification de confidentialité en pre-commit refuse les commits contenant des chemins de dossier personnel d'utilisateurs réels, des adresses e-mail ou des entrées de votre liste d'exclusion privée.

Ce que contient l'archive, ce qui est chiffré ou non, et comment la supprimer : [docs/privacy.md](docs/privacy.md).

## Comparaison avec d'autres approches

**Fichiers de mémoire chargés à chaque session** (un grand fichier d'instructions ou de notes). C'est simple, ne demande aucun outillage, et tout est toujours visible. Les inconvénients : chaque session paie pour tout, le fichier grossit sans limite, et la pertinence est laissée au lecteur. multi-lesson-path charge quelques courtes leçons uniquement quand leurs déclencheurs correspondent, et plafonne la taille de ce qu'il ajoute.

**Outils de mémoire basés sur MCP** (un serveur que l'agent peut interroger). Ils sont flexibles, et l'agent peut poser une question précise quand il le souhaite. Le compromis : l'agent doit décider d'appeler l'outil, donc la recherche dépend du fait que le modèle pense à regarder, ce qui est précisément l'échec que ce projet veut éviter. Un processus serveur ajoute aussi des pièces mobiles. multi-lesson-path fonctionne avec de simples commandes de hook que Claude Code invoque sur des événements fixes, sans serveur et sans modèle dans le chemin de recherche.

Les deux peuvent être utilisés ensemble. Les hooks décident de ce qui est poussé ; un outil peut rester utile pour des recherches délibérées.

## Résultats des tests

<p align="center"><img src="docs/assets/results-overview.svg" alt="Résultats des tests : 84 tests sur 84 réussis ; latence des hooks de 39 à 49 ms par appel avec 68 leçons (dont 33 ms de démarrage de Node) et de 62 à 65 ms avec 300 leçons ; leçons vérifiées en conditions réelles dans Claude Code pour UserPromptSubmit, PreToolUse et PostToolUse ; 0 prompt sur 10 sans rapport n'a déclenché de leçon" width="900"></p>

Ce qui a été testé, comment, et ce qui en est ressorti, y compris le pipeline de capture sur de vraies sessions et les sept problèmes trouvés en utilisant l'outil sur lui-même : [docs/RESULTS.md](docs/RESULTS.md).

## Cela économise-t-il des tokens ?

Parfois, et surtout en évitant des tentatives ratées, pas en raccourcissant les exécutions. Nous avons mené un petit benchmark A/B : six minuscules projets Node.js, dont cinq avec un piège non évident qu'une « session précédente » avait déjà résolu, plus une tâche témoin sans leçon pertinente. Chaque tâche a été exécutée en mode headless avec Claude Haiku cinq fois avec les hooks désactivés et cinq fois avec les hooks activés (60 exécutions au total).

<p align="center"><img src="docs/assets/token-cost.svg" alt="Benchmark A/B : coût total 0,1610 $ sans contre 0,1551 $ avec (-3,7 %), 26/30 contre 30/30 tâches résolues, coût par tâche résolue 0,0062 $ contre 0,0052 $ (-16,5 %), avec le coût médian par tâche pour six tâches" width="900"></p>

| | Hooks désactivés | Hooks activés | Variation |
|---|---|---|---|
| Tâches résolues | 26 / 30 | 30 / 30 | +4 |
| Coût total | $0.1610 | $0.1551 | −3,7 % |
| Tokens au total | 7,15 M | 6,72 M | −5,9 % |
| Tours au total | 266 | 229 | −13,9 % |
| **Coût par tâche résolue** | **$0.0062** | **$0.0052** | **−16,5 %** |

Comment lire ces chiffres :

- **L'effet net porte sur la réussite, pas sur le prix.** Sur `build-stage-lock` (un code d'erreur cryptique dont la solution est enfouie dans un long document), l'agent a résolu 1 exécution sur 5 sans la leçon et 5 sur 5 avec. Ces exécutions ont coûté un peu plus, parce qu'elles ont continué jusqu'à ce que le travail soit terminé.
- **Les écarts de coût par tâche sont surtout du bruit à cette taille.** La tâche témoin n'a reçu aucune leçon dans aucune exécution et est quand même ressortie 15 % moins chère dans le groupe « activé ». Considérez les écarts d'environ ±20 % sur une tâche comme de la variance d'une exécution à l'autre.
- **La correspondance n'est pas parfaite.** Sur `generated-routes`, la leçon ne s'est jamais déclenchée, car l'agent n'a jamais modifié le fichier généré que surveille le glob de chemin de la leçon.
- **Le surcoût est faible quand rien ne correspond :** aucun texte n'est ajouté.

Méthode complète, tableaux par tâche et limites : [benchmarks/token-cost/RESULTS.md](benchmarks/token-cost/RESULTS.md). Les résultats bruts sont dans `benchmarks/token-cost/results/`. Relancez-le vous-même avec `node benchmarks/token-cost/run.js --reps 5` (voir [benchmarks/token-cost/README.md](benchmarks/token-cost/README.md)).

## Limites

- **La correspondance est lexicale, pas sémantique.** Une leçon correspond quand les mots du prompt, du chemin ou de la sortie d'erreur correspondent aux mots-clés de la leçon. Un problème décrit avec des mots très différents ne correspondra pas tant qu'un mot-clé n'est pas ajouté. Écrivez les mots-clés comme vous et l'agent décrirez le problème, dans plusieurs langues si vous travaillez dans plusieurs langues.
- **Les leçons demandent de la curation.** Harvest et distill produisent des brouillons, pas un savoir fini. Une mauvaise leçon est injectée avec autant d'assurance qu'une bonne. C'est pourquoi l'acceptation est manuelle et pourquoi les retours existent.
- **L'injection est consultative.** Le texte dit « consulte d'abord ceci ». L'agent peut quand même l'ignorer, et la commande feedback existe pour les leçons fausses ou périmées.
- **Temps d'exécution des hooks.** Les hooks sont conçus pour se terminer en moins de 150 ms avec environ 300 leçons. Des ensembles de leçons très volumineux ou un disque lent peuvent dépasser ce seuil.
- **Dépend de l'interface de hooks de Claude Code.** Les cinq événements de hook et leurs formes JSON viennent de Claude Code. Si cette interface change, `mlp doctor` et le journal d'erreurs des hooks sont les premiers endroits où regarder.
- **Format des transcriptions.** Harvest lit le format de transcription de session de Claude Code. Les lignes non reconnues sont ignorées, mais la détection d'épisodes ne vaut que ce que vaut le format qu'elle voit.
- **Un petit benchmark seulement.** Le benchmark de tokens ci-dessus est synthétique et petit. Utilisez `mlp stats` et `mlp review` pour voir comment les leçons se comportent sur vos propres données.

## Désinstallation

```bash
node bin/mlp.js uninstall
```

Cela ne retire que les entrées de hook de multi-lesson-path de vos réglages Claude Code. Vos leçons, votre archive et vos journaux restent dans `MLP_HOME`. Supprimez ce dossier pour effacer toutes les données. La sauvegarde des réglages créée par `install` est également conservée.

## Documentation

- [docs/lesson-format.md](docs/lesson-format.md) : front matter, règles de correspondance, classement, filtres
- [docs/hooks.md](docs/hooks.md) : les cinq hooks, leurs entrées, sorties et comportement en cas d'échec
- [docs/capture.md](docs/capture.md) : archive, harvest, distill, accept
- [docs/privacy.md](docs/privacy.md) : ce qui est stocké, où, et ce qui n'est jamais envoyé
- [docs/faq.md](docs/faq.md) : questions fréquentes
- [docs/RESULTS.md](docs/RESULTS.md) : résultats des tests, chiffres du pipeline de capture, problèmes trouvés en utilisant l'outil sur lui-même ([Türkçe](docs/RESULTS.tr.md))
- [benchmarks/token-cost/RESULTS.md](benchmarks/token-cost/RESULTS.md) : benchmark A/B du coût en tokens
- [CONTRIBUTING.md](CONTRIBUTING.md) : mise en place du développement et règles de contribution
- [CHANGELOG.md](CHANGELOG.md) : historique des versions

## Licence

MIT. Voir [LICENSE](LICENSE).
