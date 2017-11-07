# Weekend 3
## Sobota 04.11.2017
1. Zaawansowane aspekty C#
  - kolekcje generyczne: List<T>, Dictionary<T> oraz interfejsy IList, ICollection, IEnumerable
  - zmienne nullable
  - atrybuty
  - delegaty
  - wyrażenia lambda
  - linq 
2. Referencje do innych projektów
  - podział na wiele projektów w jednej aplikacji
  - współdzielenie logiki biznesowej
  - nuget
3. Protokół HTTP
  - aplikacja webowa
  - od requestu do odpowiedzi
  - odpowiedź tekstowa
  - protokół http i https
4. Microsoft a aplikacje webowe
  - ASP.NET WebForms
  - wzorzec MVC
  - MVC w aplikacjach webowych - .NET MVC

## Niedziela 05.11.2017
1. Aplikacja .NET MVC5
  - tworzenie projektu
  - aplikacja "Hello, world"
  - IIS Express
2. Routing po stronie serwera
  - tablica routingu
  - segmenty, argumenty, kolejność wpisów do tablicy
3. Podział logiki na kontrolery i akcje
  - podział funkcjonalności na osobne części
  - odpowiedź w postaci html i json
  - aplikacja do wyświetlenia daty
4. Silnik widoku Razor
  - słowa kluczowe @model, @Model
  - przekazywanie modelu z kontrolera do widoku
  - operacje for, foreach, if, function w widoku
  - klasa @Html

---
## Praca domowa
### Fsd.{Name}.Cs.Ex4

> Stworzyć aplikację webową dostępną poprzez przeglądarkę, która udostępnia listę produktów. Dla stworzonej w pamięci, przykładowej listy 20 produktów zaiwerających 5 parametrów: producent, model, cena, data produkcji i typ wyświetlić następujące informacje w podanych adresach protokołu www:
>  - (http get) domain.com/ - wyświetlenie tekstu powitalnego i informacji ile mamy produktów
>  - (http get) domain.com/products - lista wszystkich produktów
>  - (http get) domain.com/prodcuts?page=x&items=y - pobranie części produktów ze strony x o rozmiarze y (x, y to liczby naturalne >0)
>  - (http get) domain.com/about - proste informacje o autorze strony
---
## Materiały dodatkowe
[C# Tutorial](http://www.tutorialspoint.com/csharp/)
[ASP.NET MVC](https://www.asp.net/mvc)
[Http](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol)
