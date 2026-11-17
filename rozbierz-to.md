# Rozbierz to — przykładowy zapis

Analiza fragmentu z lekcji. `SaveFileDialog` pomijam tutaj, bo jego usunięcie w Avalonia 12 opisano już w lekcji.

## 1. Aktualizacja interfejsu z timera

`System.Timers.Timer.Elapsed` wykonuje się poza wątkiem interfejsu. Bezpośrednie ustawienie `StatusText.Text` z tego zdarzenia może skończyć się wyjątkiem o dostępie do kontrolki z niewłaściwego wątku.

- **Kształt:** istniejący element użyty w niewłaściwy sposób.
- **Kiedy wyjdzie:** podczas działania, przy pierwszym tyknięciu timera (po minucie).
- **Jak sprawdzić:** uruchomić aplikację, poczekać na tyknięcie i sprawdzić, czy interfejs zgłasza wyjątek; osobno sprawdzić, czy aktualizacja jest przekazana na wątek UI.
- **Mój notatnik:** nie ma timera ani aktualizacji kontrolek ze zdarzenia działającego w tle. Sprawdziłam konstruktor i obsługę przycisku w `MainWindow.axaml.cs`; ta ścieżka błędu nie występuje.

## 2. Zapis nie zachowuje obiecanych danych

Zdarzenie timera jedynie ustawia tekst „Zapisano” — nie zapisuje notatki. Z kolei `File.WriteAllText` zastępuje całą zawartość wskazanego pliku treścią jednego pola; wskazanie istniejącego archiwum notatek usuwałoby wcześniejsze wpisy. To poprawnie działające API, ale zachowanie niezgodne z opisem notatnika, który zachowuje wiele wpisów.

- **Kształt:** istniejący element użyty niezgodnie z wymaganym zachowaniem programu.
- **Kiedy wyjdzie:** brak zapisu ujawni się po tyknięciu timera i ponownym otwarciu pliku; utrata historii — po zapisaniu kolejnej notatki do pliku zawierającego wcześniejsze wpisy.
- **Jak sprawdzić:** porównać plik przed i po tyknięciu timera, a następnie zapisać kilka notatek do tego samego pliku, zamknąć aplikację i sprawdzić, czy wszystkie wpisy nadal istnieją w kolejności od najnowszego.
- **Mój notatnik:** nie ma komunikatu o automatycznym zapisie; obsługa przycisku przekazuje całą kolekcję do `NoteStore.Save`. Test `NoteStoreKeepsFiveUtf8NotesAfterEachSave` zapisuje kolejne wpisy i po odczycie potwierdza pięć notatek w oczekiwanej kolejności. Test przeszedł. Własny zapis zastępuje plik tymczasowo utworzoną serializacją całej kolekcji, nie pojedynczą treścią pola.

## 3. Nieprawdziwy komentarz o obsłudze błędów

Komentarz obiecuje, że błędy zapisu są obsługiwane, ale `File.WriteAllText` jest wywołane bez `try`/`catch`; nie ma tu obsługi wyjątku ani komunikatu dla użytkownika.

- **Kształt:** nieprawdziwe zdanie o kodzie.
- **Kiedy wyjdzie:** czytając kod można to stwierdzić od razu; przy błędzie dostępu do pliku wyjątek może wydostać się z obsługi zdarzenia.
- **Jak sprawdzić:** otworzyć cały handler i sprawdzić, czy zapis jest objęty obsługą wyjątków; można też zasymulować brak uprawnień do zapisu.
- **Mój notatnik:** w `MainWindow.axaml.cs` wywołanie `_noteStore.Save(updatedNotes)` znajduje się w bloku `try` z `catch`, który pokazuje komunikat. To potwierdziłam przez inspekcję kodu; zachowania przy wymuszonym błędzie zapisu nie testowałam.
