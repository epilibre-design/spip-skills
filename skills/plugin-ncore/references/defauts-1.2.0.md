# N-Core 1.2.0 defects on the normal path

Read on N-Core 1.2.0 + `eb323fe`; rows marked *run* were executed (build in the skills repository's
`docs/tests/plugin-ncore-verifications.md`). Each defect has a fix proposed for
upstream (`git format-patch` series in the spip-blocs-lab repository, `experiences/n-core-ollie/correctifs/`, not
shipped with this skill): check the upstream history before relying on a row. The workarounds below stay in your
plugin and keep working on a fixed release.

| Symptom | Cause | Workaround in the plugin |
|---|---|---|
| A container renders empty, HTTP 200; `spip.log`: `ncore_conteneur_verifier(): Argument #2 ($conteneur) must be of type array, string given` *run* | `conteneur_compiler` passes the string `id_conteneur` to `noisette_repertorier()`, which hands it to `ncore_conteneur_verifier(…, array $conteneur)` | The `conteneur_compiler.html` override of SKILL.md (Display) |
| A container renders empty with an array identifier too | `#SET{noisettes,…}` then `{source table, #ENV{noisettes}}` in `conteneur_compiler.html` | Same override |
| The second container of a page shows the first one's noisettes | `noisette_repertorier()` keeps a static cache keyed by plugin, not by container | Same override (it calls `ncore_noisette_lister()`, which has no static cache); in PHP, call `noisette_repertorier()` once per hit |
| "Call to undefined function conteneur_identifier()" on a container noisette *run* | `ncore_fonctions.php` loads the balise, not `inc/ncore_conteneur` | `include_spip('inc/ncore_conteneur');` in `<prefixe>_fonctions.php` |
| "Call to undefined function noisette_encapsuler()" on the **second** display *run* | dynamic inclusion writes PHP into the page cache; SPIP evaluates it without `ncore_fonctions.php` | Static inclusion: service `type_noisette_initialiser_inclusion` → `false`, or `inclusion: 'statique'` per type |
| `autoriser('editer', 'noisette', …)` refused | hard-coded `noizetier` plugin and non-empty storage in `autoriser_noisette_editer_dist()` (`ncore_autorisations.php`) | Define `autoriser_noisette_editer()` with your rights |
| A noisette of a type added after a page was rendered shows nothing; `spip.log`: `array_flip(): Argument #1 ($array) must be of type array, false given` in `ncore_fonctions.php` *run* | type absent from the existing contexts cache: `noisette_contextualiser()` unserializes `null` (`type_noisette_ajaxifier()` likewise returns `null` from a `bool` function) | `type_noisette_decacher()` after `type_noisette_charger()` |
