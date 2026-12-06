# Index des conventions : <owner>/<repo>

_Indexé sur `origin/<base>` au commit `<commit>` le <YYYY-MM-DD>. Un cache de lecture : la source fait foi et elle est relue avant d'être citée dans une review._

## Stack

- **Langage et framework** : <PHP 8.3, Laravel 11> (`composer.json`).
- **Appliqué par la CI**, jamais relevé en review : <formatter et preset, analyse statique et niveau, linters>.
- **Tests** : <framework, niveaux unit et feature, conventions de nommage>.
- **Écarts aux défauts du framework** : <…>.

## Sources

| Source                     | Couvre |
|----------------------------|--------|
| `CLAUDE.md`                | <…>    |
| `docs/<…>.md`              | <…>    |

Globs surveillés pour les nouvelles sources : `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, `docs/**/*.md`, `**/adr/**`, `.claude/skills/**`, `.github/pull_request_template.md`, `.gitlab/merge_request_templates/**`, <configs du formatter, des linters et de l'analyse statique>.

## Règles

Une ligne par règle, citée par son ID dans une review. Les IDs ne sont jamais réutilisés ni renumérotés : une règle retirée garde sa ligne, barrée, avec la date.

### Architecture

- **C1** <La règle, en une phrase.> (`<source>`, *<section>*)

### <Thème : API, base de données, tests, sécurité…>

- **C2** <…>

## ADR

Acceptées seulement ; une ADR remplacée renvoie à celle qui la remplace.

| ADR                     | Décision          |
|-------------------------|-------------------|
| [001](<chemin>)         | <en une phrase>   |

## Non-règles

Points écartés par l'utilisateur en review, à ne plus relever.

- <Le point.> Écarté le <YYYY-MM-DD> (PR <n>) : <la raison>.
