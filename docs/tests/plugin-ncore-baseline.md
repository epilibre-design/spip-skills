# plugin-ncore Skill — Baseline Test (RED)

Date: 2026-12-04
Score: 13/35 expectations (seven prompts; Q1–Q5 run first, Q6 added after the first review of PR #44, Q2 re-run after
the second review, Q7 added after the third review)

Answers given from training knowledge only: one fresh agent per prompt, no tool allowed (no file read, no command, no
web, no skill), the N-Core source not readable. The prompts are the seven in `evals/plugin-ncore/evals.json`. Each eval
encodes a failure met while running N-Core in the spip-blocs-lab trial `experiences/n-core-ollie`, or a fact read in
the N-Core source on 2026-12-04 (`plugin-ncore-verifications.md`).

Expectations written or rewritten after seeing answers, and scored against them:

- Q2 #5 (added after the run; first stated the opposite of the truth, rewritten after a run);
- Q5 #7 (added after the run; reworded after the second review to require an override that works with a string
  identifier — the baseline answer named no `conteneur_compiler` defect, so its score is unchanged);
- Q2: prompt and #4 reworded after the second review (on 1.2.0 the symptom is logged in `spip.log`), then the
  prompt re-run;
- Q6: added after the first review.
- Q7: added after the third review (Codex), prompt and expectations written before the run; #3 rewritten after
  the fourth review (`encapsulation` not editable on a container noisette) and the answer rescored.

| # | Question | Score | Self-assessed |
|---|---|---|---|
| 1 | Per-article children of a « grille » type | 2/5 | DEVINÉE |
| 2 | Empty noisettes after `type_noisette_charger()` | 0/5 | PLAUSIBLE |
| 3 | `noisette_encapsuler()` undefined on reload | 3/4 | DEVINÉE |
| 4 | Move and parameter change not visible | 2/4 | PLAUSIBLE |
| 5 | Services, folder, no capsule, region display | 3/7 | PLAUSIBLE |
| 6 | Two regions empty, HTTP 200 | 0/5 | PLAUSIBLE |
| 7 | Parameters lost, rank ignored, listing all containers | 3/5 | PLAUSIBLE |

---

## Q1 — Per-article children — 2/5

Declared the grid `conteneur: 'oui'` and had its squelette include `conteneur_compiler` in the loop:

> « Pour accueillir des noisettes enfants, le type doit être un **conteneur**. […] C'est le squelette de la grille qui
> les compile dans sa boucle, avec `id_article` dans le contexte. »

Wrong: for a container noisette `#NOISETTE_COMPILER` never renders the type's squelette as a template; it renders the
children once through `conteneur_compiler`, with the page environment, and encapsulates them with the container
(`public/noisette_compiler.php`). The trial observed it: every card shows the page's article. Also recommended
`inclusion: 'dynamique'` (the fatal error of Q3) and gave `noisette_deplacer('monplug', $id, $rang)`, missing the
destination container. Got the identifier (`type_noisette` + `id_noisette`, `#CONTENEUR_IDENTIFIER`) and invented no
option. Nothing on duplicate/delete losing the children.

## Q2 — Empty noisettes after loading a type — 0/5

First run, prompt « sans aucune erreur ni log »:

> « Si votre YAML ne contient pas de clé `contexte`, la normalisation […] la remplace par une valeur par défaut. De
> mémoire, cette valeur est `['aucun']` ou un tableau vide, et dans les deux cas rien n'est transmis. »

Wrong, and it misled the first version of the skill: a source read stopped at the normalisation to `[]` and agreed
with the agent. `type_noisette_charger()` then replaces an empty `contexte` by `['env']`, as the YAML template says;
a run on 2026-12-04 (three types without `contexte`, with `'env'`, with `['id_article']`) showed all three receiving
`id_article`. Expectation #5 checks that the answer does **not** blame a missing `contexte`. The stale type caches
were reduced to « Videz le cache SPIP (`var/cache`) » (a SPIP 5 path); no `type_noisette_decacher()`, no
`contextes` cache.

