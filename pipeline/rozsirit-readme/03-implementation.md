# Implementace: Rozšířit README.md o základní strukturu

## Shrnutí změn
- `README.md` — přidány sekce "O hře", "Jak projekt otevřít/spustit", "Struktura
  projektu" a "Licence" dle `02-architecture.md`. Žádný jiný soubor nebyl změněn.

## Odchylky od architektury (pokud nějaké)
Žádné — implementace odpovídá navrženým nadpisům a obsahu 1:1.

## Unit testy
Tento úkol nemá spustitelný kód ani existující test runner (čistě statický
Markdown soubor, žádný `package.json`/manifest testů v repu se README netýká).
Místo unit testů byla provedena manuální verifikace acceptance kritérií proti
`01-plan.md` a reálnému obsahu repozitáře (viz tabulka níže).

Pokrytí acceptance kritérií:
| Kritérium | Ověření |
|---|---|
| Sekce "O hře" konzistentní s `project.godot` | Zmíněn Godot 4.2 / Forward+ — ověřeno proti `config/features` v `project.godot` |
| Sekce o otevření/spuštění zmiňuje Godot a `project.godot` | Přítomno, 3 kroky |
| Sekce "Struktura projektu" popisuje `Scenes/`, `Scripts/`, `Assets/` reálným obsahem | Ověřeno proti `ls` výstupu adresářů (Start_scene.tscn; CameraController/player/rope/torch .gd; Animations/Icons/Items/Terrain) |
| Sekce "Licence" odkazuje na `LICENSE` (MIT) | Odkaz `[MIT licencí](LICENSE)` přítomen, `LICENSE` obsahuje MIT text |
| Žádná jiná funkcionalita není změněna | `git diff` ukazuje změnu pouze v `README.md` |
| Validní, čitelný Markdown | Nadpisy `##`, odrážky a číslovaný seznam, konzistentní se stávajícím stylem |

## Code review — nálezy a jejich stav
Proveden vlastní review diffu (obsahová přesnost, bezpečnost dle hrozeb z
`02-architecture.md`, rozsah změny). Žádné nálezy — diff je omezen na README,
neobsahuje smyšlené tvrzení o herní mechanice ani citlivé údaje.

| Nález | Závažnost | Stav |
|---|---|---|
| (žádné) | — | — |

## Commit(y)
- `446eda7` — `Rozšířit README.md o sekce O hře, spuštění, strukturu a licenci`
