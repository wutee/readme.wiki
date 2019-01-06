## Wykonane na:
* Linux Mint 19
* Android Studio 3.2.1
* Java 10.0.2

## Instrukcja:
1. Wywołaj
```
ionic cordova build android
```
_(przypuszczalnie zakończy się błędem związanym ze zmienną środowiskową `JAVA_HOME`, zignoruj to)_

2. Uruchom Android Studio
3. Zaimportuj projekt z
```
propsy-mobile-client/platforms/android
```
4. Zainstaluj brakujące zależności itp.

_(prawdopodobnie pojawią się błędy związane z minimalną wersją SDK, zignoruj to)_

5. Stwórz konfigurację do uruchamiania:
* `Defaults` -> `Android App`
* Module: `app`
6. Uruchom aplikację
## Informacje dodatkowe
* Polecenie
```
ionic cordova build android
```
kończy się u mnie z błędami:
```
(...)
You have been opted out of telemetry. To change this, run: cordova telemetry on.
Android Studio project detected
Failed to find 'JAVA_HOME' environment variable. Try setting it manually.
[ERROR] An error occurred while running subprocess cordova.
        
        cordova build android exited with exit code 1.
```
Uruchomienie z opcją `--verbose` da nam informację, że mimo wszystko Androidowy projekt został pomyślnie utworzony:
```
(...)
Prepared android project successfully
(...)
```
Próbowałem kulturalnie zakończyć pełen proces tworzenia deployowania wersji na Androida: manualnie ustawiałem wymagane zmienne środowiskowe
```
export JAVA_HOME=/usr/lib/jvm/jdk1.8.0_191
export PATH=$PATH:$JAVA_HOME/bin

export ANDROID_HOME=/home/radek/Android
export PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
```
ale wszystko wywalało się na nie znalezieniu poprawnej instalacji Javy 1.8 (którą, oczywiście, mam i do której ustawiłem zmienną środowiskową).