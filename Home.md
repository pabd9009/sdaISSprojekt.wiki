# Welcome to the sdaISSprojekt wiki!

***

## 1. Założenia ogólne
Projekt powstał jako ćwiczenie praktyczne w ramach szkolenia SDA "Java od podstaw".
Celem projektu było utworzenie interfejsu graficznego dla [http://open-notify.org/](http://open-notify.org/) oraz poznanie od strony praktycznej kooperacji kilku (w tym przypadku trzech) osób poprzez Git i Github.

## 2. Twórcy:
* Michał "[senemedar](https://github.com/senemedar)" Pielacha
* [Patryk Badowiec](https://github.com/pabd9009)
* Krzysztof Kaczmarczyk ([William Right](https://github.com/WilliamRight))

## 3. Zadania projektu
Celem projektu było utworzenie programu, który spełniałby następujące wymagania:
* Pobieranie danych o ruchu ISS z odpowiedniego serwisu sieciowego
* Przetwarzanie pobranych danych po stronie aplikacji
* Pobrane dane powinny być zapisywane do bazy danych

Technologie, które należało wykorzystać w projekcie:
* Aplikacja konsolowa
* JDBC lub Hibernate
* Klient Http, np. HttpClient, OkHttp
* Warstwa prezentacji aplikacji oparta o wzorzec, np. MVC/MVP
* Logika domenowa podzielona na warstwy, np. DAO, Serwis
* Narzędzie do serializacji/deserializacji danych formatu JSON, np. Gson, Jackson
* Narzędzia do testowania jednostkowego
* (Opcjonalnie) framework do wstrzykiwania zależności, np. Guice
* (Opcjonalnie) frontend oparty o JavaFX

## 4. Wykonanie.
* Projekt napisany został w całości w [IntelliJ](https://www.jetbrains.com/idea/) i Java 14.
* Obsługa bazy danych [MySQL](https://www.mysql.com/) została zrealizowana w oparciu o framework [hibernate](https://pl.wikipedia.org/wiki/Hibernate) oraz bibliotekę [FasterXML/jackson](https://github.com/FasterXML/jackson).
* Komunikacja z Open Notify zaimplementowana poprzez [OkHTTP](https://mvnrepository.com/artifact/com.squareup.okhttp3/okhttp).

## 5. Działanie programu.
* [Komunikacja z użytkownikiem](https://github.com/pabd9009/sdaISSprojekt/wiki/GUI).