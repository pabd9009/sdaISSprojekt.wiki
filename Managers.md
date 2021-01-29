# Managery i ich rola w programie

W myśl zasady "jedna klasa - jedna odpowiedzialność" utworzone zostały cztery klasy z kategorii *Manager*:
1. PeopleInSpaceManager,
2. SpeedManager,
3. ISSPassesManager,
4. DatabaseManager.

Odpowiedzialność każdego z *Managerów* jest zgodna z ich nazwą i sprowadza się do obsługi wszelkich zapytań odnośnie danej funkcjonalności.
Przykładowy schemat działania został przedstawiony na diagramie poniżej.
![managers lifeline diagram](https://github.com/pabd9009/sdaISSprojekt/blob/senemedar-documentation/ISS_Project_Diagrams.png)

## PeopleInSpaceManager
Ta klasa posiada dwie metody:

1. `startIssPositionQuery`

Uruchamia niezależny wątek działający w tle, który pobiera z API dane odnośnie osób przebywających w danym momencie na stacji kosmicznej. Wątek ten aktywuje się co 24 godziny: pobiera dane a następnie wysyła do `DatabaseManager` prośbę o ich zapis do bazy danych.

2. `getPeopleInSpace`

Wysyła zapytanie do `DatabaseManager` o pobranie z bazy danych ostatniego rekordu i zwraca je jako obiekt `NumberOfAstronauts`.

## SpeedManager
Ta klasa posiada metodę `getSpeed`, która wysyła zapytanie do `DatabaseManager` o pobranie dwóch ostatnich rekordów pozycji stacji, a następnie oblicza bierzącą prędkość stacji kosmicznej i zwraca je w formie liczby `double`.

## ISSPassesManager
Ta klasa posiada metodę `getPasses`, która pobiera z API dane odnośnie przelotów nad zadaną pozycją (podaną jako argumenty dla metody), a odpowiedź zwraca w formie tablicy obiektów `ISSPass`.

## DatabaseManager


