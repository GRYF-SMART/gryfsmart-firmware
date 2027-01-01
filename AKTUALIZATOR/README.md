# 2. GRYFSMART-Programator

**[Pobierz najnowszą wersję 2.0.45](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2027.01.01-isp/GRYFSMART-Programator.exe)**

Pakiet zawiera poprawiony Instalator. Funkcje Programatora i wsady modułów pozostają bez zmian. [Pełny opis wydania](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2027.01.01-isp).

## Trzy ostatnie wersje

| Wersja | Data publikacji | Pobieranie | Zmiany |
|---|---|---|---|
| **2.0.45** | 2027-01-01 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2027.01.01-isp/GRYFSMART-Programator.exe) | Pakiet zawiera poprawiony Instalator. Funkcje Programatora i wsady modułów pozostają bez zmian. [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2027.01.01-isp) |
| **2.0.44** | 2027-01-01 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2027.01.01-mac/GRYFSMART-Programator.exe) | Wspólny pakiet z Instalatorem nadającym MAC. Aktualizacja aplikacji zachowuje adres bramki. [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2027.01.01-mac) |
| **2.0.43** | 2026-12-30 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.30-eth0812-stm/GRYFSMART-Programator.exe) | Alfabetyczny wybór modeli i rozpoznawanie ETH0812-STM także pod wcześniejszą nazwą. [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.30-eth0812-stm) |

## GRYFSMART-Programator 2.0.45

W tym wydaniu poprawiono [kontrolę kopii EEPROM w Instalatorze](../BOOTLOADER). Funkcje Programatora i wsady modułów pozostają bez zmian. Aktualizacja aplikacji modułu zachowuje jego adres MAC. W działających ETH0606T ze wspólnym MAC użyj [GRYFEXPERT 0.5.140](../GRYFSMART) przez USB lub RS-232.

## GRYFSMART-Programator 2.0.43 · ETH0812-STM

Wybierz [ETH0812-STM](../SYSTEM/ETH0812-STM.md) i bezpośrednio J6 lub Ethernet. Port serwisowy aplikacji to domyślnie TCP 5002, a transfer bootloadera używa TCP 5001. Kopia aplikacji STM zachowuje adres 0x08008000. BASIC i ustawienia sieci są oddzielne.

## GRYFSMART-Programator 2.0.41

1. Najpierw zaktualizuj GRYFEXPERT, Programator oraz Instalator do aktualnego wydania. Oba narzędzia 2.0.41 są też dostępne w menu Narzędzia. Przed zamknięciem poprzedniej wersji zapisz projekt.
2. Do szybkiego zapisu przez most zainstaluj GRYF Driver 2.38 w projekcie RTI albo integrację Home Assistant 0.3.27. Po zmianie sterownika RTI trzeba wysłać projekt do procesora. GRYF ETH 2.1 to osobny driver dla sterowania przez sieć.
3. Aktualizacja bootloadera jest opcjonalna. Starsze zgodne wersje pozostają obsługiwane. Starsze narzędzia z zamkniętą listą wersji mogą odrzucić nowy bootloader. Przy pierwszej instalacji użyj USBasp dla AVR lub ST-LINK dla STM32.
4. W obu programach wybieraj dokładny model płytki. S0804-OLD-1284 współdzieli bootloader z S0804, lecz aplikacja ma inne mapowanie przekaźników. Dla ETH-Mini-0404T zachowano starsze identyfikatory instalacji.
5. Osiem sterowników RS-232 obsługuje CHAIN2 z powrotem do CHAIN1 przed zapisem. Konfigurator sprawdza trasę oraz odpowiedź Q. Skrót CHAIN1 w Discovery zachowuje zgodność ze starszymi klientami. Po rozpoczęciu zapisu tryb pozostaje stały. Przerwaną aktualizację dokończ na tym samym module. Nie odłączaj zasilania podczas zapisu.
6. ETH0606T od FW 44 i ETH-Mini-0404T przekazują szybki zapis z TCP do kolejnych modułów. W programie Sieć wybierz właściwą bramkę. Dla aktualizacji samej Mini użyj osobnego trybu GFN1 przez RS-232 albo TCP 5001, port roboczy to TCP 5002. ETH0606T zachowuje STK500v2 i GFN1.
7. Zakładka Informacje pokazuje ostatnią potwierdzoną wersję bootloadera i tryb zapisu w bieżącym połączeniu. Brak danych nie wywołuje przełączenia urządzenia do bootloadera.


