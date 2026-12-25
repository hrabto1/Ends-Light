# Nasazení: Rozšířit README.md o základní strukturu

## Jak se projekt nasazuje
Repozitář je Godot hra (zdrojový kód/assety), ne webová ani serverová aplikace
s automatizovaným nasazením — v repu neexistuje žádná deployment konfigurace
(žádný hosting, žádný build pipeline do produkce). Jediný workflow v
`.github/workflows/` je samotná AutoDev Pipeline. Tato změna se navíc týká
pouze dokumentace (`README.md`), takže "nasazení" zde znamená jen merge PR do
`main` — žádný build/deploy krok navíc není potřeba ani relevantní.

## Pull Request
- URL: https://github.com/hrabto1/Ends-Light/pull/2
- Preview/staging odkaz: N/A — žádný preview deployment není v repu napojen.

## Checklist před mergem (pro člověka)
- [ ] Zkontrolovat, že text README věcně odpovídá projektu (zejména verze
      Godotu a popis `Scenes/`, `Scripts/`, `Assets/`).
- [ ] Zkontrolovat vykreslení Markdownu v GitHub náhledu PR (nadpisy, odkazy,
      odrážky).
- [ ] Ověřit, že diff obsahuje pouze `README.md`.

## Co sledovat po mergi
- [ ] Žádné provozní riziko — čistě dokumentační změna bez běhového dopadu.
- [ ] Při budoucím přidání nových adresářů/skriptů zvážit odpovídající
      aktualizaci sekce "Struktura projektu".
