# Plezy Custom

Prywatny projekt modyfikacji aplikacji [Plezy](https://github.com/edde746/plezy) dla Windows x64, bazujący na wersji 2.26.0 (`671a0d7b7bf7dacf37dc4a6086b6a9c0734904f7`). Nie jest to oficjalne wydanie Plezy.

## Audio Sync Edition

- Zachowana funkcja Shutdown Edition.
- Dynamiczne profile opóźnienia audio dla urządzeń wyjściowych Windows.
- Osobna instalacja i jednorazowy import konfiguracji z istniejącej instalacji.
- Oficjalne źródła i biblioteki pobierane z przypiętych wersji; własne zmiany w `patches/plezy-audio-sync.patch`.

## Kompilacja

[GitHub Actions](../../actions) automatycznie buduje instalator x64 na maszynie Windows po zmianie patcha. Można również uruchomić workflow ręcznie z zakładki Actions. Wynik poprawnie zakończonego zadania znajduje się w Artifacts jako `Plezy-Audio-Sync-Edition-Windows-x64`. Artefakty są zachowywane przez siedem dni. Nie jest wymagana kompilacja na komputerze użytkownika.

Kod bazowy jest objęty GNU GPL v3; plik LICENSE i wszelkie informacje o autorach są zachowane w pobranych źródłach. Patch zawiera modyfikacje prywatnego wydania i może zostać nałożony na wskazaną rewizję kodu bazowego.
