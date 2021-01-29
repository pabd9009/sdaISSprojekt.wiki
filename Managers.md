# Managery i ich rola w programie

W myśl zasady "jedna klasa - jedna odpowiedzialność" utworzone zostały cztery klasy z kategorii *Manager*:
1. [PeopleInSpaceManager](https://github.com/pabd9009/sdaISSprojekt/wiki/Managers/_edit#1-peopleinspacemanager),
2. [SpeedManager](https://github.com/pabd9009/sdaISSprojekt/wiki/Managers/_edit#2-speedmanager),
3. [ISSPassesManager](https://github.com/pabd9009/sdaISSprojekt/wiki/Managers/_edit#3-isspassesmanager),
4. [DatabaseManager](https://github.com/pabd9009/sdaISSprojekt/wiki/Managers/_edit#4-databasemanager).

Odpowiedzialność każdego z *Managerów* jest zgodna z ich nazwą i sprowadza się do obsługi wszelkich zapytań odnośnie danej funkcjonalności.
Przykładowy schemat działania został przedstawiony na diagramie poniżej.
![managers lifeline diagram](https://github.com/pabd9009/sdaISSprojekt/blob/senemedar-documentation/ISS_Project_Diagrams.png)

## 1. PeopleInSpaceManager
Ta klasa posiada dwie metody:

- `startIssPositionQuery` - Uruchamia niezależny wątek działający w tle, który pobiera z API dane odnośnie osób przebywających w danym momencie na stacji kosmicznej. Wątek ten aktywuje się co 24 godziny: pobiera dane a następnie wysyła do `DatabaseManager` prośbę o ich zapis do bazy danych.

 - `getPeopleInSpace` - Wysyła zapytanie do `DatabaseManager` o pobranie z bazy danych ostatniego rekordu i zwraca je jako obiekt `NumberOfAstronauts`.

## 2. SpeedManager
Ta klasa posiada metodę `getSpeed`, która wysyła zapytanie do `DatabaseManager` o pobranie dwóch ostatnich rekordów pozycji stacji, a następnie oblicza bierzącą prędkość stacji kosmicznej i zwraca je w formie liczby `double`.

## 3. ISSPassesManager
Ta klasa posiada metodę `getPasses`, która pobiera z API dane odnośnie przelotów nad zadaną pozycją (podaną jako argumenty dla metody), a odpowiedź zwraca w formie tablicy obiektów `ISSPass`.

## 4. DatabaseManager


