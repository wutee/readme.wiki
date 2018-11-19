Jak wyłączyć zabezpieczenia dotyczące CORS w przeglądarce.

1. Wyłącz przeglądarkę i wszystkie jej istniejące instancje
2. Otwórz lokalizację pliku wykonywalnego przeglądarki (Opera lub Chrome)
3. Otwórz konsolę w danej lokalizacji
4. Wykonaj polecenie: `.\chrome.exe --disable-web-security --user-data-dir=""` (dla Chrome'a)
`.\opera.exe --disable-web-security --user-data-dir=""` (dla Opery)
5. Gotowe
6. Włącz stronę `https://propsy-backend-v0.herokuapp.com/`
7. Zaloguj się jako admin
8. Uruchom przeglądarkę