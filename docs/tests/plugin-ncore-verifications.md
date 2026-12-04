# plugin-ncore — verifications

Where each *run* fact of `skills/plugin-ncore` was executed. Site: SPIP 4.4.28, SQLite, PHP built-in server, in the
spip-blocs-lab trial `experiences/n-core-ollie` (Saisies 6.4.1, YAML 3.3.0, Cache Factory 1.10.0).

N-Core builds:

- **1.2.0**: `eb323fe` (1.2.0 `97d87b0` + the upstream fix of 2026-09-03), as published.
- **patched**: fork `815e1ba` = `eb323fe` + patches 0001–0005 of the trial (`correctifs/`). The trial's phases ran
  on it: the facts below marked *patched* did not depend on the five fixes, but were not re-run on 1.2.0.

| Fact (SKILL.md section) | Build | Date |
|---|---|---|
| Children of a container noisette rendered once, page environment (Vocabulary traps) | patched | 2026-12-04 |
| Absent `contexte` → `['env']`: three types, absent / `'env'` / `['id_article']`, all render `id_article=1` | patched | 2026-12-04 |
| Operations do not invalidate the page cache | patched | 2026-12-04 |
| Type rendered before its load keeps an empty context | patched | 2026-12-04 |
| Grid workaround, pagination `debut_<id_noisette>` (One sub-tree per item) | patched | 2026-12-04 |
| `conteneur_identifier()` undefined, `noisette_encapsuler()` undefined on second display (defects; their fixes 0006, 0007 are not in the patched build) | patched | 2026-12-04 |
| 123 cache entries against 3 (Cost) | patched | 2026-12-04 |
| `conteneur_compiler` with a string container, three versions, two containers (below) | 1.2.0 and patched | 2026-12-04 |

## `conteneur_compiler` and two containers on one page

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
| patched | a: its noisette, b: its noisette | same | same |

On 1.2.0, *origin* and *#GET only* answer HTTP 200 with empty sections, and `tmp/log/spip.log` records:

```
:Pub:ERREUR: Erreur d’exécution plugins/ncoreollie/conteneur_compiler.html | File […]/plugins/ncore/ncore/ncore.php Line 1081 : ncore_conteneur_verifier(): Argument #2 ($conteneur) must be of type array, string given, called in […]/plugins/ncore/inc/ncore_noisette.php on line 762
```

The same result on both fetches. Noisettes and test files removed afterwards; the trial's plugin and fork reinstalled.

## Read in the source only

- `noisette_repertorier()` static cache keyed `[$plugin][$cle]` (`inc/ncore_noisette.php:751-765`): not observable
  on 1.2.0, where the `TypeError` comes first; the override avoids the function.
- `type_noisette_ajaxifier()` returning `null` for a type absent from an existing cache (`ncore_fonctions.php:42`,
  return type `bool`), fixed by patch 0005.
- Storage services and `ncore_chercher_service()` (`ncore/ncore.php:1304`).
