# Rozbierz to — przykładowy zapis

Analiza fragmentu z lekcji. `SaveFileDialog` pomijam tutaj, bo jego usunięcie w Avalonia 12 opisano już w lekcji.

## 1. Timer dotyka interfejsu z niewłaściwego wątku

`System.Timers.Timer.Elapsed` wykonuje się poza wątkiem interfejsu. Bezpośrednie ustawienie `StatusText.Text` z tego zdarzenia może skończyć się wyjątkiem o dostępie do kontrolki z niewłaściwego wątku. Dodatkowo handler jedynie zmienia tekst statusu — nie zapisuje notatki, więc nie wykonuje obiecanego autozapisu.

- **Kształt:** istniejący element użyty w niewłaściwy sposób.
- **Kiedy wyjdzie:** podczas działania, przy pierwszym tyknięciu timera (po minucie).
- **Jak sprawdzić:** uruchomić aplikację, poczekać na tyknięcie i sprawdzić, czy interfejs zgłasza wyjątek; osobno sprawdzić, czy aktualizacja jest przekazana na wątek UI.
- **Mój notatnik:** nie ma timera ani aktualizacji kontrolek ze zdarzenia działającego w tle — sprawdziłam konstruktor i obsługę przycisku w `MainWindow.axaml.cs`. Zapis notatek odbywa się po kliknięciu przycisku, co potwierdza `SaveButton_Click`; brak autozapisu jest zamierzony, bo aplikacja nie obiecuje go w swoim opisie.

## 2. Zapis nadpisuje zawartość wybranego pliku

`File.WriteAllText(path, NoteBox.Text)` zastępuje całą zawartość wskazanego pliku treścią jednego pola. Jeśli użytkownik wybierze istniejący plik z archiwum notatek, wcześniejsze wpisy znikną bez ostrzeżenia. API działa poprawnie, ale zapis nie zachowuje historii wielu wpisów.

- **Kształt:** istniejący element użyty niezgodnie z wymaganym zachowaniem programu.
- **Kiedy wyjdzie:** po zapisaniu notatki do pliku, który już zawierał dane; ujawni się przy ponownym otwarciu pliku.
- **Jak sprawdzić:** wykonać kopię pliku z kilkoma wpisami, zapisać do niego jedną notatkę i porównać wynik z kopią.
- **Mój notatnik:** także zastępuje plik docelowy, ale zapisuje tymczasowo pełną serializację kolekcji (`NoteStore.Save`), a nie pojedyncze pole, więc zastąpienie nie usuwa wcześniejszych wpisów. Test `NoteStoreKeepsFiveUtf8NotesAfterEachSave` zapisuje pięć wpisów, odczytuje plik i sprawdza ich liczbę oraz kolejność; test przeszedł.

## 3. Nieprawdziwy komentarz o obsłudze błędów

Komentarz obiecuje, że błędy zapisu są obsługiwane, ale `File.WriteAllText` jest wywołane bez `try`/`catch`; nie ma tu obsługi wyjątku ani komunikatu dla użytkownika.

- **Kształt:** nieprawdziwe zdanie o kodzie.
- **Kiedy wyjdzie:** czytając kod można to stwierdzić od razu; przy błędzie dostępu do pliku wyjątek może wydostać się z obsługi zdarzenia.
- **Jak sprawdzić:** otworzyć cały handler i sprawdzić, czy zapis jest objęty obsługą wyjątków; można też zasymulować brak uprawnień do zapisu.
- **Mój notatnik:** w `MainWindow.axaml.cs` wywołanie `_noteStore.Save(updatedNotes)` znajduje się w bloku `try` z `catch`, który pokazuje komunikat. To potwierdziłam przez inspekcję kodu; zachowania przy wymuszonym błędzie zapisu nie testowałam.
