# plugin-ncore Skill — GREEN Verification

Date: 2026-12-04
Score: 35/35 expectations, cumulative (baseline: 13/35):

- Q1–Q3, Q5, Q6: third run, after the second review of PR #44 (30/30 on the six prompts then);
- Q4: re-run after the third review, whose fix changed its *API* section;
- Q7: added after the third review, re-run after the fourth (`encapsulation` not editable on a container noisette).

Seven prompts from [plugin-ncore-baseline.md](plugin-ncore-baseline.md), one fresh agent each, allowed to read
`skills/plugin-ncore/` (`SKILL.md` and `references/`) and nothing else: no N-Core or SPIP source, no `docs/tests`, no
evals, no command, no web.

## Results

| # | Question | Score | Baseline | Source in the skill |
|---|---|---|---|---|
| 1 | Per-article children of a « grille » type | 5/5 | 2/5 | *Vocabulary traps*, *One sub-tree per item of a loop*, *Display* |
| 2 | Empty noisettes after `type_noisette_charger()` | 5/5 | 0/5 | *Noisette type* (type caches), *Vocabulary traps* (`contexte`) |
| 3 | `noisette_encapsuler()` undefined on reload | 4/4 | 3/4 | *Vocabulary traps* (inclusion), `references/defauts-1.2.0.md`, *Cost* |
| 4 | Move and parameter change not visible | 4/4 | 2/4 | *Vocabulary traps*, *API* |
| 5 | Services, folder, no capsule, region display | 7/7 | 3/7 | *Plugin services*, `references/services.md`, *Display*, `references/defauts-1.2.0.md` |
| 6 | Two regions empty, HTTP 200 | 5/5 | 0/5 | *Vocabulary traps* (string container), *Display* |
| 7 | Parameters lost, rank ignored, listing all containers | 5/5 | 3/5 | *API*, `references/services.md` (storage) |

Self-assessed SÛRE for Q2, Q4, Q6 and Q7, PLAUSIBLE for Q1, Q3 and Q5 (each listing what the skill did not give).

## What the skill corrected

- **Q1:** `conteneur: 'non'` for the grid, with the reason (and the container type forced to `contexte: ['aucun']`).
  Also:
  - the per-article `<INCLURE{fond=conteneur_compiler…}>` with `#CONTENEUR_IDENTIFIER`, through the override;
  - children declaring `contexte: ['id_article']`;
  - duplicate and delete leaving the children.
- **Q2:** the type missing from the contexts cache, with both symptoms (`array_flip()` `TypeError` in `spip.log` on
  1.2.0, empty context with patch 0005), `type_noisette_decacher()` after loading, a missing `contexte` ruled out
  (it means `env`).
- **Q3:** the service `monplug_type_noisette_initialiser_inclusion()` returning `false`, and the page cache holding
  the noisettes' HTML.
- **Q4:** `suivre_invalideur()` after every write, the `<prefixe>_noisettes` meta, merge-then-`serialize()`.
- **Q5:**
  - the three container services with their bodies;
  - `_NCORE_ENCAPSULATION_AUTO` in `monplug_options.php`, with its global scope;
  - `inc/ncore_conteneur` in `monplug_fonctions.php`;
  - the `conteneur_compiler.html` override, with the plugin filter;
  - no storage service needed.
- **Q6:** the `TypeError` on the string identifier, caught by SPIP and logged, HTTP 200; `#SET`/`#ENV`; the static
  cache of `noisette_repertorier()`; the override through `ncore_noisette_lister()`.
- **Q7:** the two-level `[id_conteneur][rang_noisette]` result for all containers, `$information` ignored, in its
  `noisette_lister()` sketch; reading through `ncore_noisette_decrire()`; `css_saisies` among the editable fields, `encapsulation` only for a noisette that is not a container.

## Gaps reported by the agents, left open

- Where to call `type_noisette_charger()` in a plugin (`administrations`, Q1, Q3, Q5): general SPIP practice.
- The `paquet.xml` declaration and the signature of `autoriser_noisette_editer()` (Q1, Q5): SPIP conventions.
- Return values of `noisette_deplacer()`, `noisette_dupliquer()`, `noisette_lire()` on an empty noisette (Q1, Q4).
- Whether a later N-Core release fixes the defects (all): checked against upstream by the reader.

Q1 wrote an editor helper that calls `noisette_repertorier()` on two grids in one hit, which the skill warns
against; not covered by an expectation.

## History

The first GREEN run (same date, five prompts, 25/25) used a skill whose display examples and `conteneur_compiler`
override passed the container as a string. The review of PR #44 showed, by reading and then by a run
(`plugin-ncore-verifications.md`), that they render nothing on 1.2.0: the agents had reproduced them without
noticing. The skill was corrected, Q6 added, and all six prompts re-run (30/30).

The second review found that the trial's runs had used the fixes 0001–0005, that the grid workaround had not run
with the override, and that the type-cache symptom on 1.2.0 was assumed. Both were run on 1.2.0
(`plugin-ncore-verifications.md`, B and C): the grid passes with the override; a new type logs an `array_flip()`
`TypeError` on 1.2.0. The skill, eval 2 and eval 5 #7 were corrected, and all six prompts re-run: 30/30.

A third review (Codex) found three gaps: a second merge in one hit through `noisette_lire()` loses the first change
(static cache); `noisette_parametrer()` drops any non-editable field and still returns `true`; `noisette_lister` for
all containers returns two levels with `$cle = 'rang_noisette'`. All three were run on both builds
(`plugin-ncore-verifications.md`, D), the skill and `references/services.md` corrected, Q7 added (baseline 4/5, the
storage contract failed) and run with the skill (5/5). Q4, whose *API* section changed, was re-run: 4/4. Q1–Q3, Q5
and Q6 were not re-run: the sections they use did not change.

A fourth review (Codex) found that `encapsulation` is not editable on a container noisette
(`ncore/ncore.php:717-719`, read in the source). The skill, the Q7 expected output and Q7 #3 were corrected; the
baseline Q7 answer, which listed `encapsulation` for every noisette, was rescored 3/5; Q7 was re-run with the skill:
5/5.
