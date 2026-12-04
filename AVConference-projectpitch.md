# AVConference — Project Pitch

> Inteligentne urządzenie do wideokonferencji, automatycznie lokalizujące rozmówcę i kierujące na niego kamerę.

## 1. Cel projektu

Budowa kompaktowego urządzenia konferencyjnego do spotkań hybrydowych, integrującego wielokanałowy system audio, ruchomą kamerę i komunikację z Microsoft Teams.

- Rejestracja dźwięku z otoczenia w zakresie 360° oraz określanie kierunku, z którego mówi uczestnik (DOA).
- Poprawa zrozumiałości mowy: beamforming, redukcja echa akustycznego (AEC) i redukcja szumów.
- Automatyczne kadrowanie aktywnego rozmówcy za pomocą analizy audio i obrazu oraz mechanizmu pan-tilt.
- Odtwarzanie dźwięku wokół urządzenia i dwukierunkowa transmisja audio/wideo podczas spotkań Teams.

## 2. Architektura sprzętowa (Hardware)

Urządzenie ma modułową, sześciowarstwową konstrukcję typu sandwich. Kolejność od dołu do góry:

| Warstwa | Komponenty | Funkcja |
|---|---|---|
| L1 — Power Management | Zasilacz 12 V / 6 A (docelowo), przetwornice, dystrybucja zasilania | Zasilanie SBC, elektroniki audio i napędów; niskoszumowe 3,3 V dla mikrofonów |
| L2 — Speaker System | 4 × MAX98357A, 4 × głośnik pełnopasmowy rozmieszczony co 90° | Odtwarzanie dźwięku wokół urządzenia |
| L3 — Audio Interface | ESP32-S3 (DFRobot FireBeetle 2), Audio BaseBoard | Wielokanałowa akwizycja PDM, konwersja PDM → PCM, DMA, buforowanie, odtwarzanie I²S |
| L4 — Microphone Array | ConferenceMicArray8: własne PCB z 8 × Infineon IM73D122V01 | Kołowy układ mikrofonów MEMS PDM do akwizycji dźwięku i lokalizacji mówcy |
| L5 — Main Computing Unit | Raspberry Pi 5 (4 GB), CM4 jako kandydat docelowy | DSP, przetwarzanie obrazu, sterowanie kamerą, aplikacja konferencyjna i sieć |
| L6 — Camera System | Raspberry Pi Camera Module 3, mechanizm pan-tilt (2 osie) | Rejestracja obrazu i fizyczne kierowanie kamery na rozmówcę |

### Główne interfejsy

- **Microphone Array → ESP32-S3:** PDM, wspólny CLK + 4 linie DATA, po 2 mikrofony na linię (konfiguracja docelowa).
- **ESP32-S3 ↔ Raspberry Pi:** planowany dwukierunkowy transport PCM przez SPI; cel 8 kanałów mikrofonowych i 2 kanały odtwarzania, 48 kHz / 16 bit.
- **ESP32-S3 → MAX98357A → głośniki:** I²S i wyjścia głośnikowe; 4 fizyczne głośniki, bez założenia 4 niezależnych kanałów PCM.
- **Camera Module 3 → Raspberry Pi:** MIPI CSI-2; **Raspberry Pi → Pan-Tilt:** sterowanie napędami, interfejs wykonawczy do ustalenia.
- **Raspberry Pi ↔ Microsoft Teams:** połączenie sieciowe przez warstwę integracyjną Azure Communication Services (ACS).
- **ESP32-S3 ↔ PC (Windows/Linux):** planowany tryb deweloperski USB, niezależny od Raspberry Pi; najpierw transport PCM, później ewentualnie USB Audio Class.

## 3. Architektura programowa (Software)

Preferowany język implementacji: **Rust**. Obecny prototyp firmware audio jest napisany w C z ESP-IDF; migracja do Rust/ESP-IDF jest kolejnym etapem.

| Moduł | Platforma | Odpowiedzialność |
|---|---|---|
| EspAudio Firmware | ESP32-S3 | PDM RX, PCM, DMA, synchronizacja kanałów, I²S TX, transport audio |
| Audio Transport | ESP32-S3 / SBC | Dwukierunkowy interfejs PCM, docelowo SPI, dodatkowo USB do testów na PC |
| Audio DSP | Raspberry Pi | DOA, beamforming, AEC, noise suppression, przetwarzanie sygnału odtwarzania (np. EQ/limiter) |
| Video Processing | Raspberry Pi | Akwizycja obrazu, detekcja i śledzenie osób, przygotowanie strumienia wideo |
| Active Speaker Tracking | Raspberry Pi | Łączenie estymacji kierunku mowy z analizą obrazu, wyznaczanie celu dla kamery |
| Camera Control | Raspberry Pi | Sterowanie mechanizmem pan-tilt na podstawie pozycji celu |
| Conferencing Application | Raspberry Pi | Obsługa spotkań, wymiana strumieni audio/wideo; PoC integracji: Rust backend, JS ACS Calling SDK, Microsoft Graph |

### Logiczne przepływy danych (architektura docelowa)

- **Audio uplink:** 8 mikrofonów → EspAudio → PCM multichannel → Audio DSP → aplikacja konferencyjna → Teams.
- **Audio downlink:** Teams → aplikacja konferencyjna → przetwarzanie odtwarzania → PCM 2ch → EspAudio → I²S → głośniki.
- **Echo reference:** sygnał odtwarzania → AEC; referencja umożliwia redukcję echa z własnych głośników.
- **Video uplink:** kamera → Video Processing → aplikacja konferencyjna → Teams.
- **Tracking/control:** DOA + detekcja/śledzenie osób → Active Speaker Tracking → Camera Control → pan-tilt → zmiana kierunku kamery.
- **Tryb deweloperski:** PC ↔ USB ↔ EspAudio; testowanie i rozwijanie algorytmów na surowych kanałach PCM.

Przepływy przedstawiają zależności funkcjonalne, a nie ostateczną kolejność poszczególnych algorytmów DSP. Liczba kanałów uplink po DSP oraz szczegóły integracji i synchronizacji audio/wideo pozostają do ustalenia.

## 4. Aktualny stan i następne kroki (04.12.2026)

| Status | Zakres |
|---|---|
| Zweryfikowany PoC | Rejestracja PDM i odtwarzanie przez I²S na ESP32-S3 (C/ESP-IDF), test pary mikrofonów na wspólnej linii DATA |
| Zaprojektowane | ConferenceMicArray8 (PCB 8 mikrofonów, przygotowane pliki produkcyjne), Audio BaseBoard; projekt mechaniczny i zasilanie rozwijane |
| PoC / ewaluacja | Integracja Teams przez ACS; Raspberry Pi 5 jako platforma developmentu, Pi Zero 2 W dla developmentu wideo |
| Planowane | Pełna akwizycja 8 kanałów, Rust firmware, SPI/USB audio transport, DSP, śledzenie rozmówcy, integracja wszystkich warstw |

**Rezultat docelowy:** działający prototyp urządzenia konferencyjnego łączącego przestrzenną akwizycję audio, inteligentne kierowanie kamerą i komunikację w Microsoft Teams.
