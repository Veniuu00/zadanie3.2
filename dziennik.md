## Wpis wsteczny — budowa 2 (2026-10-27; odtworzony 2026-11-17)

- Sprawdzone: przejrzałam historię repozytorium, README, testy i pliki aplikacji. Budowa 2 nie zostawiła dziennika z wynikami sprawdzeń; nie potrafię potwierdzić, że wtedy faktycznie uruchomiłam aplikację ani sprawdziłam pełny zapis i ponowne otwarcie notatek.
- Wynik: README i testy opisują zachowanie pięciu notatek oraz ich kolejność, ale samo ich zapisanie w repozytorium nie dowodzi, że te sprawdzenia wykonano przed przyjęciem zmiany. Przyjmuję, że to nie zostało wówczas udokumentowane ani zweryfikowane.
- Nie wiadomo: czy w budowie 2 ręcznie sprawdziłam działanie interfejsu i zachowanie aplikacji przy błędzie zapisu.

## 2026-11-17 — weryfikacja zadania 3.4

- Sprawdzone: `dotnet build notatnik\notatnik.csproj` → kompilacja powiodła się, 0 ostrzeżeń i 0 błędów.
- Sprawdzone: uruchomiłam aplikację poleceniem `dotnet exec notatnik\bin\Debug\net10.0\notatnik.dll`; proces pozostał aktywny przez 5 sekund po starcie, po czym został zamknięty.
- Sprawdzone: `dotnet test notatnik.Tests\notatnik.Tests.csproj` → 4 testy zaliczone, 0 niepowodzeń. Test zapisu wielokrotnie zapisuje pięć notatek, odczytuje plik i sprawdza liczbę, kolejność, polskie znaki oraz UTF-8 bez BOM.
- Wynik: zapis i ponowny odczyt zachowują pięć notatek, najnowszą na początku. Nie wykonywałam ręcznego klikania w interfejsie; test zapisu sprawdza warstwę `NoteStore`, a uruchomienie było kontrolą startu aplikacji.
- Sprawdzona nazwa: `File.Move(..., overwrite: true)` w `NoteStore.Save`. Dokumentacja [.NET — File.Move](https://learn.microsoft.com/en-us/dotnet/api/system.io.file.move?view=net-10.0), odczytana 2026-11-17, wyjaśnia, że ten wariant przenosi plik i pozwala zastąpić plik docelowy, jeśli już istnieje. W notatniku służy do zastąpienia archiwum nową, kompletną serializacją zapisaną wcześniej do pliku tymczasowego.
- Nie wiadomo: jak aplikacja zachowa się przy ręcznym klikaniu w GUI oraz przy wymuszonym błędzie systemu plików podczas zapisu.
