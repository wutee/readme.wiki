## Zarządzanie
 * **JIRA** 
    - Płatna
 * **Github + Issues**
    + Statsy się podbijają
 * **Bitbucket + Trello**
 * **Azure DevOps**
 * **Asana**
 * **Slackware**
    + Stanowcze raczej nie dla Zuckerberga

## Komponenty systemu
 * **Baza danych (MySQL)**

Dostępność, łatwość konfiguracji, wystarczający stopień zaawansowania. Świetnie idzie w parze z kolejnym komponentem.

 * **Backend dostawca REST API - REST API Provider**

[o1lab/xmysql](https://github.com/o1lab/xmysql)
🚀 One command to generate REST APIs for any MySql Database.

 * **Backend Pośredni - Middleware Backend**
 * **WWW - Frontend**

# Ku uwspólnieniu wiedzy
## Aktorzy
**1. Klient** zamawia jedzenie za pośrednictwem systemu oraz dokonuje za nie zapłaty. Ma możliwość wyrażenia opinii dot. realizacji zamówienia.
 
**2. Klient zarejestrowany** - zarejestrował się za pośrednictwem systemu, żeby uzyskać z tego tytułu jakieś korzyści, np. zdobycie a następnie wykorzystanie punktów lojalnościowych
 
**3. Menedżer sieci** jest odpowiedzialny za szeroko pojęte zarządzanie siecią restauracji – dodawanie, modyfikowanie oraz usuwanie restauracji z sieci, a także zarządzanie personelem. Jest to również osoba odpowiedzialna za zarządzanie finansami restauracji czy modyfikowanie menu.

**4. Menedżer restauracji** zajmuje się zarządzaniem restauracją na szczeblu lokalnym – zarządzanie zamówieniami czy zaopatrzeniem; również zarządzanie finansami na szczeblu lokalnym.

**5. Szef kuchni** - Osoba współodpowiedzialna za weryfikowanie stanu zaopatrzenia; ma możliwość odrzucenia zamówienia do innej restauracji, jeżeli nie ma odpowiednich składników do realizacji zamówienia.

**6. Dostawca** dostarcza zamówienie klientowi. Może również pośredniczyć w płatności, jeśli klient wybrał płatność z góry.
 
**7. Akcjonariusze** Osoba będąca w posiadaniu akcji firmy
 
**8. Właściciel firmy** Osoba będąca posiadaczem pakietu większościowego

## Wymagania Funkcjonalne

### Niezawodność - Odtwarzalność

System powinien mieć zdolność przywrócenia stabilnego działania po krytycznej awarii w czasie poniżej 5 min. Krytyczna awaria jest równoznaczna z brakiem możliwości korzystania z systemem przez użytkowników.
Sposób pomiaru
 
 * Uruchomienie 10 krotnie narzędzia Chaos Monkey.
 * Warunkiem sukcesu jest osiągnięcie w 80% czasów krótszych niż 5 min

### Wydajność - Czas

Aplikacje mobilne powinny uruchamiać się na urządzeniach modelowych Samsung Galaxy S3 (Android 4.1), Samsung Galaxy Tab S (Android 4.1), iPhone 5 (iOS 8), iPad Mini 2 (iOS 8) w czasie poniżej 6s.
Uruchomienia zaczyna się w momencie naciśnięcia ikonki aplikacji do momentu pojawienia się ekranu startowego aplikacji .

 * Średni czas uruchomienia danej aplikacji na danym urządzaniu przy 100 krotnym uruchomieniu powinien wynosić 
 * Aplikacje będą uruchamiać się w czasie poniżej 6s.

### Przenośność - Adaptowalność

Główne moduły aplikacji (backend) będą uruchamiane w kontenerach (konteneryzacja) umożliwiające uruchomienie na systemach: Windows 10, Ubuntu Server 16.04 LTS

 * Uruchomienie na podanych systemach.
 * Moduły będą dawać możliwość uruchomienia w powyższych systemach w postaci kontenerów.

### Przenośność - Zgodność

 Aplikacja front-endowa powinna działać na przeglądarkach internetowych: Safari 11, Chrome 64, Internet Explorer 11 (Windows), Firefox, Edge (Windows).

 * Każda funkcjonalność powinna zostać przetestowana/uruchomiona na podanych przeglądarkach.
 * Aplikacja będzie wspierać podane przeglądarki.

### Użyteczność - Zrozumiałość

   Klient jest w stanie nauczyć się obsługi aplikacji w 20 minut.

 *  Przeprowadzenie spotkania z docelową grupa użytkowników. Podczas spotkania potencjalni użytkownicy będę mieli czas 20 minut na zapoznanie się z systemem. Po upływie 20 minut zostanie przeprowadzony test który będzie dotyczyć głównych funkcjonalność systemu.

 * Potencjalny klient nie ma żadnego problemu w posługiwaniu się podstawowymi funkcjonalnościami po 20 minutach użytkowania.
  
### Łatwość utrzymania - Testowalność

 Aplikacja powinna dawać możliwość łatwego oraz szybkiego sposobu weryfikacji poprawność działania aplikacji po wprowadzeniu do niej modyfikacji aby do osiągnąć pokrycie kodu testami jednostkowymi powinna wynosić powyżej 60% oraz wszystkie główne funkcjonalność powinna zostać pokryte testami end-to-end.
    
 * Wykorzystanie specjalistycznych narzędzi do pomiaru pokrycia kodu.
 * Zautomatyzowana weryfikacja poprawność działania aplikacji.
 
### Ciekawostka
System powinien zostać zintegrowany z systemem płatności PayPal
 
 * Dokonanie z powodzeniem 10 płatność za pomocą PayPal
 * Możliwość dokonywania płatność za pomocą PayPal

