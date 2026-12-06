# 1. Aplikacja GRYFEXPERT

**[Pobierz najnowszą wersję 0.5.96](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.06-solar-events/GRYFEXPERT-0.5.96-win-x64.zip)**

Wschód i zachód słońca od Dawcy czasu dla całego systemu. GRYFEXPERT 0.5.96; firmware R0808 STM 6, R0806T 42, R0808 40, S0804 41, ETH0606T 40. R0808 STM jako Dawca wysyła Sunrise=D i Sunset=D tylko w chwili wschodu/zachodu, z jedną identyczną kopią po sekundzie. Synchronizacja Time= pozostaje co 10 sekund. [Pełny opis wydania](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.06-solar-events).

## Trzy ostatnie wersje

| Wersja | Data publikacji | Pobieranie | Zmiany |
|---|---|---|---|
| **0.5.96** | 2026-12-06 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.06-solar-events/GRYFEXPERT-0.5.96-win-x64.zip) | Wschód i zachód słońca od Dawcy czasu dla całego systemu. GRYFEXPERT 0.5.96; firmware R0808 STM 6, R0806T 42, R0808 40, S0804 41, ETH0606T 40. R0808 STM jako Dawca wysyła Sunrise=D i Sunset=D tylko w chwili wschodu/zachodu, z jedną identyczną kopią po sekundzie. Synchronizacja Time= pozostaje co 10 sekund. [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.06-solar-events) |
| **0.5.95** | 2026-12-06 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.06-system-time/GRYFEXPERT-0.5.95-win-x64.zip) | Dodanie zegara systemowego: moduł R0808 STM może być Dawcą czasu dla całego systemu. GRYFEXPERT 0.5.95; firmware R0808 STM 5, R0806T 41, R0808 39, S0804 40, ETH0606T 39. R0808 STM wykorzystuje RTC i rozsyła lokalny dzień tygodnia oraz godzinę w ramce Time=liczba co 10 sekund. Uwzględnia skonfigurowaną strefę i europejską zmianę czasu. RTC pozostaje w UTC. [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.06-system-time) |
| **0.5.94** | 2026-12-04 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.04-gryfexpert-0.5.94/GRYFEXPERT-0.5.94-win-x64.zip) | GRYFEXPERT 0.5.94 i Home Assistant 0.3.17 — Flash bezpośrednio w panelu HA oraz konfiguracja i Flash przez most GRYFEXPERT. Panel HA GRYFSMART — Konfiguracja: wybór modułu, pobranie publicznego HEX z kontrolą SHA-256/modelu/MCU/zegara, potwierdzenie administratora, zapis w tle i postęp. Aktualizacja działa także przy wyłączonym zewnętrznym moście TCP. Wybór… [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.04-gryfexpert-0.5.94) |

## Dawca czasu i harmonogramy tygodniowe

GRYFEXPERT 0.5.95: R0808 STM z zegarem RTC może być dawcą czasu dla całego systemu.
Co 10 sekund rozsyła `Time=liczba` — sekundy od poniedziałku 00:00:00.
R0806T, R0808, S0804, ETH0606T i R0808 STM mogą korzystać z czasu dawcy,
odliczać czas lokalnie oraz uruchamiać reguły według godziny i dni tygodnia.
Modele OLD przekazują ramki dalej, bez harmonogramów.
Zielony wpis „Dawca czasu · pon, 10:20:59” w drzewie odświeża się co 10 sekund,
nie przeładowując edytowanego formularza.
[Instrukcja czasu systemowego](../BOOTLOADER/CZAS-SYSTEMOWY-INSTRUKCJA.txt).

## Konfiguracja modułów przez Home Assistant

Integracja GRYFSMART 0.3.17 obsługuje aktualizacje w panelu HA. Połączenie z konfiguratora wymaga GRYFEXPERT 0.5.94 lub nowszego.

### Aktualizacja bezpośrednio w HA

1. Zaktualizuj integrację do 0.3.17 lub nowszej i uruchom HA ponownie. Zaloguj się jako administrator i otwórz **GRYFSMART — Konfiguracja → Aktualizacja Flash modułów**.
2. Wybierz moduł i kliknij **Sprawdź i pobierz firmware**. HA pobierze manifest i właściwy HEX z publicznego wydania GitHub oraz sprawdzi MCU, zegar, SHA-256, rekordy HEX i granicę bootloadera. Wymagany jest dostęp HTTPS do GitHub.
3. Sprawdź model, ID oraz bieżącą i docelową wersję. Kliknij **Aktualizuj Flash** i potwierdź wyłączenie wyjść. Zapewnij ciągłe zasilanie i połączenie.
4. Panel pokaże postęp. Zadanie działa w tle także po opuszczeniu panelu. Zakończenie wymaga CRC całego obrazu, startu aplikacji i ponownego odczytu wersji. Po zakończeniu HA wznowi odczyty stanów.
5. Po przerwaniu lub restarcie HA wybierz ten sam moduł i ponów **Sprawdź i pobierz firmware → Aktualizuj Flash**. Blokada sterowania pozostaje zapisana do pomyślnego zakończenia. Komunikat w panelu wskazuje moduł wymagający odzyskania.

