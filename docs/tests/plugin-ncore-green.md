# plugin-ncore Skill — GREEN Verification

Date: 2026-12-04
Score: 25/25 expectations (baseline: 10/25)

Same five prompts as [plugin-ncore-baseline.md](plugin-ncore-baseline.md), five fresh agents allowed to read
`skills/plugin-ncore/SKILL.md` and nothing else (no N-Core or SPIP source, no command, no web).

## Results

| # | Question | Score | Baseline | Source in the skill |
|---|---|---|---|---|
| 1 | Per-article children of a « grille » type | 5/5 | 2/5 | *Vocabulary traps*, *One sub-tree per item of a loop* |
| 2 | Empty noisettes after `type_noisette_charger()` | 5/5 | 0/5 | *Noisette type* (`type_noisette_decacher`), *Vocabulary traps* (`contexte`) |
| 3 | `noisette_encapsuler()` undefined on reload | 4/4 | 3/4 | *Vocabulary traps* (inclusion), *1.2.0 defects* |
| 4 | Move and parameter change not visible | 4/4 | 2/4 | *Vocabulary traps*, *API* |
| 5 | Services, folder, no capsule, region display | 7/7 | 3/7 | *Plugin services*, *Display*, *1.2.0 defects* |

Self-assessed SÛRE for Q2–Q4, PLAUSIBLE for Q1 and Q5 (each listing what the skill did not give).

## What the skill corrected

- **Q1:** `conteneur: 'non'` for the grid, with the reason (children rendered once, before the type's squelette). Also:
  - the per-article `<INCLURE{fond=conteneur_compiler…}>` with `#CONTENEUR_IDENTIFIER` ;
  - children declaring `contexte: ['id_article']` ;
  - the five-argument `noisette_deplacer()` ;
  - duplicate and delete leaving the children.
- **Q2:** `type_noisette_decacher()` after loading, `id_article` passed to `conteneur_compiler`, and a missing
  `contexte` ruled out (it means `env`). The first run of Q2 followed a wrong row of the skill (« absent `contexte`
  passes nothing »), disproved by a run the same day; the row was corrected and Q2 re-run with the corrected skill.
- **Q3:** the service `monplug_type_noisette_initialiser_inclusion()` returning `false` replaced the guessed
  « configuration ».
- **Q4:** the `<prefixe>_noisettes` meta, and merge-then-`serialize()` for `noisette_parametrer()`.
- **Q5:**
  - `conteneur_verifier`;
  - `_NCORE_ENCAPSULATION_AUTO` in `monplug_options.php`, with its global scope;
  - `inc/ncore_conteneur` in `monplug_fonctions.php`;
  - the `conteneur_compiler.html` override;
  - the array form for `noisette_repertorier()`.

## Gaps reported by the agents, closed after the run

- No body for the `conteneur_*` services, and their return contract guessed (Q1, Q5): the trial's three services
  added under *Plugin services*.
- No corrected `conteneur_compiler.html` (Q1, Q5): added under *1.2.0 defects*, identical to patch 0003 of the trial.
- Autorisation function name unknown (Q5): `autoriser_noisette_editer()` over `autoriser_noisette_editer_dist`.
- The 123 cache entries read as a cost of static inclusion (Q3): reworded — the count comes from one
  `recuperer_fond()` per noisette in any mode.

The additions were not re-run.
