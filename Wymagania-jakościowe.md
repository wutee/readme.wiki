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
