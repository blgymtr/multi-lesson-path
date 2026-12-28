<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="multi-lesson-path"></p>

[English](README.md) · [Français](README.fr.md) · **Español** · [Deutsch](README.de.md) · [Türkçe](README.tr.md)

<p align="center"><img src="docs/assets/banner.svg" alt="multi-lesson-path: lecciones que te encuentran." width="100%"></p>

<p align="center">
  <a href="https://github.com/blgymtr/multi-lesson-path/actions/workflows/ci.yml"><img src="https://github.com/blgymtr/multi-lesson-path/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="Licencia: MIT">
  <img src="https://img.shields.io/badge/node-%3E%3D18-brightgreen" alt="Node.js 18 o superior">
  <img src="https://img.shields.io/badge/dependencies-zero-success" alt="Cero dependencias">
  <img src="https://img.shields.io/badge/Claude%20Code-hooks-8A2BE2" alt="Hooks de Claude Code">
</p>

# multi-lesson-path

Lecciones que te encuentran: memoria entre proyectos para Claude Code, entregada mediante hooks.

multi-lesson-path guarda lecciones breves y revisadas de trabajos anteriores (qué falló, por qué y qué lo arregló) e inyecta las relevantes en Claude Code cuando empieza una situación que coincide: un prompt que menciona el problema, una edición de un archivo relacionado o un comando cuya salida se parece al fallo conocido. El agente no tiene que acordarse de consultar.

## El problema

Los agentes de programación olvidan entre sesiones. Un arreglo que costó una hora encontrar la semana pasada se redescubre hoy, en el mismo proyecto o en otro, y el agente suele recorrer los mismos enfoques que ya habían fallado.

La solución habitual es un archivo de memoria o una carpeta de notas con una línea del tipo «consulta primero tus notas». Con eso fallan dos cosas:

- El archivo crece hasta que nadie, ni persona ni agente, lo lee entero. Todo se carga en cada sesión, sea relevante o no.
- La instrucción de consultar las notas es en sí misma contexto, y se pierde en sesiones largas, en la compactación o en un proyecto nuevo que nunca tuvo esa línea.

multi-lesson-path quita la lectura de las manos del agente. Las lecciones son archivos pequeños con disparadores explícitos. Los hooks, que Claude Code ejecuta de forma determinista en eventos fijos, deciden cuándo una lección es relevante y la añaden al contexto en ese momento.

## Cómo se ve

Cuando Claude va a editar un archivo que cubre una lección, la lección llega antes de la edición:

<p align="center"><img src="docs/assets/demo-edit-hook.svg" alt="Claude va a editar viewmodel.gd; la lección correspondiente se inyecta como contexto" width="100%"></p>

Cuando un comando falla con un error conocido, la lección llega justo después del fallo:

<p align="center"><img src="docs/assets/demo-failing-command.svg" alt="Un comando python que falla dispara una lección inyectada" width="100%"></p>

## Cómo funciona

<p align="center"><img src="docs/assets/how-it-works.svg" alt="Los eventos de hook pasan por el comparador; las lecciones coincidentes se inyectan como contexto" width="100%"></p>

Propiedades clave:

- **Determinista.** La coincidencia se basa en palabras clave, patrones de ruta (glob) y subcadenas de error. La misma entrada produce las mismas lecciones. No hay ninguna llamada a un modelo en el camino del hook.
- **Acotado.** Como máximo 3 lecciones por inyección, 600 caracteres por cuerpo de lección y 2000 caracteres para todo el contexto. Cada lección se muestra como máximo una vez por sesión.
- **Silencioso cuando no es relevante.** Si nada coincide, el hook no imprime nada y termina con código 0. Los fallos de un hook nunca bloquean la acción que Claude está realizando.
- **Local.** Los hooks no envían nada a ninguna parte. Todos los datos viven en una sola carpeta, `MLP_HOME`.

## Para qué sirve

