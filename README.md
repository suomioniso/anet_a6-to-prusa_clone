# Anet A6 → klon Prusy – model w FreeCADzie

Przeróbka drukarki Anet A6 na konstrukcję wzorowaną na Prusie i3 MK3S: nowa rama z profili aluminiowych 2040, oś Y na prętach, silniki NEMA 17 i drukowane części mocujące.

## Struktura

| Ścieżka | Zawartość |
|---|---|
| `drukarka_diy.FCStd` | **Główny model** – kompletne złożenie (Assembly) w jednym pliku: 25 części, 68 więzów. Otwiera się samodzielnie. |
| `czesci/` | Pojedyncze części jako osobne pliki FreeCAD (źródła części w złożeniu oraz części drukowane spoza niego: karetka X, ekstruder, uchwyty krańcówek, osłona zasilacza itd.). |
| `step/` | Części wyeksportowane do STEP / 3MF – do druku albo otwarcia w innym CAD-zie. |
| `step/oryginaly_bear/` | Oryginalne pliki STEP projektu [Bear Upgrade](https://github.com/gregsaun/prusa_i3_bear_upgrade) (licencja GPLv3), na których oparte są części drukowane. |
| `archiwum/` | Stare wersje złożenia i pierwotne części zbudowane na siatkach STL. |

## Wymagania

FreeCAD z wbudowanym warsztatem Assembly. Plik zapisano w FreeCAD 26.3; starsze wersje mogą go nie otworzyć poprawnie.

## Uwagi

- Części w `drukarka_diy.FCStd` są skopiowane do środka pliku. Zmiana pliku w `czesci/` **nie** aktualizuje złożenia.
- Części zaimportowane kiedyś z STL (siatki trójkątów) zostały zastąpione prawdziwymi bryłami z oryginalnych plików STEP projektu Bear, z naniesionymi z powrotem własnymi modyfikacjami. Szkice, które odwoływały się do krawędzi siatki, mają zamrożoną geometrię zewnętrzną.
- Dwie osłony pod Aneta (`anetka_psu_holder`, `voron_psucover`) nadal są siatkami – nie dało się ich automatycznie zamienić na bryły.
- Części z profilami 2040 w nazwie (`2040_370`, `2040_359` …) to profile o danej długości w mm.