Panel działa samodzielnie w Home Assistant i korzysta z jego istniejącego połączenia RS-232 lub ETH. Sterowanie z GRYFEXPERT i lokalny zapis w HA dzielą tę samą wyłączność i trwałą blokadę. Aktualizacja z panelu HA korzysta z uwierzytelnienia administratora HA. Opcja mostu TCP dla GRYFEXPERT może pozostać wyłączona.

### Połączenie z GRYFEXPERT

1. Udostępnij adapter USB/RS-232 systemowi Home Assistant. W integracji GRYFSMART wybierz RS-232 i stałą ścieżkę `/dev/serial/by-id/...`. Parametry portu to 115200 bit/s, 8N1, bez kontroli przepływu. Most może też używać istniejącego połączenia integracji z ETH0606T lub ETH-Mini-GATE.
2. Otwórz **Ustawienia → Urządzenia i usługi → GRYFSMART → Konfiguruj → GRYFEXPERT — most serwisowy**. Włącz most, wybierz wolny port TCP, domyślnie **4212**, identyfikator, domyślnie **HA-1**, i klucz parowania złożony z 32 znaków hex. Zachowaj wygenerowany losowy klucz. Każda instancja integracji wymaga własnego portu.
3. W GRYFEXPERT wybierz **Home Assistant**. Podaj adres komputera HA, np. `homeassistant.local`, port mostu, identyczny identyfikator oraz klucz. Port 4212 jest oddzielny od portu panelu HA 8123. Jeżeli HA działa w kontenerze, udostępnij również port mostu w konfiguracji sieci kontenera.
4. Wybierz **Połącz**, następnie rozpoznaj moduły i odczytaj konfigurację. Dostępne są konfiguracja reguł, nazwy i zapis konfiguracji. Aby wgrać firmware, wybierz moduł, otwórz **Informacje → Oprogramowanie modułu**, pobierz zweryfikowany HEX z GitHub lub wskaż lokalny plik i wybierz **Aktualizuj soft**. Potwierdź wybrany model i pozycję. Zapis wyłącza wyjścia modułu i wymaga ciągłego zasilania.
5. Zapisz projekt i wybierz **Rozłącz**. HA ponownie otworzy połączenie, sprawdzi tożsamość modułu i odczyta nazwy oraz stany. Po zmianie adresów lub składu sieci wykonaj ponowne wykrywanie w HA.

Podczas sesji tylko GRYFEXPERT korzysta z komunikacji. HA wstrzymuje odpytywanie, a próba sterowania z HA zwraca błąd sesji serwisowej. Takie komendy nie są odkładane do późniejszego wykonania. Encje modułów są tymczasowo niedostępne. Czujnik diagnostyczny **GRYFEXPERT — sesja serwisowa** pokazuje `disabled`, `ready`, `active`, `flashing` lub `recovery_required`. Drugi klient otrzymuje odmowę. Utrata połączenia lub brak heartbeat przez 8 sekund kończy sesję. Po konfiguracji HA przywraca odczyty. Jeżeli rozpoczęto Flash, trwała blokada pozostaje aktywna również po restarcie HA. Połącz ponownie GRYFEXPERT, wybierz ten sam moduł i ponów wgrywanie od początku. Zakończenie wymaga potwierdzenia CRC całego obrazu, startu aplikacji i jej tożsamości. Samo rozłączenie lub restart nie usuwa blokady. Nie zmieniaj kolejności modułów ani ich adresów w trakcie odzyskiwania. Wyładowanie integracji i zatrzymanie HA zamykają sesję oraz serwer mostu.

Flash przez most HA obsługuje **R0806T, R0808 i S0804** z bootloaderem **v11-chain1 lub v13-chain1-jtag-off**, S0804 także **v12-chain1-led-on**, **S0804-OLD** z **v1-s0804-old** oraz **R0806T-OLD** z **v12–v15-old644p**. Pierwsza instalacja bootloadera AVR wymaga ISP/USBasp. Obsługiwane są adapter przy HA i trasowanie do tych modułów przez ETH0606T lub ETH-Mini-GATE. Firmware samych bramek ETH oraz R0808 STM aktualizuj dotychczasową obsługiwaną metodą. Zwykły terminal nie udostępnia operacji Flash. Komendy CHAIN zapisu są dopuszczane wyłącznie w uzgodnionej sesji i dla przypisanego celu.

