---
name: plugin-ncore
description: Use when a SPIP plugin or site uses N-Core (prefix ncore), the noisette engine behind noiZetier — declaring noisette types in YAML, writing the ncore/<prefixe>.php services, adding, moving or configuring noisettes through its API, displaying a container with conteneur_compiler or #NOISETTE_COMPILER, or debugging noisettes that render empty, ignore their children, keep stale output, or die with "Call to undefined function noisette_encapsuler()" or "conteneur_identifier()". Written for SPIP 4.x; N-Core does not run on SPIP 5.0.
---

# N-Core (noisette engine)

## Overview

N-Core is an **API**, not an editor: a "plugin utilisateur" (noiZetier, or yours) passes its prefix as first argument
of every function, provides **services** that N-Core looks up by name, and stores noisettes (block instances) in
**containers**. Read here: **1.2.0** (`97d87b0`) plus the upstream fix `eb323fe` (2026-09-03), GPL 3, requires
`yaml`, `ezcache` (Cache Factory) and `saisies`. Facts marked *run* were executed on SPIP 4.4.28 in the spip-blocs-lab
trial `experiences/n-core-ollie`; the others come from the source.

**The traps agents fall into** are defaults that contradict N-Core's own documentation, caches the API leaves stale,
and 1.2.0 defects that sit on the normal path. Check the release at hand (`paquet.xml`) before relying on a defect.

## SPIP 5.0

`paquet.xml` declares `compatibilite="[4.1.0;4.*]"`: SPIP 5.0 never activates it. Do not force the compatibility;
say the plugin needs a release whose `compatibilite` reaches 5.x.

## Vocabulary traps — verify before answering

| Wrong | Correct |
|---|---|
| "A container type's squelette loops and renders its children per item" | For a container noisette, `#NOISETTE_COMPILER` renders the children **once**, with the page environment, through `conteneur_compiler`, then puts them in place of `<!--noisettes-->` in the type's squelette (`noisette_encapsuler()`). Nothing from a loop reaches the children. *run* |
| "Inclusion is static by default" (`type_noisette.schema.json` says so) | **Dynamic**: a type with `inclusion: 'defaut'` (or no key) follows `ncore_type_noisette_initialiser_inclusion()`, which returns `true` unless the plugin provides the service. |
| "Without `contexte`, the noisette gets nothing" | It gets the whole environment: `type_noisette_charger()` turns an empty `contexte` into `['env']` (`inc/ncore_type_noisette.php`) *run*. A **container** type is forced to `contexte: ['aucun']` and `ajax: 'non'` whatever its YAML says. A list such as `['id_article']` passes only those variables, which keeps the noisette's cache key small. |
| "Types are stored in the database" | Type descriptions and signatures are ezcache files under `tmp/cache/ncore/<prefixe>/` (`ezcache/ncore.php`). Noisettes are in the meta `<prefixe>_noisettes`, `[id_conteneur][rang] => description`. |
| "The service decides the capsule" | `_NCORE_ENCAPSULATION_AUTO` (`true` by default, `ncore_fonctions.php`) forces a capsule on every non-container noisette, whatever the service returns. It is a global constant: setting it affects every plugin using N-Core on the site. |
| `noisette_deplacer($plugin, $id, $rang)` | `noisette_deplacer($plugin, $noisette, $conteneur_destination, $rang_destination, $stockage = '')` |
| "The API refreshes the pages" | No operation calls `suivre_invalideur()`: the plugin must invalidate after each one. *run* |

## Plugin services — `ncore/<prefixe>.php`

`ncore_chercher_service()` does `include_spip("ncore/<prefixe>")` and calls `<prefixe>_<service>` if it exists,
else N-Core's default in `ncore/ncore.php`.

