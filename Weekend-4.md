# Weekend 4
## Sobota 18.11.2017
1. Omówienie zadania domowego i prezentacja dodatkowych elementów
  - @Html
  - ViewBag
  - Dependency Injection
2. Przesyłanie informacji z klienta do serwera
  - mechanizm Post-Back
  - budowanie formularzy
  - atak CSRF i zapobieganie
  - walidacja formularzy
3. Serwer IIS
  - instalacja
  - plik web.config
  - dodawanie aplikacji
  - debugowanie aplikacji hostowanej na IIS
  - plik hosts
4. Layout, PartialView, ActionView
  - przekazywanie elementu do layoyut (ViewBag)
  - body() i sections() w layoucie
  - wyświetlenie takiej samej informacji na wielu stronach - PartialView
  - wyświetlenie informacji po pewnej akcji - ActionView

## Niedziela 19.11.2017
1. Instalacja SQL Server Express 2014
  - nowa instancja SQL
  - instalacja SQL Management Studio
  - poznanie DBMS
  - tworzenie prostej bazy danych samochodów
2. Ćwiczenie podstawowych zapytań
  - select * form ...
  - select distinct|all|top(n), orderby asc|desc
  - where
  - złączenia: wewnętrzne i zewnętrze
  - groupby + funkcje skalarne: min, max, anv, sum, count
  - having
  - podzapytania
  - insert into xxx values ('')
  - update xxx set pole=value where ...
  - delete from xxx where ...
3. Połączenie z bazą danych poprzez ADO.NET
  - tworzenie connection string'a
  - połączenie z bazą poprzez data reader
  - biblioteka do mapowania wyników na obiekty
4. Tworzenie aplikacji pozwalacjącej pobrań dane
 - utworzenie generycznej klasy repozytorium do pobierania danych z bazy

---
## Praca domowa

> Rozbudować poprzednią aplikację (lista produktów) dodając 
>  - dependency injection
>  - hostowanie na serwerze IIS i uruchamianie debuggera pod adresem http://fsd.dev/
>  - ładny layout dostępny na każdej stronie z odpowiednim tytułem strony
>  - partial view prezenujący reklamy na stronie
>  - bazę danych produktów (SQL server)
>  - stronę wyświetlenia szczegółów produktu (dane tylko do odczytu)
>  - stronę dodawania produktu - należy mieć możliwość wpisania wszystkich wymaganych parametrów
>  - walidację dodawania produktów - wszystkie pola wymagane, cena większa niż 0, data produkcji mniejsza niż data aktualna

---
## Materiały dodatkowe
[C# Tutorial](http://www.tutorialspoint.com/csharp/)

[ASP MVC](https://www.asp.net/mvc)

[Kurs SQL](http://www.sqlpedia.pl/kurs-sql/)

[ADO.NET](http://csharp-station.com/Tutorial/AdoDotNet)

[Entity Framework](https://docs.microsoft.com/en-us/aspnet/mvc/overview/getting-started/getting-started-with-ef-using-mvc/creating-an-entity-framework-data-model-for-an-asp-net-mvc-application)