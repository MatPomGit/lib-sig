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

**Wersja planu:** 1.1.0 · **Data:** 2026-12-03 · **Priorytet:** P1 (warunkowo, interoperacyjność)

### Stan i dowody

Identyfikator GitHub: `lib-signals`; moduł Pythona: `lib_sig`. `app-eeg-neurolyze` nie deklaruje tej zależności w badanym manifeście.

### Następny pakiet prac

Ograniczyć pierwszy odbiór do metadanych jednostek, osi czasu, masek i provenance na przykładzie offline. Nie zastępować MNE, BIDS ani kwalifikacji Muse S.

### Kryterium odbioru

Zapisać dokładne rewizje, polecenie i zakres faktycznie wykonanego testu. Walidacja sprzętu, zgoda na badanie i wydanie pozostają odrębnymi bramkami, jeśli dotyczą zadania.
