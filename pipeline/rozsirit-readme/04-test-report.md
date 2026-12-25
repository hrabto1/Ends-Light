# Testovací report: Rozšířit README.md o základní strukturu

## Regresní testy
N/A — repozitář (Godot hra) nemá žádný existující automatizovaný test runner
(žádný `package.json`, gdUnit konfigurace ani CI test krok; jediný workflow
v `.github/workflows/` je samotná AutoDev Pipeline). Změna se navíc týká
výhradně `README.md`, takže neexistuje žádná spustitelná regrese k ověření.

## Acceptance kritéria — nezávislé ověření
| Kritérium | Jak ověřeno | Výsledek |
|---|---|---|
| Sekce "O hře" konzistentní s `project.godot` | `grep config/features project.godot` → `"4.2", "Forward Plus"`, odpovídá textu v README | PASS |
| Sekce o otevření/spuštění zmiňuje Godot a `project.godot` | Čtení README — obsahuje 3 kroky, zmiňuje `project.godot` a `Scenes/Start_scene.tscn`; `run/main_scene` v `project.godot` potvrzuje shodu | PASS |
| Sekce "Struktura projektu" popisuje `Scenes/`, `Scripts/`, `Assets/` reálným obsahem | `ls Scenes Scripts Assets` → obsah odpovídá popisu (scény, GDScript soubory kamera/hráč/lano/pochodeň, grafika/animace/itemy/terén) | PASS |
| Sekce "Licence" odkazuje na `LICENSE` (MIT) | `test -f LICENSE` → existuje, `head -1 LICENSE` → "MIT License", odkaz v README je validní relativní cesta | PASS |
| Žádná jiná funkcionalita není změněna | `git diff main...auto-dev/issue-1 --name-only` → pouze `README.md` | PASS |
| Validní, čitelný Markdown | Nadpisy `#`/`##` bez přeskočení úrovně, odrážky a číslovaný seznam korektní | PASS |

Ověřeno staticky (čtení souborů a `git diff`) — nejde o aplikaci s UI/běhovým
prostředím, takže "spuštění" není relevantní; statické ověření je zde
rovnocenné funkčnímu testu.

## Edge cases
| Scénář | Výsledek |
|---|---|
| Prázdný/chybějící odkaz na LICENSE | Soubor `LICENSE` v repu existuje, odkaz je relativní a validní |
| Nesoulad verze Godotu mezi README a `project.godot` | Ověřeno shodou (4.2) — žádný nesoulad |
| Rozbitá hierarchie nadpisů (skok z `#` na `###` apod.) | Zkontrolováno skriptem — pouze `#` a `##`, bez skoku |

## Bezpečnostní spot-check
| Mitigace z fáze 02 | Pokus o obejití | Výsledek |
|---|---|---|
| Žádné citlivé/interní údaje v README | `grep -iE "key|secret|token|password|api_key" README.md` | Bez nálezu — čisté |
| Žádné smyšlené tvrzení o herní mechanice | Ruční porovnání každé věty s ověřitelným zdrojem (project.godot/adresáře) | Žádné tvrzení nepřesahuje ověřitelná fakta |
| Diff omezen jen na README | `git diff --name-only` | Potvrzeno — jediný soubor |

## Nalezené a opravené drobnosti
- Implementační commit message obsahoval v předchozím (neodeslaném) pokusu
  duplicitní řádky kvůli chybě při skládání zprávy; opraveno pomocí
  `git commit --amend` ještě před touto fází (commit nebyl nikam pushnutý ani
  sdílený, takže amend byl bezpečný).

## Otevřené nálezy (nebyly opraveny v této fázi)
- Žádné.

## Verdikt
PASS — všechna acceptance kritéria nezávisle ověřena proti skutečnému obsahu
repozitáře, diff je omezen na `README.md`, žádný bezpečnostní ani obsahový
nález zbývá otevřený.
