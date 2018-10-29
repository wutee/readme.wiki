 Dodanie potrawy do menu restauracji
------------------------------- ​SCENARIUSZE​--------------------------------------
SCENARIUSZ GŁÓWNY
PRE: Menadżer restauracji wybrał opcję dodawania nowej potrawy.
1. Menadżer restauracji wybiera opcję “DODAJ”;
2. System pyta o potwierdzenie dodania potrawy;
3. Menadżer restauracji wybiera opcję “TAK” dla potwierdzenia dodania potrawy;
4. System dodaje potrawę do menu restauracji;
5. System informuje o dodaniu potrawy do menu restauracji.
final: success
POST: potrawa dodana
SCENARIUSZ ALTERNATYWNY 1
kroki 1-2 jak w SCENARIUSZU GŁÓWNYM
3a. Menadżer restauracji wybiera opcję “Anuluj” dla potwierdzenia dodania potrawy; Powrót do zdania 1 w ​SCENARIUSZU GŁÓWNYM
------------------------------- ​SCENOPISY​----------------------------------------

 SCENARIUSZ GŁÓWNY
1. Menadżer restauracji wybiera opcję “DODAJ” dla wybranej potrawy;
 
 2. System pyta o potwierdzenie dodania potrawy
3. Menadżer restauracji wybiera opcję “TAK” dla potwierdzenia dodania potrawy 4. System informuje o dodaniu potrawy do menu restauracji.
 
  SCENARIUSZ ALTERNATYWNY 1
1. Menadżer restauracji wybiera opcję “DODAJ” dla wybranej potrawy;

  2. System pyta o potwierdzenie dodania potrawy;

  3. Menadżer restauracji wybiera opcję “Anuluj”.

  
 Scenariusz główny
PRE: Zalogowany klient jest w Historii zamówień.
1. Użytkownik klika ​Modyfikuj zamówienie w Historii zamówień.
2. System wyświetla dane Zamówienia.
3. Użytkownik dokonuje edycji wybranych danych Zamówienia (lista wybranych ofert,
adres dostawy, płatność).
4. [potwierdzenie zmian]
5. System waliduje dane zamówienia.
6. [dane poprawne]
7. System przekierowuje użytkownika do ​Historii zamówień
final: success
POST: Klient zmodyfikował zamówienie.
 Użytkownik scrolluje, żeby zobaczyć więcej danych zamówienia.

   
 Po kliknięciu Dodaj danie:
 Scenariusz alternatywny 1
1-3 takie jak w Scenariuszu głównym
[dane niepoprawne]
4. System wyświetla komunikat o błędnych danych. 5. Użytkownik klika przycisk ​Rozumiem.
Powrót do zdania 3. w Scenariuszu głównym.

  Scenariusz alternatywny 2
1-3 takie jak w scenariuszu głównym
[anulowanie zmian]
4. System wyświetla komunikat o braku zmian w danych zamówienia. 5. Użytkownik klika przycisk ​Rozumiem.
6. System przekierowuje klienta do Historii zamówień.
final: failure
POST: Klient nie zmodyfikował zamówienia.

  
 Ponowienie zamówienia
Scenariusz główny
1.Klient wybiera odpowiednie zamówienie. 2.System wyświetla zapytanie “czy na pewno?...” 3.Klient potwierdza.
final: success
 Scenariusz alternatywny 1
1.Klient klika „Anuluj” przy odpowiednim zamówieniu. 2.System wyświetla historię zamówień.
3.Klient wybiera odpowiednie zamówienie.
4.System wyświetla zapytanie “czy na pewno?...” 5.Klient potwierdza.
final: success

  6.System wyświetla zapytanie “czy na pewno?...”
 Paweł Wysmyk Piotr Zadrożny

 Scenariusz główny
PRE: Klient ma włączoną aplikację.
1. Klient otwiera menu.
2. System wyświetla menu.
3. Klient wybiera Historia zamówień.
4. System wyświetla historię zamówień. 
final: success
  
 
 Przejrzenie oferty
SCENARIUSZ GŁÓWNY
1. Klient chce przejrzeć oferty.
2. System wyświetla nie przefiltrowane oferty wraz z formularzem filtracji. 3. Klient przegląda oferty.
[klient znalazł interesującą ofertę]
final: success
SCENARIUSZ ALTERNATYWNY 1
1-3 tak jak w SCENARIUSZU GŁÓWNYM
[klient nie znalazł interesującej oferty]
4. Klient wypełnia formularz filtracji.
[oferty istnieją]
5. System wyświetla przefiltrowane oferty wraz z formularzem filtracji. Powrót do zdania 3. w SCENARIUSZU GŁÓWNYM
SCENARIUSZ ALTERNATYWNY 2
1-4 tak jak w SCENARIUSZU ALTERNATYWNYM 1
[oferty nie istnieją]
5a. System wyświetla komunikat o braku ofert oraz sugeruje o zmianę filtrów. Powrót do zdania 4. w SCENARIUSZU ALTERNATYWNYM 1
------------------------------------------------------------------------------------------------------------------------
1. Klient chce przejrzeć oferty.
2. System wyświetla nie przefiltrowane oferty wraz z formularzem filtracji
3. Klient znajduje interesującą ofertę

  ---------------------------------------------------------------------------------------------------------------------------
