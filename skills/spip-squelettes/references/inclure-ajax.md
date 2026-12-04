# INCLURE & AJAX Reference

Topics: INCLURE fragments, static `#INCLURE` vs dynamic `<INCLURE>`, file resolution order, argument passing, AJAX
partial reload.

---

## INCLURE — Including Fragments

`INCLURE` composes a squelette from smaller reusable parts. The fond argument names the template file (without `.html`).

### Syntax forms

```html
<!-- Dynamic include: evaluated on every display of the page -->
<INCLURE{fond=inc-sidebar} />

<!-- Static include: computed with the page, its HTML frozen in the page cache -->
[(#INCLURE{fond=inc-sidebar})]

<!-- Pass the full current environment -->
<INCLURE{fond=inc-sidebar,env} />

<!-- Pass specific arguments -->
<INCLURE{fond=inc-liste-articles,id_rubrique=#ID_RUBRIQUE,nb=5} />

<!-- Mix: pass env + override one key -->
<INCLURE{fond=inc-header,env,titre_page=Mon titre} />
```

A missing fond behaves the same in both forms: `recuperer_fond()` reports a squelette error
(`info_erreur_squelette2`, `ecrire/inc/utils.php`) and the visitor gets nothing (run on 4.4.31: `A=` and `B=` both
empty). The brackets of `[(#INCLURE…)]` only make the surrounding text conditional, like any balise; they do not make
the inclusion "optional".

### Static `#INCLURE` or dynamic `<INCLURE>`

The two forms differ in **when** the fragment runs, not in syntax sugar:

| | `#INCLURE{fond=…}` (static) | `<INCLURE{fond=…} />` (dynamic) |
|---|---|---|
| Compiled to | a `recuperer_fond()` call made while the page is computed (`balise_INCLURE_dist`, `ecrire/public/balises.php`) | the text `<?php echo recuperer_fond(…); ?>` written **into** the page output (`calculer_inclure`, `ecrire/public/compiler.php`) |
| Page served from its cache | fragment HTML already in the page: nothing runs | the cached page is `eval`ed (`ecrire/public/evaluer_page.php`): each fragment is fetched from its own cache, or computed |
| Fragment's own `#CACHE` | only consulted when the page is recomputed; the result then lives as long as the **page** cache | applies on every display |
| Cost on a cached page | none | one `recuperer_fond()` per inclusion and per display |

Run on 4.4.31: a parent with `#CACHE{3600}` includes the same `#CACHE{0}` fragment (it prints `microtime(true)`) both
ways; on the second hit the static value is unchanged, the dynamic one is new.

Choose:

- **Dynamic** when the fragment must change more often than the page (shorter `#CACHE`, `#CACHE{0}`), or to keep
  `#SESSION` out of the page cache: a fragment using `#SESSION` raises a flag to the squelettes that compute it
  (`cache_utilise_session`, `ecrire/public/assembler.php`), and their cache becomes one per session. Included
  statically, it makes the whole page session-cached; included dynamically, the page cache stays shared. `{ajax}` is
  accepted by both forms (`balise_INCLURE_dist` handles the option).
- **Static** when the fragment is part of the page and changes with it (presentation blocks, components of a
  generated squelette): no runtime cost once the page is cached, which matters when a page has many fragments (one
  dynamic inclusion per block of a block editor means dozens of `recuperer_fond()` on every display).
- Both forms still give the fragment its own cache entry when it is computed: a static fragment is reused, while that
  cache is valid, by the next page computation that asks for the same fond and context.

### Gotcha: code in a cached page runs without the `_fonctions.php` files

A page served from its cache is only `eval`ed; plugin and squelette `*_fonctions.php` are loaded by
`ecrire/public/parametrer.php` (`include_fichiers_fonctions()`), i.e. when something is **computed**. PHP written into
the page output (a balise that emits `<?php … ?>`, as dynamic inclusions do) may therefore only call functions that are
loaded on every hit (`*_options.php`, core), or must `include_spip()` what it needs itself. Otherwise the first
display works and the next one, served from the cache, ends in "Call to undefined function"
(observed on 4.4.28 with N-Core 1.2.0, whose `#NOISETTE_COMPILER` emits such PHP). `<?php echo
recuperer_fond(…) ?>` is safe: `recuperer_fond()` is core and loads the rest when the fragment is computed.

### Argument passing

Arguments become `#ENV{key}` inside the included file:

```html
<!-- parent template -->
<INCLURE{fond=inc-card,id_article=#ID_ARTICLE,classe=featured} />

<!-- inc-card.html -->
<BOUCLE_a(ARTICLES){id_article=#ENV{id_article}}>
  <article class="[(#ENV{classe})]">
    <h2>#TITRE</h2>
  </article>
</BOUCLE_a>
```

### File resolution order

SPIP searches for the template in this order:

