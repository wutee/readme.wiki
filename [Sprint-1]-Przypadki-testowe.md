# Wzór dla przypadków testowych
* [nazwa zespolu]
* {wykonawcy}
* Scenariusz
* [DEV6]
* {Michał Wróbelwski, Mateusz Sykut}
* Scenariusz do testowania formularza:
* Aplikacja wyświetla dania dla wybranego menu restauracji
1. Klient naciska przycisk “restaurant”
2. System wyświetla listę restauracji 
3. Klient wybiera restauracje 
4. System wyświetla menu danej restauracji 
5. Klient wybiera menu
6. System wyświetla dania 
* Aplikacja pozwala na dodawanie i usuwanie dań z koszyka
1. Klient naciska przycisk “restaurant”
2. System wyświetla listę restauracji 
3. Klient wybiera restauracje 
4. System wyświetla menu danej restauracji 
5. Klient wybiera menu
6. System wyświetla dania 
7. Klient naciska “Dodaj”
8. System umieszcza danie w koszyku
9. Klient naciska “Bucket”
10. System wyświetla dania w koszyku 
11. Klient naciska “Remove”
12. System usuwa danie z koszyka 
13. Klient naciska “Do sklepu”
14. System wyświetla listę restauracji 



* [DEV5]
* {Anastasiia Afanasieva, Radek Hurski}
* Scenariusz do testowania formularza:
PRE: Użytkownik znajduje się na stronie zamówienia
1. Użytkownik wypełnia wszystkie pola formularza
2. Użytkownik naciska przycisk "Submit"

* Scenariusz do testowania zmiany języka:
PRE: Użytkownik znajduje się na stronie zamówienia
1. Użytkownik naciska na przełącznik językowy na dole strony
2. Użytkownik wybiera dowolny język
3. System zmienia nazwę pol zgodnie z wybranym poprzez Użytkownika językiem

Filip Szcześniak
KLIENT
* [DEV4]
* {Filip Szcześniak, Yevhen Balitskyi}
* Wyświetl zawartość koszyka:
1.	Klient naciska przycisk „Bucket”
2.	System wyświetla zawartość koszyka

* [DEV4]
* {Filip Szcześniak}
* Wyświetl szczegóły dotyczące zamówienia:

PRE: Użytkownik jest na karcie z listą zamówień
1.	Klient naciska na wybrane zamówienie
2.	System wyświetla informacje o danej restauracji

* [DEV4]
* {Filip Szcześniak, Yevhen Balitskyi}
* Dodaj danie do koszyka:

PRE: Użytkownik ma wyświetloną listę dań z danego menu restauracji
1.	Klient naciska na ikonę koszyka przy danym produkcie
2.	System dodaje danie do koszyka
3.	System podświetla fab z ikoną koszyka

* [DEV4]
* {Filip Szcześniak, Yevhen Balitskyi}
* Usuń danie z koszyka:

PRE: Użytkownik jest na karcie z koszykiem
1.	Klient naciska przycisk „Usuń” przy danym daniu w koszyku
2.	System usuwa wybrane danie z koszyka
[jeżeli koszyk pusty]
3.	System wyświetla informacje że koszyk jest pusty

POST: Z koszyka został usunięte wybrane danie

* [DEV4]
* {Filip Szcześniak, Yevhen Balitskyi}
* Dodatkowo wykonane zadania:
1. usunięcie niepotrzebnych kart
2. dodanie serwisów i modeli do gotowej obsługi back-endu z front-endu wygenerowanych z api swaggerowego
3. wyświetlanie informacji w jakim statusie jest zamówienie na stronie z zamówieniami i na stronie ze szczegółami zamówienia


**[DEV3]**
**Emanuel Zarzecki, Mikołaj Trzaskowski**  
_**Wyświetl listę restauracji**_
1. Użytkownik naciska przycisk “Restaurants”.
2. System wyświetla listę restauracji

**[DEV3]**
**Emanuel Zarzecki, Mikołaj Trzaskowski**  
_**Wyświetl dania konkretnej restauracji**_  
PRE: Użytkownik ma wyświetloną listę restauracji.
1. Użytkownik naciska na wybraną restaurację.
2. System wyświetla menu wybranej restauracji. [Komponent wyświetlający menu restauracji realizował zespół: Michał Wróblewski, Mateusz Sykut]

**[DEV3]**
**Emanuel Zarzecki, Mikołaj Trzaskowski**  
_**Wyświetl listę zamówień**_
1. Użytkownik naciska przycisk “Orders”.
2. System wyświetla listę zamówień.

**[DEV3]**
**Emanuel Zarzecki, Mikołaj Trzaskowski**  
_**Wyświetl menu kontekstowe wybranego zamówienia**_  
PRE: Użytkownik ma wyświetloną listę zamówień.
1. Użytkownik zaznacza wybrane zamówienie.
2. System wyświetla menu kontekstowe.

**[DEV3]**
**Emanuel Zarzecki, Mikołaj Trzaskowski**  
_**Wyświetl szczegóły wybranego zamówienia**_  
PRE: Użytkownik ma wyświetloną listę zamówień.
1. Użytkownik klika na wybrane zamówienie.
2. System wyświetla szczegóły zamówienia. [Komponent wyświetlający menu restauracji realizował Filip Szcześniak]

**[DEV2]**
**{Kamil Konat, Jakub Mrozowski}**

*Backend - zgodnie z rozmową warunkiem wystarczającym jest dostarczenie linka do heroku projektu oraz dostępów

*Link: https://propsy-backend-v0.herokuapp.com/

*Login: admin
*Hasło: admin

*Wystawione api można przetestować wchodząc w link: https://propsy-backend-v0.herokuapp.com/#/admin/docs

*Tam wystarczy wybrać poszczególne api i kliknąć przycisk "Try it out!"

*Naprawiliśmy CORS więc nie ma potrzeby usuwania czegokolwiek z przeglądarki

