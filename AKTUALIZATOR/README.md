# 2. GRYFSMART-Programator

**[Pobierz najnowszą wersję 2.0.37](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.21-chain2-0.5.123/GRYFSMART-Programator.exe)**

GRYFEXPERT 0.5.123 — szybsza aktualizacja CHAIN2 i narzędzia serwisowe W menu Narzędzia znajdziesz GRYFSMART-Programator 2.0.37 oraz GRYFSMART-Instalator 2.0.36. Oba programy są osadzone w GRYFEXPERT i otwierają się we własnych oknach Windows. Zawierają te same funkcje co samodzielne wersje. Rozpakuj całą paczkę z folderem programator. Po zamknięciu… [Pełny opis wydania](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.21-chain2-0.5.123).

## Trzy ostatnie wersje

| Wersja | Data publikacji | Pobieranie | Zmiany |
|---|---|---|---|
| **2.0.37** | 2026-12-21 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.21-chain2-0.5.123/GRYFSMART-Programator.exe) | GRYFEXPERT 0.5.123 — szybsza aktualizacja CHAIN2 i narzędzia serwisowe W menu Narzędzia znajdziesz GRYFSMART-Programator 2.0.37 oraz GRYFSMART-Instalator 2.0.36. Oba programy są osadzone w GRYFEXPERT i otwierają się we własnych oknach Windows. Zawierają te same funkcje co samodzielne wersje. Rozpakuj całą paczkę z folderem programator. Po zamknięciu… [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.21-chain2-0.5.123) |
| **2.0.36** | 2026-12-17 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.17-led0812-stm/GRYFSMART-Programator.exe) | GRYFEXPERT 0.5.110 i GRYF LED 0812 STM v1 — 12 kanałów PWM, 16 reguł i 4 SLOT-y GRYFEXPERT rozpoznaje moduł LED w środku łańcucha, obsługuje nadawanie adresu, dodawanie offline i zapis pozycji w projekcie. W układzie R0808 STM → GRYF LED 0812 STM → R0808 STM można przesyłać polecenia w obie strony i zapisywać konfigurację kolejnych sterowników. LED… [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.17-led0812-stm) |
| **2.0.35** | 2026-12-11 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.11-s0804-old-1284/GRYFSMART-Programator.exe) | Dodano S0804 OLD 1284: pełny firmware S0804 42 dla ATmega1284P i kwarcu 18,432 MHz ze starym mapowaniem przekaźników. Roleta 1: PC0/PC1, 2: PC2/PC3, 3: PC4/PC5, 4: PC6/PC7 (zasilanie/kierunek). STOP odcina zasilanie, a zmiana kierunku zachowuje przerwę 300 ms. JTAG wyłączany programowo. GRYFEXPERT 0.5.102 rozpoznaje wariant jako osobny model: 8 wejść, 4… [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.11-s0804-old-1284) |

## GRYFSMART-Programator 2.0.37

Przed rozpoczęciem zapisu GRYFEXPERT i Programator sprawdzają bootloader i drogę do modułu. CHAIN2 zmniejsza liczbę potwierdzeń i lokalnie czyści puste obszary aplikacji. Kontrola modelu i CRC całego obrazu pozostaje aktywna. Starsze bootloadery korzystają z CHAIN1. Instalacja nowego bootloadera jest opcjonalna.

Przez TCP z ETH0606T najpierw zaktualizuj aplikację bramki do wersji 44. Starsze wersje bramki, RTI i HA zachowują CHAIN1 dla obsługiwanych modeli. Same bramki korzystają z dotychczasowych protokołów. Nowe bootloadery bramek pomijają ponowny zapis identycznych stron w trybie GFN1.

## GRYF LED 0812 STM

Pierwsza instalacja na PCB LED v1 wymaga **GRYFSMART-Instalatora 2.0.37** oraz ST-LINK/SWD. Wybierz GRYF LED 0812 STM. Plik [LED0812-STM-bootloader.hex](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/latest/download/LED0812-STM-bootloader.hex) zawiera bootloader v1-stm32-led. R0808 STM ma inny układ wyprowadzeń i osobny bootloader. Przygotuj kopię Flash. Sprawdź sygnały przy resecie bez zasilania sekcji LED.

