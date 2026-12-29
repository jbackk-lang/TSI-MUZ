# TSI-MUZ — budżet, dokumenty i terminy

**Wydanie aplikacji: 1.3 · wspólny runtime TSI: 1.4 · 13 listopada 2026 · Windows x64**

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

## Kod źródłowy — MUZ i TSI 1.4

Repozytorium udostępnia kod aplikacyjnego modułu MUZ oraz kompletny wspólny snapshot źródeł TSI 1.4 przez submoduł `tsi_runtime`. Nie jest to wyłącznie dokumentacja ani samo demo.

- **Kod modułu MUZ:** `tsi_runtime/TSI_lokalna/muz_module/` — pakiet `muz/`, adapter `bridge.py`, logika budżetowa, import danych i pozostałe elementy modułu.
- **Wspólny runtime TSI:** m.in. `tsi_runtime/TSI_lokalna/tsi_general/`, `tsi_runtime/TSI_lokalna/tsi_native/` oraz `tsi_runtime/TSI_lokalna/app/tsi_shared/`.
- **Wersja źródeł:** submoduł jest przypięty do wydania `tsi-1.4-2026-12-29`, commit `272b5e9e492367b4851afb4c8be8b8070b74e6c9`. Walidator korzysta z tego samego snapshotu.

### Pobranie pełnych źródeł

Klonuj repozytorium razem z submodułem:

```bash
git clone --recurse-submodules https://github.com/jbackk-lang/TSI-MUZ.git
```

Jeżeli repozytorium zostało już sklonowane bez submodułów:

```bash
git submodule update --init --recursive
```

Szczegóły struktury i integracji: [TSI_INTEGRATION_1_4.md](TSI_INTEGRATION_1_4.md).

**Uwaga:** dostępność kodu źródłowego nie oznacza jeszcze potwierdzenia pełnego uruchomienia całej aplikacji na każdym komputerze. Informacje o zakresie testów i ograniczeniach integracji znajdują się w dokumencie integracyjnym. Licencje komponentów zewnętrznych i zależności pozostają odrębne — zobacz `THIRD_PARTY_NOTICES.md`.
