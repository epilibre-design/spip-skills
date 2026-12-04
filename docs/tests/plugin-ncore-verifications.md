# plugin-ncore — verifications

Where each fact of `skills/plugin-ncore` comes from. Runs: SPIP 4.4.28, SQLite, PHP built-in server, in the
spip-blocs-lab trial `experiences/n-core-ollie` (Saisies 6.4.1, YAML 3.3.0, Cache Factory 1.10.0, trial plugin
`ncoreollie`: static inclusion, no ajax, no capsule, `inc/ncore_conteneur` loaded in its `_fonctions.php`).

N-Core builds:

- **1.2.0**: `eb323fe` (1.2.0 `97d87b0` + the upstream fix of 2026-09-03), as published.
- **1.2.0 + 0001–0005**: the trial's fork `815e1ba`, with the fixes 0001–0005 proposed for upstream (string
  container, static cache, `conteneur_compiler` `#GET`, autorisation, missing type in ajax/contexts caches). The
  trial's phases ran on it, through N-Core's own `conteneur_compiler` with string identifiers: they depended on fixes
  0001 and 0003 (and 0002 with several containers per page). Fixes 0006 and 0007 are not in it.

## Runs

| Fact (SKILL.md section) | Build | Date |
|---|---|---|
| Children of a container noisette rendered once, page environment (Vocabulary traps) | 1.2.0 + 0001–0005 | 2026-12-04 |
| Absent `contexte` → `['env']`: three types, absent / `'env'` / `['id_article']`, all render `id_article=1` | 1.2.0 + 0001–0005 | 2026-12-04 |
| Operations do not invalidate the page cache | 1.2.0 + 0001–0005 | 2026-12-04 |
| `conteneur_identifier()` undefined, `noisette_encapsuler()` undefined on second display (defects 6, 7) | 1.2.0 + 0001–0005 | 2026-12-04 |
| 123 cache entries against 3 (Cost) | 1.2.0 + 0001–0005 | 2026-12-04 |
| `conteneur_compiler` with a string container, three versions, two containers (A) | 1.2.0 and 1.2.0 + 0001–0005 | 2026-12-04 |
| The override on the trial's recipes: grid per article, pagination `debut_<id_noisette>`, two grids, header with container noisettes (B) | 1.2.0 and 1.2.0 + 0001–0005 | 2026-12-04 |
| New type, caches not emptied (C) | 1.2.0 and 1.2.0 + 0001–0005 | 2026-12-04 |
| `noisette_parametrer()` and `ncore_noisette_lister()` for all containers (D) | 1.2.0 and 1.2.0 + 0001–0005 | 2026-12-04 |

### A. `conteneur_compiler` and two containers on one page

Two squelette containers `zz_a` and `zz_b`, one noisette each (type `zz_marque`, `contexte: 'aucun'`,
`inclusion: 'statique'`, squelette `<p data-zz="[(#ENV{id_noisette})]"></p>`). The page includes both:

```html
<section id="a"><INCLURE{fond=conteneur_compiler, plugin=ncoreollie, id_conteneur=zz_a}></section>
<section id="b"><INCLURE{fond=conteneur_compiler, plugin=ncoreollie, id_conteneur=zz_b}></section>
```