| Service | Default | When to write it |
|---|---|---|
| `conteneur_verifier($plugin, array $conteneur): array` | none | **Always** for containers that are not noisettes (a page region…). |
| `conteneur_identifier($plugin, array $conteneur): string` | only for container noisettes (`type|noisette|id`) | Same. Never put `|` in your own identifiers. |
| `conteneur_construire($plugin, string $id_conteneur): array` | same | Same; needed when the API receives a string identifier. |
| `type_noisette_initialiser_dossier($plugin): string` | `'noisettes/'` | Own folder, e.g. `'noisettes_monplug/'` (relative to the SPIP path). |
| `type_noisette_initialiser_inclusion($plugin): bool` | `true` (dynamic) | Return `false` for static inclusion (see 1.2.0 defects). |
| `type_noisette_initialiser_ajax($plugin): bool` | `true` | Return `false`, or each noisette gets an `ajaxbloc` div. |
| `noisette_initialiser_encapsulation($plugin): bool` | `true` | Return `false` **and** define `_NCORE_ENCAPSULATION_AUTO` to `false` in `<prefixe>_options.php`. |
| `noisette_stocker`, `noisette_decrire`, `noisette_lister`, `type_noisette_stocker`… | meta / ezcache | Only for your own storage (SQL table…). |

Full list: `grep -n '^function ncore_' ncore/ncore.php` (28 functions, services and their helpers).

The three container services for page regions, as run in the trial (`verifier` returns the cleaned container, or
`[]` when it is not valid; `construire` is its inverse from the identifier):

```php
function monplug_conteneur_verifier(string $plugin, array $conteneur): array {
	$nom = $conteneur['squelette'] ?? '';
	return (is_string($nom) and preg_match('/^[a-z0-9_-]+$/', $nom)) ? ['squelette' => $nom] : [];
}
function monplug_conteneur_identifier(string $plugin, array $conteneur): string {
	return monplug_conteneur_verifier($plugin, $conteneur)['squelette'] ?? '';
}
function monplug_conteneur_construire(string $plugin, string $id_conteneur): array {
	return monplug_conteneur_verifier($plugin, ['squelette' => $id_conteneur]);
}
```

## Noisette type — `<dossier>/<type>.yaml` + `<type>.html`

```yaml
nom: 'Titre de l’article'
conteneur: 'non'          # 'oui' only for a group whose children are rendered as-is (see above)
contexte: ['id_article']  # 'env' if absent; a list passes only these variables
ajax: 'non'               # 'defaut' | 'oui' | 'non'
inclusion: 'statique'     # 'defaut' | 'statique' | 'dynamique'
parametres:               # Saisies
  - saisie: 'input'
    options: {nom: 'classes', label: 'Classes'}
```

A container type's `.html` is a **capsule**: its markup around a literal `<!--noisettes-->`. The squelette receives the
noisette's parameters (and its declared context) as `#ENV`.

Load or reload the types, then **empty the type caches**, or noisettes of a type seen before the load keep an empty
context and render nothing, silently (*run*):

```php
include_spip('inc/ncore_type_noisette');
type_noisette_charger('monplug');      // second arg true: force, ignoring the md5 signatures
type_noisette_decacher('monplug');     // ajax, inclusions, contextes caches
```

## API — `inc/ncore_noisette.php`, `inc/ncore_conteneur.php`

```php
include_spip('inc/ncore_noisette');
$id = noisette_ajouter('monplug', 'titre', ['squelette' => 'article'], $rang = 0);   // array or string identifier
noisette_parametrer('monplug', $id, ['parametres' => serialize($tous_les_parametres)]);
noisette_deplacer('monplug', $id, ['squelette' => 'entete'], 1);
noisette_dupliquer('monplug', $id, $conteneur, $rang = 0, $parametrage = null);
noisette_supprimer('monplug', $id);
noisette_lire('monplug', $id, 'parametres');            // unserialized array
noisette_repertorier('monplug', ['squelette' => 'article']);   // array container in 1.2.0
include_spip('inc/invalideur'); suivre_invalideur('monplug');  // after every write
```

- `noisette_parametrer()` stores each given field **as is**: read the current parameters, merge, `serialize()`.
- The children of a container noisette live in the container `<type>|noisette|<id_noisette>`
  (`#CONTENEUR_IDENTIFIER{monplug, #ARRAY{type_noisette, <type>, id_noisette, <id>}}`).
- `noisette_dupliquer()` and `noisette_supprimer()` copy or delete children **only** if the type is `conteneur: 'oui'`.

## Display

```html
<INCLURE{fond=conteneur_compiler, plugin=monplug, id_conteneur=article, id_article, env} />
```

