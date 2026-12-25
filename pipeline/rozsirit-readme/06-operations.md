# Provoz: Rozšířit README.md o základní strukturu

## Rollback
Pokud se po mergi ukáže problém s obsahem README (např. nepřesnost), stačí
`git revert` mergovacího commitu nebo rovnou upravit `README.md` v novém PR —
jde o čistě dokumentační soubor bez běhové logiky, žádný redeploy ani feature
flag není potřeba.

## Co sledovat
Žádný automatizovaný monitoring není relevantní (statický text, žádný běhový
dopad). Jediný signál je lidská zpětná vazba — reviewer/čtenář README si
všimne nepřesnosti nebo zastaralého obsahu (např. až se změní struktura
adresářů nebo verze Godotu).

## Známé limity a předpoklady (souhrn ze všech fází)
- (fáze 01) Struktura projektu je popsána jen stručně na úrovni adresářů
  (`Scenes/`, `Scripts/`, `Assets/`), bez detailů o jednotlivých souborech —
  vědomé zjednodušení dle zadání ("stručně co je kde").
- (fáze 01) Zmíněna verze Godot 4.2 / Forward+ dle `project.godot`
  (`config/features`) — pokud se projekt v budoucnu přepne na jinou verzi
  enginu, README je potřeba ručně aktualizovat.
- (fáze 04) Nebyl spuštěn žádný automatizovaný test ani regresní suite —
  repozitář žádný test runner nemá; veškeré ověření bylo statické (čtení
  souborů, `git diff`), což je pro čistě dokumentační změnu rovnocenné.
- (fáze 05) Žádný preview/staging deployment neexistuje k ověření vzhledu —
  finální vizuální kontrola Markdownu proběhne až v GitHub náhledu PR, což je
  checklist položka pro člověka.

## Odkazy
- PR: https://github.com/hrabto1/Ends-Light/pull/2
- Artefakty: `pipeline/rozsirit-readme/`
