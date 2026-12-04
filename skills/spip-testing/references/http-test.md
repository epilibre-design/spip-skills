# Testing pages over HTTP — cache-aware end-to-end checks

PHPUnit (`howto-test.md`) tests functions and squelettes in-process. Some properties only exist on a running site:
what a visitor gets from the **page cache** after an edit, invalidation, rendering through `spip.php`, browser
measurements. These checks drive a real site with an HTTP client (Python `urllib`, `curl`, Playwright) and write
to it from the command line (spip-cli `php:eval`, or a PHP script loading `ecrire/inc_version.php`).

The pitfalls below each cost real debugging time; they give **false passes** (a stale page that looks right) as
often as false failures. Code references are SPIP 4.4.31.

## 1. SPIP compares dates to the second

- **Page cache.** `cache_valide()` (`ecrire/public/cacher.php`) recomputes a page when
  `$date < $GLOBALS['meta']['derniere_modif']`, both in whole seconds. A page cached **in the same second** as an
  invalidation (`suivre_invalideur()`, any edit) is still valid: the next request serves the old page.
- **Compiled squelettes.** `squelette_obsolete()` (`ecrire/public/composer.php`) recompiles when the source
  `filemtime` is **greater** than the compiled file's. A source written in the same second as the last compilation is
  not recompiled.

A script that edits, invalidates and fetches in a tight loop therefore sees stale results at random. Wait a little
over a second on **both** sides of an invalidation, and before rewriting a squelette:

```python
time.sleep(1.1); invalidate(); time.sleep(1.1)
html = get(url)
```

A timing benchmark that skips the first wait measures the cache instead of the computation; count the cache entries
written by the request (files under `tmp/cache/calcul/` newer than the request) to prove it computed.

## 2. Metas written from the CLI may not reach the web server

`ecrire_meta()` (`ecrire/inc/meta.php`) antedates the meta cache file (`tmp/cache/meta_cache.php`) so that other
processes reload the metas from the database — but only on the **first** write of a process (`static $touch`). If the
web server reloads and rewrites that file between two writes of the same CLI process, the later writes no longer mark
it stale, and the site keeps the older values (configuration, plugin data stored in metas).

In a CLI helper that writes metas, reload them from the database first and rewrite the cache file at the end:

```php
include_spip('inc/meta');
lire_metas();          // start from the database, not from a possibly stale cache file
// … writes (ecrire_meta, ecrire_config, plugin APIs that store in metas) …
touch_meta(false);     // rewrite tmp/cache/meta_cache.php from the current values
```

## 3. Test clients are robots for the security screen

`config/ecran_securite.php` (shipped with SPIP, 1.6.7 in 4.4.31) defines `_IS_BOT` before the core does, with a longer
list of patterns than `ecrire/inc_version.php`. Checked by loading that file with each User-Agent:

| User-Agent | `_IS_BOT` |
|---|---|
| `Python-urllib/3.12`, `python-requests/2.31` | true (`python`) |
| Playwright headless Chromium (`… HeadlessChrome/…`) | true (`head`) |
| `curl/8.5.0`, `Wget/1.21` | false |
| `Mozilla/5.0 (X11; Linux x86_64) test` | false |

For a robot, `cache_valide()` ignores `derniere_modif` and the cache duration: **a robot is served the cached page
even after an edit**. It only gets a computed page when there is no cache, after a cache purge (`cache_mark`), or
with `#CACHE{0}`. A robot requesting a URL with two `debut_…` parameters is also refused with a 403 by the security
screen ("robot agenda/double pagination") — several paginations on one page cannot be tested with a robot
User-Agent.

Send a browser User-Agent from every client, including Playwright (`browser.newPage({userAgent: …})`).

## 4. No `image_process` meta, no thumbnails

`image_reduire` and the other image filters choose their method from the `image_process` meta
(`process_image_reduire()`, `ecrire/inc/filtres_images_lib_mini.php`). A site installed from the CLI may not have it:
then no thumbnail is created, and the filter returns the original image with reduced `width`/`height` attributes —
no error, and the markup looks right (observed on 4.4.28). Set it as the image configuration page does:

```php
ecrire_meta('image_process', 'gd2');
```

## 5. PHP's built-in server

`php -S` handles one request at a time. With a browser loading assets in parallel, or a page that calls the site
back, start it with workers (PHP 7.4+, not on Windows):

```sh
PHP_CLI_SERVER_WORKERS=4 php -S 127.0.0.1:8080 -t /path/to/site
```

## 6. Prove that a check can fail

A check that passes may be checking nothing (stale cache, wrong selector, a pattern that never matches). Apply a
deliberate **mutation** to the code under test — remove an element, hard-code a label, share a parameter — and
confirm the check fails; restore the code afterwards. Mind pitfall 1: write the mutation more than a second after the
last compilation.
