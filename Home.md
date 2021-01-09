# Welcome to the sdaISSprojekt wiki!

***

## 1. Założenia ogólne
Projekt powstał jako ćwiczenie praktyczne w ramach szkolenia SDA "Java od podstaw".
Celem projektu było utworzenie interfejsu graficznego dla [http://open-notify.org/](http://open-notify.org/) oraz poznanie od strony praktycznej kooperacji kilku (w tym przypadku trzech) osób poprzez Git i Github.

Projekt utworzony w [IntelliJ](https://www.jetbrains.com/idea/), korzystając z [MySQL](https://www.mysql.com/) (w oparciu o [hibernate](https://pl.wikipedia.org/wiki/Hibernate)) oraz [OkHTTP](https://mvnrepository.com/artifact/com.squareup.okhttp3/okhttp).

## 2. Zadania projektu
Celem projektu było utworzenie programu, który spełniałby następujące wymagania:
* Pobieranie danych o ruchu ISS z odpowiedniego serwisu sieciowego
* Przetwarzanie pobranych danych po stronie aplikacji
* Pobrane dane powinny być zapisywane do bazy danych

Technologie, które należałoby wykorzystać w projekcie:
* Aplikacja konsolowa
* JDBC lub Hibernate
* Klient Http, np. HttpClient, OkHttp
* Warstwa prezentacji aplikacji oparta o wzorzec, np. MVC/MVP
* Logika domenowa podzielona na warstwy, np. DAO, Serwis
* Narzędzie do serializacji/deserializacji danych formatu JSON, np. Gson, Jackson
* Narzędzia do testowania jednostkowego
* (Opcjonalnie) framework do wstrzykiwania zależności, np. Guice
* (Opcjonalnie) frontend oparty o JavaFX