Three `conteneur_compiler.html`: N-Core's own file (*origin*); the version first shipped by the skill, `#GET` instead
of `#ENV` (*#GET only*); the current override, `ncore_noisette_lister()` through a plugin filter (*override*). Each
page fetched twice (computation, then from the cache), after invalidation and a 1.1 s wait.

| Build | origin | #GET only | override |
|---|---|---|---|
| 1.2.0 | a: none, b: none | a: none, b: none | a: its noisette, b: its noisette |
| 1.2.0 + 0001–0005 | a: its noisette, b: its noisette | same | same |

On 1.2.0, *origin* and *#GET only* answer HTTP 200 with empty sections, and `tmp/log/spip.log` records:

```
:Pub:ERREUR: Erreur d’exécution plugins/ncoreollie/conteneur_compiler.html | File […]/plugins/ncore/ncore/ncore.php Line 1081 : ncore_conteneur_verifier(): Argument #2 ($conteneur) must be of type array, string given, called in […]/plugins/ncore/inc/ncore_noisette.php on line 762
```

### B. The trial's recipes with the override

The trial's compositions and Blocs Core reference HTML (`preuves/core/`), HTML only (no browser): `cartes-articles`
(a grid type including `conteneur_compiler` per article) compared to Core, computed then from the cache;
`articles-pagines`: one `debut_<id_noisette>` parameter and pages 1–3 compared to Core; `articles-pagines-double`:
two distinct parameters, the first grid moved to page 2 alone; `entete` (container noisettes) on an article and a
rubrique compared to Core, twice each.

| Build | without override | with override |
|---|---|---|
| 1.2.0 | the four fail | the four pass |
| 1.2.0 + 0001–0005 | — (the trial's phases) | the four pass |

### C. New type, caches not emptied

Page rendered (type caches written), then a new type `zz_neuf` (`contexte: ['id_article']`, squelette
`<p data-zz="neuf">id_article=[(#ENV{id_article})]</p>`) loaded with `type_noisette_charger()` only, one noisette
added, page with `id_article=1` rendered; then `type_noisette_decacher()` and rendered again.

| Build | without decacher | `spip.log` | after decacher |
|---|---|---|---|
| 1.2.0 | noisette absent, HTTP 200 | `ncore_fonctions.php Line 275 : array_flip(): Argument #1 ($array) must be of type array, false given` | `id_article=1` |
| 1.2.0 + 0001–0005 | `id_article=` (empty context) | nothing | `id_article=1` |

Noisettes and test files removed after each run; the trial's plugin and fork reinstalled.

### D. `noisette_parametrer()` and listing all containers

One PHP hit (`spip php:eval`), noisettes of the trial's first type in containers `zz_a` and `zz_b`. Same results on
both builds.

| Call | Result |
|---|---|
| Three merges `a`, `b`, `c`, each reading the parameters with `noisette_lire()` | `{a: 1, c: 3}`: `b` lost |
| Same, reading with `ncore_noisette_decrire()` | `{classes: '', a: 1, b: 2, c: 3}` |
| `noisette_parametrer($p, $id, ['rang_noisette' => 1])` on a noisette at rank 3 | returns `true`, rank still 3 |
| `ncore_noisette_lister($p, [], 'id_noisette', 'rang_noisette')` | keyed by container (`article`, `zz_a`, `zz_b`…), each `[rang] => description`: `zz_a` has ranks 1, 2, 3, `zz_b` rank 1 |
| `ncore_noisette_lister($p, [], 'type_noisette', 'id_noisette')` | one level, `[id_noisette] => type_noisette` (19 entries) |

Noisettes removed with `conteneur_vider()`; the trial's plugin reinstalled.

## Read in the source only (1.2.0 + `eb323fe`)

| Fact | Source |
|---|---|
| Inclusion: schema says `statique`, code defaults to dynamic | `noisettes/type_noisette.schema.json:101`; `ncore/ncore.php:455-470` |
| Ajax default `true` | `ncore/ncore.php:422` |
| Encapsulation service default `true`; `_NCORE_ENCAPSULATION_AUTO` | `ncore/ncore.php:1021`; `ncore_fonctions.php:10-16, 335` |
| Container type forced to `contexte: ['aucun']`, `ajax: 'non'` | `inc/ncore_type_noisette.php:144-153` |
| `noisette_deplacer()` signature | `inc/ncore_noisette.php:440` |
| `noisette_parametrer()` keeps only the editable fields (no `encapsulation` for a container noisette), stores them as given | `inc/ncore_noisette.php:188-193`; `ncore/ncore.php:717-731` |
| `noisette_lire()` static caches | `inc/ncore_noisette.php:337-338, 357-361` |
| Children copied / deleted only for `est_conteneur === 'oui'` | `inc/ncore_noisette.php:263-266, 676` |
| Invalidation only in the form | `formulaires/editer_noisette.php:361` |
| `#ENV{noisettes}` after `#SET{noisettes}` | `conteneur_compiler.html:17-18` |
| `noisette_repertorier()` static cache keyed `[$plugin][$cle]` (not observable on 1.2.0, where the `TypeError` comes first) | `inc/ncore_noisette.php:751-765` |
| `type_noisette_ajaxifier()` returns `null` for a type missing from an existing cache | `ncore_fonctions.php:42, 89` |
| `autoriser_noisette_editer_dist()`: hard-coded `noizetier`, non-empty storage | `ncore_autorisations.php:37-46` |
| Service lookup, `$stockage`, services searched without it | `ncore/ncore.php:1304-1322`; `:426, 459, 491, 1025, 1053` |
| Storage service calls | `ncore/ncore.php:58, 325, 373, 528, 603, 783, 837, 893, 957, 1258`; `ncore_noisette_lister` `:889-934` |
| Stored descriptions carry `plugin` (DATA `{plugin}` criterion) | `inc/ncore_noisette.php:84` |