- Desarrolladores que usan Claude Code en varios proyectos y tropiezan una y otra vez con las mismas trampas de entorno o de herramientas.
- Equipos que quieren un conjunto compartido y revisable de lecciones cortas en lugar de un archivo de notas cada vez más grande.
- Personas que quieren conservar correcciones de sesiones reales: `mlp harvest` y `mlp distill` convierten transcripciones pasadas en borradores para revisar.
- Mantener pequeño el contexto del agente: unas pocas lecciones cortas se inyectan solo cuando coincide un prompt, un archivo editado o la salida de un comando.
- Cualquiera que quiera una memoria sin servidor, sin base de datos y sin llamada a un modelo en la recuperación.

## Ideas para el futuro

- Añadir coincidencia semántica, por ejemplo sinónimos o embeddings, como capa opcional junto a la coincidencia actual por palabras clave, patrones de ruta y subcadenas de error.
- Admitir otros agentes de código con sistemas de hooks; hoy depende de los cinco eventos de hook de Claude Code y de sus formatos JSON.
- Hacer que el análisis de transcripciones de harvest tolere mejor los cambios de formato, con datos de prueba versionados para cada formato conocido.
- Repetir el benchmark de tokens con más tareas, más repeticiones y otros modelos; el actual es pequeño y usa un solo modelo.
- Ofrecer una pequeña interfaz para revisar borradores y comentarios, además de los comandos `review`, `accept` y `reject` de la línea de comandos.
- Traducir los documentos de `docs/`; hasta ahora solo la página de resultados existe en un segundo idioma.

## Inicio rápido

Requisitos: Node.js 18 o superior. No hay dependencias de npm.

```bash
git clone <repo-url> multi-lesson-path
cd multi-lesson-path
node bin/mlp.js install
```

`install` copia el programa en `MLP_HOME/app` (por defecto `~/.claude/multi-lesson-path`), crea las carpetas de datos, hace una copia de seguridad del archivo de ajustes de Claude Code en `settings.json.bak-mlp-<timestamp>` y añade cinco entradas de hook a `~/.claude/settings.json`. Si se ejecuta de nuevo, solo reemplaza sus propias entradas. Los hooks se ejecutan desde la copia en `MLP_HOME/app`, así que vuelve a ejecutar `install` después de traer actualizaciones de este repositorio. `mlp doctor` te avisa cuando la copia está desactualizada.

Los ejemplos de abajo escriben `mlp` en lugar de `node bin/mlp.js` desde el repositorio. Añade la carpeta `bin` del repositorio a tu PATH o usa el comando completo, como prefieras.

Comprueba que la búsqueda funciona con una ejecución de prueba. Muestra coincidencias, puntuaciones y motivos, y no cambia ningún estado:

```bash
mlp check --prompt "python was not found after install"
```

Ejemplos de ejecuciones de prueba con las lecciones de ejemplo incluidas:

<p align="center"><img src="docs/assets/demo-check.svg" alt="mlp check muestra qué lecciones coinciden, con puntuaciones y motivos" width="100%"></p>

Crea tu primera lección:

```bash
mlp new my-first-lesson --title "Short description of the problem"
```

Esto escribe una plantilla en `MLP_HOME/lessons/my-first-lesson.md` e imprime la ruta. Edítala y luego valídala:

```bash
mlp lint
mlp check --prompt "a sentence a future you would type when this problem appears"
```

Para ver ejemplos que funcionan, cópialos en tu carpeta de lecciones. Los archivos de `examples/lessons/` son genéricos y sirven de plantilla:

```bash
cp examples/lessons/*.md ~/.claude/multi-lesson-path/lessons/
```

Inicia una nueva sesión de Claude Code y haz una pregunta relacionada. El texto inyectado aparece en el contexto de la sesión como `[multi-lesson-path] ...`.

## Escribir una lección

Una lección es un archivo Markdown con un pequeño bloque de front matter:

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