1. firstly in the list of folders specified in the `$dossier_squelettes` folder, if one has been defined;
2. then in the 'squelettes/' folder located at site root;
3. then in the list of folders in the `$plugins` variable;
4. then in the site root;
5. then in the 'squelettes-dist/' folder;
6. and finally in the 'ecrire/' directory.

This means you can override any default fond by creating a same-named file in `squelettes/`.

### Gotcha: `fond` is relative to the path roots, not to the including file

`fond` is looked up from each path root above, never from the directory of the squelette that includes it. A
fragment stored in `prive/squelettes/inclure/` (plugin or `squelettes/`) needs its full path, in the private space as
in public pages:

```html
<!-- WRONG — looks for inclure/liste_items.html at the path roots: "Aucun squelette inclure/liste_items" -->
<INCLURE{fond=inclure/liste_items,env}>

<!-- CORRECT -->
<INCLURE{fond=prive/squelettes/inclure/liste_items,env}>
```

`fond=inclure/nom` works in the private space when the file is in `inclure/` at a path root.

### Gotcha: env is not inherited automatically

Without `env` or explicit arguments, the included template starts with an empty environment. Always be explicit about what the fragment needs.

```html
<!-- WRONG: inc-nav.html has no access to #ID_RUBRIQUE -->
<INCLURE{fond=inc-nav} />

<!-- CORRECT: pass what the fragment needs -->
<INCLURE{fond=inc-nav,id_rubrique=#ID_RUBRIQUE} />
<!-- or pass everything -->
<INCLURE{fond=inc-nav,env} />
```

---

## AJAX — Partial Reload

Adding `{ajax}` to an INCLURE makes the block reloadable without a full page refresh. SPIP's built-in JavaScript intercepts links and form submissions inside the block and replaces only that block's HTML.

### Syntax

```html
<!-- INCLURE with ajax reloading -->
<INCLURE{fond=inc-liste-articles,env}{ajax} />

<!-- Custom container ID (useful for JS targeting) -->
<INCLURE{fond=inc-recherche,env}{ajax id=zone-resultats} />
```

### How it works

1. SPIP wraps the output in a container that carries the encoded context (output of SPIP 4.4.31):
   `<div class="ajaxbloc ajax-id-1" data-ajax-env="daadbaac…|yo52iYNd…" data-origin="spip.php?page=test_ajax&amp;x=1">`
2. Links with `class="ajax"` (and forms) inside that div are intercepted by `ajaxCallback.js`
3. SPIP fetches the new content for just that fond, with the decoded context, and replaces the div

### Requirements

SPIP's JavaScript must be loaded in the page: `#INSERT_HEAD` in the `<head>` of the main squelette loads
jQuery, `jquery.form.js` and `ajaxCallback.js` (`f_jQuery()`, `ecrire/inc/pipelines.php`; more scripts through the
`jquery_plugins` pipeline). Without `#INSERT_HEAD` the block renders but never reloads.

### Where the Ajax context lives (4.4.26+)

The context of an Ajax block is no longer carried in the page as a signed blob that a visitor could replay
(securite#4920, #196, `Spip\Calcul\AjaxContext`):

- `data-ajax-env` = `<md5>|<base64>`. The sensitive part (`fond`, `connect`) is stored server-side in
  `tmp/cache/contextes/<first hex char of the md5>/<md5>` (or in memoization when `_MEMOIZE_CONTEXTES_AJAX` is
  `true`); the rest of the `env` travels in the page as signed base64, checked on decoding.
  `define('_CACHE_CONTEXTES_AJAX', true)` stores the whole context on disk.
- A context coming from outside (forged `var_ajax_env`) is refused; `$_POST` values of a form are never stored.
- No context is stored for an empty block or a context containing PHP code.
- Robots (`_IS_BOT`) get the block **without** the Ajax container (run: `curl -A Googlebot` → plain `<p>…</p>`).
- The hourly cron `optimiser_contextes` purges old files (up to 50 000 per run).

Consequences: an Ajax reload needs a writable `tmp/cache/`; after emptying `tmp/cache/contextes/`, blocks of pages
already open stop reloading until the page is reloaded. Everything in the `env` of an Ajax inclusion except
`fond`/`connect` is readable in the page source — never pass a secret through it.

### Limitations

- The included fond must be a self-contained SPIP template (no inline PHP)
- The fond is re-executed server-side on each AJAX request — keep it cacheable
- Does not work across different domains (same-origin only)
- `{ajax}` is not inherited by nested INCLUREs — add it to each one explicitly

### Gotcha: CACHE and AJAX

If the included fond is cached (`#CACHE{3600}`), AJAX reloads serve cached content until the cache expires. Use `#CACHE{0}` for live data, or set a short TTL.

```html
<!-- inc-live-results.html -->
#CACHE{0}
<BOUCLE_arts(ARTICLES){recherche}>
  <p>#TITRE</p>
</BOUCLE_arts>
```