W drugim kroku użyj **GRYFSMART-Programatora 2.0.37** i portu RS‑232 J5, 115200 8N1. Wybierz [LED0812-STM-firmware.hex](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/latest/download/LED0812-STM-firmware.hex). Aktualizacje przez CHAIN1 zachowują adres i reguły. [Instrukcja oraz ograniczenia płytki v1](../SYSTEM/LED0812-STM.md).

## S0804 OLD 1284

**GRYFEXPERT 0.5.102 i programator 2.0.35** dodają osobny wariant S0804 OLD 1284: ATmega1284P, kwarc 18,432 MHz, stare przypisanie przekaźników PC0/PC1 … PC6/PC7. Ma pełne funkcje S0804, 16 reguł i cztery sloty w każdej. Korzysta z dotychczasowego bootloadera S0804. Odrębny model i kontrola HEX chronią przed pomyleniem z S0804 oraz OLD na ATmega644PA. [Opis wariantu i wgrywanie](../SYSTEM/S0804-OLD-1284.md).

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

Flash przez RTI obsługuje **R0806T, R0808, S0804, S0804-OLD i R0806T-OLD** ze zgodnym bootloaderem CHAIN1. R0806T-OLD wymaga drivera 2.31 i bootloadera **v12–v15-old644p**; aplikacja zajmuje 240 stron (0x0000–0xEFFF), a bootloader pozostaje chroniony od 0xF000. S0804-OLD ma osobny obszar aplikacji kończący się na 0xDFFF. ETH0606T, R0808-STM i ETH Mini GATE nie są obsługiwane w tym trybie aktualizacji.

Alternatywnie te same moduły można aktualizować przez RTI w **GRYFEXPERT 0.5.91 lub nowszym**, korzystając z zapisanego połączenia i zakładki Aktualizacja firmware. Nie trzeba instalować obu programów, jeżeli używasz tylko jednego z nich. Instalator bootloaderów nie wymaga aktualizacji w ramach tego wydania.

### Ethernet i sieć modułów

Dla ETH0606T użyj **ETH przez Ethernet (v12)**. Port aplikacji i port bootloadera to różne usługi: programowanie ETH korzysta z TCP 5001. W oknie **Sieć — RS232 / ETH / RTI** dostępne są wykrywanie CHAIN1 i aktualizacja obsługiwanej linii; wybierz transport i sprawdź wykryte modele przed zapisem.

Dla [ETH Mini GATE](../SYSTEM/ETH-Mini-4T.md) wybierz **GitHub — najnowszy HEX**. Standardowy firmware 9 obsługuje cztery wyjścia i cztery czujniki na ID 1. Wersje GATE 1–8 pełnią wyłącznie funkcję mostu. Archiwalny wariant **ETH-Mini-4T v1** z obsługą wyjść i czujników można przywrócić ręcznie przez **Plik z komputera**.

Mini GATE można aktualizować przez RS-232 lub Ethernet. Bootloader pozostaje bez zmian i używa `192.168.1.201:5001`. Przez Ethernet uruchom go przyciskiem RESET. AUTO przez RS-232 działa od aplikacji GATE v2. Po aktualizacji aplikacja korzysta z portu TCP 5002.

Jeżeli bootloader nie jest zainstalowany, zacznij od [instrukcji ISP/USBasp](../BOOTLOADER). Wybór niewłaściwego modelu lub brak komunikacji wymaga wyjaśnienia przed zapisem.


[1. Aplikacja GRYFEXPERT](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/GRYFSMART) · [2. GRYFSMART-Programator](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/AKTUALIZATOR) · [3. Driver Home Assistant](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/HOME-ASSISTANT) · [4. Driver RTI](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/RTI) · [5. Instalator Bootloader](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/BOOTLOADER) · [6. Protokół GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/PROTOKOL) · [7. System i moduły GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/SYSTEM)