Most TCP przesyła klucz i komendy bez szyfrowania. Korzystaj z zaufanej sieci lokalnej lub VPN, bez przekierowania portu do Internetu. Zmiana klucza lub wyłączenie mostu w opcjach przeładowuje integrację i kończy dotychczasową sesję.

Aktualizacja istniejącej integracji zachowuje jej identyfikatory encji. Przy zastępowaniu starszego, odrębnego sterownika wykonaj kopię zapasową HA i zaplanuj mapowanie encji, zwłaszcza istniejących `light.*` na wyjścia `switch.*`. Instalacja mostu sama nie migruje pulpitu ani automatyzacji. Testy wykonano na symulatorach komunikacji. Odbiór fizycznego adaptera i modułów wymaga testu instalacyjnego.

## Edytor GRYF BASIC — GRYFEXPERT 0.5.93

Wybierz **R0808 STM → GRYF BASIC**. Edytor koloruje kod podczas pisania: warunki są pogrubione, zmienne niebieskie, funkcje zielone, liczby pomarańczowe, a akcje różowe. Przyciski obok edytora wstawiają IF / ELSE / END, WHILE, REPEAT, WAIT, WAIT UNTIL, LET oraz SetOut, SetShutter, SetLED, StanOut, StanIn i T w miejscu kursora. Przykładowe ID i parametry dostosuj do instalacji.

**Średniki tylko po prostych komendach**, np. `SetOut(8,1,ON);`, `LET jasnosc = 70;` i `WAIT 1;`. Instrukcje `IF (...) THEN`, `ELSE`, `WHILE (...)`, `REPEAT`, `WAIT UNTIL (...)`, `END`, `ENDIF`, `ENDWHILE` i `ENDREPEAT` zapisuj bez średnika.

