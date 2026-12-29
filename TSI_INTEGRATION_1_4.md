# Integracja TSI 1.4 — MUZ

Wspólny kod TSI jest podłączony jako submoduł `tsi_runtime`, przypięty do oficjalnego wydania `tsi-1.4-2026-12-29` (commit `272b5e9e492367b4851afb4c8be8b8070b74e6c9`). Takie rozwiązanie utrzymuje jedno źródło prawdy: MUZ i Walidator korzystają z identycznego snapshotu TSI zamiast utrzymywać dwie niezależne kopie rdzenia.

## Kod aplikacyjny MUZ

Moduł MUZ znajduje się w podłączonym wydaniu pod ścieżką:

`tsi_runtime/TSI_lokalna/muz_module/`

W tym katalogu znajduje się m.in. pakiet `muz/`, adapter `bridge.py`, logika budżetowa, import danych, audyt i blokada pochodzenia komponentów vendored.

## Wspólny runtime TSI

Wspólne komponenty systemu znajdują się m.in. w:
- `tsi_runtime/TSI_lokalna/tsi_general/`
- `tsi_runtime/TSI_lokalna/tsi_native/`
- `tsi_runtime/TSI_lokalna/app/tsi_shared/`

Pobranie repozytorium wraz z runtime:

```bash
git clone --recurse-submodules https://github.com/jbackk-lang/TSI-MUZ.git
```

Dla istniejącego klonu:

```bash
git submodule update --init --recursive
```

## Zakres i kontrola

Submoduł wskazuje dokładnie ten sam commit TSI 1.4, który jest używany w repozytorium Walidatora. Kod źródłowy MUZ jest dostępny wewnątrz tego snapshotu; nie utrzymujemy drugiej kopii modułu, która mogłaby się rozjechać.

To podłączenie źródeł nie jest jeszcze potwierdzeniem pełnego uruchomienia panelu MUZ na Windows. Pozostaje sprawdzenie ścieżek, zależności i przepływu `bridge.py` w pełnej aplikacji. Nie uruchamiano treningu i nie zmieniano wag.

Przed dalszą redystrybucją modułu MUZ należy sprawdzić warunki licencyjne jego kodu i zależności zewnętrznych. Plik `muz/_vendor/VENDOR.lock.json` wskazuje pochodzenie części vendored.
