<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="multi-lesson-path"></p>

[English](README.md) · [Français](README.fr.md) · [Español](README.es.md) · **Deutsch** · [Türkçe](README.tr.md)

<p align="center"><img src="docs/assets/banner.svg" alt="multi-lesson-path: Lektionen, die dich finden." width="100%"></p>

<p align="center">
  <a href="https://github.com/blgymtr/multi-lesson-path/actions/workflows/ci.yml"><img src="https://github.com/blgymtr/multi-lesson-path/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="Lizenz: MIT">
  <img src="https://img.shields.io/badge/node-%3E%3D18-brightgreen" alt="Node.js 18 oder neuer">
  <img src="https://img.shields.io/badge/dependencies-zero-success" alt="Keine Abhängigkeiten">
  <img src="https://img.shields.io/badge/Claude%20Code-hooks-8A2BE2" alt="Claude-Code-Hooks">
</p>

# multi-lesson-path

Lektionen, die dich finden: projektübergreifendes Gedächtnis für Claude Code, geliefert über Hooks.

multi-lesson-path bewahrt kurze, geprüfte Lektionen aus früherer Arbeit auf (was gescheitert ist, warum, und was es behoben hat) und fügt die passenden in Claude Code ein, sobald eine passende Situation beginnt: ein Prompt, der das Problem erwähnt, die Bearbeitung einer zugehörigen Datei oder ein Befehl, dessen Ausgabe dem bekannten Fehler ähnelt. Der Agent muss nicht daran denken, nachzuschauen.

## Das Problem

Coding-Agenten vergessen zwischen Sessions. Eine Lösung, für die letzte Woche eine Stunde nötig war, wird heute neu entdeckt, im selben Projekt oder in einem anderen, und der Agent geht oft dieselben Ansätze durch, die schon gescheitert sind.

Die übliche Notlösung ist eine Memory-Datei oder ein Notizordner mit einer Zeile wie „sieh zuerst in deinen Notizen nach“. Dabei gehen zwei Dinge schief:

- Die Datei wächst, bis niemand mehr, weder Mensch noch Agent, sie ganz liest. In jeder Session wird alles geladen, ob relevant oder nicht.
- Die Anweisung, die Notizen zu prüfen, ist selbst nur Kontext und geht in langen Sessions, bei der Kompaktierung oder in einem neuen Projekt, das diese Zeile nie hatte, verloren.

multi-lesson-path nimmt dem Agenten das Lesen aus der Hand. Lektionen sind kleine Dateien mit expliziten Auslösern. Hooks, die Claude Code deterministisch bei festen Ereignissen ausführt, entscheiden, wann eine Lektion relevant ist, und fügen sie in diesem Moment dem Kontext hinzu.

## So sieht es aus

Wenn Claude eine Datei bearbeiten will, die eine Lektion abdeckt, kommt die Lektion vor der Bearbeitung an:

<p align="center"><img src="docs/assets/demo-edit-hook.svg" alt="Claude will viewmodel.gd bearbeiten; die passende Lektion wird als Kontext eingefügt" width="100%"></p>

Wenn ein Befehl mit einem bekannten Fehler scheitert, kommt die Lektion direkt nach dem Fehlschlag:

<p align="center"><img src="docs/assets/demo-failing-command.svg" alt="Ein fehlschlagender python-Befehl löst eine eingefügte Lektion aus" width="100%"></p>

## Wie es funktioniert

<p align="center"><img src="docs/assets/how-it-works.svg" alt="Hook-Ereignisse laufen durch den Matcher; passende Lektionen werden als Kontext eingefügt" width="100%"></p>

Wichtige Eigenschaften:

- **Deterministisch.** Das Matching arbeitet mit Schlüsselwörtern, Pfad-Globs und Fehler-Teilstrings. Dieselbe Eingabe liefert dieselben Lektionen. Auf dem Hook-Pfad gibt es keinen Modellaufruf.
- **Begrenzt.** Höchstens 3 Lektionen pro Einfügung, 600 Zeichen pro Lektionstext, 2000 Zeichen für den gesamten Kontext. Jede Lektion wird höchstens einmal pro Session angezeigt.
- **Still, wenn nichts relevant ist.** Wenn nichts passt, gibt der Hook nichts aus und beendet sich mit 0. Hook-Fehler blockieren nie die Aktion, die Claude gerade ausführt.
- **Lokal.** Hooks senden nirgendwohin etwas. Alle Daten liegen in einem einzigen Ordner, `MLP_HOME`.

## Wofür es gut ist

- Entwickler, die Claude Code in mehreren Projekten nutzen und immer wieder auf dieselben Umgebungs- oder Werkzeugfallen stoßen.
- Teams, die statt einer ständig wachsenden Notizdatei einen gemeinsamen, prüfbaren Satz kurzer Lektionen wollen.
- Menschen, die Lösungen aus echten Sessions festhalten wollen: `mlp harvest` und `mlp distill` machen aus alten Transkripten Entwürfe zur Prüfung.
- Den Kontext des Agenten klein halten: Wenige kurze Lektionen werden nur eingespielt, wenn ein Prompt, eine bearbeitete Datei oder eine Befehlsausgabe passt.
- Alle, die ein Gedächtnis ohne Server, ohne Datenbank und ohne Modellaufruf beim Abruf wollen.

## Ideen für die Zukunft

- Semantisches Matching ergänzen, etwa Synonyme oder Embeddings, als optionale Schicht neben dem heutigen Matching über Schlüsselwörter, Pfad-Globs und Fehler-Teilstrings.
- Andere Coding-Agenten mit Hook-Systemen unterstützen; heute hängt das Projekt an den fünf Hook-Ereignissen von Claude Code und ihren JSON-Formaten.
- Das Transkript-Parsing für Harvest toleranter gegenüber Formatänderungen machen, mit versionierten Testdaten für jedes bekannte Format.
- Den Token-Benchmark mit mehr Aufgaben, mehr Wiederholungen und anderen Modellen wiederholen; der aktuelle ist klein und nutzt nur ein Modell.
- Neben den Kommandozeilenbefehlen `review`, `accept` und `reject` eine kleine Oberfläche zum Prüfen von Entwürfen und Feedback anbieten.
- Die Dokumente unter `docs/` übersetzen; bisher gibt es nur die Ergebnisseite in einer zweiten Sprache.

## Schnellstart

Voraussetzungen: Node.js 18 oder neuer. Es gibt keine npm-Abhängigkeiten.

```bash
git clone <repo-url> multi-lesson-path
cd multi-lesson-path
node bin/mlp.js install
```

`install` kopiert das Programm nach `MLP_HOME/app` (Standard `~/.claude/multi-lesson-path`), legt die Datenordner an, sichert deine Claude-Code-Einstellungsdatei als `settings.json.bak-mlp-<timestamp>` und fügt fünf Hook-Einträge in `~/.claude/settings.json` ein. Wird der Befehl erneut ausgeführt, ersetzt er nur seine eigenen Einträge. Hooks laufen aus der Kopie in `MLP_HOME/app`; führe `install` daher nach dem Abrufen von Updates dieses Repositorys erneut aus. `mlp doctor` meldet, wenn die Kopie veraltet ist.

Die folgenden Beispiele schreiben `mlp` für `node bin/mlp.js` aus dem Repository. Füge den `bin`-Ordner des Repositorys zu deinem PATH hinzu oder nutze den vollständigen Befehl, wie du möchtest.

Prüfe mit einem Probelauf, ob die Suche funktioniert. Er zeigt Treffer, Punktzahlen und Gründe und ändert keinen Zustand:

```bash
mlp check --prompt "python was not found after install"
```

