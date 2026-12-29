# TSI-MUZ — budżet, dokumenty i terminy

**Wersja aplikacji 1.3 · Windows x64**

MUZ pomaga uporządkować domowy budżet i sprawy związane z dokumentami. W jednym panelu możesz przejrzeć wydatki, zaplanować stałe płatności i sprawdzić nadchodzące terminy.

## Co oferuje aplikacja

- **Budżet.** Przeglądanie i filtrowanie transakcji, podsumowania wydatków oraz import wyciągów bankowych w obsługiwanych formatach.
- **Stałe koszty i przypomnienia.** Planowanie płatności cyklicznych oraz reguły przesuwania terminów na dni robocze, w obsługiwanym zakresie polskiego kalendarza świąt.
- **Dokumenty i sprawy.** Porządkowanie dokumentów, rachunków i powiązanych terminów.
- **Asystent TSI.** Pomoc kontekstowa podczas pracy z budżetem, kosztami i terminami.

## Demo

[Pobierz START.html](https://raw.githubusercontent.com/jbackk-lang/TSI-MUZ/main/demo/1.3/START.html), zapisz plik i otwórz go w przeglądarce. Demo działa bez instalacji i serwera; pozwala filtrować przykładowe wydatki według nazwy lub kwoty i podlicza widoczne pozycje.

## Pełna paczka — 29 grudnia 2026

Przygotowano pełne archiwum katalogu źródłowego `Pełne/MUZ`. To odrębna, kompletna paczka, a nie małe demo HTML ani sam kod aplikacji.

| Element | Wartość |
|---|---:|
| Pliki w archiwum | 39 313 |
| Rozmiar po rozpakowaniu | ok. 4,28 GB |
| Rozmiar ZIP | ok. 1,786 GB |
| SHA-256 ZIP | `274C65919D3288EA17F6895569C317BBB4AB6AB23E0F4AC045B031C00E2AB876` |

Paczka zachowuje zawartość katalogu źródłowego, w tym środowisko Python, biblioteki, cache, dane, modele/wagi oraz zagnieżdżone katalogi `.git`. Nie jest to odchudzona dystrybucja instalacyjna. Z tego powodu archiwum jest duże i może zawierać składniki z własnymi licencjami.

**Docelowy adres wydania (link będzie aktywny po publikacji zasobów):** [TSI-MUZ — GitHub Releases](https://github.com/jbackk-lang/TSI-MUZ/releases/tag/tsi-muz-full-2026-12-29)

Po utworzeniu wydania zostaną do niego dołączone:
- `TSI-MUZ-PELNE.zip` — pełne archiwum;
- `TSI-MUZ-MANIFEST.csv` — spis plików i metadane;
- `TSI-MUZ-SHA256.txt` — suma kontrolna archiwum.

Po pobraniu sprawdź SHA-256 w PowerShell:

```powershell
Get-FileHash .\TSI-MUZ-PELNE.zip -Algorithm SHA256
```

Otrzymany hash powinien być zgodny z wartością podaną powyżej i w pliku SHA-256. Manifest służy do kontroli zawartości archiwum. Zachowaj strukturę katalogów podczas rozpakowywania. Uruchamiaj lokalny panel zgodnie z plikami startowymi znajdującymi się w paczce; dostępność i nazwy skryptów mogą zależeć od konkretnego zestawu.

**Uwaga dotycząca licencji:** prawa do oryginalnego kodu projektu i licencje komponentów zewnętrznych to odrębne kwestie. Biblioteki, narzędzia, modele, dane i inne składniki osób trzecich zachowują własne warunki licencyjne i wymagane informacje o autorach. Przed dalszą redystrybucją sprawdź odpowiednie licencje i notices.

## Sprzęt i połączenie

- **System:** Windows x64; panel wymaga przeglądarki z obsługą JavaScriptu.
- **Sprzęt:** uruchomienie panelu sprawdzono na komputerze z Intel Core i5-3470T.
- **RAM i dysk:** 8 GB RAM, lokalny SSD i co najmniej 8 GB wolnego miejsca to zalecenie orientacyjne, nie formalnie zmierzone minimum. Pełna paczka wymaga dodatkowego miejsca na pobranie i rozpakowanie.
- **Internet:** podstawowe funkcje działają lokalnie; wyszukiwanie online i usługi zewnętrzne wymagają połączenia.

[Archiwalny opis i wcześniejsze wydania](docs/README-przed-wersja-1.3.md)

## Kod źródłowy TSI 1.4

Wspólny runtime TSI 1.4 oraz kod modułu MUZ są dostępne przez submoduł `tsi_runtime`, przypięty do wydania `tsi-1.4-2026-12-29`. Aby pobrać również ten kod:

```bash
git clone --recurse-submodules https://github.com/jbackk-lang/TSI-MUZ.git
```

Szczegóły integracji: [TSI_INTEGRATION_1_4.md](TSI_INTEGRATION_1_4.md).
