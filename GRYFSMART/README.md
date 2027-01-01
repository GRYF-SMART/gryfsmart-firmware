# 1. Aplikacja GRYFEXPERT

**[Pobierz najnowszą wersję 0.5.141](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2027.01.01-gryfexpert-0.5.141/GRYFEXPERT-0.5.141-win-x64.zip)**

Wybierz cel w regule. Po potwierdzeniu wysyłki GRYFEXPERT uzupełni i sprawdzi powiązania UDP w obu bramkach. [Pełny opis wydania](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2027.01.01-gryfexpert-0.5.141).

## Trzy ostatnie wersje

| Wersja | Data publikacji | Pobieranie | Zmiany |
|---|---|---|---|
| **0.5.141** | 2027-01-01 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2027.01.01-gryfexpert-0.5.141/GRYFEXPERT-0.5.141-win-x64.zip) | Wybierz cel w regule. Po potwierdzeniu wysyłki GRYFEXPERT uzupełni i sprawdzi powiązania UDP w obu bramkach. [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2027.01.01-gryfexpert-0.5.141) |
| **0.5.140** | 2027-01-01 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2027.01.01-isp/GRYFEXPERT-0.5.140-win-x64.zip) | W menu Narzędzia znajdziesz Instalator 2.0.45 z poprawioną kontrolą kopii EEPROM bramek AVR. [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2027.01.01-isp) |
| **0.5.139** | 2027-01-01 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2027.01.01-mac/GRYFEXPERT-0.5.139-win-x64.zip) | Informacje → Sieć z datą nadania MAC i odczytem ustawień. Naprawa wspólnego MAC w ETH0606T przez kabel. [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2027.01.01-mac) |

## GRYFEXPERT 0.5.141 · Powiązania UDP z poziomu reguły

W regule wybierz **Inne moduły → Między gałęziami**, ustaw gałąź, sterownik, działanie i kanał. Kliknij **Dodaj do reguły** i sprawdź cel w podsumowaniu. Połącz się przez TCP z bramką nadawczą i wybierz **Podgląd i wyślij**. Po potwierdzeniu GRYFEXPERT odczyta tabele, uzupełni brakujące wpisy u odbiorców i nadawcy, sprawdzi odczyt zwrotny i wyśle regułę.

Obie bramki muszą być dostępne przez TCP. Zgodne wpisy można wykorzystywać w kolejnych regułach tego samego sterownika. Konflikt numeru lub brak miejsca zatrzyma wysyłkę. Po przerwaniu operacji dodane wpisy pozostają w bramkach. Przy ponowieniu program sprawdza ich stan. ETH0606T nadal wymaga firmware od 47.

## GRYFEXPERT 0.5.140 · Kontrola kopii EEPROM

Wybierz **Narzędzia → GRYFSMART-Instalator**, aby uruchomić [Instalator 2.0.45](../BOOTLOADER). Dla ETH0606T i ETH-Mini-0404T oba odczyty EEPROM odbywają się teraz w jednej sesji ISP. Jeśli moduł już działa, sama aktualizacja GRYFEXPERT nie wymaga ponownej instalacji bootloadera ani wgrywania firmware.

## GRYFEXPERT 0.5.139 · Konflikt MAC w ETH0606T

Wybierz bramkę ID 1 i otwórz **Informacje → Sieć**. W sekcji widać adres MAC, IP i port serwisowy. Przycisk **Odśwież dane** odczytuje je przez bezpośrednie połączenie TCP/IP lub COM. Dane z powiązania w projekcie są oznaczone oddzielnie. Odświeżenie nie zmienia ustawień sieci.

**Czas nadania MAC** dla nowych adresów ETH0606T i ETH-Mini-0404T jest wyświetlany w czasie polskim, z sekundami i zmianą czasu letniego. Wskaż wartość, aby odczytać UTC. **Ostatni odczyt sieci** pokazuje czas odświeżenia w tej sesji. Zmiana IP lub aktualizacja firmware nie zmienia daty zakodowanej w MAC. Starsze adresy i ETH0812-STM nie udostępniają daty w tym formacie.

Gdy dwie bramki ETH0606T zgłaszają `02:47:52:06:06:01`, zmiana IP nie usuwa konfliktu. W GRYFEXPERT 0.5.139 podłącz bezpośrednio jedną bramkę przez USB lub RS-232. Odłącz dalszą linię szeregową. Wybierz **Narzędzia → Bramki Ethernet → RS-232 / USB → Odczytaj bramkę**. Sprawdź port COM i adres IP, wybierz **Nadaj indywidualny MAC** i potwierdź. Po kontroli zapisu powtórz czynność dla drugiej bramki, a następnie ponów wyszukiwanie UDP. Każda bramka potrzebuje też własnego IP.

Program zachowuje IP i porty. Jeżeli nie otrzymasz potwierdzenia, odczytaj ponownie ustawienia przez kabel. Wykrywanie UDP nie zmienia MAC. Przy już nadanym indywidualnym adresie przycisk nadawania jest niedostępny. Jeśli w routerze masz rezerwację adresu dla starego MAC, sprawdź jej przypisanie.

