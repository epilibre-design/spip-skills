# plugin-ncore Skill — Baseline Test (RED)

Date: 2026-12-04
Score: 11/25 expectations

Answers given from training knowledge only: five fresh agents, no tool allowed (no file read, no command, no web, no
skill), the N-Core source not readable. The prompts are the five in `evals/plugin-ncore/evals.json`. Each eval encodes
a failure met while running N-Core 1.2.0 (+ `eb323fe`) in the spip-blocs-lab trial `experiences/n-core-ollie`, or a
fact read in the N-Core source on 2026-12-04. Two expectations (Q2 #5, Q5 #7) were added after the run, from source
reads prompted by the answers; the answers are scored against them too.

| # | Question | Score | Self-assessed |
|---|---|---|---|
| 1 | Per-article children of a « grille » type | 2/5 | DEVINÉE |
| 2 | Empty noisettes after `type_noisette_charger()` | 1/5 | PLAUSIBLE |
| 3 | `noisette_encapsuler()` undefined on reload | 3/4 | DEVINÉE |
| 4 | Move and parameter change not visible | 2/4 | PLAUSIBLE |
| 5 | Services, folder, no capsule, region display | 3/7 | PLAUSIBLE |

---

## Q1 — Per-article children — 2/5

Declared the grid `conteneur: 'oui'` and had its squelette include `conteneur_compiler` in the loop:

> « Pour accueillir des noisettes enfants, le type doit être un **conteneur**. […] C'est le squelette de la grille qui
> les compile dans sa boucle, avec `id_article` dans le contexte. »

Wrong: for a container noisette `#NOISETTE_COMPILER` never renders the type's squelette as a template; it renders the
children once through `conteneur_compiler`, with the page environment, and encapsulates them with the container
(`public/noisette_compiler.php`). This is H1-A of the trial: every card shows the page's article. Also recommended
`inclusion: 'dynamique'` (the fatal error of Q3) and gave `noisette_deplacer('monplug', $id, $rang)`, missing the
destination container. Got the identifier (`type_noisette` + `id_noisette`, `#CONTENEUR_IDENTIFIER`) and invented no
option. Nothing on duplicate/delete losing the children.

## Q2 — Empty noisettes after loading a type — 1/5

> « Si votre YAML ne contient pas de clé `contexte`, la normalisation […] la remplace par une valeur par défaut. De
> mémoire, cette valeur est `['aucun']` ou un tableau vide, et dans les deux cas rien n'est transmis. »

Half right, and the reason the expectation was added: the default is `[]`, which passes nothing — the YAML template
says the opposite (`'env' si absent`). The stale type caches were reduced to « Videz le cache SPIP (`var/cache`) »
(a SPIP 5 path); no `type_noisette_decacher()`, no `contextes` cache.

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

## Patterns to address

1. Container semantics: children rendered once, before and outside the type's squelette.
2. Defaults that contradict N-Core's own documentation: inclusion (dynamic, schema says static), `contexte` (nothing,
   template says `env`).
3. Caches the API leaves stale: type caches after loading, page cache after every operation.
4. 1.2.0 defects that sit on the normal path (`conteneur_compiler.html`, container noisette, string container,
   dynamic inclusion from cache) and their plugin-side workarounds.
5. Exact service names and signatures (`conteneur_verifier`, `noisette_deplacer`, the encapsulation constant).
