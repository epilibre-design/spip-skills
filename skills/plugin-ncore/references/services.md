# N-Core services — `ncore/<prefixe>.php`

Read on N-Core 1.2.0 + `eb323fe` (`ncore/ncore.php`). A service is a function `<stockage>_<service>` in
`ncore/<stockage>.php`; N-Core calls it with the plugin prefix first, and falls back to its own `ncore_<service>`.

## Which file N-Core searches

`ncore_chercher_service($plugin, $service, $stockage)`:

- `$stockage` empty (the default of every API function): `ncore/<plugin>.php`, functions `<plugin>_<service>`;
- `$stockage = 'ncore'`: no search, N-Core's own storage (meta and ezcache) is used;
- any other value: `ncore/<stockage>.php`, functions `<stockage>_<service>` — a storage shared by several plugins.

The `*_initialiser_*` services and `noisette_verifier_identifiant` are searched **without** `$stockage`: always in
`ncore/<plugin>.php`.

## Configuration services

| Service | Default | When to write it |
|---|---|---|
| `type_noisette_initialiser_dossier($plugin): string` | `'noisettes/'` | Own folder, e.g. `'noisettes_monplug/'` (relative to the SPIP path). |
| `type_noisette_initialiser_inclusion($plugin): bool` | `true` (dynamic) | Return `false` for static inclusion (`defauts-1.2.0.md`, second display). |
| `type_noisette_initialiser_ajax($plugin): bool` | `true` | Return `false`, or each noisette gets an `ajaxbloc` div. |
| `noisette_initialiser_encapsulation($plugin): bool` | `true` | Return `false` **and** define `_NCORE_ENCAPSULATION_AUTO` to `false` in `<prefixe>_options.php`. |

## Container services

N-Core identifies only container noisettes (`<type>|noisette|<id>`); every other container needs the three services.
Never put `|` in your own identifiers.

| Service | Contract |
|---|---|
| `conteneur_verifier($plugin, array $conteneur): array` | The cleaned container, or `[]` when it is not valid. |
| `conteneur_identifier($plugin, array $conteneur): string` | Its string identifier, `''` on error. |
| `conteneur_construire($plugin, string $id_conteneur): array` | The inverse: the array from the identifier. |

The three services for page regions, as run (`['squelette' => 'article']` ↔ `'article'`):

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

## Storage services

Write them only to store noisettes or types elsewhere than N-Core's default: noisettes in the meta
`<plugin>_noisettes` (`[id_conteneur][rang_noisette] => description`, identifiers `uniqid('<plugin>_')`), types in
ezcache files under `tmp/cache/ncore/<plugin>/`. Write the **whole set** for what you move: N-Core falls back to its
own storage for any service you leave out, and would then read one store and write the other.

| Service (called as) | Returns |
|---|---|
| `noisette_stocker($plugin, array $description)` | The new id (no `id_noisette` in `$description`: add) or the same id (update); `''` on error. |
| `noisette_decrire($plugin, $noisette)` | The description; `$noisette` is an id or `['id_conteneur' => …, 'rang_noisette' => …]`. |
| `noisette_lister($plugin, $conteneur, string $information, string $cle)` | One container (array **or** string identifier): its noisettes keyed by `$cle` (`rang_noisette` or `id_noisette`), only the field `$information` when given. All containers (`$conteneur` empty): with `$cle = 'rang_noisette'`, **two levels** `[id_conteneur][rang_noisette] => description`, `$information` ignored (ranks repeat across containers); with `id_noisette`, one level keyed by id (*run*). |
| `noisette_ranger($plugin, array $description, int $rang_destination): bool` | Moves a noisette within its container. |
| `noisette_changer_conteneur($plugin, array $description, string $id_conteneur, int $rang, int $profondeur): array` | The description in its new container. |
| `noisette_destocker($plugin, array $description): bool` | Deletes one noisette. |
| `conteneur_destocker($plugin, $conteneur): bool` | Empties a container: an array, a string identifier, or the description of a container noisette (N-Core recurses into nested containers before calling it). |
| `noisette_verifier_identifiant($plugin, $id_noisette)` | The identifier in your type (e.g. `(int)` for an SQL key). Searched without `$stockage`, like the configuration services. |
| `type_noisette_stocker($plugin, array $types_noisette, bool $recharger): bool` | Stores the loaded types (`$types_noisette` holds `a_ajouter`, `a_changer`, `a_effacer`). |
| `type_noisette_decrire($plugin, string $type_noisette): array` | One type's description. |
| `type_noisette_lister($plugin, string $information): array` | All types, or only the field `$information`, keyed by type. |
