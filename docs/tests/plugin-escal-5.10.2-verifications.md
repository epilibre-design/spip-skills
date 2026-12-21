# plugin-escal — re-read on Escal 5.10.2

Date: 2026-12-21
Source: `https://git.spip.net/spip-contrib-squelettes/escal`, tag `v5.10.2` (`b2ccfdb`, 2026-12-21), compared with
`de508fb` (5.6.2), the release the skill was written against. The `paquet.xml` of the 5.10.2 archive served by
`plugins.spip.net` (`escal-79c88-escal-v5.10.2.zip`) is identical to the tag's.

Method: source reading and `git diff de508fb v5.10.2` only. No SPIP run, no eval re-run. The first release carrying
each change comes from `git tag --contains <commit>`.

## Changed — the skill was updated

| Claim (5.6.2) | 5.10.2 | Evidence | Since |
|---|---|---|---|
| `paquet.xml`: version 5.6.2, schema 1.0.17, `categorie="squelette"` | 5.10.2, schema 1.0.18, no `categorie` | `git diff de508fb v5.10.2 -- paquet.xml` | 5.6.18 (`eeb4e86`) for `categorie` |
| `<necessite>` list | `medias` added (ships in `plugins-dist/`: no change to the install recipe) | same diff | — |
| Six generated stylesheets and 13 `layout*.css.html` at the plugin root | Same six, moved to `styles/` | `git diff --name-status -M` : `R100 layoutPMP.css.html styles/layoutPMP.css.html`… | 5.8.0 (`a63e10c`) |
| Override `squelettes/persoconfig.css.html` | `squelettes/styles/persoconfig.css.html` — `inc-head.html` does `#PRODUIRE{fond=styles/persoconfig.css}` | `inclusions/inc-head.html:38` | 5.8.0 (`47b5c21`) |
| « both hooks load after every generated stylesheet » | Already inexact in 5.6.2: `styles/‹lang›.css`, `mobile.css`, `accessconfig.css`, `‹saison›.css` and the generated `saison.css` load **after** `perso.css` / `persoconfig` | `inc-head.html:37-45` (5.10.2), `:19-27` (5.6.2) | — |
| 107 noisettes | 112: `inc-forum_site`, `inc-liens_evitement`, `inc-menu_langues`, `inc-menu_ssrub`, `inc-vignettes_actions`; none in a slot list | `git ls-tree v5.10.2 inclusions/` ; `git grep -l inc-‹nom›` | 5.6.16–5.10.0 |
| Annuaire screenshots from `image.thum.io` in the visitor's browser | Local copy in `local/cache-escal-vignettes/`, downloaded by the job queue, renewed after `vignettesduree` days; provider setting `vignettesfournisseur` (`thumio`, `microlink`, `perso`) | `inc/escal_vignettes.php`, `inc/escal_vignettes_fournisseurs.php`, `formulaires/configurer_escal_elements.php` | 5.10.0 (`2b9ea13`) |
| Pipelines: five functions | Two more: `escal_header_prive` (loads `scripts/escal_vignettes_prive.js`), `escal_declarer_tables_objets_sql` (adds `image_inline` to `spip_documents` models). `header_prive_css` is still declared without a function | `inc/escal_pipelines.php`, `paquet.xml` | 5.7.1, 5.10.0 |
| Filters | Five more: `escal_vignette_site`, `escal_title_lien`, `escal_nettoyer_title`, `escal_trier_langues`, `escal_liste_fichiers` | `escal_fonctions.php` | 5.6.10–5.10.0 |
| Only `escal_bloc` has a `.yaml` | `escal_bloc`, `tag`, `choix_article` had one already; `image_inline.yaml` added | `git ls-tree modeles/` | 5.7.1 |
| `escal_upgrade()` | Step `1.0.18` = `escal_vider_cache()`, purges `local/cache-css/` | `escal_administrations.php:35-55` | 5.9.0 (`57ed587`) |
| Annonce settings | `descriptif_annonce`, `texte_annonce`, `taille_logo_annonce`, `texte_sous_image` | `formulaires/configurer_escal_sommaire_annonces.php` | 5.6.5 (descriptif/texte), 5.6.6 (logo) |
| `largeurimagenoisettes` set on « Paramétrage des blocs » | Removed from the form, still read by nine noisettes with default 170 | `git grep largeurimagenoisettes v5.10.2` | 5.9.0 (`a0920b9`) |
| Mentions légales starter article | Text from lang module `mentions-escal:texte`, filled with `adresse_site`, `nom_site`, `email_webmaster` | `escal_fonctions.php` `install_contenus()` | 5.10.1 (`da54aec`) |
| Contact form markup | Accessible markup (`aria-describedby`, `autocomplete`, `type="email"`, RGPD sentence `contact_rgpd`); fields and keys unchanged | `formulaires/contact.html` | 5.8.0 (`56ed20c`) |

## Unchanged — checked, nothing to edit

- `compatibilite="[4.1.0;4.*]"`: still refused by SPIP 5.0.
- `formulaires/configurer_escal_choix_blocs.php`: no diff, so the slot lists and the option counts (29/27, 22/20, 20/18,
  21/19, 16) stand.
- `escal_options.php` (`_ESCAL_PAGES_CONFIG`, `forcer_lang`, `_IMG_GD_MAX_PIXELS`, nospam registration): no diff.
- Technical mots-clés: 44 in `affichage`, 5 in `Agenda_couleur` (`grep -c "'type'=>'affichage'"`).
- « À la une » tab values: same `data` keys in `configurer_escal_sommaire_une.php`.
- Dead files `configurer_escal_{article,rubrique,contact,forumsite}_principal.php`: still present, still referenced
  nowhere; `autres_principal.php` 25 029 bytes.
- `inc-nav_mots.html`: no diff.

## Not re-run

- The spip-cli recipe was verified with Escal 5.6.15 on SPIP 4.4.31; the `MAJ 1.0.17` line it prints is from that run.
- The five eval prompts (`evals/plugin-escal/evals.json`): only the `persoconfig` path of expectation 5 was corrected.
