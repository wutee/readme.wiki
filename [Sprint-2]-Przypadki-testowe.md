# Wzór dla przypadków testowych
### [nazwa zespolu]
### {wykonawcy}
### Scenariusz

**[DEV3]**
**Michał Wróblewski , Mateusz Sykut**  
**Szukanie najbliższej restauracji**
1. Klient wybiera zakładkę "Map"
2. System pobiera lokalizację klienta i wyświetla na mapie najbliższą restaurację.


**[DEV3]**
**Emanuel Zarzecki, Mikołaj Trzaskowski**  
_**Wyświetl listę wszystkich zamówień klienta**_
1. Klient wybiera zakładkę “Orders”.
2. System wyświetla listę zamówień klienta.

**[DEV3]**
**Emanuel Zarzecki, Mikołaj Trzaskowski**  
_**Wyświetl menu kontekstowe wybranego zamówienia**_  
PRE: Klient ma wyświetloną listę zamówień.
1. Klient odnajduje zamówienie
2. Klient przytrzymuje wybrane zamówienie
3. System wyświetla menu kontekstowe

**[DEV3]**
**Emanuel Zarzecki, Mikołaj Trzaskowski**  
_**Edycja złożonego zamówienia**_  
PRE: Klient ma wyświetloną menu kontekstowe wybranego zamówienia
1. Klient wybiera opcje “Edit”.
2. System dodaje produkty wybranego zamówienia z powrotem do koszyka 
3. Klient edytuje zamówienie w koszyku
4. Klient klika przycisk “MAKE AN ORDER”
5. System powinien dodać zedytowana zamówienie do bazy (Problem po stronie backendu)

**[DEV4]**
**Filip Szcześniak**  
_**Oceń wybrane zamówienie**_ 

PRE: użytkownik znajduje się na stronie ze szczegółami zamówienia
1. Użytkownik klika na przycisk "Dodaj komentarz"
2. System wyświetla formularz z gwiazdkami do oceny (czasu, jakości i ceny) i pole tekstowe do wpisania komentarza.
3. Użytkownik klika przycisk "zapisz" 
4. System wysyła dane do serwera
5. System zamyka formularz i wyświetla informacje że komentarz został zapisany.

**[DEV4]**
**Filip Szcześniak**  
_**Wybór płatności zamówienia**_ 

PRE: użytkownik znajduje się na stronie z formularzem danych osobowych do zamówienia
1. Użytkownik klika na przycisk "Zamów"
2. System wyświetla stronę z 4 opcjami do wyboru (karta kredytowa, przelew, zapłata przy odbiorze, punkty lojalnościowe)

[ALT - użytkownik wybiera opcję karty kredytowej]

3.1 Użytkownik wybiera opcję karty kredytowej

3.2 System wyświetla formularz do uzupełnienia (numer karty kredytowej, cvv, data ważności karty)

3.3 Użytkownik wypełnia pola formularza.

3.4 System wyświetla przycisk "Zamów"

3.5 Użytkownik klika na przycisk "Zamów"

[ALT - użytkownik wybiera opcję przelewu]

3.1 Użytkownik wybiera opcję przelewu

3.2 System wyświetla link na zewnętrzny system płatniczy

3.3 Użytkownik klika na link i zostaje przekierowany zewnętrzny serwer

[ALT - użytkownik wybiera opcję płatności przy odbiorze]

3.1 Użytkownik wybiera opcję płatności przy odbiorze

3.2 System wyświetla przycisk "Zamów"

3.3 Użytkownik klika na przycisk "Zamów"

4. System wysyła dane na serwer.
5. System przekierowuje na stronę z zamówieniami.

POST: Na serwerze zostaje zapisane informacje o zamówieniu

**DOSTAWCA**

**[DEV3]**
**Michał Wróblewski , Mateusz Sykut**  
**Dodanie jakiejkolwiek mapy**
**PRE: Dostawca posiada listę zamówień**
1. Dostawca wybiera zakładkę "Orders"
2. System wyświetla listę zamówień klienta.
3. Dostawca wybiera zamówienie i naciska "mapa"
4. System wyświetla mapę z zaznaczoną trasą od obecnej lokalizacji dostawcy, do restauracji.


**[DEV3]**
**Emanuel Zarzecki, Mikołaj Trzaskowski**  
_**Wyświetl listę zamówień do zrealizowania**_
1. Dostawca klika przycisk “Orders”.
2. System wyświetla listę zamówień do zrealizowania.

**[DEV3]**
**Emanuel Zarzecki, Mikołaj Trzaskowski**  
_**Filtruj listę zamówień**_  
PRE: Dostawca ma wyświetloną listę zamówień.
1. Dostawca wprowadza frazę w pole wyszukiwania
2. Dostawca naciska przycisk “Search”
3. System wyświetla zamówienia zawierające podaną frazę 

**[DEV3]**
**Emanuel Zarzecki, Mikołaj Trzaskowski**  
_**Przypisz zamówienie**_  
PRE: Dostawca ma wyświetloną listę zamówień.
1. Dostawca naciska przycisk “Assign” przy wybranym zamówieniu.
2. System powinien przypisać wybrane zamówienie do dostawcy (Problem po stronie backendu).

**[DEV3]**
**Emanuel Zarzecki, Mikołaj Trzaskowski**  
_**Wyświetl szczegóły wybranego zamówienia**_  
PRE: Dostawca ma wyświetloną listę zamówień
1. Dostawca naciska przycisk “Details” przy wybranym zamówieniu.
2. System wyświetla szczegóły zamówienia.