`conteneur_compiler` loops on the container's noisettes and calls `#NOISETTE_COMPILER` for each. In 1.2.0 it renders
**nothing** (defect below): override it in your plugin first.

## One sub-tree per item of a loop (query grid)

No N-Core option renders children per loop item (*run*, H1-A of the trial). Workaround (*run*, H1-B): a type
declared `conteneur: 'non'` whose squelette includes the container of its children for each item:

```html
#SET{conteneur, #CONTENEUR_IDENTIFIER{monplug, #ARRAY{type_noisette, grille, id_noisette, #ENV{id_noisette}}}}
<BOUCLE_g(ARTICLES){par date}{inverse}{0,4}>
  <INCLURE{fond=conteneur_compiler, plugin=monplug, id_conteneur=#GET{conteneur}, id_article} />
</BOUCLE_g>
```

Add the children with `noisette_ajouter('monplug', 'titre', ['type_noisette' => 'grille', 'id_noisette' => $id])`;
they declare `contexte: ['id_article']`. Cost: duplicate and delete of the grid do not handle its children (copy with
none, children left orphan in the meta) — the editor must do it. Pagination per instance: name it after the noisette,
`#SET{nom, #VAL{_}|concat{#ENV{id_noisette}}}` then `{pagination 4, #GET{nom}}` gives the URL parameter
`debut_<id_noisette>`, stable when the noisette moves (*run*).

## 1.2.0 defects on the normal path

Fixes for all of them, as `git format-patch` series, are in spip-blocs-lab (`experiences/n-core-ollie/correctifs/`),
not yet submitted upstream on 2026-12-04. Workarounds that stay in your plugin:

| Symptom | Cause | Workaround in the plugin |
|---|---|---|
| `conteneur_compiler` renders no noisette | `#SET{noisettes,…}` then `{source table, #ENV{noisettes}}` | `conteneur_compiler.html` at the root of your plugin, below (overrides it for the whole site) |
| "Call to undefined function conteneur_identifier()" on a container noisette | `ncore_fonctions.php` loads the balise, not `inc/ncore_conteneur` *run* | `include_spip('inc/ncore_conteneur');` in `<prefixe>_fonctions.php` |
| "Call to undefined function noisette_encapsuler()" on the **second** display | dynamic inclusion writes PHP into the page cache; SPIP evaluates it without `ncore_fonctions.php` *run* | static inclusion: service `type_noisette_initialiser_inclusion` → `false`, or `inclusion: 'statique'` per type |
| `TypeError` from `noisette_repertorier('monplug', 'article')` | a string container reaches `ncore_conteneur_verifier()` | pass the array form |
| Second `noisette_repertorier()` of a hit returns the first container's list | static cache keyed without the container | one container per hit, or the patch |
| `autoriser('editer', 'noisette', …)` refused | hard-coded `noizetier` plugin and non-empty storage | define `autoriser_noisette_editer()` (overrides `autoriser_noisette_editer_dist`, `ncore_autorisations.php`) with your rights |
| `TypeError` in `type_noisette_ajaxifier()` / `noisette_contextualiser()` | type absent from an existing ezcache cache | `type_noisette_decacher()` after loading |

Corrected `conteneur_compiler.html` (same as the 1.2.0 file, `#GET` instead of `#ENV`):

```html
#SET{noisettes, #NOISETTE_REPERTORIER{#ENV{plugin}, #ENV{id_conteneur}, #ENV{stockage}}}
<BOUCLE_noisettes_conteneur(DATA) {source table, #GET{noisettes}}{plugin}{par rang_noisette}>
	[(#NOISETTE_COMPILER{#VALEUR{id_noisette}, #ENV{stockage, ''}})]
</BOUCLE_noisettes_conteneur>
```

Static inclusion puts the noisettes' HTML in the page cache: no cost on a cached page, recomputed with the page.
Each noisette is still its own `recuperer_fond()` with its own cache entry when the page is computed, whatever the
inclusion mode (*run*: 123 entries for a page with a header and two grids of 4 cards, against 3 for a single generated
squelette); dynamic inclusion adds one call per noisette on **every** display. On static vs dynamic in general, see `spip-squelettes`
(`references/inclure-ajax.md`).
