# Etapy realizacji

| Etap | Zadanie | Status |
| --- | --- | --- |
| D0 | Architektura i dokumentacja | IMPLEMENTED |
| D1 | `core`: model danych i czasu | MERGED (PR #2) |
| D2 | `filters`: causal FIR, średnia ruchoma | MERGED TO MAIN (PR #3) |
| D3 | `spectral`: RFFT, periodogram PSD | MERGED (PR #4), odbiór pakietu oczekuje |
| D4 | Welch PSD i dane z rzeczywistego urządzenia | NOT_STARTED |

D2 został scalony; D3 jest scalony; test czystej instalacji pakietu i integracja u odbiorcy pozostają otwarte. Filtry IIR, resampling, analiza strumieniowa i spektrogram pozostają poza bieżącym zakresem. Nie publikować wydania ani Pages na podstawie samego CI.

## Najbliższe pakiety prac

**Wersja planu:** 1.0.0 · **Data:** 2026-12-03 · **Priorytet:** P1 (kolejny etap po P0)
**Szacunek:** 2–3 PR do odbioru zaplanowanego zakresu. To liczba pakietów pracy, nie procent gotowości ani gwarancja wydania.

### Punkt wyjścia

Kod `lib_sig` zawiera rdzeń, FIR i RFFT/PSD. PR #4 jest scalony, choć README, roadmapa i `PROJECT_STATE.yaml` opisują go jako oczekujący. Brak manifestu pakietu w katalogu głównym.

Wersja źródłowa zapisana w metadanych: `0.1.0`.

Źródła: [main af4482784e](https://github.com/MatPomGit/lib-signals/commit/af4482784e75e5ba4ed50f8f5e834f80876b98fe) · [README](https://github.com/MatPomGit/lib-signals/blob/af4482784e75e5ba4ed50f8f5e834f80876b98fe/README.md) · [PROJECT_STATE.yaml](https://github.com/MatPomGit/lib-signals/blob/af4482784e75e5ba4ed50f8f5e834f80876b98fe/PROJECT_STATE.yaml) · [kod](https://github.com/MatPomGit/lib-signals/blob/af4482784e75e5ba4ed50f8f5e834f80876b98fe/src/lib_sig/core/models.py) · [scalony PR #4](https://github.com/MatPomGit/lib-signals/pull/4).

### Kolejność realizacji

1. **Pierwsze zadanie.** Zsynchronizować dokumentację po #4 i przygotować minimalny pakiet z jawną, opcjonalną zależnością spektralną. W czystej instalacji rdzeń ma działać bez NumPy.
2. **Weryfikacja.** Uruchomić regresję FIR/RFFT/PSD: sinus o znanej częstotliwości, kontrola jednostek i skali mocy, sygnały stałe, maski i nieregularna oś czasu zgodnie z kontraktem.
3. **Odbiór i dalszy zakres.** Odebrać jeden sygnał offline i przypiąć konsumenta. Welch, resampling i streaming dopiero po uzasadnieniu.

### Kryterium zamknięcia

Pakiet albo minimalny przepływ offline zweryfikowany poza checkoutem, udokumentowane testy na docelowym SHA i jeden opisany przypadek użycia. Walidacja urządzenia wyłącznie tam, gdzie jest wymagana przez zakres. Stabilne wydanie wymaga dodatkowo niezależnej recenzji, licencji, zgodności kontraktu, autoryzacji oraz testu instalacji wydanego artefaktu.