Dla [ETH-Mini-0404T](../SYSTEM/ETH-Mini-0404T.md) dostępny jest jeden profil. Wybierz **ETH-Mini-0404T → GitHub — najnowszy HEX** albo wskaż pobrany plik [ETH-Mini-0404T-firmware.hex](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/latest/download/ETH-Mini-0404T-firmware.hex) na dysku. Po uruchomieniu moduł odpowiada na `AT+Find=1` ramką `AT+Find=1,12,ETH-Mini-0404T`.

Mini z firmware 21 obsługuje wyszukiwanie przez UDP 5001. **ETH-Mini-0404T z firmware 22** i **ETH0606T z firmware 46** obsługują także identyfikację diodą i autoryzowany zapis IP przez UDP. Wystarczy aktualizacja aplikacji, bootloader pozostaje bez zmian. Zapis przez UDP wymaga indywidualnego MAC oraz parowania przez kabel. W **GRYFEXPERT 0.5.135** wybierz **Narzędzia → Bramki Ethernet**. [Instrukcja konfiguracji](../GRYFSMART#bramki-ethernet) · [Nadawanie MAC w produkcji](../BOOTLOADER#nadawanie-adresu-mac-w-produkcji).

### Aktualizacja sterowników w linii

Przed rozpoczęciem zapisu GRYFEXPERT i Programator sprawdzają bootloader i drogę do modułu. CHAIN2 zmniejsza liczbę potwierdzeń i lokalnie czyści puste obszary aplikacji. Kontrola modelu i CRC całego obrazu pozostaje aktywna. Starsze bootloadery korzystają z CHAIN1. Instalacja nowego bootloadera jest opcjonalna.

Przez TCP z ETH0606T najpierw zaktualizuj aplikację bramki do wersji 44. Starsze wersje bramki i starsze mosty RTI oraz HA zachowują CHAIN1 dla obsługiwanych modeli. Same bramki korzystają z dotychczasowych protokołów. Nowe bootloadery bramek pomijają ponowny zapis identycznych stron w trybie GFN1.

## LED0812-STM

Pierwsza instalacja na PCB LED v1 wymaga **GRYFSMART-Instalatora 2.0.41** oraz ST-LINK/SWD. Wybierz LED0812-STM. Plik [LED0812-STM-bootloader.hex](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/latest/download/LED0812-STM-bootloader.hex) zawiera bootloader v1-stm32-led. R0808-STM ma inny układ wyprowadzeń i osobny bootloader. Przygotuj kopię Flash. Sprawdź sygnały przy resecie bez zasilania sekcji LED.

W drugim kroku użyj **GRYFSMART-Programatora 2.0.41** i portu RS‑232 J5, 115200 8N1. Wybierz [LED0812-STM-firmware.hex](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/latest/download/LED0812-STM-firmware.hex). Aktualizacje przez CHAIN1 zachowują adres i reguły. [Instrukcja oraz ograniczenia płytki v1](../SYSTEM/LED0812-STM.md).

## S0804-OLD-1284

**GRYFEXPERT 0.5.102 i programator 2.0.35** dodają osobny wariant S0804-OLD-1284: ATmega1284P, kwarc 18,432 MHz, stare przypisanie przekaźników PC0/PC1 … PC6/PC7. Ma pełne funkcje S0804, 16 reguł i cztery sloty w każdej. Korzysta z dotychczasowego bootloadera S0804. Odrębny model i kontrola HEX chronią przed pomyleniem z S0804 oraz OLD na ATmega644PA. [Opis wariantu i wgrywanie](../SYSTEM/S0804-OLD-1284.md).

## Aktualizacja aplikacji modułu

**GRYFSMART-Programator** służy do wgrywania najnowszej wersji oprogramowania do pamięci Flash modułów. Program automatycznie pobiera najnowszy firmware z GitHuba lub pozwala ręcznie wybrać plik z komputera.

Przed rozpoczęciem aktualizacji wybierz **typ modułu**, a następnie **wsad oprogramowania (plik Flash/HEX)** przeznaczony dla wybranego modelu. Przy dostępie do internetu, po wybraniu źródła **GitHub — najnowszy HEX**, program automatycznie łączy się z repozytorium i pobiera najnowszy wsad dla tego modułu. Alternatywnie wybierz **Plik z komputera** i wskaż wsad ręcznie.

Jeżeli w module znajduje się tylko bootloader, bez aplikacji, program rozpoznaje bootloader i nie pokazuje wersji firmware aplikacji, ponieważ nie jest ona wgrana. Można wtedy wgrać wsad pobrany z GitHuba lub wybrany z komputera.

1. Pobierz program z linku na górze. Wybierz dokładny model, z uwzględnieniem osobnych wariantów R0806T-OLD i S0804-OLD. Modele OLD mają inne procesory i rozmiary pamięci niż nowsze moduły.
2. Wybierz źródło **GitHub — najnowszy HEX** albo **Plik z komputera**. [Ręczne pobieranie HEX](../HEX).
3. Wybierz port COM dla RS-232/USB. Parametry aktualizacji: 115200, 8N1. Zamknij inne aplikacje zajmujące port.
4. Kliknij **Sprawdź bootloader**. Dopiero po zgodnym rozpoznaniu modelu wybierz **Wgraj aplikację** i zaczekaj na zakończenie weryfikacji.
5. Sprawdź wersję i działanie modułu po ponownym uruchomieniu.

![UWAGA: Podczas konfiguracji i wgrywania oprogramowania nie można odłączać zasilania. Należy zapewnić ciągłe zasilanie przez cały czas operacji.](../docs/assets/uwaga-zasilanie.svg)

### Aktualizacja przez RTI

Od wersji **GRYFSMART-Programator 2.0.33** wybierz **Sieć — RS232 / ETH / RTI**, a następnie **Bramka RTI**. Podaj adres IP procesora RTI, port konfiguracji (domyślnie **4211**, edytowalny), identyfikator oraz klucz parowania zapisane w driverze. Podczas tej sesji rozłącz GRYFEXPERT, aby oba programy nie zajmowały bramki równocześnie.

1. W Integration Designer zaktualizuj istniejącą instancję do **GRYF Driver 2.31** i prześlij projekt do procesora RTI. Sama podmiana pliku na komputerze nie aktualizuje procesora.
2. W programatorze wykryj moduły przez CHAIN1. Wybierz pojedynczy moduł albo aktualizację całej sieci. Dostępny jest najnowszy wsad z GitHuba oraz ręczny plik HEX dla pojedynczego modułu.
3. Program sprawdza model, pozycję w linii, bootloader i obsługę modelu przez driver przed zapisem. Seria jest wykonywana od końca linii. Zakończenie wymaga poprawnego CRC oraz potwierdzenia uruchomienia właściwego modułu.
4. Jeśli połączenie zostanie przerwane, połącz ponownie i dokończ aktualizację tego samego modułu. RTI zachowuje blokadę niedokończonego celu; nie przechodź do następnego urządzenia.

Flash przez GRYF Driver 2.38 obsługuje osiem modeli RS-232. Dostępność CHAIN2 jest sprawdzana przed zapisem.

Alternatywnie te same moduły można aktualizować przez RTI w **GRYFEXPERT 0.5.91 lub nowszym**, korzystając z zapisanego połączenia i zakładki Aktualizacja firmware. Nie trzeba instalować obu programów, jeżeli używasz tylko jednego z nich. Instalator bootloaderów nie wymaga aktualizacji w ramach tego wydania.

### Ethernet i sieć modułów

Dla ETH0606T użyj **ETH przez Ethernet (v12)**. Port aplikacji i port bootloadera to różne usługi: programowanie ETH korzysta z TCP 5001. W oknie **Sieć — RS232 / ETH / RTI** dostępne są wykrywanie CHAIN1 i aktualizacja obsługiwanej linii; wybierz transport i sprawdź wykryte modele przed zapisem.

W **ETH-Mini-0404T** przed wgrywaniem przez Ethernet użyj przycisku RESET i portu **TCP 5001**. Bootloadery v2 i v3 używają adresu IP zapisanego w EEPROM. Przy braku poprawnej konfiguracji oraz ze starszym bootloaderem v1 użyj `192.168.1.201`. Przy pierwszym uruchomieniu podłączaj pojedynczą bramkę. Przez RS-232 funkcja AUTO działa od wersji 2 aplikacji.

Po aktualizacji aplikacja korzysta z **TCP 5002** i udostępnia cztery wyjścia oraz cztery czujniki na ID 1. Aktualizacja HEX aplikacji pozostawia dotychczasową wersję bootloadera.

Jeżeli bootloader nie jest zainstalowany, zacznij od [instrukcji ISP/USBasp](../BOOTLOADER). Wybór niewłaściwego modelu lub brak komunikacji wymaga wyjaśnienia przed zapisem.


[1. Aplikacja GRYFEXPERT](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/GRYFSMART) · [2. GRYFSMART-Programator](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/AKTUALIZATOR) · [3. Driver Home Assistant](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/HOME-ASSISTANT) · [4. Driver RTI](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/RTI) · [GRYF ETH Driver](https://github.com/GRYF-SMART/gryfsmart-firmware/blob/main/RTI/GRYF-ETH.md) · [5. Instalator Bootloader](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/BOOTLOADER) · [6. Protokół GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/PROTOKOL) · [7. System i moduły GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/SYSTEM)