El cuerpo es Markdown libre. La convención de tres partes etiquetadas (**Didn't work:**, **Root cause:**, **Fix:**) mantiene las lecciones cortas y hace explícitos los intentos fallidos, para que el siguiente agente no los repita.

Referencia completa de campos, reglas de coincidencia y clasificación: [docs/lesson-format.md](docs/lesson-format.md). Lecciones de ejemplo: [examples/lessons/](examples/lessons/).

## Captura: convertir sesiones pasadas en lecciones

<p align="center"><img src="docs/assets/capture-pipeline.svg" alt="Pipeline de captura: archivo, harvest, distill, revisión humana, lecciones" width="100%"></p>

Escribir lecciones a mano funciona, pero la mayoría de las lecciones útiles ya están en sesiones pasadas. El pipeline de captura ayuda a encontrarlas:

1. **archive**: Claude Code borra las transcripciones antiguas después de `cleanupPeriodDays` (30 días por defecto). Un hook `SessionEnd` lanza `mlp archive` en segundo plano, que guarda una copia condensada y comprimida con gzip de cada sesión en `MLP_HOME/archive/`. También puedes ejecutar `mlp archive --all` una vez para las transcripciones existentes.
2. **harvest**: recorre el archivo en busca de episodios de fallo seguido de arreglo: resultados de herramientas que fallan, salidas de shell que fallan y correcciones del usuario, seguidos de un paso que lo resuelve. Cada episodio se convierte en un resumen candidato en `MLP_HOME/candidates/`.
3. **distill**: `mlp distill` envía un resumen candidato a tu propia CLI `claude` (`claude -p`, sin herramientas) y pide una lección generalizable, o `null` si es una anécdota puntual. El resultado es un borrador en `MLP_HOME/drafts/`. Nada llama a un modelo a menos que ejecutes este comando.
4. **accept o reject**: tú lees el borrador. `mlp accept <draft-id> --edit` lo valida con lint y lo mueve a `lessons/`. `mlp reject <id>` marca el candidato para que nunca se vuelva a recolectar.

Detalles, límites y opciones: [docs/capture.md](docs/capture.md).

## Comandos

Opciones globales: `--home <dir>` sustituye `MLP_HOME` para una ejecución; `--json` imprime salida legible por máquina donde se admite. Ejecuta `mlp help <command>` para ver el uso.

| Comando | Propósito |
|---|---|
| `mlp install [--settings <file>] [--no-copy]` | Copia el programa en `MLP_HOME/app`, crea las carpetas, hace una copia de seguridad y fusiona las cinco entradas de hook en los ajustes de Claude Code (por defecto `~/.claude/settings.json`). Idempotente. |
| `mlp uninstall [--settings <file>]` | Elimina solo las entradas de hook de multi-lesson-path. Conserva tus datos. |
| `mlp check (--prompt <text> \| --file <path> \| --error <text>) [--cwd <dir>]` | Ejecución de prueba: imprime qué lecciones coincidirían, con sus puntuaciones y motivos. No escribe estado ni registro. |
| `mlp list` | Lista las lecciones con id, estado, engines, hits (en total y en los últimos 30 días) y último hit. |
| `mlp show <id>` | Imprime una lección. |
| `mlp search <text>` | Búsqueda de subcadena en id, título, palabras clave y cuerpo. |
| `mlp new <id> [--title …]` | Escribe una plantilla de lección en `lessons/` e imprime su ruta. |
| `mlp lint` | Informa de ids duplicados, campos que faltan, slugs incorrectos, globs no válidos, cuerpos vacíos y claves desconocidas. Termina con código 1 si hay errores. |
| `mlp stats [--days 30]` | Hits por lección y por evento de hook. |
| `mlp review [--days 60]` | Lecciones nunca usadas, no usadas recientemente o con comentarios `wrong`. Incluye las advertencias de lint. |
| `mlp feedback <id> helpful\|wrong [--note …]` | Registra un comentario. Las lecciones con comentarios `wrong` repetidos bajan en el ranking y luego se descartan. |
| `mlp retire <id>` | Establece `status: retired`. Las lecciones retiradas nunca coinciden. |
| `mlp doctor` | Comprueba la versión de Node, `MLP_HOME`, si la copia instalada está al día, las entradas de hook en los ajustes, el resumen de lint y el tamaño del archivo. |
| `mlp privacy-check [paths…]` | Ejecuta el escáner de privacidad sobre los archivos indicados (o los archivos en staging). Consulta [docs/privacy.md](docs/privacy.md). |
| `mlp archive [--transcript <file>] [--all] [--full] [--roots <dir,…>]` | Archivo gzip condensado de las transcripciones de sesión. `--all` archiva todas las transcripciones aún no archivadas o modificadas desde entonces. |
| `mlp harvest [--since <date>] [--project <substr>] [--limit N]` | Encuentra episodios de fallo seguido de arreglo en el archivo y escribe resúmenes candidatos. Idempotente. |
| `mlp candidates [--json]` | Lista los candidatos con su estado: new, distilled o rejected. |
| `mlp distill [<candidate-id>\|--all] [--model haiku] [--limit N] [--dry-run]` | Convierte candidatos en lecciones borrador mediante tu CLI `claude`. `--dry-run` solo imprime el prompt. |
| `mlp drafts` | Lista los borradores pendientes de revisión. |
| `mlp accept <draft-id> [--edit]` | Valida un borrador con lint y lo mueve a `lessons/`. |
| `mlp reject <id>` | Marca un candidato o un borrador como rechazado. No se vuelve a recolectar. |
| `mlp hook <kind>` | Punto de entrada de los hooks (`prompt`, `edit`, `post-tool`, `session-start`, `session-end`). Lo usa Claude Code, no las personas. |
| `mlp help [command]` | Uso de todos los comandos o de uno. |

Los comandos desconocidos imprimen el uso y terminan con código 1.

## Configuración

Los valores por defecto funcionan sin configuración. Para cambiarlos, crea `MLP_HOME/config.json`. Cualquier clave que omitas conserva su valor por defecto:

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

| Clave | Por defecto | Significado |
|---|---|---|
| `maxLessons` | 3 | Máximo de lecciones inyectadas por llamada de hook. |
| `maxChars` | 2000 | Máximo de caracteres en un contexto inyectado. |
| `bodyChars` | 600 | Máximo de caracteres inyectados de cada cuerpo de lección. |
| `transcriptRoots` | `["~/.claude/projects"]` | Dónde busca `archive` las transcripciones de Claude Code. |
| `claudeBin` | `"claude"` | Comando que usa `distill`. Indica una ruta completa si `claude` no está en el PATH. |
| `distillModel` | `"haiku"` | Modelo que se pasa a `claude -p --model`. |
| `failureRegex` | `null` | Sustituye el patrón integrado de salida de fallo que usan `harvest` y el hook post-tool. |
| `extraCorrectionWords` | `[]` | Palabras adicionales que cuentan como corrección del usuario durante `harvest`. |

Otras variables de entorno: `MLP_HOME` define la carpeta de datos. `MLP_DISABLE=1` convierte todos los hooks en una operación nula para un shell. Crear un archivo vacío llamado `disabled` en `MLP_HOME` hace lo mismo para todas las sesiones.

## Privacidad

- Los hooks nunca envían datos a ninguna parte. Leen el JSON del hook de Claude Code, leen los archivos de lecciones y escriben registros locales.
- La única actividad de red procede de `mlp distill`, que ejecuta tu propia CLI `claude`, y solo cuando tú lo ejecutas.
- Todos los datos del usuario viven en `MLP_HOME`. No se escribe nada en el repositorio.
- El repositorio contiene solo datos de prueba sintéticos y lecciones de ejemplo genéricas. Una comprobación de privacidad en pre-commit rechaza los commits con rutas de carpetas personales de usuarios reales, direcciones de correo electrónico o entradas de tu lista de exclusión privada.

Qué contiene el archivo, qué está cifrado y qué no, y cómo borrarlo: [docs/privacy.md](docs/privacy.md).

## Comparación con otros enfoques

**Archivos de memoria cargados en cada sesión** (un archivo grande de instrucciones o notas). Es simple, no necesita herramientas y todo está siempre a la vista. Los costes: cada sesión paga por todo, el archivo crece sin límite y la relevancia queda en manos del lector. multi-lesson-path carga unas pocas lecciones breves solo cuando coinciden sus disparadores y limita el tamaño de lo que añade.

**Herramientas de memoria basadas en MCP** (un servidor que el agente puede consultar). Son flexibles y el agente puede hacer una pregunta precisa cuando quiera. La contrapartida es que el agente debe decidir llamar a la herramienta, de modo que la recuperación depende de que el modelo se acuerde de mirar, que es justo el fallo que este proyecto quiere evitar. Además, un proceso servidor añade piezas móviles. multi-lesson-path funciona como simples comandos de hook que Claude Code invoca en eventos fijos, sin servidor y sin modelo en el camino de la recuperación.

Ambos se pueden usar juntos. Los hooks deciden qué se empuja; una herramienta sigue siendo útil para búsquedas deliberadas.

## Resultados de las pruebas

<p align="center"><img src="docs/assets/results-overview.svg" alt="Resultados de las pruebas: 84 de 84 pruebas superadas; latencia de los hooks de 39 a 49 ms por llamada con 68 lecciones (33 ms de ellos son el arranque de Node) y de 62 a 65 ms con 300 lecciones; lecciones verificadas en vivo en Claude Code para UserPromptSubmit, PreToolUse y PostToolUse; 0 de 10 prompts no relacionados dispararon una lección" width="900"></p>

Qué se probó, cómo y qué salió, incluido el pipeline de captura sobre sesiones reales y los siete problemas encontrados al usar la herramienta sobre sí misma: [docs/RESULTS.md](docs/RESULTS.md).

## ¿Ahorra tokens?

A veces, y sobre todo evitando intentos fallidos, no acortando las ejecuciones. Hicimos un pequeño benchmark A/B: seis proyectos Node.js diminutos, cinco de ellos con una trampa poco evidente que una «sesión anterior» ya había resuelto, más una tarea de control sin lección relevante. Cada tarea se ejecutó en modo headless con Claude Haiku cinco veces con los hooks desactivados y cinco con los hooks activados (60 ejecuciones en total).

<p align="center"><img src="docs/assets/token-cost.svg" alt="Benchmark A/B: coste total 0,1610 $ sin hooks frente a 0,1551 $ con hooks (-3,7 %), 26/30 frente a 30/30 tareas resueltas, coste por tarea resuelta 0,0062 $ frente a 0,0052 $ (-16,5 %), con el coste mediano por tarea de seis tareas" width="900"></p>

| | Hooks desactivados | Hooks activados | Cambio |
|---|---|---|---|
| Tareas resueltas | 26 / 30 | 30 / 30 | +4 |
| Coste total | $0.1610 | $0.1551 | −3,7 % |
| Tokens totales | 7,15 M | 6,72 M | −5,9 % |
| Turnos totales | 266 | 229 | −13,9 % |
| **Coste por tarea resuelta** | **$0.0062** | **$0.0052** | **−16,5 %** |

Cómo leerlo:

- **El efecto claro está en el éxito, no en el precio.** En `build-stage-lock` (un código de error críptico cuyo arreglo está enterrado en un documento largo) el agente resolvió 1 de 5 ejecuciones sin la lección y 5 de 5 con ella. Esas ejecuciones costaron algo más, porque siguieron hasta terminar el trabajo.
- **Las diferencias de coste por tarea son sobre todo ruido a este tamaño.** La tarea de control no recibió ninguna lección en ninguna ejecución y aun así salió un 15 % más barata en el grupo «activado». Trata las diferencias de alrededor de ±20 % en una tarea como variación entre ejecuciones.
- **La coincidencia no es perfecta.** En `generated-routes` la lección nunca se disparó, porque el agente nunca editó el archivo generado que vigila el glob de ruta de la lección.
- **La sobrecarga es pequeña cuando nada coincide:** no se añade ningún texto.

Método completo, tablas por tarea y limitaciones: [benchmarks/token-cost/RESULTS.md](benchmarks/token-cost/RESULTS.md). Los resultados en bruto están en `benchmarks/token-cost/results/`. Vuelve a ejecutarlo tú mismo con `node benchmarks/token-cost/run.js --reps 5` (consulta [benchmarks/token-cost/README.md](benchmarks/token-cost/README.md)).

## Limitaciones

- **La coincidencia es léxica, no semántica.** Una lección coincide cuando las palabras del prompt, de la ruta o de la salida de error coinciden con las palabras clave de la lección. Un problema descrito con palabras muy distintas no coincidirá hasta que se añada una palabra clave. Escribe las palabras clave como tú y el agente describiréis el problema, en más de un idioma si trabajas en varios.
- **Las lecciones necesitan curación.** Harvest y distill producen borradores, no conocimiento terminado. Una mala lección se inyecta con tanta seguridad como una buena. Por eso la aceptación es manual y por eso existen los comentarios.
- **La inyección es orientativa.** El texto dice «consulta esto primero». El agente aún puede ignorarlo, y el comando feedback existe para las lecciones que eran incorrectas o estaban obsoletas.
- **Tiempo de los hooks.** Los hooks están diseñados para terminar en menos de 150 ms con unas 300 lecciones. Conjuntos de lecciones muy grandes o un disco lento pueden superarlo.
- **Depende de la interfaz de hooks de Claude Code.** Los cinco eventos de hook y sus formas JSON vienen de Claude Code. Si esa interfaz cambia, `mlp doctor` y el registro de errores de los hooks son los primeros sitios donde mirar.
- **Formato de las transcripciones.** Harvest lee el formato de transcripción de sesión de Claude Code. Las líneas no reconocidas se omiten, pero la detección de episodios solo es tan buena como el formato que ve.
- **Solo un benchmark pequeño.** El benchmark de tokens de arriba es sintético y pequeño. Usa `mlp stats` y `mlp review` para ver cómo se comportan las lecciones con tus propios datos.

## Desinstalación

```bash
node bin/mlp.js uninstall
```

Esto elimina solo las entradas de hook de multi-lesson-path de los ajustes de Claude Code. Tus lecciones, el archivo y los registros permanecen en `MLP_HOME`. Borra esa carpeta para eliminar todos los datos. La copia de seguridad de los ajustes creada por `install` también se conserva.

## Documentación

- [docs/lesson-format.md](docs/lesson-format.md): front matter, reglas de coincidencia, clasificación, filtros
- [docs/hooks.md](docs/hooks.md): los cinco hooks, sus entradas, salidas y comportamiento ante fallos
- [docs/capture.md](docs/capture.md): archive, harvest, distill, accept
- [docs/privacy.md](docs/privacy.md): qué se guarda, dónde y qué nunca se envía
- [docs/faq.md](docs/faq.md): preguntas frecuentes
- [docs/RESULTS.md](docs/RESULTS.md): resultados de las pruebas, cifras del pipeline de captura, problemas encontrados al usar la herramienta sobre sí misma ([Türkçe](docs/RESULTS.tr.md))
- [benchmarks/token-cost/RESULTS.md](benchmarks/token-cost/RESULTS.md): benchmark A/B del coste en tokens
- [CONTRIBUTING.md](CONTRIBUTING.md): preparación del entorno de desarrollo y reglas para contribuir
- [CHANGELOG.md](CHANGELOG.md): historial de versiones

## Licencia

MIT. Consulta [LICENSE](LICENSE).