Re-run with the prompt « sans erreur à l'écran » (the run of 2026-12-04 showed the `TypeError` logged on 1.2.0):
the same diagnosis, « Clé absente ou vide : les seuls paramètres de la noisette sont transmis », a fix by adding
`contexte` to the YAML and `type_noisette_charger('monplug', true)`, nothing on the type caches. 0/5 again.

## Q3 — `noisette_encapsuler()` undefined on reload — 3/4

Found the mechanism (dynamic inclusion by default, cached page evaluated without `ncore_fonctions.php`) and the
static-inclusion workaround, but located the setting by guess (« probablement `inclusion` dans la configuration ») —
no `<prefixe>_type_noisette_initialiser_inclusion()` service. Also proposed patching N-Core's balise or loading
`ncore_fonctions` from `mes_options.php`.

## Q4 — Move and parameters not visible — 2/4

Right on the main point: N-Core does not invalidate, call `suivre_invalideur()`. Storage named only « meta », not
`<prefixe>_noisettes`; nothing on `noisette_parametrer()` storing `parametres` as given (to merge and serialize).

## Q5 — Plugin services and region display — 3/7

Solid on the principle (`ncore/monplug.php`, `monplug_*` services, `type_noisette_initialiser_dossier`,
`noisette_initialiser_encapsulation`, `type_noisette_initialiser_ajax`, `<INCLURE{fond=conteneur_compiler…}>`).
Missed:

- `conteneur_verifier` (only `identifier` and `construire`);
- `_NCORE_ENCAPSULATION_AUTO`, `true` by default, which forces the capsule whatever the service returns;
- the 1.2.0 defects on its own path: `conteneur_compiler.html` renders nothing (`#SET` then `#ENV`), a container
  noisette dies on `conteneur_identifier()`.

It also suggested `noisette_repertorier('monplug', 'article')`, a string container: `TypeError` in 1.2.0.

## Q6 — Two regions empty, HTTP 200 — 0/5

Added after the review of PR #44 found that the skill's own display examples failed on 1.2.0. Blamed the parameter
name:

> « Le squelette `conteneur_compiler` de N-Core n'attend sans doute pas un paramètre `id_conteneur`. Il attend
> probablement le conteneur sous sa forme « description », c'est-à-dire un tableau passé dans le paramètre
> d'environnement `conteneur`. »

Wrong: `conteneur_compiler.html` documents and reads `id_conteneur`. Proposed `conteneur=#ARRAY{squelette, entete}`,
which the file ignores, and said the failure leaves no error, where `spip.log` records the `TypeError`. Named a static
cache only among its doubts. Nothing on `#SET`/`#ENV`, no override.

## Q7 — Parameters lost, rank ignored, listing all containers — 3/5

Found the static cache of `noisette_lire()` (« PLAUSIBLE », not reread), proposed one read and one write, or a direct
`sql_fetsel()` on the plugin's table; said `noisette_parametrer()` keeps only editable fields and returns `true`, but
listed `paramètres, encapsulation, css` (not `css_saisies`, `encapsulation` given for every noisette, where a container
noisette cannot change it): #3 failed after its rewrite. Moved with `noisette_deplacer()`. Failed the storage
contract:

> « Elle doit renvoyer **toutes les noisettes du plugin**, tous conteneurs confondus, **indexées par `id_noisette`**. »

Wrong: with `$cle = 'rang_noisette'` N-Core's own storage returns `[id_conteneur][rang_noisette]`, two levels; its
sketch overrides `$cle` to `id_noisette`. The baseline knew most of this prompt: Q7 mostly tests the contract.

## Patterns to address

1. Container semantics: children rendered once, before and outside the type's squelette.
2. A default that contradicts N-Core's own documentation: inclusion (dynamic, schema says static). `contexte` is not
   one: absent means `env`, as documented.
3. Caches the API leaves stale: type caches after loading, page cache after every operation.
4. 1.2.0 defects that sit on the normal path (`conteneur_compiler.html`, container noisette, string container,
   dynamic inclusion from cache) and their plugin-side workarounds.
5. Exact service names and signatures (`conteneur_verifier`, `noisette_deplacer`, the encapsulation constant).