1. Klient chce przejrzeć oferty.
2. System wyświetla nie przefiltrowane oferty wraz z formularzem filtracji
3. Klient wypełnia formularz filtracji
4. Klient naciska przycisk filtruj
5. System wyświetla przefiltrowane oferty
6. Klient znajduje interesującą ofertę

  ---------------------------------------------------------------------------------------------------------------------------
1. Klient chce przejrzeć oferty.
2. System wyświetla nie przefiltrowane oferty wraz z formularzem filtracji
3. Klient wypełnia formularz filtracji
4. Klient naciska przycisk filtruj
5. System wyświetla komunikat o braku ofert
6. Klient modyfikuje formularz filtracji
7. Klient naciska przycisk filtruj
8. System wyświetla przefiltrowane oferty
9. Klient znajduje interesującą ofertę

   
  
 5.Usunięcie potrawy z menu restauracji
SCENARIUSZ GŁÓWNY
PRE: W menu restauracji istnieje co najmniej jedna potrawa
1. Menadżer restauracji wybiera opcję “Usuń” dla wybranej potrawy;
2. System pyta o potwierdzenie usunięcia potrawy;
3. Menadżer restauracji wybiera opcję “TAK” dla potwierdzenia usunięcia potrawy;
4. System usuwa potrawę z menu ogólnego;
5. System informuje o usunięciu potrawy z menu restauracji.
final: success
POST: potrawa usunięta
SCENARIUSZ ALTERNATYWNY 1
PRE: W menu ogólnym istnieje co najmniej jedna potrawa
kroki 1-2 jak w SCENARIUSZU GŁÓWNYM
3a. Menadżer restauracji wybiera opcję “Anuluj” dla potwierdzenia usunięcia potrawy; 4a. System nie zmienia menu restauracji.
final: failure
POST: Menadżer restauracji zrezygnował z usunięcia potrawy z menu ogólnego

 ------------------------------- ​SCENOPISY​ ----------------------------------------
SCENARIUSZ GŁÓWNY
1. Menadżer restauracji wybiera opcję “Usuń” dla wybranej potrawy;
 
 2. System pyta o potwierdzenie usunięcia potrawy;
 3. Menadżer restauracji wybiera opcję “TAK” dla potwierdzenia usunięcia potrawy;
4. System usuwa potrawę z menu ogólnego;

 5. System informuje o usunięciu potrawy z menu restauracji.
 
 SCENARIUSZ ALTERNATYWNY 1
1. Menadżer restauracji wybiera opcję “Usuń” dla wybranej potrawy;
 
 2. System pyta o potwierdzenie usunięcia potrawy;
 3a. Menadżer restauracji wybiera opcję “Anuluj” dla potwierdzenia usunięcia potrawy; 4a. System nie zmienia menu restauracji.

  Paweł Wysmyk Piotr Zadrożny

 Złożenie zamówienia 1. Klient postanawia złożyć zamówienie.
 SCENARIUSZ GŁÓWNY
2. Klient klika przycisk „złóż zamówienie”
 3. System wyświetla formularz z danymi klienta.
4. Klient wypełnia formularz swoimi danymi i zatwierdza.

  5. System waliduje dane klienta.
6. [dane poprawne]
7. ​System wyświetla sposoby płatności. 8. ​Klient wybiera sposób płatności.
 
 9. ​a) Klient wybiera płatność kartą, system przekierowuje go do strony z płatnościami online, klient dokonuje płatności.
b) Klient wybiera płatność przy odbiorze.
10. System waliduje poprawność transakcji.
11. [płatność zatwierdzona]
12. ​System wyświetla informację o powodzeniu transakcji.
success
SCENARIUSZ ALTERNATYWNY 1
1-5. tak jak w SCENARIUSZU GŁÓWNYM 6. [dane nieprawidłowe]
Powrót do punktu 5 w SCENARIUSZU GŁOWNYM.
failure
 SCENARIUSZ ALTERNATYWNY 2
1-10. tak jak w SCENARIUSZU GŁÓWNYM 11. [płatność odrzucona]
Powrót do punktu 9 w SCENARIUSZU GŁOWNYM.
failure

  