`StanOut(ID,nr_wyjścia)` odczytuje stan ON lub OFF. `StanIn(ID,nr_wejścia)`: **1 — zwarte, 0 — rozwarte, / — moment zwarcia (0 → 1), \ — moment rozwarcia (1 → 0)**. Symbole zboczy oznaczają pojedynczą zmianę. Przyciski **Zwarcie /** i **Rozwarcie \** wstawiają gotowe warunki, a symbole w warunkach są wyróżnione kolorem. Wcześniej zapisany kod pozostaje niezmieniony; starsze szkice można poprawić ręcznie.

Każdy R0808 STM ma własny kod zapisany w projekcie. **Zapisz projekt** zachowuje go na dysku lub w chmurze; obejmują go także eksport i import JSON. Edytor działa offline, przechowuje niedokończone szkice i mieści do 16 000 znaków na moduł. Starsze projekty otwierają się z pustym edytorem.

**To wydanie zawiera edytor i zapis kodu. Nie kompiluje ani nie wykonuje BASIC w sterowniku.** Wysłanie konfiguracji EEPROM nie wysyła programu BASIC. Aktualizacja HEX nie jest potrzebna do korzystania z edytora.

## Aktualizacja Flash przez RTI — GRYFEXPERT 0.5.91+ / GRYF Driver 2.31+

Użyj istniejącego ekranu **Aktualizacja firmware**. Połączenie jest zapisane w projekcie; odczyt wersji, pobranie najnowszego HEX, kontrola SHA-256, zapis i weryfikacja mają ten sam przebieg dla obsługiwanych połączeń COM, Ethernet ETH i bramki RTI.

1. W Integration Designer wybierz **Driver Utilities → Update Driver**, wskaż bieżący `GRYF.rtidriver`, a następnie prześlij projekt do procesora RTI. Zachowaj dotychczasową instancję i przypisania.
2. Włącz **Konfiguracja przez GRYFEXPERT**, wybierz właściwy COM i 115200 bit/s, 8N1. Port TCP pozostaje domyślnie **4211** i jest edytowalny. GRYFEXPERT łączy się do IP procesora RTI tym samym portem, identyfikatorem i kluczem parowania.
3. W GRYFEXPERT wybierz moduł i **Odczytaj wersję → Sprawdź i pobierz najnowszy wsad → Aktualizuj soft**. Możesz też wskazać lokalny HEX w istniejącej sekcji programatora. Program sprawdza model, MCU, rozmiar i sumy kontrolne przed zapisem.
4. Dla całej linii wybierz **Sprawdź całą sieć i pobierz najnowsze wsady**, a następnie **Aktualizuj wszystkie wymagające aktualizacji**. Moduły aktualizują się pojedynczo, od najdalszej fizycznej pozycji. Pozycja w przewodzie i ID modułu to odrębne wartości, obie w zakresie 1–35.
5. Po zakończeniu odczytaj konfigurację i zapisz projekt. Rozłącz GRYFEXPERT, aby RTI wznowiło sterowanie i synchronizację stanów.

Przez RTI obsługiwane są **R0806T, R0808 i S0804** z bootloaderem **v11-chain1 lub v13-chain1-jtag-off**, a S0804 także **v12-chain1-led-on**. **S0804-OLD** wymaga drivera 2.24+ i bootloadera **v1-s0804-old**. **R0806T-OLD** wymaga GRYFEXPERT 0.5.91+, drivera 2.31+ i bootloadera **v12–v15-old644p**. Pierwsza instalacja bootloadera nadal wymaga ISP/USBasp. Przez RTI nie aktualizuje się ETH0606T ani ETH Mini; dotychczasowe sposoby ich aktualizacji pozostają dostępne.

**Podczas zapisu zapewnij ciągłe zasilanie.** Driver wstrzymuje swoje komendy i odpytywanie. Potwierdzenie CRC całego obrazu, uruchomienie aplikacji i odczyt jej tożsamości są wymagane do zakończenia sesji. Utracone potwierdzenie zapisu strony jest sprawdzane przez odczyt tej strony.

Jeżeli zapis zostanie przerwany, blokada sterowania pozostaje w pamięci trwałej RTI, również po restarcie procesora. Połącz GRYFEXPERT ponownie, wybierz ten sam moduł z projektu i ponów **Aktualizuj soft**. Wgrywanie rozpoczyna się od początku; nie jest to automatyczny powrót do poprzedniej aplikacji. Nie zmieniaj kolejności przewodów ani ID podczas odzyskiwania. Zmienna **Status bramki** pokazuje niedokończoną aktualizację. Nie usuwaj instancji drivera w celu obejścia blokady.

Sprawdzono pełne obrazy Flash w symulatorze z rzeczywistym kodem bramki RTI i klientem TCP, utratę potwierdzeń, przerwę TCP i blokadę po restarcie. Odbiór na fizycznym procesorze RTI i rzeczywistych modułach wymaga osobnego testu instalacyjnego.

## Konfiguracja przez GRYFEXPERT — driver RTI 2.22 / GRYFEXPERT 0.5.76

Połączenie: **GRYFEXPERT → adres IP procesora RTI + port TCP → RS232 → port 0 pierwszego modułu GRYF**. Odpowiedzi wracają tą samą drogą. Moduł ETH nie jest wymagany. RTI działa jako serwer ze stałym adresem IP; GRYFEXPERT inicjuje połączenie jako klient.

### Ustawienia drivera RTI

W Integration Designer zaktualizuj driver do **2.22**. Wybierz **RS-232**, port procesora połączony z GRYF i **115200, 8N1**. W osobnej sekcji **Konfiguracja przez GRYFEXPERT**:

- włącz konfigurację przez GRYFEXPERT;
- ustaw **Port TCP konfiguracji GRYFEXPERT**: domyślnie **4211**, z możliwością zmiany na wolny port w zakresie 1024–65535;
- wpisz identyfikator RTI oraz klucz parowania (32 znaki hex, skopiowany z GRYFEXPERT).

Port służy do konfiguracji i aktualizacji obsługiwanych modułów przez GRYFEXPERT; nie jest portem bramki ETH. W driverze **nie wpisuje się IP komputera**. Stały adres IP lub rezerwację DHCP procesora ustaw w konfiguracji sieci RTI. Zapisz i prześlij projekt do procesora. Wymagany runtime RTI 15+ obsługujący GenericServer. Zmienna **Status bramki** informuje o nasłuchu lub błędzie portu.

### Ustawienia GRYFEXPERT

1. Wybierz **Bramka RTI** obok COM i Ethernet ETH.
2. Wpisz **Adres IP RTI** (np. `192.168.0.15`) oraz **Port TCP RTI**. Domyślnie **4211**, można go edytować. Musi być taki sam jak w driverze.
3. Ustaw identyfikator i klucz parowania zgodne z driverem. Zapisz projekt, aby zachować ustawienia.
4. Kliknij **Połącz**. Program łączy się do RTI — nie uruchamia serwera na komputerze. Następnie rozpoznaj moduły i odczytaj konfigurację jak przy bezpośrednim COM.
5. Po zakończeniu kliknij **Rozłącz**. RTI wraca do normalnej pracy i odczytuje stany modułów. Po zmianie ID lub modeli w GRYFEXPERT dostosuj także konfigurację drivera w Integration Designer.

Most obsługuje konfigurację, nazwy, reguły, wykrywanie modułów i diagnostykę. Od GRYF Driver 2.22 i GRYFEXPERT 0.5.76 obsługuje również aktualizację Flash R0806T/R0808/S0804 opisaną powyżej. Podczas sesji wstrzymane są komendy i odpytywanie tego drivera RTI; moduły nadal wykonują własny program. Drugi klient nie może przejąć aktywnej sesji. Po zwykłej konfiguracji zerwanie połączenia lub brak heartbeat przez ponad 10 s zwalnia most i uruchamia synchronizację. Przy niedokończonym zapisie Flash sterowanie pozostaje zablokowane do skutecznego ponowienia aktualizacji. Odrzucone polecenia RTI nie są odtwarzane. Nie używaj drugiej instancji drivera na tym samym COM.

Zmienne **Status bramki** oraz **Trwa konfiguracja GRYFEXPERT** można umieścić na panelu RTI. Port i klucz są ustawieniami konkretnej instalacji. Używaj mostu w zaufanym LAN; transmisja nie jest szyfrowana i portu nie należy przekierowywać z Internetu.

**Zmiana względem 0.5.51 / 2.13:** kierunek zestawiania połączenia został odwrócony na GRYFEXPERT → RTI. Zaktualizuj obie strony. Stary klucz i numer portu można zachować, ale w projekcie GRYFEXPERT trzeba podać adres RTI i ponownie potwierdzić przypisanie modułów do połączenia. Testy obejmują symulację RTI i rzeczywiste połączenia TCP na komputerze; test instalacyjny na fizycznym RTI pozostaje do wykonania.

## Do czego służy program

**GRYFSMART / GRYFEXPERT** to program Windows do konfiguracji sterowników GRYF: modułów, wejść, wyjść, flag, reguł, czasów, PWM i rolet. Nazwa pliku oraz aplikacji pozostaje GRYFEXPERT.

## Uruchomienie

1. Pobierz ZIP z linku na górze, rozpakuj cały katalog i uruchom GRYFEXPERT. Przed podmianą starszej instalacji zapisz projekt i zamknij program; zachowaj swoje projekty.
2. Wybierz **TCP/IP** i adres bramki ETH0606T lub ETH Mini. Dla aktualnego ETH0606T port 5002 służy konfiguratorowi; port 5000 może obsługiwać integrację. ETH Mini domyślnie używa `192.168.1.201:5002` i jednego klienta.
3. Przy połączeniu **RS-232** wybierz port COM, 115200 bit/s, 8N1, bez kontroli przepływu. Port nie może być otwarty w drugim programie.
4. Odczytaj moduły i ich konfigurację. Nadaj nazwy wejściom, wyjściom, roletom i flagom. Zapisz projekt na komputerze; zapis konfiguracji do modułów jest osobną czynnością.
5. Skonfiguruj funkcje odpowiednie dla modelu i wersji firmware, następnie zapisz ustawienia do modułów.

## Nazwy w RTI

W RTI wyeksportuj konfigurację instancji GRYF do `.driverconfig`. W GRYFEXPERT wybierz eksport nazw RTI w menu **Plik**, wskaż ten plik i zapisz wynik. Zaimportuj wynik do tej samej instancji w Integration Designer. ID i typy modułów w obu projektach muszą się zgadzać. [Dokładna instrukcja](../RTI/INSTRUKCJA.md#jak-przenieść-nazwy-z-gryfexpert-do-rti).

[Protokół i przykłady](../PROTOKOL) · [Najnowsze firmware modułów](../HEX)

Wschód i zachód słońca od Dawcy czasu: GRYFEXPERT 0.5.96 udostępnia wyzwalacze dzienne i tygodniowe również w odbiornikach AVR. STM wysyła dwa identyczne komunikaty zdarzenia w odstępie jednej sekundy, a odbiorniki wykonują akcję jednokrotnie. Lokalizację ustawia się tylko w Dawcy.


[1. Aplikacja GRYFEXPERT](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/GRYFSMART) · [2. GRYFSMART-Programator](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/AKTUALIZATOR) · [3. Driver Home Assistant](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/HOME-ASSISTANT) · [4. Driver RTI](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/RTI) · [5. Instalator Bootloader](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/BOOTLOADER) · [6. Protokół GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/PROTOKOL) · [7. System i moduły GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/SYSTEM)
