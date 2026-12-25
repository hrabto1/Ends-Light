# Plán: Rozšířit README.md o základní strukturu

## Shrnutí
README.md aktuálně obsahuje jen název a jednu větu o hře. Uživatel chce stručné
rozšíření o 4 sekce: o hře, jak projekt spustit, strukturu projektu a licenci —
vše ověřitelné přímo z repozitáře, bez vymýšlení herní mechaniky, která v kódu
není vidět.

## Rozsah
### Zahrnuto
- Sekce "O hře" — krátké shrnutí na základě `project.godot` (název `Ends-light`,
  Godot 4.2, Forward+ renderer) a stávající jedné věty z README.
- Sekce "Jak projekt otevřít/spustit" — obecný postup otevření Godot projektu
  (Godot Engine 4.2, otevřít `project.godot` v editoru, spustit hlavní scénu).
- Sekce "Struktura projektu" — stručný popis `Scenes/`, `Scripts/`, `Assets/`
  (a případně `images/`, `docs/`) na základě skutečného obsahu adresářů.
- Sekce "Licence" — odkaz na existující `LICENSE` soubor (MIT License).

### Nezahrnuto
- Žádné vymýšlení herních mechanik, příběhu nebo funkcí, které nejsou patrné
  z kódu/scén/assetů.
- Žádné changelogy, badges, CI štítky, screenshoty ani odkazy na externí stránky.
- Žádné úpravy jiných souborů než `README.md`.
- Žádné instalační kroky specifické pro konkrétní OS nad rámec "otevři v Godotu".

## Acceptance kritéria
- [ ] README.md obsahuje sekci "O hře" se shrnutím konzistentním s `project.godot`
      (Godot 4.2) a původní větou z README.
- [ ] README.md obsahuje sekci popisující, jak projekt otevřít/spustit (zmiňuje
      Godot Engine a `project.godot`).
- [ ] README.md obsahuje sekci "Struktura projektu" popisující `Scenes/`,
      `Scripts/`, `Assets/` s reálným obsahem těchto adresářů (ne smyšleným).
- [ ] README.md obsahuje sekci "Licence" s odkazem/zmínkou na soubor `LICENSE`
      (MIT).
- [ ] Žádná jiná funkcionalita/kód repozitáře není změněna.
- [ ] Markdown je validní a čitelný (nadpisy, odrážky).

## Dotčené části systému
- `README.md` — jediný měněný soubor.
- (pouze pro čtení/ověření) `project.godot`, `Scenes/`, `Scripts/`, `Assets/`,
  `LICENSE` — zdroj pravdy pro obsah README.

## Rizika a předpoklady
| Riziko/otázka | Zvolený předpoklad | Proč |
|---|---|---|
| Jak podrobně popsat jednotlivé skripty/scény | Jen stručný výčet adresářů a jejich účelu, bez detailů o jednotlivých souborech (např. `rope.gd`, `player.gd`) | Zadání žádá "stručně co je kde", ne dokumentaci API; detailní popis by mohl obsahovat nepřesné domněnky o mechanice |
| Jaký engine/verze zmínit | Godot Engine 4.2 (Forward+), dle `config/features` v `project.godot` | Ověřitelné přímo ze souboru |
| Formát sekce Licence | Krátká věta + odkaz na `LICENSE`, bez kopírování celého textu licence | README obvykle jen odkazuje na LICENSE soubor, nekopíruje ho |

## Velikost
S — jde o úpravu jediného dokumentačního souboru bez zásahu do kódu nebo logiky
hry; nevyžaduje testování běhu aplikace.
