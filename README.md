# TSI-MUZ — budżet, dokumenty i terminy

**Wersja 1.3 · 13 listopada 2026 · Windows x64**

MUZ pomaga uporządkować domowy budżet i sprawy związane z dokumentami. W jednym panelu możesz przejrzeć wydatki, zaplanować stałe płatności i sprawdzić nadchodzące terminy.

## Co oferuje pełna wersja

- **Budżet.** Przeglądaj i filtruj transakcje, podsumowuj wydatki oraz importuj wyciągi bankowe w obsługiwanych formatach.
- **Stałe koszty i przypomnienia.** Planuj płatności cykliczne i stosuj reguły przesunięcia terminu na dzień roboczy, w tym polski kalendarz świąt w obsługiwanym zakresie.
- **Dokumenty i sprawy.** Porządkuj dokumenty, rachunki i powiązane terminy.
- **Asystent TSI.** Zadawaj pytania w panelu, gdy przeglądasz budżet, stałe koszty lub terminy płatności.

## Demo i pełna wersja

| Wydanie | Rozmiar | Jak uruchomić |
|---|---:|---|
| Demo 1.3 | ok. 2,2 KB | Pobierz [START.html](https://raw.githubusercontent.com/jbackk-lang/TSI-MUZ/main/demo/1.3/START.html), zapisz plik i otwórz go w przeglądarce. |
| Pełne 1.3 | ok. 3,69 GB | W lokalnym zestawie 1.3 otwórz `Pełne/MUZ`. Skopiuj cały folder na lokalny dysk i uruchom `START.bat`. |

Demo pozwala filtrować przykładowe wydatki według nazwy lub kwoty i podlicza widoczne pozycje. Działa bez instalacji i bez serwera. Pełna paczka zawiera Pythona i modele. Panel otwiera się w przeglądarce, a serwer można zamknąć przez `ZATRZYMAJ.bat`. Podane rozmiary dotyczą plików w folderach wydania.

## Sprzęt i połączenie

- **Windows x64** i przeglądarka z obsługą JavaScriptu. Uruchomienie panelu sprawdzono na komputerze z **Intel Core i5-3470T**.
- **8 GB RAM**, lokalny SSD i **co najmniej 5 GB wolnego miejsca** to zalecenie na start. Formalnego minimum RAM jeszcze nie zmierzono.
- Podstawowe funkcje działają lokalnie. Wyszukiwanie online i zewnętrzne usługi wymagają internetu.

[Archiwalny opis i wcześniejsze wydania](docs/README-przed-wersja-1.3.md)


## Kod źródłowy TSI 1.4

Wspólny runtime TSI 1.4 oraz kod modułu MUZ są dostępne przez submoduł `tsi_runtime`, przypięty do oficjalnego wydania `tsi-1.4-2026-12-29`. Aby pobrać również ten kod, klonuj z opcją:

```bash
git clone --recurse-submodules https://github.com/jbackk-lang/TSI-MUZ.git
```

Szczegóły: [TSI_INTEGRATION_1_4.md](TSI_INTEGRATION_1_4.md).
