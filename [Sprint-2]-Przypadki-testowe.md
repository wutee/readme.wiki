# Wzór dla przypadków testowych
### [nazwa zespolu]
### {wykonawcy}
### Scenariusz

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

**DOSTAWCA**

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