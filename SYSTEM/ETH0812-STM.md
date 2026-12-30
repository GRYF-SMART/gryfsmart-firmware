# ETH0812-STM

**Pierwsze uruchomienie** · firmware 3 · bootloader v2-stm32-eth · GRYFEXPERT 0.5.138 · narzędzia 2.0.43

[Pobierz wydanie z GitHub](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.30-udp-eth) · [Mapa sprzętu](#sprzęt)

Moduł łączy lokalny sterownik z bramką Ethernet. Ustaw go jako **ID 1 na początku gałęzi**. Kolejny moduł łączysz przez RS-232 J6 do jego portu 0. R0808-STM, LED0812-STM i ETH0606T mają inne profile oraz inne obrazy pamięci.

## Aktualizacja z wersji 1 lub 2

W GRYFEXPERT 0.5.138 wybierz **Dodaj moduł offline → ETH0812-STM**. Na liście modeli wyszukaj go pod literą E. Zapisane wcześniej projekty i urządzenia zgłaszające dawną nazwę są rozpoznawane automatycznie. Kolejność urządzeń na magistrali i własne nazwy użytkownika pozostają bez zmian.

Przy działającym bootloaderze v1 lub v2 wystarczy aktualizacja aplikacji do wersji 3. Zapytanie o bootloader zwróci odpowiednio `VERSION=1` albo `VERSION=2`. Jeżeli wymieniasz też bootloader v1, wykonaj kopię Flash, zaktualizuj najpierw aplikację do wersji 3 i sprawdź jej działanie. Dopiero potem wgraj bootloader v2 przez SWD. Aplikacja w wersji 1 nie rozpozna nowego bootloadera.

## Uruchomienie nowej płytki

1. Sprawdź zgodność płytki z mapą pinów, oznaczenie STM32F103RET6 oraz rezonatory. Pierwsze próby wykonaj bez obciążenia styków i bez podłączonych napędów.
2. W GRYFEXPERT wybierz **Narzędzia → GRYFSMART-Instalator**, a następnie **ETH0812-STM**. Podłącz ST-LINK do SWD według schematu. Skorzystaj z kopii pełnej Flash przed zapisem. Instalator używa STM32CubeProgrammer. Pierwszy zapis dotyczy pliku `ETH0812-STM-bootloader.hex`.
3. Otwórz **GRYFSMART-Programator**, wskaż **ETH0812-STM** i `ETH0812-STM-firmware.hex`. Wybierz bezpośrednio port J6 (UART4, 115200, 8N1) albo Ethernet. Dla pustej aplikacji łącz się z działającym bootloaderem. Po programowaniu sprawdź CRC, start aplikacji i rozpoznanie modelu oraz wersji.
4. Dodaj moduł do projektu, wybierając **ETH0812-STM** jako pierwszy w gałęzi. W **Online** porównaj WE1–WE8 i WY1–WY12 z płytką. Zweryfikuj kolejno każdy kanał, w tym WY9 na PA4. Po podłączeniu kolejnych sterowników odczytaj listę urządzeń oraz sprawdź kolejność ID.
5. Przy następnych aktualizacjach aplikacji pozostaw istniejący bootloader. Wybierz ten sam profil. Kopia aplikacji STM w Programatorze zaczyna się od 0x08008000. Zachowaj też projekt, programy BASIC i konfigurację sieci. Sama kopia aplikacji ich nie zawiera.

## Sieć

| Funkcja | Ustawienie początkowe |
|---|---|
| Adres statyczny | 192.168.1.200 / 255.255.255.0 |
| Brama i DNS | 192.168.1.1 |
| Integracja | TCP 5000 |
| GRYFEXPERT | TCP 5002 |
| Aktualizacja aplikacji bramki GFN1 | TCP 5001 |
| Wykrywanie i konfiguracja | UDP 5001 |
| Polecenia między gałęziami | UDP 5003 po skonfigurowaniu tras |
| Panel lokalny | HTTP 80 |

MAC jest wyznaczany z UID procesora. Dodając kilka nowych bramek, konfiguruj je pojedynczo, aby uniknąć konfliktu fabrycznego IP. W **Narzędzia → Bramki Ethernet** odczytaj bramkę przez J6, sparuj ją przewodowo i zapisz własny adres. Potwierdź zgodność MAC, adresu i portów w ponownym odczycie. Zmiany adresu i portów przez UDP 5001 wymagają podpisu HMAC. Identyfikacja zwiększa aktywność sieciową przez 10 sekund. Dioda RUN jest podłączona do zasilania.

TCP, panel HTTP i UDP 5003 są przeznaczone do wydzielonej, zaufanej sieci lokalnej. Dostęp do panelu umożliwia przełączanie wyjść i edycję reguł. Polecenia między gałęziami są jawne i bez uwierzytelniania kryptograficznego. Osoba z dostępem do sieci może je odczytać i podrobić. Nie wystawiaj portów publicznie.

## Trasy między gałęziami

Bramka mieści 64 trasy łącznie dla obu kierunków. W GRYFEXPERT do tej gałęzi można przypisać do 32 innych bramek. Zapisz trasę nadawczą w pierwszej bramce i odbiorczą w drugiej. Po obu stronach muszą się zgadzać numer połączenia, ID sterowników, typ operacji, kanał i wartość. Każda bramka przechowuje adres IPv4 drugiej. Numery pozycji w tabelach mogą być różne. Przy pustej tabeli gniazdo UDP 5003 pozostaje zamknięte.

Polecenia `AT+Route` i `AT+GetRoute` działają przez port serwisowy TCP (domyślnie 5002) oraz bezpośrednio przez J6. Bramka przyjmuje wyzwolenie `AT+Link` tylko z J6. Przykładowo sterownik ID 10 może uruchomić połączenie nr 27 poleceniem `AT+Link=1,10,27,38`. Bramka odbiorcza wysyła sterownikowi ID 5 lokalną komendę zapisaną w trasie. Potwierdzenie UDP oznacza przyjęcie polecenia do kolejki RS. Stan wyjścia sprawdź osobnym odczytem.

Sama bramka też może być źródłem lub celem trasy. W regule ETH0812-STM ustaw slot typu 10 z ID 1 i numerem połączenia. Reguła wyzwala transmisję wewnętrznie. Dla celu ID 1 na drugiej bramce ETH0812-STM wybierz operację dla 12 wyjść i kanał WY1–WY12. Przekaźnik można włączyć, wyłączyć lub przełączyć. Nadal obowiązują lokalne blokady impulsów. Polecenie skierowane do własnego wyjścia bramki nie trafia na J6.

Odbiorca oczekuje polecenia przez około 300 ms od zgłoszenia żądania. Gdy zginie potwierdzenie, powtórzona ramka wykonania z tym samym numerem nie przełączy drugi raz wyjścia. Po restarcie bramka używa nowego numeru sesji.

## Funkcje

- 8 wejść z krótkim i długim naciśnięciem oraz oboma zboczami. 12 przekaźników z obsługą poleceń, timerów i lokalnych akcji.
- 16 reguł z czterema slotami, flagi, harmonogramy, zdarzenia słoneczne, dwa termostaty oraz cztery programy GRYF BASIC. Dla WY9–WY12 użyj lokalnych reguł, timerów, BASIC lub Online. Standardowy zdalny slot przekaźnikowy typu 3 ma osiem kanałów.
- T1–T3 obsługują po jednym DS18B20 na każdej magistrali. Firmware steruje podciąganiem BOOST i CHARGE. T4 mierzy temperaturę na płytce. W **Informacjach** wpisz stałą B z dokumentacji faktycznie zamontowanego NTC 10 kΩ. Zakres wynosi od 2000 do 6000 K. Wartość 0 wyłącza pomiar. Odczyty napięcia i temperatury wymagają porównania z pomiarem wzorcowym.
- W **Czas** włącz RTC. Ustaw datę i godzinę lub wpisz adres IPv4 własnego serwera NTP i zapisz. Synchronizacja UTC jest domyślnie wyłączona. Po udanej próbie odbywa się co 6 godzin, a po nieudanej ponawia się po minucie. Strefę i zmianę czasu ustaw w zegarze astronomicznym. W jednej instalacji wybierz jednego dawcę czasu. Odbiorcy zliczają sekundy lokalnie pomiędzy aktualizacjami co 10 sekund.
- Osobno zapisuj ustawienia NTP i NTC w module. Po zapisaniu reguł na dysku wyślij konfigurację do modułu i odczytaj ją kontrolnie.

## Kontrola komunikacji

| Zapytanie | Oczekiwany wynik |
|---|---|
| `AT+Find=0` | `AT+Find=1,3,ETH0812-STM` dla firmware 3 |
| `AT+NetBoot=1` | `NETBOOT=1,VERSION=2,PORT=5001` przy zgodnym bootloaderze |
| `AT+Net=1` | MAC, model, wersja, IP, maska, brama, DNS, porty, numer do parowania i stan sieci |
| `AT+Board=1` | Diagnostyka płytki, ADC, napięcie i NTC |
| `AT+Ntp=1` | Stan OFF, WAIT, OK lub ERROR oraz IPv4 serwera |
| `AT+GetInputs=1` / `AT+GetOut=1` | Stany 8 wejść i 12 wyjść |

Zapytanie NetBoot jedynie sprawdza wersję. Wejście do bootloadera na czas aktualizacji wyłącza sterowanie. Przez J6 pozycja zerowa protokołu CHAIN wskazuje samą bramkę. Przez TCP bramka przekazuje Discovery i CHAIN bez zmiany liczby przeskoków. Pozycja zerowa wskazuje wtedy pierwszy moduł za bramką. Aktualizacja własna przez TCP korzysta z GFN1.

## Kontrola przed oddaniem instalacji

Sprawdzono aplikację i bootloader w emulatorze ARM oraz transmisję z rzeczywistym Programatorem na lokalnym połączeniu TCP. Do potwierdzenia na prototypie pozostają kolejność i polaryzacja wszystkich kanałów, poziomy BOOST i CHARGE, pomiary ADC, stabilność RTC po zaniku zasilania, komunikacja W5500, UART4 i zapis przez ST-LINK. Drivery zewnętrzne RTI i HA nie dostały osobnego profilu ETH0812-STM w tym wydaniu.

## Sprzęt

Moduł ma stały adres **ID 1** i zajmuje pierwszą pozycję w instalacji. Odpowiedź na `AT+Find=1` to `AT+Find=1,3,ETH0812-STM`. Kod aplikacji i bootloadera współdzieli inicjalizację płytki. Przed przełączeniem GPIO na wyjścia firmware zeruje wszystkie 12 linii sterujących przekaźnikami. Po starcie reguły, termostaty i programy BASIC z autostartem mogą je ponownie włączyć.

## Połączenia mikrokontrolera

STM32F103RET6 pracuje z HSE 12 MHz i PLL ×6. Zegar systemowy ma nominalnie 72 MHz, licznik programowy wykonuje krok co 2 ms. W przypadku braku HSE pozostaje HSI 8 MHz. Wtedy odpowiedź `BOARD` zawiera `HSE=0`. RTC korzysta z osobnego rezonatora LSE 32 768 Hz. Firmware wyłącza JTAG, zachowuje SWD i udostępnia PA15, PB3 i PB4 dla urządzeń lokalnych.

| Kanał | Wejście | Wyjście |
|---|---|---|
| 1 | PA15 | PB10 |
| 2 | PA12 | PB11 |
| 3 | PA11 | PB12 |
| 4 | PA8 | PB13 |
| 5 | PC9 | PB14 |
| 6 | PC8 | PB15 |
| 7 | PC7 | PC5 |
| 8 | PC6 | PC4 |
| 9 | — | PA4 |
| 10 | — | PB0 |
| 11 | — | PB1 |
| 12 | — | PB2 |

Wejścia po transoptorach LTV217 są aktywne stanem niskim. Wyjścia do ULN2003 są aktywne stanem wysokim. Numery kanałów na przewodzie zaczynają się od 1. Bit 0 raportowanych masek oznacza kanał 1. `AT+GetInputs=1` zwraca osiem stanów, `AT+GetOut=1` zwraca dwanaście stanów. Stan `O=` dotyczy wysterowania wyjść przez program. Płytka nie odczytuje położenia fizycznych styków.

| Interfejs | Linie | Działanie |
|---|---|---|
| W5500 | PA1 CS, PA2 RESET, PA3 INT, PA5 SCK, PA6 MISO, PA7 MOSI | SPI1, cykliczne odpytywanie, port logiczny 0 |
| J6 | PC10 TX, PC11 RX | RS-232 przez UART4, 115200 8N1, port logiczny 1 |
| J16 | PA9 TX, PA10 RX | Zarezerwowane dla USART1, bez komunikacji w tej wersji |
| SWD | PA13 SWDIO, PA14 SWCLK | Pierwsza instalacja i serwis |
| RUN | Wskaźnik sprzętowy | Nie ma niezależnej linii GPIO do migania z programu |

## Temperatura i zasilanie

| Kanał temperatury | DATA | BOOST | CHARGE |
|---|---|---|---|
| T1 | PB3 | PC12 | PD2 |
| T2 | PB6 | PB5 | PB4 |
| T3 | PB9 | PB8 | PB7 |

Każdy z trzech torów 1-Wire obsługuje jeden DS18B20. Firmware stosuje SKIP ROM i stałe przypisanie do złącza. DATA pracuje jako otwarty dren. Bramka PMOS jest aktywna stanem niskim. BOOST dołącza rezystor 4,7 kΩ, a CHARGE 51 Ω na czas konwersji. Stałe podciąganie wynosi 2,2 kΩ. Mocniejsze podciąganie może zostać włączone dopiero po odczytaniu wysokiego poziomu na zwolnionej magistrali. Czas przewidziany na konwersję wynosi 800 ms. Każdy odczyt obejmuje sprawdzenie CRC czujnika.

T4 mierzy temperaturę na PA0. W obliczeniu przyjęto NTC 10 kΩ przy 25°C od strony 3,3 V i stały rezystor 10 kΩ po stronie masy. Domyślne `NTC_BETA=0` wyłącza przeliczenie na temperaturę. Dopiero po potwierdzeniu parametru B zamontowanego termistora należy podać go przez `AT+BoardNTC=1,B` w zakresie 2000–6000 K. Parametr zapisuje się trwale. Odczyt kontrolny `AT+Board=1` zwraca m.in. `NTC_ADC`, `NTC_VALID`, `NTC_T10` i `NTC_BETA`. Przy `NTC_VALID=0` wartość `-32768` oznacza brak pomiaru. `AT+ReadTemp=1,4,5` zwróci wtedy `RuleERROR=1`.

PC1 mierzy napięcie na linii VDD_PROBE przez dzielnik 10 kΩ / 1 kΩ. Wartość `SUPPLY_MV` przyjmuje napięcie odniesienia 3,3 V. Błąd dzielnika i rzeczywistego napięcia odniesienia wpływa na wynik. Pomiar powtarza się co sekundę. Brak lub nasycenie pomiaru daje `EXT_POWER=0` i `SUPPLY_MV=0` w `BOARD`. Raport `AT+Power=1` pomija niepoprawne napięcie. Wskazanie `BOD=FIXED` opisuje sprzętowe wykrywanie spadku napięcia w STM32F103.

## Automatyka i interfejsy

- Dostępne są 16 reguł z 8 maskami wyzwalania i 12 akcjami lokalnymi, po 4 sloty w każdej regule. Obsługiwane są zbocza, krótkie i długie naciśnięcie, progi temperatury, zegar i zdarzenia astronomiczne.
- `AT+SetOut=1,...` przyjmuje 12 akcji lub starsze 8 akcji, które pozostawiają kanały 9–12 bez zmian. Kody 0, 1, 2 i 3 oznaczają kolejno brak zmiany, włączenie, wyłączenie i przełączenie. Pulse i Timed obejmują kanały 1–12. Lokalnie są przekaźniki. Sloty rolet, PWM, RGBW i CCT kierują komendy do urządzeń zewnętrznych. Klasyczny zdalny slot przekaźnikowy przenosi 6 albo 8 akcji.
- Dwa termostaty obsługują do 4 wyjść każdy. W AUTO utrata ważnego pomiaru wstrzymuje zmianę stanu na podstawie temperatury. Poprzedni stan może pozostać aktywny. Trzeba sprawdzić, czy takie zachowanie jest dopuszczalne w konkretnej instalacji.
- Cztery programy GRYF BASIC mają niezależne stany wykonania i pamięć na maksymalnie 14 000 znaków źródła oraz 32 704 bajty kodu wynikowego na program. Mogą uruchamiać się po starcie lub z reguł. WAIT jednego programu pozostawia pozostałe zadania aktywne.
- RTC przechowuje sekundy UTC. Klient SNTP wymaga włączonego, gotowego RTC i skonfigurowanego adresu serwera IPv4. Dawca czasu wysyła `Time=` co 10 s i dodatkowo po zmianie czasu. Utrzymanie wskazania po odłączeniu zasilania zależy od podtrzymania domeny VBAT.
- `AT+Search=0,1` identyfikuje bramkę. Dla pozycji 2–35 z sieci przesyłane jest `AT+Search=1,n`. Ramki Discovery, ModuleInfo i CHAIN przechodzą z LAN do J6 z niezmienionym HOPS. HOPS 0 po LAN wskazuje pierwszy sterownik za bramką. Na bezpośrednim J6 HOPS 0 oznacza ETH0812-STM.
- J6 obsługuje CHAIN1 i CHAIN2. Samą bramkę można aktualizować po Ethernet przez GFN1. `AT+BootInfo=1` wykrywa sygnaturę bootloadera. `AT+BOOT=1` wygasza przekaźniki i zleca restart po wysłaniu potwierdzenia. Nie używać tej komendy jako odczytu diagnostycznego.
- `AT+FlashCRC=1` zwraca CRC32 obrazu transmisyjnego o długości 0x70000 bajtów. W miejscu programów użytkownika przy obliczaniu CRC podstawiane jest 0xFF. Zgodność potwierdza zgodność zawartości aplikacji z obrazem odniesienia. Test nie diagnozuje mechanicznej sprawności przekaźników ani trwałości komórek Flash.

## Mapa Flash

| Początek | Koniec włącznie | Zastosowanie |
|---|---|---|
| 0x08000000 | 0x08007FFF | Bootloader v2-stm32-eth |
| 0x08008000 | 0x08037FFF | Kod aplikacji, maks. 192 KiB |
| 0x08038000 | 0x08077FFF | 4 programy BASIC, po dwa banki po 32 KiB |
| 0x08078000 | 0x080787FF | Metadane aplikacji |
| 0x08078800 | 0x08078FFF | Pierwszy zapis parametrów sieci |
| 0x08079000 | 0x0807BFFF | Bank 0 emulowanej EEPROM |
| 0x0807C000 | 0x0807EFFF | Bank 1 emulowanej EEPROM |
| 0x0807F000 | 0x0807F7FF | Drugi zapis parametrów sieci |
| 0x0807F800 | 0x0807FFFF | Rezerwa fabryczna |

Wirtualna EEPROM ma 5120 bajtów. Zawiera ustawienia, reguły, harmonogramy, diagnostykę restartów i 27 nazw. Numery nazw to 0 dla modułu, 1–8 dla wejść, 9–20 dla wyjść, 21–22 dla termostatów oraz 23–26 dla temperatur.

Dziennik nazw kończy się pod adresem 0x1029. Od wersji 3 obszar 0x1040–0x12C9 jest zarezerwowany dla 64 rekordów tras po 10 bajtów, dwóch naprzemiennych kopii licznika sesji po 3 bajty i 4 bajtów rezerwy. Rozmiar obrazu i położenie banków pozostają takie jak w wersji 2. Pusta tabela po aktualizacji nie uruchamia UDP 5003. W5500 używa dla tras gniazda 5, niezależnego od HTTP, SNTP, wykrywania i obu usług TCP.

## Weryfikacja

Dwie emulowane bramki obsłużyły polecenie z WE1 pierwszej bramki do WY12 drugiej. Ponowienie po utracie potwierdzenia nie przełączyło wyjścia drugi raz. Symulacja sprawdza też wszystkie kombinacje stanów wejść i wyjść, sesję konfiguracji, trwałość ustawień, komunikaty AT, obsługę przerwań UART4, przekazywanie CHAIN, CRC względem HEX, odpowiedzi czujników, SNTP, RTC i autostart BASIC. Wynik dotyczy działania programu przy symulowanych sygnałach. Na prototypie pozostają do potwierdzenia polaryzacja i kolejność kanałów, przebiegi 1-Wire i prąd CHARGE, odczyt napięcia względem miernika, charakterystyka NTC, start rezonatorów, podtrzymanie RTC oraz komunikacja przez W5500 i J6 pod obciążeniem.

[1. Aplikacja GRYFEXPERT](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/GRYFSMART) · [2. GRYFSMART-Programator](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/AKTUALIZATOR) · [3. Driver Home Assistant](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/HOME-ASSISTANT) · [4. Driver RTI](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/RTI) · [GRYF ETH Driver](https://github.com/GRYF-SMART/gryfsmart-firmware/blob/main/RTI/GRYF-ETH.md) · [5. Instalator Bootloader](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/BOOTLOADER) · [6. Protokół GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/PROTOKOL) · [7. System i moduły GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/SYSTEM)