[Format MAC i rejestr stanowisk](../BOOTLOADER#nadawanie-adresu-mac-w-produkcji).

## GRYFEXPERT 0.5.138 · Sterowanie między gałęziami

Przycisk sterownika ID 10 w jednej gałęzi może włączyć WY1 sterownika ID 5 w drugiej. Po konfiguracji obie bramki wymieniają akcje przez UDP 5003 bez udziału komputera. [Przykład i wymagane wersje](../PROTOKOL#powiązania-między-gałęziami-przez-udp-5003).

1. Zapisz kopię projektu, zaktualizuj aplikacje bramek i sterowników oraz rozpoznaj je w odpowiednich gałęziach. Ustaw różne stałe adresy IPv4.
2. W regule źródła wybierz **Inne moduły → Między gałęziami**, następnie gałąź, urządzenie docelowe i akcję. Przy Mini po dowolnej stronie program ogranicza akcje do włączenia lub wyłączenia wyjścia.
3. Zapisz projekt. Od wersji 0.5.141 użyj **Podgląd i wyślij** w gałęzi źródłowej. Sprawdź działanie przycisku.
4. Starsze wersje wymagają ręcznego zapisu najpierw u odbiorcy, następnie u nadawcy. **Narzędzia → Powiązania UDP** pozwalają nadal porównać obie tabele. Ręczny zapis może usunąć wpisy spoza projektu.

Transmisja jest jawna. Używaj zaufanej, wydzielonej sieci. ETH0606T od firmware 47 działa bez serwera HTTP. Program zachowuje wcześniejsze ustawienia i obsługę starszych bramek.

## GRYFEXPERT 0.5.137 · ETH0812-STM

Lista modeli w oknie **Dodaj moduł offline** ma kolejność alfabetyczną. Wybierz [ETH0812-STM](../SYSTEM/ETH0812-STM.md) na początku gałęzi z ID 1. Program obsługuje 8 wejść, 12 wyjść, 16 reguł po 4 sloty i 4 programy BASIC. W zakładce **Czas** włącz RTC i opcjonalnie synchronizację NTP.

## GRYFEXPERT 0.5.135 — bramki Ethernet i gałęzie instalacji

1. Najpierw zaktualizuj GRYFEXPERT, Programator oraz Instalator do aktualnego wydania. Oba narzędzia 2.0.41 są też dostępne w menu Narzędzia. Przed zamknięciem poprzedniej wersji zapisz projekt.
2. Do szybkiego zapisu przez most zainstaluj GRYF Driver 2.38 w projekcie RTI albo integrację Home Assistant 0.3.27. Po zmianie sterownika RTI trzeba wysłać projekt do procesora. GRYF ETH 2.1 to osobny driver dla sterowania przez sieć.
3. Aktualizacja bootloadera jest opcjonalna. Starsze zgodne wersje pozostają obsługiwane. Starsze narzędzia z zamkniętą listą wersji mogą odrzucić nowy bootloader. Przy pierwszej instalacji użyj USBasp dla AVR lub ST-LINK dla STM32.
4. W obu programach wybieraj dokładny model płytki. S0804-OLD-1284 współdzieli bootloader z S0804, lecz aplikacja ma inne mapowanie przekaźników. Dla ETH-Mini-0404T zachowano starsze identyfikatory instalacji.
5. Osiem sterowników RS-232 obsługuje CHAIN2 z powrotem do CHAIN1 przed zapisem. Konfigurator sprawdza trasę oraz odpowiedź Q. Skrót CHAIN1 w Discovery zachowuje zgodność ze starszymi klientami. Po rozpoczęciu zapisu tryb pozostaje stały. Przerwaną aktualizację dokończ na tym samym module. Nie odłączaj zasilania podczas zapisu.
6. ETH0606T od FW 44 i ETH-Mini-0404T przekazują szybki zapis z TCP do kolejnych modułów. W programie Sieć wybierz właściwą bramkę. Dla aktualizacji samej Mini użyj osobnego trybu GFN1 przez RS-232 albo TCP 5001, port roboczy to TCP 5002. ETH0606T zachowuje STK500v2 i GFN1.
7. Zakładka Informacje pokazuje ostatnią potwierdzoną wersję bootloadera i tryb zapisu w bieżącym połączeniu. Brak danych nie wywołuje przełączenia urządzenia do bootloadera.


Jeden projekt może zawierać wiele gałęzi. Każda ma własne połączenie oraz niezależną numerację ID od 1 do 35. Nazwa projektu, notatki i grupy pomieszczeń są wspólne.

1. W drzewie instalacji wybierz „Skonfiguruj gałąź”. Dla linii RS-232 za procesorem wybierz RTI i podaj parametry bramki. Dla kabla z komputera wybierz port COM.
2. Użyj „Dodaj gałąź” dla każdego osobnego połączenia. Wybierz ETH-Mini-0404T lub ETH0606T i wpisz adres IP oraz port konfiguracji bramki. Bramka otrzyma ID 1 w projekcie. Kolejne sterowniki dodawaj od ID 2.
3. Kliknij gałąź lub moduł w drzewie. Sprawdź nazwę przy polu połączenia i wybierz „Połącz”. Możesz też dodawać moduły offline. Przejście z podłączonej linii na inną zapisaną gałąź zamyka poprzednią sesję i próbuje połączyć się z wybraną linią. Nową gałąź podłączasz ręcznie.
4. Skan, odczyt, podgląd AT, eksport nazw dla RTI, reguły, zapis EEPROM i aktualizacja firmware dotyczą aktywnej gałęzi. Wybór gałęzi jest wspólny dla otwartych kart tego programu. W trakcie zapisu poczekaj na zakończenie operacji.
5. „Zapisz projekt” i eksport JSON obejmują całe drzewo. Starszy projekt otwiera się jako jedna gałąź. Po dodaniu lub nazwaniu gałęzi zapisz kopię w formacie 2 i używaj GRYFEXPERT od 0.5.131. Jeżeli serwer Cloud nie obsługuje tego formatu, zapisz projekt na dysku.

Przykładowy projekt **Dom**

```text
  RTI / RS-232       · 1 R0806T, 2 S0804
  ETH-Mini-0404T     · 1 ETH-Mini-0404T, 2 R0806T, 3 R0808-STM
  ETH0606T           · 1 ETH0606T, 2 LED 0812 STM
```

### ETH-Mini-0404T

W oknie **Dodaj moduł offline** wybierz **ETH-Mini-0404T**. Bramka ma stałe **ID 1**. Kolejne sterowniki w tej linii otrzymują **ID 2–35**. W ustawieniach połączenia TCP/IP podaj adres IP wybranej bramki oraz port **5002**. Dodanie urządzenia do projektu nie zmienia konfiguracji sprzętowej.

Na płytce 328_v10 [ETH-Mini-0404T](../SYSTEM/ETH-Mini-0404T.md) obsługuje cztery wyjścia i cztery czujniki DS18B20. Otwórz **Wyjścia i temperatury** dla ID 1, aby sprawdzić stany i pomiary. Nazwy i grupy są zapisywane w projekcie. Od firmware 20 bramka zgłasza się jako `ETH-Mini-0404T`. Wersja 9 używa wcześniejszego identyfikatora. Wersje 1–8 działają jako most bez lokalnego sterowania.

Przed skanem zapisz projekt. Użyj **Rozpoznaj moduły tylko**, aby sprawdzić adresy. Jeśli wcześniej pierwszy sterownik za bramką miał ID 1, zaplanuj zmianę adresów i popraw odwołania w regułach oraz RTI. Funkcja **Rozpoznaj moduły i nadaj ID** zapisuje kolejne ID w urządzeniach za bramką. ETH-Mini-0404T przyjmuje jednego klienta TCP. Przed serwisem zwolnij połączenie z RTI lub Home Assistant. Po serwisie rozłącz GRYFEXPERT.

### Bramki Ethernet

Wybierz **Narzędzia → Bramki Ethernet**. Zapisz projekt i rozłącz główne połączenie. Do identyfikacji diodą i zapisu IP przez UDP użyj **ETH-Mini-0404T z firmware 22** lub **ETH0606T z firmware 46** z indywidualnym, stałym MAC. W Mini z firmware 21 przez UDP działa tylko wyszukiwanie.

#### Wykrywanie i identyfikacja

1. W zakładce **Wyszukiwanie UDP** wybierz kartę sieciową podłączoną do instalacji i kliknij **Wykryj bramki**. Program wykrywa także urządzenia z innej podsieci IPv4, jeśli w tym samym segmencie sieci działa rozgłaszanie na UDP 5001. Wyszukiwanie pozostawia projekt i urządzenia bez zmian.
2. Wybierz bramkę według MAC. Kliknij **Identyfikuj · 10 s**. Na wybranej bramce miga dioda, a stany przekaźników pozostają bez zmian. Do identyfikacji nie potrzebujesz klucza.
3. Jeżeli kilka bramek zgłasza to samo IP, nadaj im różne adresy przed połączeniem TCP. Przy jednakowych MAC podłączaj urządzenia pojedynczo. Dwa urządzenia z tym samym MAC i IP mogą wyglądać jak jedna bramka.

#### Ustawienie IP i parowanie

- **Przez przewód** podłącz jedną bramkę bezpośrednio do komputera. Dla Mini użyj XS2 i ustaw SW1 na RS-UART. Dla ETH0606T użyj USB lub PORT 1 po odłączeniu dalszej linii. Wybierz **RS-232 / USB**, wskaż COM i kliknij **Odczytaj bramkę** (115200 bit/s, 8N1). Przez przewód można ustawić IP bez klucza, również bez stałego MAC.
- **Przed pierwszym zapisem przez UDP** wybierz **Sparuj przez kabel**. GRYFEXPERT wygeneruje klucz. Kliknij **Kopiuj klucz** i zachowaj go w menedżerze haseł razem z MAC bramki. Klucz nie trafia do projektu. Po zamknięciu okna lub zmianie bramki wpisz go ponownie w polu **Klucz UDP**. Jeśli go utracisz, ponów parowanie przez kabel. Nowy klucz zastąpi poprzedni.
- **Przez UDP** wróć do zakładki **Wyszukiwanie UDP**, wykryj bramki i wybierz właściwy MAC. Brak indywidualnego MAC wyklucza parowanie i zapis przez UDP. Dotyczy to Mini z `FACTORY=0` i ETH0606T ze wspólnym MAC `02:47:52:06:06:01`. [Nadawanie MAC w produkcji](../BOOTLOADER#nadawanie-adresu-mac-w-produkcji).

W obu zakładkach wybierz **Konfiguruj IP**, wpisz wolny adres, maskę, bramę i DNS. Kliknij **Zapisz IP i sprawdź**. Zmiana IP przerywa bieżące połączenia TCP. Program potwierdza wynik ponownym odczytem. Jeśli nie uzyskasz potwierdzenia, wykryj bramkę ponownie lub odczytaj ją przez kabel. W ETH0606T porty TCP zapisujesz osobno przyciskiem **Zapisz porty i sprawdź**.

#### Test połączenia i dodanie gałęzi

Przywróć połączenie bramki z linią i podłącz Ethernet. Przed testem zwolnij połączenie RTI lub HA z Mini, która obsługuje jednego klienta TCP. Kliknij **Test połączenia** i sprawdź cztery kontrolki.

| Kontrolka | Co potwierdza |
|---|---|
| Zapisano w EEPROM | Parametry sieci są zapisane w pamięci bramki (`SAVED`). |
| Zastosowano adres IP | Układ Ethernet przyjął parametry IP (`IP_OK`). |
| Podłączono przewód Ethernet | Aktywne łącze fizyczne (`LINK`). |
| Potwierdzono komunikację TCP | Na zapytanie `AT+Find=0` na porcie konfiguracji odpowiedział oczekiwany model z ID 1. |

Kliknij **Dodaj do projektu / aktualizuj gałąź** i potwierdź operację. Dla nowej bramki powstaje osobna gałąź z ID 1. Przy znanym stałym MAC program aktualizuje połączenie i zachowuje moduły, nazwy, pomieszczenia oraz reguły. Bez stałego MAC program zapisze IP i port. Po zmianie adresu wskaż gałąź ręcznie. Dodanie gałęzi nie uruchamia skanowania linii ani nadawania ID. Zapisz projekt, a po zmianie adresu uaktualnij go również w RTI lub Home Assistant.

W menu **Narzędzia** znajdziesz też **GRYFSMART-Programator i GRYFSMART-Instalator 2.0.41**. Mini używa TCP 5002 w aplikacji i TCP 5001 w bootloaderze. [Instrukcja uruchomienia Mini](../SYSTEM/ETH-Mini-0404T.md).

## GRYFEXPERT 0.5.128 — wykrywanie spadku napięcia i diagnostyka Flash

Diagnostyka zasilania i pamięci Flash

Po wykryciu problemu kliknij trójkąt ostrzegawczy w drzewie modułów. Otworzy zakładkę „Informacje” wybranego modułu. Wyniki pozostają widoczne po przełączeniu zakładki w tym samym połączeniu. Po usunięciu przyczyny ponów odpowiedni test. Kontrolę CRC uruchamiasz ręcznie.

W zakładce „Informacje” kliknij „Sprawdź wykrywanie spadku napięcia zasilania”. Zielony napis BOD pokazuje aktywny próg resetu procesora AVR. Przy wyłączonym BOD zobaczysz instrukcję i przycisk „Otwórz Instalator”. STM32 ma stały próg resetu. R0808-STM pokazuje też napięcie na wejściu płytki.

„Sprawdź Flash” porównuje CRC32 aplikacji z HEX-em tego samego modelu i wydania. „Brak wzorca” oznacza, że porównanie wymaga zgodnego pliku i sprawdzonej sumy SHA-256. Wynik nie obejmuje danych użytkownika, programu BASIC ani bootloadera.

Niezgodność może wynikać z innego wsadu. Po sprawdzeniu wersji, zasilania i kopii konfiguracji można zlecić ponowny zapis przy bezpośrednim połączeniu COM lub Ethernet. GRYFEXPERT powtarza kontrolę przed zapisem i po restarcie. Operacja wymaga potwierdzenia i może wyłączyć wyjścia. Dla ETH-Mini-0404T użyj GRYFSMART-Programatora. Jeśli błąd wróci, sprawdź pamięć programatorem sprzętowym.

Przed serwisem zapisz projekt, zatrzymaj urządzenia i sprawdź zasilanie procesora AVR (5 V). USBasp resetuje moduł. Użyj jednego źródła zasilania. Podłącz USBasp do złącza ISP modułu. Dla ETH-Mini-0404T wyłącz zasilanie z USBasp i użyj złącza XS1. Wybierz „Otwórz Instalator” lub Narzędzia → GRYFSMART-Instalator, a następnie profil modułu.

Na płytkach AVR z procesorem zasilanym napięciem 5 V pełna instalacja ustawia BOD na typowo 4,3 V i weryfikuje odczyt przed zapisem bootloadera. Kasuje aplikację. W działającym module wybierz „Tylko BOD 4,3 V”, aby przez USBasp ustawić sam próg bez kasowania Flash i EEPROM. Dla S0804-OLD-1284 wybierz S0804. Gdy układ jest zablokowany, tryb „Tylko BOD” zatrzyma się bez kasowania. Aktualizacja HEX przez RS-232 lub Ethernet nie ustawia fuse bitów.

R0808-STM i LED0812-STM mają stały sprzętowy próg resetu. Instalator sprawdza przed zapisem napięcie referencyjne ST-LINK. Dla tych płytek 3,3 V przyjęto zakres serwisowy 3,0–3,6 V. Odczyt spoza zakresu, uszkodzony lub sprzeczny blokuje zapis. Przy braku odczytu potwierdź własny pomiar albo anuluj. Kontrola dotyczy chwili instalacji. Program nie zmienia Option Bytes.

## GRYFEXPERT 0.5.125 — sterowanie roletami na żywo

W zakładce **Rolety** i w edytorze **Reguły → Akcje** przy każdej rolecie R1–R4 znajdziesz **Otwórz**, **Stop** i **Zamknij**. Przyciski **Na żywo** sterują od razu wskazaną roletą w module lokalnym lub docelowym. Przed kliknięciem sprawdź ID modułu i numer rolety. Ręczne sterowanie nie zmienia zapisanej reguły.

Zielone podświetlenie wskazuje kierunek ruchu zgłoszony przez moduł. **Postój** oznacza zatrzymanie w dowolnym położeniu. Przy **OFFLINE** sterowanie jest zablokowane. Jeśli po prawidłowym odczycie zabraknie kolejnego potwierdzenia, przy zachowanym połączeniu pozostaje dostępny **Stop**. Wyłączenie reguły blokuje wszystkie przyciski w jej edytorze.

## GRYFEXPERT 0.5.124 — przełączanie wyjść w edytorze reguł

Wybierz numer reguły i włącz ją przełącznikiem obok nazwy. Wyłączenie reguły zachowuje ustawienia, wyszarza pola i blokuje edycję, zerowanie oraz sterowanie z tej reguły. Możesz nadal wybrać inną regułę lub ponownie włączyć bieżącą.

W **Reguły → Akcje** przy każdym przekaźniku znajdziesz przycisk **Na żywo**. Działa w widokach **W tym module** i **Inne moduły**. Zielony **ON** oznacza wyjście włączone, szary **OFF** oznacza wyjście wyłączone. Sprawdź ID modułu i numer WY przed kliknięciem. Przycisk przełącza fizyczne wyjście od razu, a program ponownie odczytuje jego stan. **OFFLINE** oznacza brak potwierdzonego odczytu i blokuje sterowanie.

Wybór **Włącz**, **Wyłącz** lub **Przełącz** w części **Akcja reguły** nadal służy do ustawienia działania reguły w projekcie. Ręczne przełączanie wyjść nie zmienia tych ustawień.

## GRYFEXPERT 0.5.123 — szybsza aktualizacja CHAIN2 i narzędzia serwisowe

Programator i Instalator są osadzone w GRYFEXPERT i otwierają się we własnych oknach Windows. Zawierają te same funkcje co samodzielne wersje. Rozpakuj całą paczkę z folderem programator. Po zamknięciu narzędzia połącz się ponownie.

Przed rozpoczęciem zapisu GRYFEXPERT i Programator sprawdzają bootloader i drogę do modułu. CHAIN2 zmniejsza liczbę potwierdzeń i lokalnie czyści puste obszary aplikacji. Kontrola modelu i CRC całego obrazu pozostaje aktywna. Starsze bootloadery korzystają z CHAIN1. Instalacja nowego bootloadera jest opcjonalna.

## GRYFEXPERT 0.5.122 — Ikony w menu Narzędzia

W menu **Narzędzia** termometr prowadzi do czujników temperatury, a lupa do wyszukiwania sterowników RTI. Wybierz **Bramki Ethernet**, aby skonfigurować ETH0606T lub ETH-Mini-0404T.

## GRYFEXPERT 0.5.121 — Spójne ikony w menu Plik

Wszystkie pozycje menu **Plik** mają teraz dopasowane ikony w jasnym i ciemnym motywie. Kliknięcie wiersza **Importuj projekt JSON** otwiera okno wyboru pliku.

## GRYFEXPERT 0.5.120 — Termostaty w jednym wierszu

W zakładce Termostaty każdy regulator ma osobny wiersz z nazwą, pomieszczeniem, trybem, funkcją, źródłem temperatury, czujnikiem, nastawą, histerezą i pomiarem. Przycisk + w kolumnie Wyjścia dodaje przypisanie pod danym regulatorem. Na węższych ekranach pola układają się w kilku wierszach.

Objaśnienia trybów OFF, ON i AUTO znajdziesz pod ikoną „i”. Do zapisu projektu służy główny przycisk „Zapisz projekt”. Odczyt regulatorów oraz odczyt i zapis nazw w EEPROM pozostają w zakładce Termostaty.

## GRYFEXPERT 0.5.119 — Czujniki temperatury i kanały PWM w wierszach

W Narzędzia → Czujniki temperatury każdy wiersz pokazuje moduł, czujnik, nazwę, temperaturę, stan i czas pomiaru. Przycisk „Odczytaj” dotyczy jednego czujnika. Pod ikoną „i” przy stanie znajdziesz szczegóły zapytania i informacje o obsłudze odczytu.

W LED0812-STM każdy kanał PWM ma własny wiersz w zakładkach Reguły, Kanały PWM i Online. Oznaczenia PWM 1–12, sekcja i numer CH ułatwiają identyfikację. W regułach ustawiasz akcję, poziom i rampę. W Online przycisk „Wykonaj” steruje od razu wybranym kanałem.

## GRYFEXPERT 0.5.118 — sterowanie LED0812-STM ze SLOT-ów

Wybierz w module źródłowym **Reguły → Inne moduły**, a następnie docelowy **LED0812-STM**. Możesz wybrać ten sam LED w kilku SLOT-ach jednej reguły. Sterowniki zachowują 16 reguł i cztery SLOT-y w każdej. Po zapisaniu konfiguracji do sterownika reguła działa bez komputera.

- **R0808-STM 10 i LED 0812 STM 2** obsługują pojedynczy PWM, RGBW na kanałach 1–4 i CCT na jednej z sześciu par. Każda grupa zajmuje jeden SLOT.
- **R0808 AVR 42, R0806T 44 i ETH0606T 43** sterują dowolnym kanałem PWM 1–12. Wybierz włączenie ostatniego poziomu, wyłączenie, przełączenie, ustawienie jasności lub przełączenie do zadanej wartości. Rampa wynosi 0–5 s z krokiem 0,1 s.
- **S0804 43, S0804-OLD-1284 43, S0804-OLD 4, R0806T-OLD 13 i ETH-Mini-0404T 6** przekazują polecenia LED i odpowiedzi. Wszystkie 10 modeli przeszło symulowane testy komunikacji.
- Zachowano motywy i układ kanałów z wydania 0.5.117. GRYFEXPERT sprawdza wersję firmware nadawcy przed zapisem. Projekt można przygotować offline.

### Przykład reguły LED

W regule modułu R0808-STM wybierz krótkie naciśnięcie na WE3. W pierwszym slocie ustaw RGBW na LED ID 4. W drugim wybierz ten sam LED, CCT na PWM 5–6, jasność 80% i udział ciepłej bieli 25%. Kanały 5 i 6 otrzymają odpowiednio 60% i 20%. W pozostałych slotach możesz ustawić PWM 9 i PWM 12.

## Wygląd aplikacji i kanały

Wybierz **Plik → Ustawienia → Wygląd**, a następnie Jasny lub Ciemny. Kolory zmieniają się od razu. Program zapamiętuje motyw dla użytkownika Windows i stosuje go we wszystkich projektach. Przy pierwszym uruchomieniu obowiązuje dotychczasowy jasny motyw.

Na komputerze zakładki Wejścia i Wyjścia mają wspólne nagłówki kolumn. Obok oznaczeń WE i WY widać nazwę, pomieszczenie oraz stan kanału. W Wejściach ustawisz progi krótkiego i długiego naciśnięcia. W Wyjściach modułu R0806T nazwa PWM, pomieszczenie, suwak i odczyt zajmują jeden wiersz. Kliknięcie stanu wyjścia lub puszczenie suwaka steruje sprzętem od razu.

## Wybór modułu

Od wersji **0.5.116** wszystkie zakładki modułu mają wspólny nagłówek. Kliknięcie nazwy lub miniatury przewija ekran do konfiguracji. Przy zmianie modułu program zachowuje otwartą zakładkę, a jeśli nowy model jej nie obsługuje, otwiera **Reguły**.

W zakładkach **Wejścia** i **Wyjścia** każdy kanał zajmuje jeden wiersz na komputerze. Obok nazwy i grupy widać progi naciśnięć albo sterowanie wyjściem. Na R0806T pod listą wyjść znajdziesz suwak PWM. Kliknięcie stanu wyjścia lub puszczenie suwaka steruje sprzętem od razu.

Modele **S0804**, **R0806T** i **R0808** mają wbudowane miniatury. Pozostałe modele zachowują swoje symbole.

Wszystkie zakładki korzystają z jednego drzewa instalacji. Ikony, ID, nazwy i wersje firmware mają ten sam układ także w Notatkach, Aktualizacji firmware i Wykrywaniu wejść. Pod numerem ID modułu widać jego typ, również po nadaniu własnej nazwy.

## Kompaktowy edytor reguł

Od wersji **0.5.114** kliknięcie modułu w drzewie przewija ekran do jego nagłówka. Temperatura, warunki i akcje flag oraz lokalny PWM zajmują mniej miejsca. W zakładce **Flagi** każda flaga ma osobny wiersz z nazwą, stanem i przyciskami sterowania. W zakładce **Online** widać jednocześnie więcej wejść i wyjść. Przyciski w wierszu wyjścia sterują nim od razu.

W zakładce **Online** przyciski **Otwórz**, **Stop**, **Zamknij** i **STEP** sterują wybraną roletą od razu. Akcję z listy **Więcej** potwierdź przyciskiem **Wykonaj**. Dostępne opcje zależą od modelu i wersji firmware.

Od wersji **0.5.113** przycisk **Utwórz regułę** przenosi do właściwego modułu i pierwszej wolnej reguły. Po lewej widać źródło zdarzenia i wybrane wyjścia. Do ręcznego sterowania przekaźnikami służą przyciski **ON/OFF** w tabeli oraz sekcja **Sterowanie na żywo**.

## Wykrywanie wejść

Od wersji **0.5.112** kliknięcie **Wykrywanie wejść** przewija stronę do wyników. Lista pokazuje 10 ostatnich krótkich naciśnięć. Najnowszy wpis jest wyróżniony. W każdym wierszu rozpoznanego wejścia zobaczysz godzinę, ID, numer wejścia, nazwę modułu, pole nazwy i przycisk **Utwórz regułę**. Podczas wpisywania nazwy wiersze pozostają na miejscu. Po wyjściu z pola lista uwzględnia kolejne naciśnięcia.

## LED0812-STM

Od wersji **0.5.110** GRYFEXPERT rozpoznaje **LED0812-STM** w łańcuchu RS‑232. Możesz go też dodać przez **Dodaj moduł offline**. Moduł obsługuje chroniony zapis, odczyt i przekazywanie poleceń do pozostałych sterowników.

Każda z 16 reguł ma 8 wejść z wyzwalaniem PS, PL, zwarciem i rozwarciem, 12 niezależnych akcji PWM oraz 4 SLOT-y. Wybierz **W tym module**, aby ustawić poziomy i rampy kanałów, lub **Inne moduły**, aby wybrać cele zdalne. **Online** pozwala sterować pojedynczym kanałem. Górna płytka J14 pozostaje nieaktywna.

Do sterowania barwą użyj palety RGBW na PWM 1–4 lub miksera CCT na jednej z sześciu par. Pierwszy kanał pary to biel zimna, drugi ciepła. Przy jasności 80% i udziale ciepłej bieli 25% para otrzymuje 60% i 20%. W regule przycisk „Wpisz do reguły” ustawia poziomy dla grupy. W Online przycisk „Wykonaj dla grupy” wysyła jedno polecenie.

[Pierwsza instalacja i podłączenie](../SYSTEM/LED0812-STM.md). Przed podłączeniem obciążeń sprawdź zabezpieczenie prądowe i sygnały przy resecie. Próg układu na schemacie przekracza 12 A.

## Workspace i notatki

W **GRYFEXPERT 0.5.109** wybierz **Plik → Workspace**, wskaż folder na dysku lub wpisz nową ścieżkę i kliknij **Użyj folderu**. Każdy projekt ma osobny plik `.gryf.json`. Program zapamięta folder w profilu Windows, także po ponownej instalacji na tym samym koncie.

- **Skopiuj bieżące projekty** kopiuje zapisane pliki i zachowuje oryginały. Wyłącz tę opcję, aby otworzyć inny zbiór projektów. Możesz zmienić folder w dowolnym momencie.
- Aby zachować projekty przy reinstalacji, wybierz folder poza katalogiem programu, np. `D:\Workspace`. Gdy dysk będzie odłączony, podłącz go ponownie lub wskaż inny folder.
- W zakładce **Notatki** obok **Konfiguracji modułów** możesz zapisywać przebieg prac i uwagi do konkretnej instalacji. Wybierz **Wstaw szablon**, aby dodać datę i pola „Wykonano” i „Uwagi”. Edytor obsługuje nagłówki, listy, pogrubienie i kursywę. **Zapisz projekt** zachowuje wpisy razem z konfiguracją na dysku lub na dysku i w Cloud.
- **Dodaj zdjęcia** wstawia miniatury w miejscu kursora. Kliknięcie otwiera oryginał w osobnej karcie. Zdjęcia i miniatury pozostają w lokalnym folderze `Zdjecia` w Workspace. Pamiętaj o nim przy wykonywaniu kopii zapasowych.
- Wybierz **A**, aby zmienić kolor tekstu. Opcja **Szyfruj** pozwala wpisać poufną treść w osobnym oknie lub zaszyfrować zaznaczenie. Ustal login i hasło do wpisu. Po zapisaniu projektu kliknij **Odszyfruj**, aby przeczytać wpis. Bez tych danych dostęp do treści nie będzie możliwy. Szyfrowanie nie obejmuje zdjęć ani wcześniejszych kopii.

## Nazwy i usuwanie plików

Wybierz **Plik → Otwórz projekt**. Zaznacz jeden projekt i kliknij **Zmień nazwę**, aby zmienić nazwę pliku oraz zapisaną w nim nazwę projektu. Rozszerzenie dopisuje program. Zmiana dotyczy dysku lokalnego.

Aby usunąć kilka plików naraz, zaznacz pola przy nazwach, wybierz **Usuń z dysku** i sprawdź listę przed potwierdzeniem. **Cofnij usunięcie** przywraca ostatnią grupę w tym oknie. Później pliki możesz przenieść ręcznie z podfolderu `Usunięte` w Workspace. Kopie `.bak` i projekty w Cloud pozostają bez zmian.

Program sprawdza rzeczywistą zawartość plików. Starsze projekty bez zapisanego klucza RTI można usuwać bez fałszywego ostrzeżenia „Plik zmienił się”. Jeśli któryś z plików zmienił się na dysku, kliknij **Odśwież** i wybierz projekty ponownie.

## Synchronizacja i projekty na dysku

Wybierz **Zapisz projekt → Na dysku i w chmurze**. Projekt zachowa jedną nazwę. Jeżeli wcześniejszą historię usunięto z Cloud, program może utworzyć nową pod tą samą nazwą.

Porównanie wskazuje nowszy zapis, podaje obie daty, liczbę modułów i aktywnych reguł oraz różnice w konfiguracji. Jeżeli program znajdzie kilka pasujących historii, wybierz właściwą.

- **Zapisz bieżący w obu miejscach** aktualizuje plik na komputerze i dodaje wersję do historii Cloud.
- **Zastąp wersją z Cloud** zastępuje otwarty projekt i lokalny plik. Stracisz niezapisane zmiany. Przed pobraniem rozłącz sprzęt.
- **Anuluj** zamyka porównanie. Program nie wysyła zmian w tle.

Najedź na kolorową kropkę obok nazwy lub przejdź do niej klawiszem Tab, aby odczytać stan zapisu. Listę Cloud odświeżysz w oknie **Cloud → Odśwież listę**.

**Cloud → Usuń z chmury** wymaga osobnego potwierdzenia nazwy i wersji. Plik na komputerze pozostaje na dysku. Jeśli serwer nie potwierdzi usunięcia, odśwież listę przed kolejną próbą.

## Kontynuacja wysyłania reguł

**GRYFEXPERT 0.5.105** umożliwia zastąpienie reguły, która po zmianie ID wskazuje na własny moduł. Program najpierw wyłącza wybraną regułę i czyści jej stare akcje zdalne, a następnie wpisuje ustawienia z projektu. Podgląd i eksport AT pokazują tę samą kolejność.

**GRYFEXPERT 0.5.104** przechodzi też do następnego modułu, kiedy poprzedni wyraźnie odrzuci zapis EEPROM. Odpowiedź `RuleERROR` lub `SaveERROR` na `AT+SaveConfig` jest zgłaszana osobno. Tylko `SaveOK` zwiększa liczbę potwierdzonych zapisów. Po odmowie sprawdź ustawienia i ponów zapis wskazanego modułu.

**GRYFEXPERT 0.5.103** przy wysyłaniu modułu lub instalacji wyświetla błąd odrzuconej reguły i przechodzi do następnej. Dziennik zawiera ID modułu, numer reguły, polecenie i wynik zapisu. Po odmowie pierwszego polecenia reguły program zachowuje jej bieżący stan i zapisuje pozostałe reguły. Przy częściowej zmianie reguły, błędzie jej weryfikacji lub odrzuceniu wszystkich reguł pomija EEPROM tego modułu i przechodzi do kolejnego. Podsumowanie wskazuje moduły wymagające ponownego zapisu. Utrata łączności lub ochrony sesji nadal przerywa operację.

## S0804-OLD-1284

**GRYFEXPERT 0.5.102 i programator 2.0.35** dodają osobny wariant S0804-OLD-1284: ATmega1284P, kwarc 18,432 MHz, stare przypisanie przekaźników PC0/PC1 … PC6/PC7. Ma pełne funkcje S0804, 16 reguł i cztery sloty w każdej. Korzysta z dotychczasowego bootloadera S0804. Odrębny model i kontrola HEX chronią przed pomyleniem z S0804 oraz OLD na ATmega644PA. [Opis wariantu i wgrywanie](../SYSTEM/S0804-OLD-1284.md).

## Chroniony zapis konfiguracji

**GRYFEXPERT 0.5.101** wstrzymuje automatykę całej wykrytej linii na czas zapisu i odczytu kontrolnego. Czujki ruchu i przyciski nie uruchamiają wtedy reguł, a zdarzenia z czasu zapisu nie są odtwarzane. Potwierdzenia mają identyfikator sesji, numer polecenia i CRC. Po utracie połączenia ochrona wygasa do 60 sekund od ostatniego podtrzymania.

Wymagane firmware wszystkich modułów linii: **R0806T 43, R0808 41, S0804 42, ETH0606T 42, R0806T-OLD 12, S0804-OLD 3, R0808-STM 9, ETH-Mini-0404T 5**. Program sprawdza zgodność przed zapisem i nie używa starszego trybu w razie braku obsługi. Przerwany zapis nie cofa ustawień już zapisanych w poszczególnych modułach. [Instrukcja ochrony konfiguracji](../BOOTLOADER/TRYB-KONFIGURACJI-INSTRUKCJA.txt).

## Czujniki temperatury

**GRYFEXPERT 0.5.100** pokazuje także temperatury wysyłane samoczynnie przez moduły. Okno uwzględnia raporty odebrane w bieżącym połączeniu przed jego otwarciem oraz kolejne raporty. Co **10 sekund** aktualizuje wartości i czas odbioru, zachowując wpisywane nazwy, pozycję przewijania i otwarte okno. Nie przeładowuje strony i nie wysyła dodatkowych zapytań do modułów.

R0806T z firmware **39** może być wyświetlany na podstawie automatycznych raportów `T`. Przycisk odczytu na żądanie wymaga **R0806T 40+, R0808 38+, R0808-STM 4+ lub ETH0606T 38+**. Odrzucone zapytanie nie usuwa ostatniego otrzymanego pomiaru; tabela rozróżnia pomiar z raportu, wynik zapytania i czas odbioru. Po ponownym połączeniu dane pochodzą z nowej sesji.

Od GRYFEXPERT **0.5.99** menu **Narzędzia → Czujniki temperatury** pozwala rozpoznać czujniki w modułach projektu, odczytać wszystkie rozpoznane temperatury albo pojedynczy kanał. Tabela pokazuje moduł, numer i nazwę czujnika, temperaturę, czas oraz status odczytu. Pasek postępu i animowany wskaźnik informują o trwającym rozpoznawaniu. Dostępne jest anulowanie i ponowienie odczytu.

Obsługiwane są dwa kanały R0806T, R0808 i R0808-STM oraz pięć kanałów ETH0606T. Ręczne odczyty korzystają z `AT+ReadTemp`; brak odpowiedzi jest odróżniony od braku poprawnego pomiaru. Automatyczne odświeżanie tabeli korzysta z otrzymanych raportów `T`.

Nazwy (do 18 znaków, w tym polskie litery) są wspólne z termostatami i regułami wyzwalanymi temperaturą, także z akcjami PWM. Przycisk **Zapisz** otwiera okno wyboru miejsca:

- **Na dysku** — zapis całego projektu lokalnie.
- **Na dysku i w chmurze** — aktualizuje plik lokalny i zapisuje wersję na zalogowanym koncie.
- **W modułach (EEPROM)** — zapis wyłącznie nazw czujników, z odczytem kontrolnym każdej zmiany. R0806T/R0808 wymagają firmware 29+, R0808-STM 1+, a ETH0606T **41+**. Moduły OLD są wykluczone. Przed zapisem program sprawdza wszystkie moduły; błąd zatrzymuje serię i wskazuje potwierdzone zapisy.

Rozpoznawanie temperatur samo nie zapisuje nazw do modułów. Zapis projektu oraz zapis EEPROM są oddzielne. Otwarcie projektu wczytuje nazwy z pliku lub chmury, a **Odczytaj gałąź** wczytuje nazwy czujników z EEPROM obsługujących je modułów. Osobny odczyt nazw z modułów także pozostaje dostępny. ETH41 dodaje pięć nazw czujników z zachowaniem wcześniejszych nazw i konfiguracji; nie wymaga wymiany bootloadera.

## Dawca czasu i harmonogramy tygodniowe

GRYFEXPERT 0.5.95: R0808-STM z zegarem RTC może być dawcą czasu dla całego systemu.
Co 10 sekund rozsyła `Time=liczba` — sekundy od poniedziałku 00:00:00.
R0806T, R0808, S0804, ETH0606T i R0808-STM mogą korzystać z czasu dawcy,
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

1. Udostępnij adapter USB/RS-232 systemowi Home Assistant. W integracji GRYFSMART wybierz RS-232 i stałą ścieżkę `/dev/serial/by-id/...`. Parametry portu to 115200 bit/s, 8N1, bez kontroli przepływu. Most może też używać istniejącego połączenia integracji z ETH0606T lub ETH-Mini-0404T.
2. Otwórz **Ustawienia → Urządzenia i usługi → GRYFSMART → Konfiguruj → GRYFEXPERT — most serwisowy**. Włącz most, wybierz wolny port TCP, domyślnie **4212**, identyfikator, domyślnie **HA-1**, i klucz parowania złożony z 32 znaków hex. Zachowaj wygenerowany losowy klucz. Każda instancja integracji wymaga własnego portu.
3. W GRYFEXPERT wybierz **Home Assistant**. Podaj adres komputera HA, np. `homeassistant.local`, port mostu, identyczny identyfikator oraz klucz. Port 4212 jest oddzielny od portu panelu HA 8123. Jeżeli HA działa w kontenerze, udostępnij również port mostu w konfiguracji sieci kontenera.
4. Wybierz **Połącz**, następnie rozpoznaj moduły i odczytaj konfigurację. Dostępne są konfiguracja reguł, nazwy i zapis konfiguracji. Aby wgrać firmware, wybierz moduł, otwórz **Informacje → Oprogramowanie modułu**, pobierz zweryfikowany HEX z GitHub lub wskaż lokalny plik i wybierz **Aktualizuj soft**. Potwierdź wybrany model i pozycję. Zapis wyłącza wyjścia modułu i wymaga ciągłego zasilania.
5. Zapisz projekt i wybierz **Rozłącz**. HA ponownie otworzy połączenie, sprawdzi tożsamość modułu i odczyta nazwy oraz stany. Po zmianie adresów lub składu sieci wykonaj ponowne wykrywanie w HA.

Podczas sesji tylko GRYFEXPERT korzysta z komunikacji. HA wstrzymuje odpytywanie, a próba sterowania z HA zwraca błąd sesji serwisowej. Takie komendy nie są odkładane do późniejszego wykonania. Encje modułów są tymczasowo niedostępne. Czujnik diagnostyczny **GRYFEXPERT — sesja serwisowa** pokazuje `disabled`, `ready`, `active`, `flashing` lub `recovery_required`. Drugi klient otrzymuje odmowę. Utrata połączenia lub brak heartbeat przez 8 sekund kończy sesję. Po konfiguracji HA przywraca odczyty. Jeżeli rozpoczęto Flash, trwała blokada pozostaje aktywna również po restarcie HA. Połącz ponownie GRYFEXPERT, wybierz ten sam moduł i ponów wgrywanie od początku. Zakończenie wymaga potwierdzenia CRC całego obrazu, startu aplikacji i jej tożsamości. Samo rozłączenie lub restart nie usuwa blokady. Nie zmieniaj kolejności modułów ani ich adresów w trakcie odzyskiwania. Wyładowanie integracji i zatrzymanie HA zamykają sesję oraz serwer mostu.

Flash przez most HA obsługuje **R0806T, R0808 i S0804** z bootloaderem **v11-chain1 lub v13-chain1-jtag-off**, S0804 także **v12-chain1-led-on**, **S0804-OLD** z **v1-s0804-old** oraz **R0806T-OLD** z **v12–v15-old644p**. Pierwsza instalacja bootloadera AVR wymaga ISP/USBasp. Obsługiwane są adapter przy HA i trasowanie do tych modułów przez ETH0606T lub ETH-Mini-0404T. Firmware samych bramek ETH oraz R0808-STM aktualizuj dotychczasową obsługiwaną metodą. Zwykły terminal nie udostępnia operacji Flash. Komendy CHAIN zapisu są dopuszczane wyłącznie w uzgodnionej sesji i dla przypisanego celu.

Most TCP przesyła klucz i komendy bez szyfrowania. Korzystaj z zaufanej sieci lokalnej lub VPN, bez przekierowania portu do Internetu. Zmiana klucza lub wyłączenie mostu w opcjach przeładowuje integrację i kończy dotychczasową sesję.

Aktualizacja istniejącej integracji zachowuje jej identyfikatory encji. Przy zastępowaniu starszego, odrębnego sterownika wykonaj kopię zapasową HA i zaplanuj mapowanie encji, zwłaszcza istniejących `light.*` na wyjścia `switch.*`. Instalacja mostu sama nie migruje pulpitu ani automatyzacji. Testy wykonano na symulatorach komunikacji. Odbiór fizycznego adaptera i modułów wymaga testu instalacyjnego.

## GRYF BASIC w R0808-STM — GRYFEXPERT 0.5.98

Przycisk **Zatrzymaj program** kończy wybrany BASIC, także w WHILE i WAIT.
Wymaga firmware STM **8**. Zwalnia bank pamięci do ponownego wgrania,
zachowując kod i stany wyjść. Reguła lub kolejny start mogą uruchomić program
ponownie; STOP nie wyłącza autostartu po restarcie modułu.

R0808-STM z firmware 7 ma cztery niezależne programy, po 14 000 znaków źródła.
Edytor kompiluje kod, wskazuje błędy i przesyła sprawdzony program do modułu.
Program można uruchamiać przy starcie modułu oraz z reguły. `RETURN 0;` kończy
program także z pętli, a `WAIT(20,1);` czeka 20,1 sekundy bez zatrzymywania
pozostałych programów i reguł. Obsługiwane są funkcje z parametrami.

Bootloader **v2-stm32-basic** i narzędzia **2.0.34** chronią osobne banki BASIC
podczas aktualizacji firmware. Pierwsze przejście z bootloadera v1 wymaga
ST-LINK/SWD. Źródła zachowuj w projekcie GRYFEXPERT; do modułu trafia bytecode.
Stary szkic jest zachowany w pierwszej zakładce. Zapis konfiguracji reguł
pozostaje oddzielny od przesłania programu BASIC.

[Instrukcja GRYF BASIC](../BOOTLOADER/GRYF-BASIC-INSTRUKCJA.txt).

## Aktualizacja Flash przez RTI — GRYFEXPERT 0.5.91+ / GRYF Driver 2.31+

Użyj istniejącego ekranu **Aktualizacja firmware**. Połączenie jest zapisane w projekcie; odczyt wersji, pobranie najnowszego HEX, kontrola SHA-256, zapis i weryfikacja mają ten sam przebieg dla obsługiwanych połączeń COM, Ethernet ETH i bramki RTI.

1. W Integration Designer wybierz **Driver Utilities → Update Driver**, wskaż bieżący `GRYF.rtidriver`, a następnie prześlij projekt do procesora RTI. Zachowaj dotychczasową instancję i przypisania.
2. Włącz **Konfiguracja przez GRYFEXPERT**, wybierz właściwy COM i 115200 bit/s, 8N1. Port TCP pozostaje domyślnie **4211** i jest edytowalny. GRYFEXPERT łączy się do IP procesora RTI tym samym portem, identyfikatorem i kluczem parowania.
3. W GRYFEXPERT wybierz moduł i **Odczytaj wersję → Sprawdź i pobierz najnowszy wsad → Aktualizuj soft**. Możesz też wskazać lokalny HEX w istniejącej sekcji programatora. Program sprawdza model, MCU, rozmiar i sumy kontrolne przed zapisem.
4. Dla całej linii wybierz **Sprawdź gałąź i pobierz najnowsze wsady**, a następnie **Aktualizuj wszystkie wymagające aktualizacji**. Moduły aktualizują się pojedynczo, od najdalszej fizycznej pozycji. Pozycja w przewodzie i ID modułu to odrębne wartości, obie w zakresie 1–35.
5. Po zakończeniu odczytaj konfigurację i zapisz projekt. Rozłącz GRYFEXPERT, aby RTI wznowiło sterowanie i synchronizację stanów.

Przez RTI obsługiwane są **R0806T, R0808 i S0804** z bootloaderem **v11-chain1 lub v13-chain1-jtag-off**, a S0804 także **v12-chain1-led-on**. **S0804-OLD** wymaga drivera 2.24+ i bootloadera **v1-s0804-old**. **R0806T-OLD** wymaga GRYFEXPERT 0.5.91+, drivera 2.31+ i bootloadera **v12–v15-old644p**. Pierwsza instalacja bootloadera nadal wymaga ISP/USBasp. Przez RTI nie aktualizuje się ETH0606T ani ETH-Mini-0404T. Użyj Programatora.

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
2. Wybierz **TCP/IP** i adres bramki. Dla ETH0606T domyślny port GRYFEXPERT to 5002, a port integracji to 5000. ETH-Mini-0404T domyślnie używa `192.168.1.201:5002` i obsługuje jednego klienta TCP.
3. Przy połączeniu **RS-232** wybierz port COM, 115200 bit/s, 8N1, bez kontroli przepływu. Port nie może być otwarty w drugim programie.
4. Odczytaj moduły i ich konfigurację. Nadaj nazwy wejściom, wyjściom, roletom i flagom. Zapisz projekt na komputerze; zapis konfiguracji do modułów jest osobną czynnością.
5. Skonfiguruj funkcje odpowiednie dla modelu i wersji firmware, następnie zapisz ustawienia do modułów.

## Nazwy w RTI

W RTI wyeksportuj konfigurację właściwej instancji GRYF Driver albo [GRYF ETH Driver](../RTI/GRYF-ETH.md) do `.driverconfig`. W GRYFEXPERT wybierz eksport nazw RTI w menu **Plik**, wskaż ten plik i zapisz wynik. Zaimportuj wynik do tej samej instancji w Integration Designer. ID i typy modułów w obu projektach muszą się zgadzać. Dla kolejnej bramki powtórz eksport i import z plikiem jej własnej instancji. [Dokładna instrukcja](../RTI/INSTRUKCJA.md#jak-przenieść-nazwy-z-gryfexpert-do-rti).

[Protokół i przykłady](../PROTOKOL) · [Najnowsze firmware modułów](../HEX)

Wschód i zachód słońca od Dawcy czasu: GRYFEXPERT 0.5.96 udostępnia wyzwalacze dzienne i tygodniowe również w odbiornikach AVR. STM wysyła dwa identyczne komunikaty zdarzenia w odstępie jednej sekundy, a odbiorniki wykonują akcję jednokrotnie. Lokalizację ustawia się tylko w Dawcy.


[1. Aplikacja GRYFEXPERT](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/GRYFSMART) · [2. GRYFSMART-Programator](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/AKTUALIZATOR) · [3. Driver Home Assistant](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/HOME-ASSISTANT) · [4. Driver RTI](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/RTI) · [GRYF ETH Driver](https://github.com/GRYF-SMART/gryfsmart-firmware/blob/main/RTI/GRYF-ETH.md) · [5. Instalator Bootloader](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/BOOTLOADER) · [6. Protokół GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/PROTOKOL) · [7. System i moduły GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/SYSTEM)
