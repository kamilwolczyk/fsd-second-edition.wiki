# Weekend 5
## Sobota 02.12.2017
1. Entity framework
 - wyjaśnić po co entity framework - co to jest i jakie ma zastosowanie
 - zainstalować entity framework poprzez nuget package manager
 - utworzyć connection string w aplikacji
 - dodać kontekst bazy danych - DbContext oraz DbSet wskazujące na tabele
 - pobranie danych poprzez entity framework
2. Mechanizm code first w Entity Framework
 - zmodyfikować encje w aplikacji
 - wygenerować migrację poprzez komendę 'add-migration'
 - zaktualizować bazę danych poprzez komendę 'update-database'
 - ćwiczenie pobierania i zapisywania danych z użyciem DbContext oraz DbSet<TEntity>. Użycie metody SaveChanges()
3. HTML - podstawy
 - opowiedzieć o odpowiedzi tekstowej z serwera
 - wyjaśnić jak działa podział na części: html, css, javascript
 - jak działa przeglądarka - tworzenie drzewa DOM
 - struktura dokumentu html: head i body
 - html5 - nowe elementy w strukturze: header, footer, nav, section, aside
4. Css - podstawy
 - rodzaje selektorów css: a) znacznik html  b) id, klasa  c) potomek d) atrubytut  
 - zasady kaskadowych arkuszy styli
 - nadawanie elementom stylu: kolor, wielkość, obramowanie
 - model pudełka: margin, border, padding, width
 - pozycjonowanie: static, relative, absolute, fixed
 - sposób wyświetlenia: block, inline itp
 - ćwiczenie na pozycjonowanie elementów

## Niedziela 03.12.2017
1. Biblioteka bootstrap
 - instalacja visual studio code oraz NodeJS z narzędziem npm
 - ogólna charakterystyka, wyjaśnienie RWD
 - dołączenie biblioteki bootstrap do aplikacji poprzez CDN
 - dołączenie biblioteki poprzez NPM
 - komponenty: przyciski, panele, tła, chcionki, nagłówki
 - ćwiczenie wyświetlenia komponentów na stronie
2. Grid system w Bootstrap
 - omówienie 12 kolumnowego układu
 - ćwiczenie z tworzenia układów w oparciu o kolumny: container, fluid-container
 - ćwiczenie z łączeniem komórek, zawieraniem row w cell, offset itp
 - wykonanie kilku komponentów na stronie: przyciski z ikonami, panele, kontenery z tłem
3. Preprocesory css: less i sass
 - omówienie potrzeby stosowania preprocesorów
 - sass: variables, mixins, import
 - ćwiczenie z użycia sass - wykonanie kilku plików scss (variables, global, site1, site2) i kompilacja przez dodatek visual studio code
4. Web API
 - wyjaśnić po co jest api - mechanizm SinglePageApp
 - dodać kontroler api do aplikacji
 - stworzyć prostą metodę zwracającą obiekt listy zespołów w API
 - skonfigurować routing webapi w aplikacji mvc
 - skonfigurować kontener DI (AutoFac) aby działał w ApiControlerze 

---
## Praca domowa
### Fsd.{Name}.Client.Ex1

> Stworzyć szkielet aplikacji webowej zawierający baner, menu poziome z 3 statycznymi przyciskami, kontener na zawartość, a także stopkę z dwoma listami odnośników.
> Konkretny styl nie jest wymagany, jednak strona powinna zawierać następujące cechy:
> - szerokość strony 70% rozmiaru okna, zawartość odseparowana od tła (obramowanie lub cień)
> - baner z odpowiednio dobranym zdjęciem w tle, z kolorowym tekstem logo
> - odseparowane menu z "animowanymi" przyciskami
> - kontener pozwalający wprowadzać różną zawartość na różnych stronach
> - stopka z dwoma listami zawierającymi linki do kilku przypadkowych stron
> - podpis autora strony

> Pliki html, css i skrypty dodać odpowiednio w katalogu Fsd.{Name}.Client/Fsd.{Name}.Client.Ex1
> Strona powinna być przygotowana w technologii RWD

![Rezultat](https://raw.githubusercontent.com/kamilwolczyk/fsd-second-edition/develop/docs/images/client-ex1.PNG)

---
## Materiały dodatkowe
[Tutorial JavaScript](https://www.tutorialspoint.com/javascript/javascript_variables.htm)

[Biblioteka bootstrap](http://getbootstrap.com/)

[Html5](https://www.w3schools.com/html/html5_intro.asp)

[SASS Guide](http://sass-lang.com/guide)

[WebAPI 2 Tutorial](https://docs.microsoft.com/en-us/aspnet/web-api/overview/getting-started-with-aspnet-web-api/tutorial-your-first-web-api)