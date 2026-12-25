# Architektura: Rozšířit README.md o základní strukturu

## API / datový návrh
N/A — úkol nemá API ani datový dopad, jde čistě o statický Markdown dokument
(`README.md`).

## UI/UX návrh
### Obrazovky/komponenty
Žádné aplikační UI. "Rozhraním" je zde pouze struktura samotného `README.md`
souboru, zobrazovaného na GitHubu. Navrhovaná struktura nadpisů:

1. `# Ends-Light` (ponechat stávající název)
2. `## O hře` — krátké shrnutí (na základě `project.godot`: Godot 4.2,
   Forward+ renderer, + stávající věta z README)
3. `## Jak projekt otevřít/spustit` — obecný postup: nainstalovat Godot Engine
   4.2, otevřít `project.godot` v editoru, spustit hlavní scénu
   (`Scenes/Start_scene.tscn`)
4. `## Struktura projektu` — odrážkový seznam: `Scenes/` (herní scény),
   `Scripts/` (GDScript logika — CameraController, player, rope, torch),
   `Assets/` (grafika, animace, itemy, terén)
5. `## Licence` — odkaz na `LICENSE` (MIT)

### Stavy (loading/empty/error/success)
Nerelevantní — statický text bez interakce, bez stavů.

### Accessibility poznámky
Standardní Markdown sémantika (nadpisy v hierarchickém pořadí `#`/`##`,
odrážky pro seznamy) zajišťuje dobrou čitelnost ve screen readerech i
v GitHub renderu. Žádné obrázky se nepřidávají, takže není potřeba alt text.

### Zdroje
Žádný externí research nebyl potřeba — obsah vychází výhradně z existujícího
repozitáře (`project.godot`, adresářová struktura, `LICENSE`).

## Bezpečnostní analýza
| Hrozba | Mitigace |
|---|---|
| Vložení citlivých/interních údajů do veřejné dokumentace | Čerpat jen z veřejně viditelného obsahu repa (project.godot, struktura adresářů, LICENSE); nic o infrastruktuře, klíčích ani interních procesech |
| Nepravdivé/smyšlené tvrzení o herní mechanice v README | Psát pouze ověřitelná fakta z kódu/scén/assetů, jak žádá zadání |
| Neúmyslná změna jiných souborů | Diff v implementační fázi omezit výhradně na `README.md` |

## Požadavky na člověka (pokud nějaké)
Žádné — úkol nevyžaduje nová oprávnění, secrety ani rozhodnutí mimo automatický běh.
