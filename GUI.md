# Komunikacja z użytkownikiem (GUI).

Komunikacja z użytkownikiem odbywa się poprzez interfejs graficzny oparty na bibliotece [Swing](https://en.wikipedia.org/wiki/Swing_(Java)).

## Okno główne
Główne okno programu zawarte jest w klasie `MainWindow` (pliki: `MainWindow.java` i `mainWindow.form` w pakiecie `MainWindow`). Pliki te generowane są automatycznie przez IntelliJ, i o ile `mainWindow.form` nie była później modyfikowana (poza ewentualnym dodawaniem nowych elementów), o tyle klasa `MainWindow.java` została rozszerzona o dodatkowe funkcje, poza tymi narzucanymi przez wygenerowany interfejs użytkownika.

Przede wszystkim, w klasie tej przechowywane są statycznie obiekty typu manadżer:
* `PeopleInSpaceManager`,
* `SpeedManager`,
* `ISSPassesManager`,
* `DatabaseManager`.

O roli tych obiektów w programie możesz przeczytać [tutaj](https://github.com/pabd9009/sdaISSprojekt/wiki/managers).

Oprócz tego, klasa MainWindow została rozszerzona o dwie metody:
1. `preparePassTimesWindow()` - która ma za zadanie przygotować okno dialogowe "_Czasy przelotów ISS_" używane do pobierania danych przelotów (ale go nie wyświetla), oraz
2. `startApplication` - która uruchamia program: wyświetla główne okno aplikacji, inicjalizuje obiekty menadżerów i uruchamia [dodatkowe wątki](https://github.com/pabd9009/sdaISSprojekt/wiki).

## Okno dialogowe
Okno dialogowe zawarte jest w klasie `PassTimes` (pliki: `Passtimes.java` oraz `passTimes.form` w pakiecie `PassTimes`). Podobnie jak w przypadku `MainWindow`, oba te pliki zostały wygenerowane automatycznie przez IntelliJ, jednak poza dodaniem funkcjonalności w postaci pobierania informacji czy obsługi przycisku, klasa `PassTimes` nie została w żaden sposób rozszerzona.

Pojawianie się i chowanie okna dialogowego zrealizowane jest poprzez modyfikowanie widoczności obiektu `JFrame` który zawiera nasze okno dialogowe (metody `passTimeFrame.setVisible(true)` oraz `passTimeFrame.setVisible(false)`.