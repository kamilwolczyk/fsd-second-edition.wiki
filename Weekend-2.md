# Weekend 2
## Sobota 21.10.2017
1. Scrum
  - metodyka zwinna
  - role w zespole
  - proces
  - spotkania
2. Pojęcie klasy
  - definicja klasy
  - słowo kluczowe this
  - tworzenie instancji klasy: operator new
  - klasa a instancja
3. Zawartość klas
  - elementy występujące w klasie
  - konstruktory
  - destruktor
  - elementy statyczne w klasie. Klasy statyczne
  - dobre praktyki tworzenia klas i nazewnictwa
4. Dziedziczenie
  - dziedziczenie klas
  - polimorfizm
  - przeciążanie metod

## Niedziela 22.10.2017
1. Klasy abstrakcyjne
  - tworzenie elementu abstrakcyjnego
  - polimorfizm w klasie abstrakcyjnej: słowo kluczowe abstract
2. Interfejsy
  - wyjaśnienie interfejsu
  - różnica pomiędzy klasą, instancją, klasą abstrakcyjną, klasą statyczną i interfejsem
  - używanie interfejsów jako typów w aplikacji (wartwa abstrakcji)
3. Dobre praktyki tworzenia obiektów
  - wstęp do SOLID
  - zasada KISS
  - separacja odpowiedzialności
  - wstrzykiwanie zależności
  - przewidywanie rozbudowy komponentów
  - rozmieszczenie aplikacji
4. Omówienie zadań domowych
  - analiza wymagań biznesowych
  - projektowanie architektury

---
## Praca domowa

### Fsd.{Name}.Cs2
> Napisać program który będzie symulował "fabrykę zwierząt". Dla zdefiniowanych gatunków zwierząt (np. krowa, kot, pies, świnia) program ma pytać użytkownika o liczbę zwierząt danego gatunku oraz o imię każdego tworzonego zwierzaka. Następnie po akcji utworzenia każdy zwierzak przedstawia się wydając odpowiedni odgłos. Przykładowy screen programu zaprezentowano poniżej:

![Screen](https://github.com/kamilwolczyk/fsd-second-edition/blob/develop/docs/images/cs-ex2-interfaces.PNG) 

### Fsd.{Name}.Cs3
> Stwórz program magazynu produktów, który umożliwia użytkownikowi dodawanie produktów, wyświetlania stanu magazynowego oraz zakup produktu. Konsola powinna odświeżać wygląd po każdej akcji. Należy pamiętać o odpowiedniej architekturze programu: podział na komponenty, zasady SOLID, KISS a także to dobrych praktykach tworzenia oprogramowania

![screen1](https://github.com/kamilwolczyk/fsd-second-edition/blob/develop/docs/images/cs-ex3-objects-1.PNG)

![screen2](https://github.com/kamilwolczyk/fsd-first-edition/blob/develop/docs/images/cs-ex3-objects-2.PNG)

![screen3](https://github.com/kamilwolczyk/fsd-first-edition/blob/develop/docs/images/cs-ex3-objects-3.PNG)

UWAGA
Oba zadania wykonujemy w branchu feature/fsd-{nazwisko}-{imie}-cs2-3 i tworzymy 1 pull request do sprawdzenia

---
## Materiały dodatkowe
[C# Tutorial](http://www.tutorialspoint.com/csharp/)

[What is Scrum](https://www.scrumalliance.org/why-scrum)

[SOLID for C# developers](https://www.codeproject.com/Articles/703634/SOLID-architecture-principles-using-simple-Csharp)

## Zadanie dodatkowe
Napisać program dla biblioteki umożliwiający wypożyczanie książek. Wymogu:
- obiekt książka powinien zawierać tytuł, typ i liczbę stron
- obiekt biblioteka jest zamykany i otwierany. W zależności od jego stanu książki mogą być zwracane i wypożczyne
- w systemie zdefiniowane są 2 rol: klienta który wypożycza i zwraca książki oraz pracownika, który otwiera i zamyka bibliotekę


```c#

    public class Book
    {
        public string Title { get; set; }

        public int PageCount { get; set; }

        public BookType Type { get; set; }

        public Book(string title, int pageCount, BookType type)
        {
            Title = title;
            PageCount = pageCount;
            Type = type;
        }
    }

    public enum BookType
    {
        Horror,
        Comedy
    }

    public class BooksSource
    {
        public List<Book> GetBooks()
        {
            return new List<Book>
            {
                new Book("Stary człowiek i morze", 420, BookType.Comedy),
                new Book("The Ring", 370, BookType.Horror),
                new Book("O psie który jeździł koleją", 256, BookType.Comedy),
            };
        }
    }
```