Beispiel-Probeläufe mit den mitgelieferten Beispiellektionen:

<p align="center"><img src="docs/assets/demo-check.svg" alt="mlp check zeigt, welche Lektionen passen, mit Punktzahlen und Gründen" width="100%"></p>

Lege deine erste Lektion an:

```bash
mlp new my-first-lesson --title "Short description of the problem"
```

Das schreibt eine Vorlage nach `MLP_HOME/lessons/my-first-lesson.md` und gibt den Pfad aus. Bearbeite sie und validiere sie anschließend:

```bash
mlp lint
mlp check --prompt "a sentence a future you would type when this problem appears"
```

Um funktionierende Beispiele zu sehen, kopiere sie in deinen Lektionenordner. Die Dateien in `examples/lessons/` sind allgemein gehalten und als Vorlage geeignet:

```bash
cp examples/lessons/*.md ~/.claude/multi-lesson-path/lessons/
```

Starte eine neue Claude-Code-Session und stelle eine passende Frage. Der eingefügte Text erscheint im Session-Kontext als `[multi-lesson-path] ...`.

## Eine Lektion schreiben

Eine Lektion ist eine Markdown-Datei mit einem kleinen Front-Matter-Block:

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

Der Textteil ist freies Markdown. Die Konvention mit drei beschrifteten Teilen (**Didn't work:**, **Root cause:**, **Fix:**) hält Lektionen kurz und macht die gescheiterten Versuche explizit, damit der nächste Agent sie nicht wiederholt.

Vollständige Feldreferenz, Matching-Regeln und Ranking: [docs/lesson-format.md](docs/lesson-format.md). Beispiellektionen: [examples/lessons/](examples/lessons/).

## Erfassung: aus vergangenen Sessions Lektionen machen

<p align="center"><img src="docs/assets/capture-pipeline.svg" alt="Erfassungs-Pipeline: Archiv, Harvest, Distill, menschliche Prüfung, Lektionen" width="100%"></p>

Lektionen von Hand zu schreiben funktioniert, aber die meisten nützlichen Lektionen stecken bereits in vergangenen Sessions. Die Erfassungs-Pipeline hilft, sie zu finden:

1. **archive**: Claude Code löscht alte Transkripte nach `cleanupPeriodDays` (standardmäßig 30 Tage). Ein `SessionEnd`-Hook startet im Hintergrund `mlp archive`, das eine verdichtete, gzip-komprimierte Kopie jeder Session unter `MLP_HOME/archive/` ablegt. Du kannst außerdem einmal `mlp archive --all` für vorhandene Transkripte ausführen.
2. **harvest**: durchsucht das Archiv nach Episoden aus Fehler und Behebung: fehlgeschlagene Tool-Ergebnisse, fehlgeschlagene Shell-Ausgaben und Korrekturen des Nutzers, gefolgt von einem lösenden Schritt. Jede Episode wird zu einem Kandidaten-Digest in `MLP_HOME/candidates/`.
3. **distill**: `mlp distill` schickt einen Kandidaten-Digest an deine eigene `claude`-CLI (`claude -p`, ohne Tools) und bittet um eine verallgemeinerbare Lektion oder `null` bei einmaliger Nebensächlichkeit. Das Ergebnis ist ein Entwurf in `MLP_HOME/drafts/`. Kein Modell wird aufgerufen, solange du diesen Befehl nicht ausführst.
4. **accept oder reject**: Du liest den Entwurf. `mlp accept <draft-id> --edit` prüft ihn mit Lint und verschiebt ihn nach `lessons/`. `mlp reject <id>` markiert den Kandidaten, damit er nie wieder geerntet wird.

Details, Grenzen und Optionen: [docs/capture.md](docs/capture.md).

## Befehle

Globale Optionen: `--home <dir>` überschreibt `MLP_HOME` für einen Lauf; `--json` gibt, wo unterstützt, maschinenlesbare Ausgabe aus. Mit `mlp help <command>` siehst du die Verwendung.

| Befehl | Zweck |
|---|---|
| `mlp install [--settings <file>] [--no-copy]` | Kopiert das Programm nach `MLP_HOME/app`, legt Ordner an, sichert und führt die fünf Hook-Einträge in die Claude-Code-Einstellungen ein (Standard `~/.claude/settings.json`). Idempotent. |
| `mlp uninstall [--settings <file>]` | Entfernt nur die Hook-Einträge von multi-lesson-path. Behält deine Daten. |
| `mlp check (--prompt <text> \| --file <path> \| --error <text>) [--cwd <dir>]` | Probelauf: gibt aus, welche Lektionen passen würden, mit Punktzahlen und Gründen. Schreibt weder Zustand noch Log. |
| `mlp list` | Listet Lektionen mit id, Status, engines, Treffern (insgesamt und in den letzten 30 Tagen) und letztem Treffer. |
| `mlp show <id>` | Gibt eine Lektion aus. |
| `mlp search <text>` | Teilstring-Suche über id, Titel, Schlüsselwörter und Text. |
| `mlp new <id> [--title …]` | Schreibt eine Lektionsvorlage nach `lessons/` und gibt ihren Pfad aus. |
| `mlp lint` | Meldet doppelte ids, fehlende Felder, ungültige Slugs, ungültige Globs, leere Texte und unbekannte Schlüssel. Beendet sich bei Fehlern mit 1. |
| `mlp stats [--days 30]` | Treffer pro Lektion und pro Hook-Ereignis. |
| `mlp review [--days 60]` | Lektionen, die nie, zuletzt nicht oder mit `wrong`-Feedback getroffen wurden. Enthält Lint-Warnungen. |
| `mlp feedback <id> helpful\|wrong [--note …]` | Zeichnet Feedback auf. Lektionen mit wiederholtem `wrong`-Feedback werden herabgestuft und dann verworfen. |
| `mlp retire <id>` | Setzt `status: retired`. Ausgemusterte Lektionen passen nie. |
| `mlp doctor` | Prüft Node-Version, `MLP_HOME`, Aktualität der installierten Kopie, Hook-Einträge in den Einstellungen, Lint-Zusammenfassung und Archivgröße. |
| `mlp privacy-check [paths…]` | Führt den Datenschutz-Scanner über die angegebenen (oder gestageten) Dateien aus. Siehe [docs/privacy.md](docs/privacy.md). |
| `mlp archive [--transcript <file>] [--all] [--full] [--roots <dir,…>]` | Verdichtetes gzip-Archiv von Session-Transkripten. `--all` archiviert jedes Transkript, das noch nicht archiviert oder seitdem geändert wurde. |
| `mlp harvest [--since <date>] [--project <substr>] [--limit N]` | Findet Fehler-zu-Behebung-Episoden im Archiv und schreibt Kandidaten-Digests. Idempotent. |
| `mlp candidates [--json]` | Listet Kandidaten mit Status: new, distilled oder rejected. |
| `mlp distill [<candidate-id>\|--all] [--model haiku] [--limit N] [--dry-run]` | Macht über deine `claude`-CLI aus Kandidaten Lektionsentwürfe. `--dry-run` gibt nur den Prompt aus. |
| `mlp drafts` | Listet Entwürfe, die auf Prüfung warten. |
| `mlp accept <draft-id> [--edit]` | Prüft einen Entwurf mit Lint und verschiebt ihn nach `lessons/`. |
| `mlp reject <id>` | Markiert einen Kandidaten oder Entwurf als abgelehnt. Er wird nicht erneut geerntet. |
| `mlp hook <kind>` | Hook-Einstiegspunkt (`prompt`, `edit`, `post-tool`, `session-start`, `session-end`). Wird von Claude Code genutzt, nicht von Menschen. |
| `mlp help [command]` | Verwendung aller Befehle oder eines Befehls. |

Unbekannte Befehle geben die Verwendung aus und beenden sich mit 1.

## Konfiguration

Die Standardwerte funktionieren ohne Konfiguration. Um sie zu überschreiben, lege `MLP_HOME/config.json` an. Jeder weggelassene Schlüssel behält seinen Standardwert:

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

| Schlüssel | Standard | Bedeutung |
|---|---|---|
| `maxLessons` | 3 | Höchstzahl der pro Hook-Aufruf eingefügten Lektionen. |
| `maxChars` | 2000 | Höchstzahl der Zeichen in einem eingefügten Kontext. |
| `bodyChars` | 600 | Höchstzahl der eingefügten Zeichen pro Lektionstext. |
| `transcriptRoots` | `["~/.claude/projects"]` | Wo `archive` nach Claude-Code-Transkripten sucht. |
| `claudeBin` | `"claude"` | Von `distill` verwendeter Befehl. Gib einen vollständigen Pfad an, wenn `claude` nicht im PATH liegt. |
| `distillModel` | `"haiku"` | An `claude -p --model` übergebenes Modell. |
| `failureRegex` | `null` | Ersetzt das eingebaute Muster für Fehlerausgaben, das `harvest` und der Post-Tool-Hook verwenden. |
| `extraCorrectionWords` | `[]` | Zusätzliche Wörter, die bei `harvest` als Korrektur des Nutzers zählen. |

Weitere Umgebungsvariablen: `MLP_HOME` legt den Datenordner fest. `MLP_DISABLE=1` macht jeden Hook für eine Shell wirkungslos. Eine leere Datei namens `disabled` in `MLP_HOME` bewirkt dasselbe für alle Sessions.

## Datenschutz

- Hooks senden nie Daten irgendwohin. Sie lesen das Hook-JSON von Claude Code, lesen die Lektionsdateien und schreiben lokale Logs.
- Netzwerkaktivität entsteht nur durch `mlp distill`, das deine eigene `claude`-CLI ausführt, und nur dann, wenn du es ausführst.
- Alle Nutzerdaten liegen unter `MLP_HOME`. Ins Repository wird nichts geschrieben.
- Das Repository enthält nur synthetische Testdaten und allgemeine Beispiellektionen. Eine Datenschutzprüfung im Pre-Commit lehnt Commits mit Home-Ordner-Pfaden echter Nutzer, E-Mail-Adressen oder Einträgen aus deiner privaten Sperrliste ab.

Was das Archiv enthält, was verschlüsselt ist und was nicht, und wie man es löscht: [docs/privacy.md](docs/privacy.md).

## Vergleich mit anderen Ansätzen

**Memory-Dateien, die in jeder Session geladen werden** (eine große Anweisungs- oder Notizdatei). Das ist einfach, braucht keine Werkzeuge, und alles ist immer sichtbar. Die Kosten: Jede Session zahlt für alles, die Datei wächst unbegrenzt, und die Relevanz bleibt dem Leser überlassen. multi-lesson-path lädt wenige kurze Lektionen nur dann, wenn ihre Auslöser passen, und begrenzt die Größe dessen, was es hinzufügt.

**MCP-basierte Memory-Tools** (ein Server, den der Agent abfragen kann). Sie sind flexibel, und der Agent kann jederzeit eine gezielte Frage stellen. Der Nachteil: Der Agent muss sich entscheiden, das Tool aufzurufen, die Suche hängt also davon ab, dass das Modell ans Nachschauen denkt, genau der Fehler, den dieses Projekt vermeiden soll. Ein Serverprozess bringt außerdem bewegliche Teile mit. multi-lesson-path läuft als einfache Hook-Befehle, die Claude Code bei festen Ereignissen aufruft, ohne Server und ohne Modell im Suchpfad.

Beides lässt sich zusammen nutzen. Hooks entscheiden, was gepusht wird; ein Tool kann für gezielte Suchen trotzdem nützlich sein.

## Testergebnisse

<p align="center"><img src="docs/assets/results-overview.svg" alt="Testergebnisse: 84 von 84 Tests bestanden; Hook-Latenz 39 bis 49 ms pro Aufruf mit 68 Lektionen (davon 33 ms Node-Start) und 62 bis 65 ms mit 300 Lektionen; Lektionen live in Claude Code verifiziert für UserPromptSubmit, PreToolUse und PostToolUse; 0 von 10 nicht zugehörigen Prompts lösten eine Lektion aus" width="900"></p>

Was getestet wurde, wie, und was dabei herauskam, einschließlich der Erfassungs-Pipeline an echten Sessions und der sieben Probleme, die beim Einsatz des Werkzeugs an sich selbst gefunden wurden: [docs/RESULTS.md](docs/RESULTS.md).

## Spart es Tokens?

Manchmal, und vor allem indem es fehlgeschlagene Versuche verhindert, nicht indem es Läufe kürzer macht. Wir haben einen kleinen A/B-Benchmark durchgeführt: sechs winzige Node.js-Projekte, fünf davon mit je einem nicht offensichtlichen Stolperstein, den eine „frühere Session“ bereits gelöst hatte, plus eine Kontrollaufgabe ohne relevante Lektion. Jede Aufgabe lief headless mit Claude Haiku fünfmal mit deaktivierten Hooks und fünfmal mit aktivierten Hooks (insgesamt 60 Läufe).

<p align="center"><img src="docs/assets/token-cost.svg" alt="A/B-Benchmark: Gesamtkosten 0,1610 $ aus gegenüber 0,1551 $ an (-3,7 %), 26/30 gegenüber 30/30 gelöste Aufgaben, Kosten pro gelöster Aufgabe 0,0062 $ gegenüber 0,0052 $ (-16,5 %), mit den mittleren Kosten pro Aufgabe für sechs Aufgaben" width="900"></p>

| | Hooks aus | Hooks an | Änderung |
|---|---|---|---|
| Gelöste Aufgaben | 26 / 30 | 30 / 30 | +4 |
| Gesamtkosten | $0.1610 | $0.1551 | −3,7 % |
| Tokens gesamt | 7,15 Mio. | 6,72 Mio. | −5,9 % |
| Turns gesamt | 266 | 229 | −13,9 % |
| **Kosten pro gelöster Aufgabe** | **$0.0062** | **$0.0052** | **−16,5 %** |

So ist es zu lesen:

- **Der klare Effekt liegt beim Erfolg, nicht beim Preis.** Bei `build-stage-lock` (ein kryptischer Fehlercode, dessen Lösung in einem langen Dokument vergraben ist) löste der Agent 1 von 5 Läufen ohne die Lektion und 5 von 5 mit ihr. Diese Läufe kosteten etwas mehr, weil sie weiterliefen, bis die Arbeit erledigt war.
- **Kostenunterschiede pro Aufgabe sind bei dieser Größe meist Rauschen.** Die Kontrollaufgabe erhielt in keinem Lauf eine Lektion und war in der „An“-Gruppe trotzdem 15 % günstiger. Betrachte Unterschiede innerhalb von etwa ±20 % bei einer Aufgabe als Streuung von Lauf zu Lauf.
- **Das Matching ist nicht perfekt.** Bei `generated-routes` wurde die Lektion nie ausgelöst, weil der Agent die generierte Datei, die der Pfad-Glob der Lektion beobachtet, nie bearbeitet hat.
- **Der Mehraufwand ist gering, wenn nichts passt:** Es wird überhaupt kein Text hinzugefügt.

Vollständige Methode, Tabellen pro Aufgabe und Einschränkungen: [benchmarks/token-cost/RESULTS.md](benchmarks/token-cost/RESULTS.md). Die Rohergebnisse liegen in `benchmarks/token-cost/results/`. Du kannst den Benchmark selbst erneut ausführen mit `node benchmarks/token-cost/run.js --reps 5` (siehe [benchmarks/token-cost/README.md](benchmarks/token-cost/README.md)).

## Einschränkungen

- **Das Matching ist lexikalisch, nicht semantisch.** Eine Lektion passt, wenn Wörter im Prompt, im Pfad oder in der Fehlerausgabe zu den Schlüsselwörtern der Lektion passen. Ein Problem, das mit ganz anderen Wörtern beschrieben wird, passt erst, wenn ein Schlüsselwort ergänzt wird. Schreibe Schlüsselwörter so, wie du und der Agent das Problem beschreiben würdet, bei mehreren Sprachen auch in mehr als einer.
- **Lektionen brauchen Pflege.** Harvest und Distill liefern Entwürfe, kein fertiges Wissen. Eine schlechte Lektion wird genauso selbstsicher eingefügt wie eine gute. Deshalb ist die Annahme manuell und deshalb gibt es Feedback.
- **Die Einfügung ist ein Hinweis.** Der Text sagt „sieh dir das zuerst an“. Der Agent kann ihn trotzdem ignorieren, und der Befehl feedback ist für falsche oder veraltete Lektionen da.
- **Hook-Laufzeit.** Hooks sind darauf ausgelegt, mit etwa 300 Lektionen in unter 150 ms fertig zu sein. Sehr große Lektionsmengen oder ein langsamer Datenträger können das überschreiten.
- **Abhängig von der Hook-Schnittstelle von Claude Code.** Die fünf Hook-Ereignisse und ihre JSON-Formen stammen von Claude Code. Ändert sich diese Schnittstelle, sind `mlp doctor` und das Hook-Fehlerlog die ersten Anlaufstellen.
- **Transkriptformat.** Harvest liest das Session-Transkriptformat von Claude Code. Nicht erkannte Zeilen werden übersprungen, aber die Episodenerkennung ist nur so gut wie das Format, das sie sieht.
- **Nur ein kleiner Benchmark.** Der Token-Benchmark oben ist synthetisch und klein. Mit `mlp stats` und `mlp review` siehst du, wie sich Lektionen mit deinen eigenen Daten verhalten.

## Deinstallation

```bash
node bin/mlp.js uninstall
```

Das entfernt nur die Hook-Einträge von multi-lesson-path aus deinen Claude-Code-Einstellungen. Deine Lektionen, das Archiv und die Logs bleiben in `MLP_HOME`. Lösche diesen Ordner, um alle Daten zu entfernen. Das von `install` angelegte Einstellungs-Backup bleibt ebenfalls erhalten.

## Dokumentation

- [docs/lesson-format.md](docs/lesson-format.md): Front Matter, Matching-Regeln, Ranking, Filter
- [docs/hooks.md](docs/hooks.md): die fünf Hooks, ihre Eingaben, Ausgaben und ihr Verhalten bei Fehlern
- [docs/capture.md](docs/capture.md): archive, harvest, distill, accept
- [docs/privacy.md](docs/privacy.md): was gespeichert wird, wo, und was nie gesendet wird
- [docs/faq.md](docs/faq.md): häufige Fragen
- [docs/RESULTS.md](docs/RESULTS.md): Testergebnisse, Zahlen der Erfassungs-Pipeline, beim Einsatz an sich selbst gefundene Probleme ([Türkçe](docs/RESULTS.tr.md))
- [benchmarks/token-cost/RESULTS.md](benchmarks/token-cost/RESULTS.md): A/B-Benchmark der Token-Kosten
- [CONTRIBUTING.md](CONTRIBUTING.md): Entwicklungsumgebung und Regeln für Beiträge
- [CHANGELOG.md](CHANGELOG.md): Versionsverlauf

## Lizenz

MIT. Siehe [LICENSE](LICENSE).
