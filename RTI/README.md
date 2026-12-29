# 4. Driver RTI

**[Pobierz GRYF Driver 2.39](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.29-rti-2.39/GRYF.rtidriver)** · **[Pobierz GRYF ETH Driver](https://github.com/GRYF-SMART/gryfsmart-firmware/raw/main/RTI/GRYF-ETH.rtidriver)** · [Instrukcja dla Ethernet](https://github.com/GRYF-SMART/gryfsmart-firmware/blob/main/RTI/GRYF-ETH.md)

GRYF360 porównuje CRC32 pamięci Flash z wzorcem firmware. Osobne klucze i historia dla każdej bramki ETH i ETH Mini na tym samym RTI. [Pełny opis wydania](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.29-rti-2.39).

## Trzy ostatnie wersje GRYF Driver

| Wersja | Data publikacji | Pobieranie | Zmiany |
|---|---|---|---|
| **2.39** | 2026-12-29 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.29-rti-2.39/GRYF.rtidriver) | GRYF360 porównuje CRC32 pamięci Flash z wzorcem firmware. Osobne klucze i historia dla każdej bramki ETH i ETH Mini na tym samym RTI. [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.29-rti-2.39) |
| **2.38** | 2026-12-29 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.29-compat-0.5.135/GRYF.rtidriver) | CHAIN2 dla ośmiu modeli RS-232. Nowy typ 13 i rozpoznawanie ETH-Mini-0404T. [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.29-compat-0.5.135) |
| **2.37** | 2026-12-28 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.28-rti-2.37/GRYF.rtidriver) | Po uruchomieniu procesora wskaźniki ON/OFF regulatorów temperatury pokazują stan zapisany w projekcie. Sama inicjalizacja wskaźników nie przełącza przekaźników. [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.28-rti-2.37) |

## Który driver wybrać

| Połączenie z procesorem RTI | Driver | Pierwszy moduł |
|---|---|---|
| Linia RS-232 | [GRYF Driver 2.39](GRYF.rtidriver) | Sterownik podłączony do portu COM |
| Ethernet przez ETH-Mini-0404T | [GRYF ETH Driver 2.2](GRYF-ETH.rtidriver) | ID 1, 4 wyjścia, 4 czujniki temperatury, TCP 5002 |
| Ethernet przez ETH0606T | [GRYF ETH Driver 2.2](GRYF-ETH.rtidriver) | ID 1, 6 wejść, 6 wyjść, do 5 czujników temperatury, domyślnie TCP 5000 |

Dodaj osobną instancję **GRYF ETH Driver** dla każdej bramki. Wybierz jej model i wpisz adres IP oraz port. Wlicz bramkę do liczby modułów. Dalsze sterowniki w tej linii mają ID 2–35. Te same numery mogą pojawić się w innej linii. Podczas przypisywania przycisków, podświetleń i czujników wybieraj instancję odpowiadającą właściwej bramce.

Zapisz kopię projektu przed migracją. GRYF ETH Driver jest odrębnym driverem. W istniejącej instalacji sprawdź przypisania akcji i zmiennych oraz wyłącz drugie połączenie z tą samą bramką. ETH-Mini-0404T przyjmuje jednego klienta TCP.

[Instrukcja GRYF ETH Driver](GRYF-ETH.md) · [ETH-Mini-0404T](../SYSTEM/ETH-Mini-0404T.md) · [ETH0606T](../SYSTEM/ETH0606T.md)

## GRYF Driver 2.39 i GRYF ETH Driver 2.2

Wybierz model o nazwie zgodnej z identyfikatorem GRYFEXPERT. Dla S0804-OLD-1284 służy typ 13, z tymi samymi akcjami rolet co w S0804. Starsze projekty przypisujące tę płytkę do typu 1 pozostają obsługiwane. Wariant S0804-OLD z ATmega644PA ma osobny typ 8. LED0812-STM zachowuje typ 11, a ETH-Mini-0404T typ 12.

GRYF Driver od wersji 2.38 udostępnia aktualizacje w linii RS-232 przez GRYFEXPERT 0.5.135. Obsługuje osiem modeli oraz automatyczny wybór CHAIN1 lub CHAIN2. Do sterowania oddzielnymi gałęziami Ethernet służy GRYF ETH Driver 2.2.

## Stan regulatora po uruchomieniu RTI

Od wersji **2.37** przy uruchomieniu driver przekazuje do RTI stan **ON** lub **OFF** ustawiony w polu **Stan regulatora (On/Off)**. Dzięki temu panel od razu pokazuje, czy regulator jest włączony, jeszcze przed pierwszym naciśnięciem przycisku. Samo przekazanie stanu nie wysyła dodatkowej komendy do przekaźnika.

Zmienna `Stan_Regulatora_N` informuje, czy regulator numer N jest włączony. Stan przekaźnika odczytasz osobno ze zmiennej **Stan Wy** danego modułu. Przykładowo `Stan_Regulatora_1` może mieć wartość **ON**, a przypisane wyjście `O3_ID2` pozostawać wyłączone, gdy pomieszczenie jest już nagrzane.

## ETH-Mini-0404T w GRYF Driver 2.39

Starsza nazwa w projekcie zostanie zastąpiona przez ETH-Mini-0404T po aktualizacji drivera. Typ 12 i przypisania pozostają bez zmian.

1. W **Driver Properties → Moduł 1 → Typ modułu** wybierz profil z czterema wyjściami i czterema czujnikami (typ 12). Bramka zajmuje **ID 1**. Wlicz ją do liczby modułów. Dalsze sterowniki mają adresy **2–35**. Dla bramki i jednego sterownika wybierz liczbę modułów **2**.
2. W **Komunikacja** zaznacz **TCP/IP**, odznacz **RS-232**, podaj adres IP bramki i ustaw port TCP bramki (domyślnie **5002**). Firmware 10 odpowiada ramką `AT+Find=1,10,ETH-Mini-0404T`.
3. Nadaj nazwy wyjściom **1–4**. W **Sterowanie wyjściami** wybierz jedno wyjście lub wszystkie cztery oraz **WŁĄCZ**, **WYŁĄCZ**, **PRZEŁĄCZ** albo **WŁĄCZ NA CZAS**. Czas wynosi od **0,1** do **6553,5 s** z krokiem 0,1 s. W polu **Reversed** każdego przycisku przypisz stan właściwego wyjścia od `O1_ID1` do `O4_ID1`. Stan zmienia się po odebraniu raportu bramki.
4. W **Czujniki temperatury** włącz samodzielny pomiar i wybierz **ID 1** oraz czujnik **1–4**. Nadaj mu nazwę. W regulatorze możesz wybrać ten sam czujnik. Driver odczytuje wszystkie cztery kanały przy starcie i po zakończeniu sesji konfiguracji. Bramka wysyła kolejne pomiary przy zmianie temperatury oraz co 12 s przy stałej temperaturze. Po utracie połączenia, po trzech pominiętych raportach (36 s) lub po zgłoszeniu błędu czujnika driver wyświetla „—” i wstrzymuje obliczenia regulatora do powrotu prawidłowego pomiaru. Sam brak odczytu nie powoduje przełączenia przekaźnika.

Po odczycie Find można użyć funkcji Komenda protokołu dla ETH-Mini-0404T. Dostępne są Find, GetOut, SetOut, Pulse i ReadTemp. Bramka przyjmuje jednego klienta TCP. Przed serwisem zwolnij sesję RTI.

Ustawienie **Tylko most TCP (FW 1–8)** (typ 10) dotyczy starszych urządzeń bez lokalnych wyjść i czujników. ETH-Mini-0404T nie ma lokalnych wejść, flag ani PWM. Do wgrania wsadu użyj Programatora. Przed przejściem ze starszej instalacji IUVO o ID 95 sprawdź adresy i zaktualizuj odwołania w projekcie.

[Opis płytki, instalacja oraz HEX dla ETH-Mini-0404T](../SYSTEM/ETH-Mini-0404T.md)

## Monitoring GRYF360 i spójność Flash

Monitoring jest **domyślnie wyłączony**. Po włączeniu GRYF Driver wysyła raporty wyłącznie do GRYF360 przez HTTPS. W jednej inwestycji możesz monitorować RS-232 oraz kilka bramek ETH i ETH Mini na tym samym XP-3. Na każdą bramkę przypada osobna instancja GRYF ETH Driver z własnym adresem IP i kluczem. Moduły o takim samym ID na różnych odnogach mają odrębne stany i historie.

### Przygotowanie i pierwsze uruchomienie

1. Zapisz kopię projektu RTI. W Integration Designer dla każdej używanej instancji wybierz **GRYF Driver → Driver Utilities → Update Driver** i wskaż plik `GRYF.rtidriver`. Zachowaj istniejące instancje i sprawdź liczbę oraz typy modułów. Procesor wymaga dostępu do Internetu i obsługi HTTPS. Sprawdź aktualność firmware XP-3 oraz wersję Runtime (minimum 15).
2. W aplikacji GRYF360 wybierz **Dodaj projekt** i właściwą inwestycję z konta chmurowego GRYFSMART. Dla pierwszej pary RS-232 i ETH możesz wybrać **Przygotuj RTI · RS-232 i ETH → Przygotuj obie odnogi**. Każdą dodatkową bramkę dodaj w tej samej inwestycji przez **Dodaj ETH** lub **Dodaj ETH Mini**. Obie odmiany mają wspólną numerację, np. ETH #1 i ETH Mini #2.
3. Przy przygotowanej odnodze wybierz **Odbierz klucz → Wygeneruj klucz**. Przy dodawaniu pojedynczej odnogi wybierz właściwy interfejs i wygeneruj jej klucz. Zostaw dotychczasowe klucze działających odnóg. Klucz jest dostępny tylko na tym ekranie.
4. W Integration Designer otwórz **Driver Properties → GRYF360** właściwej instancji. Wklej 64 znaki w pole **Klucz GRYF360** i zaznacz **Włącz monitoring**. Driver rozpoznaje odnogę po ustawieniu **Komunikacja**. Dla portu szeregowego użyj klucza RS-232, dla TCP/IP przez bramkę Ethernet użyj klucza ETH.
5. W aplikacji wybierz **Klucz zapisany · Przejdź do instalacji**. Powtórz kroki 3 i 4 dla każdej nowej odnogi. Wyczyść schowek, zapisz projekt i prześlij go do procesora. **Chroń plik projektu RTI i jego kopie, ponieważ zawierają klucze.**

### Jak odczytać wynik Flash

Przy włączonym monitoringu driver pyta w tle najwyżej jeden moduł na pełny skan o CRC32 aplikacji. Przy skanie co minutę pierwsze pomiary ośmiu zgodnych modułów zajmą zwykle około ośmiu minut. Po przyjęciu raportu driver ponowi odczyt tego modułu po około 24 godzinach. Po nieudanej próbie spróbuje ponownie najwcześniej po godzinie. Restart drivera rozpoczyna pomiary od nowa.

GRYF360 pokazuje **Flash spójny** po porównaniu odczytu z wzorcem dla danego modelu, wersji firmware i długości aplikacji. **Flash bez wzorca** oznacza brak znanej sumy porównawczej. **Flash bez odczytu** oznacza, że brakuje pomiaru. Po 48 godzinach lub przy utracie łączności potwierdzenie traci aktualność. Niezgodność i powrót zgodności trafiają do historii i powiadomień. Przy **Niezgodności Flash** sprawdź wersję i odczyt modułu w GRYFEXPERT. Ta kontrola nie zapisuje pamięci ani nie restartuje sterownika.

Odczyt obsługują R0806T od FW 46, R0808 od 44, S0804 i S0804-OLD-1284 od 45, R0806T-OLD od 15, S0804-OLD od 6, R0808-STM od 12, LED0812-STM od 4, ETH0606T od 45, ETH-Mini-0404T od 10 i wybrane archiwalne wersje Mini. Dostępność wzorca zależy od wersji aplikacji.

### Częstotliwość i kontrola działania

| Pole w Driver Properties | Ustawienia | Znaczenie |
|---|---|---|
| Raport bramki | **30 s** (domyślnie) lub 60 s | Potwierdza, że procesor przesyła stan odnogi. |
| Pełny skan modułów | **60 s** (domyślnie), 120 s lub 300 s | Sprawdza odpowiedzi modułów, ich modele, firmware i dostępne liczniki restartów. Sterowanie lokalne oraz sesje GRYFEXPERT mają pierwszeństwo. |

W Integration Designer sprawdź zmienne **GRYF360** dla każdej instancji. **Odnoga monitoringu** wskazuje interfejs. **Stan wysyłki do GRYF360** i **Potwierdzono ostatni raport** pozwalają sprawdzić, czy serwer przyjął raport (HTTP 204). Poczekaj na **Ostatni potwierdzony skan**, a następnie porównaj listy modułów na karcie inwestycji z projektem RTI. Nawet gdy bramka raportuje regularnie, pojedynczy moduł może nie odpowiadać.

- **HTTP 403** może oznaczać zamianę kluczy RS-232 i ETH. Sprawdź, czy obie instancje mają właściwe klucze RTI. Po poprawieniu ustawień ponownie wgraj projekt.
- Jeśli **brakuje potwierdzenia**, sprawdź dostęp XP-3 do Internetu i działanie HTTPS na procesorze. Przy braku raportów sama aplikacja nie rozróżni utraty Internetu od wyłączenia procesora.
- Dawna akcja `SendStatusMail` po włączeniu monitoringu wywołuje ręczny raport do GRYF360. Nie wysyła wiadomości e-mail. Przy wyłączonym monitoringu nie wysyła raportu.

## Podświetlenie przycisków i stany wyjść w wersji 2.33

Dla każdego adresu **ID 1–35** driver udostępnia po sześć stanów przekaźników w modułach **R0806T, R0806T-OLD i ETH0606T** oraz po osiem w **R0808 i R0808-STM**. Wersja 2.33 uzupełnia brakujące stany i nazwy wyjść 7 i 8. Zachowuje dotychczasowe identyfikatory i makra. Moduły nie wymagają zmiany firmware.

1. W Integration Designer wybierz istniejący **GRYF Driver → Driver Utilities → Update Driver** i wskaż plik `GRYF.rtidriver`. W **Driver Properties** sprawdź liczbę i typy modułów.
2. Zaznacz przycisk. W **Tag Editor → Variable → Global → Reversed** wybierz stan wyjścia sterowanego przez makro. Dla modułu ID 5 i wyjścia 2 będzie to **ID 5 → Stan Wy 2** (`O2_ID5`). Sprawdź szczególnie przyciski, przy których wcześniej brakowało zmiennej.
3. Ustaw różne grafiki lub kolory **Normal** i **Active**. Po wgraniu projektu do procesora i odświeżeniu panelu sprawdź, czy podświetlenie zmienia się także po przełączeniu wyjścia przyciskiem ściennym.

## LED0812-STM

Od wersji **2.32** driver obsługuje moduł **LED0812-STM** z firmware od wersji **1**. Każdy moduł ma 12 niezależnych kanałów PWM i 8 wejść. Obsługiwane są połączenia RS-232 i TCP przez bramkę.

1. W Integration Designer otwórz istniejący **GRYF Driver → Driver Utilities → Update Driver** i wskaż plik `GRYF.rtidriver`. Zachowaj istniejącą instancję, aby pozostały przypisania przycisków i zmiennych.
2. W **Driver Properties** ustaw liczbę modułów. Dla właściwego ID z zakresu 1–35 wybierz **Typ modułu → LED0812-STM**. Wpisz nazwę modułu, kanałów PWM i wejść. Nazwy kanałów zapisują się w projekcie RTI. Po imporcie sprawdź nazwy w Driver Properties.
3. W **Tag Editor → Command → GRYF Driver** wybierz grupę z ID i nazwą modułu **LED 0812**. Wskaż akcję i kanał. Czas przejścia, czyli rampę, wpisuj w sekundach od **0 do 5** co **0,1 s**. Wartość `0` oznacza zmianę od razu. Możesz użyć przecinka lub kropki.

| Akcja | Jak ustawić |
|---|---|
| Steruj kanałem LED | **WŁĄCZ** przywraca ostatni niezerowy poziom. **WYŁĄCZ** wygasza kanał. **PRZEŁĄCZ** przechodzi między tymi stanami. |
| Ustaw poziom kanału LED | Wybierz jasność od 0 do 100% i czas przejścia. |
| Przełącz kanał LED | Przełączaj między 0% a wskazaną jasnością, np. 30%. |
| Ustaw RGBW | Kanały 1–4 odpowiadają kolejno R, G, B, W. Podaj cztery liczby oddzielone przecinkami. RGB przyjmuje wartości 0–255, W od 0 do 100%. Przy `255,128,0,25` i jasności 80% kanały otrzymają 80%, 40%, 0% i 20%. |
| Ustaw CCT 1–6 | Wybierz parę 1/2, 3/4, 5/6, 7/8, 9/10 albo 11/12. Pierwszy kanał pary to zimna biel, drugi to ciepła. Przy jasności 80% i udziale ciepłej bieli 25% kanały otrzymają 60% i 20%. |
| Odczytaj stan kanałów LED | Wskaż jeden kanał lub **Wszystkie kanały PWM (1–12)**. Odczyt pozostawia jasność bez zmian. |

**RGBW i CCT korzystają z tych samych fizycznych wyjść.** Polecenie RGBW zmienia także kanały par CCT 1 i 2. Dobierz funkcję do podłączonego oświetlenia. Driver przesyła grupę jedną komendą z takim samym czasem przejścia dla wszystkich składowych.

### Wskazania na panelu

W **Variable → GRYF Driver** wybierz grupę z ID modułu i nazwą kanału PWM. Suwak powiąż z **Poziom aktualny [%]**, a podświetlenie przycisku z **Kanał włączony**. Do dyspozycji są też **Poziom docelowy [%]**, **Zapamiętany poziom [%]**, **Rampa aktywna** i **Odebrano stan kanału**. Gdy ostatnia zmienna ma wartość `false`, ukryj poziom lub wyświetl „Brak danych”. Prawidłowo odebrane 0% oznacza wyłączony kanał.

Driver odczytuje wszystkie kanały przy starcie i po rozłączeniu GRYFEXPERT. Po wysłaniu akcji odczytuje zmieniane kanały, a podczas rampy ponawia odczyt. Wskazanie pochodzi z raportu PWM modułu. Nie jest pomiarem prądu taśmy. W tle co 10 s odświeżany jest kolejny moduł. Gdy moduł zgłosi utratę raportów, driver oznacza dane jako nieaktualne i ponownie odpytuje 12 kanałów. Brak odpowiedzi po zmianie powoduje utratę ważności wskazania po około 7–8 s. Driver nie ponawia samoczynnie przełączenia.

Wejścia 1–8 udostępniają bieżący stan, krótkie i długie naciśnięcie oraz zbocze narastające i opadające. Moduł nie udostępnia lokalnych przekaźników, flag ani pomiarów temperatury. Wgrywanie aplikacji obsługuje GRYF Driver od 2.38.

## Aktualizacja R0806T-OLD przez RTI

Od **GRYF Driver 2.31**, **GRYFEXPERT 0.5.91** i **GRYFSMART-Programatora 2.0.33** można wgrywać aplikację do R0806T-OLD przez bramkę RTI. Wymagany bootloader **v12–v16-old644p** (ATmega644P, 11,0592 MHz). Program zapisuje 240 stron aplikacji do adresu 0xEFFF; bootloader od 0xF000 pozostaje chroniony. Nie trzeba zmieniać zgodnego bootloadera ani pliku HEX tylko z powodu użycia RTI.

1. W Integration Designer wybierz istniejący **GRYF Driver → Driver Utilities → Update Driver**, wskaż aktualny plik i **prześlij projekt do procesora RTI**.
2. W GRYFEXPERT wybierz **Bramka RTI → Aktualizacja firmware**. W samodzielnym programatorze wybierz **Sieć — RS232 / ETH / RTI → Bramka RTI**.
3. Podaj adres IP RTI, edytowalny port (domyślnie **4211**), identyfikator i klucz parowania zgodne z sekcją **Konfiguracja przez GRYFEXPERT** w driverze. Przed użyciem programatora rozłącz GRYFEXPERT; bramka obsługuje jednego klienta.
4. Wykryj CHAIN1 i wybierz moduł lub sprawdź całą sieć. Dostępny jest najnowszy HEX z GitHuba oraz ręczny wybór pliku dla jednego modułu. RTI nie zajmuje pozycji w łańcuchu: pierwszy moduł za portem COM jest pozycją 1.

Program sprawdza model, MCU, pozycję i bootloader, a po zapisie CRC całego obrazu, start aplikacji i jej wersję. W CHAIN1 utrata potwierdzenia zapisu strony uruchamia odczyt kontrolny 256 bajtów. Przy zerwaniu połączenia blokada właściwego celu pozostaje w RTI. Połącz ponownie, wykryj CHAIN1 i dokończ zapis tego samego modułu. Nie usuwaj blokady ręcznie. Kopia całej pamięci i nadawanie ID w programatorze są niedostępne w trybie RTI.

**Podczas aktualizacji zapewnij ciągłe zasilanie.** Sterowanie z paneli jest wstrzymane na czas sesji; po nieukończonym Flash pozostaje zablokowane do poprawnego zakończenia. Testy z lokalnym symulatorem nie zastępują sprawdzenia konkretnej instalacji.

## Odczyt temperatury przy starcie

Od **GRYF Driver 2.29** synchronizacja przy starcie procesora oraz po zakończeniu sesji GRYFEXPERT odpytuje **wszystkie obsługiwane kanały temperatury**, również nieprzypisane do regulatorów. Zapytania są wysyłane co **0,1 s**, od ostatniego skonfigurowanego modułu do ID 1, po odczycie wyjść, rolet, PWM, wejść i flag.

| Moduł | Kanały temperatury | Firmware obsługujący odczyt |
|---|---|---|
| R0806T | 1–2 | **40 lub nowszy** |
| R0808 | 1–2 | 38 lub nowszy |
| R0808-STM | 1–2 | 4 lub nowszy |
| ETH0606T | 1–5 | **38 lub nowszy** |
| ETH-Mini-0404T (ID 1) | 1–4 | **10 lub nowszy** |

Komenda `AT+ReadTemp=ID,czujnik,suma<CR>` zwraca `T=ID,czujnik,temperatura<CR>`, gdzie temperatura jest liczbą całkowitą w dziesiątych częściach °C, np. `231` oznacza **23,1 °C**, a `-5` oznacza **−0,5 °C**. Suma to ID + numer czujnika. Odpowiedź jest wysyłana także wtedy, gdy temperatura się nie zmieniła. Automatyczne raportowanie zmian pozostaje aktywne. Brak prawidłowego pomiaru nie jest zastępowany zerem.

S0804, S0804-OLD, R0806T-OLD, LED0812-STM i starsze bramki ETH-Mini-0404T (FW 1–8) nie udostępniają lokalnego pomiaru temperatury i są pomijane. Historyczne typy 2/3 oraz mapowanie STM jako R0808 zachowują odczyt dwóch kanałów. Liczba modułów i ich typy muszą odpowiadać instalacji.

W **Driver Properties → Regulator temperatury N** przypisz właściwy **moduł pomiaru** i **numer czujnika**. Na stronie OGRZEWANIE połącz pole tekstowe z **Regulatory temperatury → Regulator N → Temperatura mierzona** (`TemperaturaMierzona_RegN`). Aktualizacja drivera nie zmienia przypisania czujników w projekcie. Samo wgranie drivera 2.29 nie dodaje obsługi zapytania do starszego firmware R0806T ani ETH0606T — wymagają wskazanej aktualizacji.

## Samodzielne czujniki temperatury — opcjonalny podgląd

Od wersji 2.30 można wyświetlać do **35 nazwanych pomiarów** bez tworzenia regulatorów i bez przypisywania wyjść. Domyślna liczba wynosi **0**, a każda pozycja jest domyślnie nieaktywna, więc aktualizacja istniejącego projektu nie dodaje pomiarów automatycznie.

1. W **Driver Properties → Czujniki temperatury** ustaw liczbę potrzebnych pozycji.
2. W **Czujnik temperatury N** ustaw **Czujnik aktywny: Tak**, wpisz nazwę i opcjonalny opis.
3. W **Moduł pomiarowy** wybierz ID i nazwę skonfigurowanego modułu, np. **ID 5: Garaż**, a w **Numer czujnika** wybierz kanał. Dla ETH-Mini-0404T wybierz ID 1 i kanał 1–4, dla ETH0606T kanał 1–5. Driver sprawdza typ, ID i kanał. Błędne przypisanie pozostawia **—** i **Pomiar dostępny = false**.
4. Na panelu powiąż pole tekstowe przez **Variable → GRYF Driver → Czujniki temperatury / N: nazwa → Temperatura**. Tekst zawiera jednostkę, np. **23,1 °C**; nie dopisuj drugiego °C.

| Zmienna | Znaczenie |
|---|---|
| `DisplayTempValueN` | Temperatura z jednym miejscem po przecinku i jednostką, np. −0,1 °C; przed poprawnym odczytem **—**. |
| `DisplayTempLabelN` | Nazwa nadana czujnikowi. |
| `DisplayTempInfoN` | Opcjonalny opis czujnika. |
| `DisplayTempValidN` | Wartość logiczna potwierdza odbiór poprawnego pomiaru od startu drivera lub ostatniej synchronizacji. Dla ETH-Mini-0404T uwzględnia też utratę pomiaru lub brak kolejnych raportów przez 36 s. |

R0806T, R0808 i R0808-STM udostępniają kanały **1–2**, ETH-Mini-0404T **1–4**, a ETH0606T **1–5**. Ten sam kanał może obsługiwać samodzielny wskaźnik i regulator. Przy starcie drivera oraz po sesji GRYFEXPERT odczytywane są wszystkie kanały obsługiwanych modułów. Dalej wskazania aktualizują raporty **T=** wysyłane przez moduły przy zmianach. ETH-Mini-0404T ponawia raporty co około 12 s także przy stałej temperaturze. Nieprawidłowe źródło lub wartość poza zakresem −55,0…125,0 °C nie daje pozornego zera.

Odczyt przy starcie wymaga firmware z ReadTemp: **R0806T 40+, R0808 38+, R0808-STM 4+, ETH0606T 38+, ETH-Mini-0404T 10+**. S0804, S0804-OLD, R0806T-OLD, LED0812-STM i starsze bramki ETH-Mini-0404T (FW 1–8) nie udostępniają lokalnego pomiaru.

## Zakres aktualizacji Flash przez bramkę RTI

| Model | Aktualizacja aplikacji przez GRYF Driver 2.39 i GRYFEXPERT 0.5.135 |
|---|---|
| R0806T, R0808 | v11-chain1, v13-chain1-jtag-off, v14-chain2-jtag-off |
| S0804, S0804-OLD-1284 | Bootloader S0804. Aplikacja musi odpowiadać układowi wyjść. Wybierz właściwy model z listy. |
| R0806T-OLD | v12–v16-old644p, aplikacja do 0xEFFF |
| S0804-OLD | v1-s0804-old lub v2-s0804-old, aplikacja do 0xDFFF |
| R0808-STM | v1-stm32-chain1, v2-stm32-basic lub v3-stm32-basic. Do ochrony programów BASIC wymagana wersja co najmniej v2. |
| LED0812-STM | v1-stm32-led lub v2-stm32-led |
| ETH0606T, ETH-Mini-0404T | Własną aplikację bramki aktualizuje się osobno w GRYFEXPERT lub Programatorze przez GFN1. |

**Wybór protokołu jest automatyczny.** Driver zachowuje zgodność ze starszymi klientami CHAIN1. GRYFEXPERT 0.5.135 sprawdza obsługę CHAIN2 w driverze i odpowiedź bootloadera na próbę przesłaną rzeczywistą trasą. Brak potwierdzenia oznacza powrót do CHAIN1 przed rozpoczęciem zapisu, po ponownym sprawdzeniu celu. Napis CHAIN1 w Discovery jest prawidłowy także dla szybkich bootloaderów. O użytym protokole informuje dziennik aktualizacji.

W CHAIN2 cztery fragmenty po 64 bajty tworzą jedną stronę. Potwierdzenie dotyczy całej strony. Przy braku odpowiedzi program ponawia ją w całości. Puste odcinki są przesyłane oddzielną komendą. W CHAIN1 po utracie potwierdzenia zapisu program odczytuje stronę. Obie ścieżki wymagają sprawdzenia CRC całej aplikacji i rozpoznania właściwego modułu po jego uruchomieniu.

Testy wydania 2.30 obejmują rzeczywisty kod drivera i programatora połączone przez lokalny symulator TCP/RS232: pełny obraz, utratę potwierdzenia zapisu strony, zerwanie sesji i wznowienie, weryfikację CRC, ochronę bootloadera oraz blokadę innego celu. Wyniki symulacji nie stanowią potwierdzenia konkretnej instalacji: potrzebne są właściwe połączenie, bootloader i ciągłe zasilanie.

## Ikona trybu programisty — GRYFEXPERT

Od wersji **2.28** wybierz w zmiennych drivera **GRYF Driver → Bramka GRYFEXPERT → Tryb programisty: GRYFEXPERT połączony**. Jest to zmienna bool `ExpertBridgeActive`: **true** oznacza aktywne, uwierzytelnione połączenie GRYFEXPERT; **false** — brak sesji.

W Integration Designer dodaj na stronie telefonu ikonę serwisową (np. klucz) lub przycisk z napisem **TRYB PROGRAMISTY**. W **Tag Editor → Variable → Global** przypisz tę zmienną do **Visible**, aby pokazywać ikonę tylko podczas sesji, albo do **Reversed**, aby przełączać jej wygląd Normal/Active. Dla stanu Active ustaw wyraźne podświetlenie i napis **GRYFEXPERT połączony — sterowanie wstrzymane**. To wskaźnik stanu; nie przypisuj mu komendy do modułu. Sam driver udostępnia zmienną, a położenie i grafikę ikony wybiera się w projekcie panelu.

W **Driver Events → Bramka GRYFEXPERT** są dostępne:

- **GRYFEXPERT połączony — włączono tryb programisty** (`ExpertBridgeConnected`);
- **GRYFEXPERT rozłączony — zakończono sesję programisty** (`ExpertBridgeDisconnected`).

Zdarzenia uruchamiają makro raz przy zmianie sesji. Bool jest aktualizowany przed zdarzeniem. Sam start drivera, wykrywanie RTI w sieci, błędny klucz i odrzucony drugi klient nie generują zdarzenia połączenia. Rozłączenie TCP albo brak heartbeat przez ponad 10 sekund ustawia false i generuje zdarzenie rozłączenia. Dotychczasowe przypisania zmiennej **Trwa konfiguracja GRYFEXPERT** nadal działają — jej identyfikator nie zmienił się.

**Podczas połączenia GRYFEXPERT sterowanie z panelu RTI jest wstrzymane.** Po zakończeniu konfiguracji kliknij **Rozłącz** w GRYFEXPERT. Wygaśnięcie ikony oznacza koniec sesji; po przerwanej aktualizacji Flash blokada sterowania może pozostać aktywna. Jej przyczynę pokazuje zmienna tekstowa **Status bramki** i trzeba dokończyć aktualizację. Nie używaj zdarzenia rozłączenia do wymuszania ruchu ani omijania tej blokady.

## Sterowanie wyjściami przekaźnikowymi z przycisku

W makrze przycisku wybierz **Command → GRYF Driver → ID modułu: nazwa → Sterowanie wyjściami**. Następnie wybierz wyjście (lub wszystkie wyjścia) i akcję:

| Akcja | Działanie |
|---|---|
| **WŁĄCZ** | Włącza wybrane wyjście. |
| **WYŁĄCZ** | Wyłącza wybrane wyjście. |
| **PRZEŁĄCZ** | Zmienia stan wyjścia na przeciwny. |
| **WŁĄCZ NA CZAS (co 0,1 s)** | Włącza wyjście na podany czas, a następnie wyłącza. |

Te cztery akcje są dostępne dla **R0806T, R0808, ETH0606T, ETH-Mini-0404T, R0806T-OLD i R0808-STM**. R0808 i R0808-STM mają osiem wyjść, ETH-Mini-0404T ma cztery, a pozostałe modele po sześć. W **Driver Properties → Moduł N → Typ modułu** ustaw rzeczywisty model. Od tego ustawienia zależy menu komend. Moduły roletowe zachowują osobne funkcje sterowania roletami.

Dla akcji czasowej wpisz w **Czas [s]** np. `5,0` (5 sekund) lub `0,5` (pół sekundy). Zakres: **0,1–6553,5 s**, krok **0,1 s**; akceptowana jest kropka i przecinek. Dla WŁĄCZ, WYŁĄCZ i PRZEŁĄCZ pole czasu jest ignorowane. Odliczanie wykonuje moduł, nie procesor RTI. Ponowne wywołanie WŁĄCZ NA CZAS rozpoczyna odliczanie od nowa; zwykłe sterowanie WŁĄCZ/WYŁĄCZ/PRZEŁĄCZ anuluje ten timer.

R0806T, R0808 i R0808-STM oferują także **WŁĄCZ PO CZASIE** oraz **IMPULS PO OPÓŹNIENIU**. Dla impulsu wpisz `opóźnienie / czas włączenia`, np. `2,5 / 0,7`. Dostępność komend wymaga firmware modułu obsługującego odpowiednio `AT+Pulse` lub `AT+Timed`.

Wersja 2.26 naprawia błąd kompilacji warunków widoczności, przez który sterowanie wyjściami znikało z listy komend. Poprawka obejmuje również zależne od typu modułu pola konfiguracji, zdarzenia i zmienne. Gotowa paczka jest sprawdzana pod kątem zgodności widoczności z wybranym modelem.

Aktualizacja z wersji 2.25 zachowuje przypisania istniejących przycisków: wcześniejsze **Ustaw wyjscie** ma teraz nazwę **Sterowanie wyjściami**, z tym samym identyfikatorem funkcji i kodami akcji.

## Termostaty RTI — nastawy co 0,1 °C i ECO / COMFORT / NOC

W **Driver Properties → Ilość regulatorów temperatury** wybierz od 0 do 20 regulatorów. W sekcji **Regulator temperatury N** ustaw jego nazwę, czujnik temperatury, moduł i wyjście grzewcze oraz trzy niezależne nastawy:

| Preset | Wartość domyślna | Ustawienie w driverze |
|---|---|---|
| **ECO** | 17,0 °C | Temperatura ECO [°C] — krok 0,1 |
| **COMFORT** | 21,0 °C | Temperatura COMFORT [°C] — krok 0,1 |
| **NOC** | 19,0 °C | Temperatura NOC [°C] — krok 0,1 |

Wartości są osobne dla każdego regulatora. Można wpisać przecinek lub kropkę, np. `20,5` albo `20.5`. Zakres nastawy wynosi −55,0…125,0 °C, z krokiem 0,1 °C; dobierz temperaturę do instalacji. Wpis z większą liczbą miejsc dziesiętnych jest odrzucany podczas wywołania presetu.

W makrze przycisku wybierz **Reg. Temp. N → Ustaw temperaturę zadaną**, a następnie **Zwiększ o 0,1 °C**, **Zmniejsz o 0,1 °C**, **ECO**, **COMFORT** lub **NOC**. Trzy przyciski z presetami pozwalają natychmiast wybrać temperaturę z konfiguracji drivera. Preset zmienia nastawę; stan regulatora ustawia osobna funkcja **Regulator: ON / OFF / TOGGLE**.

Od wersji **2.27** w **Reg. Temp. N → Regulator: ON / OFF / TOGGLE** dostępne są **OFF**, **ON** oraz **PRZEŁĄCZ (TOGGLE)**. TOGGLE zmienia stan danego regulatora na przeciwny, więc jeden przycisk może go włączać i wyłączać. **OFF oraz TOGGLE przechodzący na OFF automatycznie wysyłają wyłączenie wyjścia przypisanego do regulatora**, także bez odczytu temperatury. ON przelicza regulację na podstawie ostatniego prawidłowego pomiaru; przed pierwszym pomiarem czeka na dane z czujnika. Podczas konfiguracji lub Flash przez GRYFEXPERT żądanie wyłączenia jest zapamiętywane i wysyłane po zwolnieniu połączenia.

Do podświetlenia przycisku regulatora przypisz **Variable → Reversed → GRYF Driver → Reg. Temp. N → Stan regulatora On/Off**. Do kontrolki przekaźnika przypisz **Stan Wy** odpowiedniego modułu. Dotychczasowe identyfikatory pozostały bez zmian. Kody akcji to OFF = `0`, ON = `1` i TOGGLE = `2`.

Na panelu można wyświetlić **Temperaturę mierzoną**, **Temperaturę zadaną**, **Stan regulatora On/Off** oraz **Tryb temperatury** (`ECO`, `COMFORT`, `NOC`, `RĘCZNY`). Nastawa jest prezentowana z jednym miejscem po przecinku. Zmiana przyciskiem plus/minus ustawia tryb RĘCZNY. Obliczenia odbywają się w dziesiątych częściach stopnia, bez narastającego błędu zaokrągleń.

Zmiana nastawy od razu przelicza sterowanie włączonego regulatora na podstawie ostatniego prawidłowego pomiaru. Przed pierwszym odczytem oraz po ponownej synchronizacji driver czeka na nowy pomiar. Podczas sesji konfiguracji lub Flash przez GRYFEXPERT nie wysyła poleceń termostatu do modułów.

Regulator działa w procesorze RTI. Zachowano dotychczasową regulację ON/OFF bez histerezy: poniżej nastawy włącza wyjście, powyżej wyłącza, a przy równej temperaturze pozostawia stan wyjścia. Dokładność **nastawy** 0,1 °C nie oznacza dokładności pomiarowej czujnika. Po restarcie RTI nastawa wraca do 21,0 °C w trybie RĘCZNYM; wartości trzech presetów pozostają zapisane w konfiguracji projektu.

Aktualizacja zachowuje identyfikatory funkcji i zmiennych oraz działanie zapisanych akcji ±1/±2 °C i ECO. Po **Driver Utilities → Update Driver** sprawdź wcześniejsze wartości ECO — pole przyjmuje teraz również część dziesiętną — oraz ustaw COMFORT i NOC. Następnie zapisz projekt i prześlij go do procesora RTI.

## Aktualizacja Flash przez RTI — GRYFEXPERT 0.5.135 / GRYF Driver 2.39

Użyj istniejącego ekranu **Aktualizacja firmware**. Połączenie jest zapisane w projekcie; odczyt wersji, pobranie najnowszego HEX, kontrola SHA-256, zapis i weryfikacja mają ten sam przebieg dla obsługiwanych połączeń COM, Ethernet ETH i bramki RTI.

1. W Integration Designer wybierz **Driver Utilities → Update Driver**, wskaż bieżący `GRYF.rtidriver`, a następnie prześlij projekt do procesora RTI. Zachowaj dotychczasową instancję i przypisania.
2. Włącz **Konfiguracja przez GRYFEXPERT**, wybierz właściwy COM i 115200 bit/s, 8N1. Port TCP pozostaje domyślnie **4211** i jest edytowalny. GRYFEXPERT łączy się do IP procesora RTI tym samym portem, identyfikatorem i kluczem parowania.
3. W GRYFEXPERT wybierz moduł i **Odczytaj wersję → Sprawdź i pobierz najnowszy wsad → Aktualizuj soft**. Możesz też wskazać lokalny HEX w istniejącej sekcji programatora. Program sprawdza model, MCU, rozmiar i sumy kontrolne przed zapisem.
4. Dla całej linii wybierz **Sprawdź całą sieć i pobierz najnowsze wsady**, a następnie **Aktualizuj wszystkie wymagające aktualizacji**. Moduły aktualizują się pojedynczo, od najdalszej fizycznej pozycji. Pozycja w przewodzie i ID modułu to odrębne wartości, obie w zakresie 1–35.
5. Po zakończeniu odczytaj konfigurację i zapisz projekt. Rozłącz GRYFEXPERT, aby RTI wznowiło sterowanie i synchronizację stanów.

Pierwsza instalacja bootloadera wymaga programatora ISP dla AVR lub ST-LINK dla STM32. Przez RTI wgrywasz aplikację. W razie przerwania zapisu wróć do tej samej pozycji i modelu. Po zakończeniu sprawdź komunikat potwierdzający wersję aplikacji.

**Podczas zapisu zapewnij ciągłe zasilanie.** Driver wstrzymuje swoje komendy i odpytywanie. Potwierdzenie CRC całego obrazu, uruchomienie aplikacji i odczyt jej tożsamości są wymagane do zakończenia sesji. W CHAIN2 można ponowić całą stronę po utracie potwierdzenia.

Jeżeli zapis zostanie przerwany, blokada sterowania pozostaje w pamięci trwałej RTI, również po restarcie procesora. Połącz GRYFEXPERT ponownie, wybierz ten sam moduł z projektu i ponów **Aktualizuj soft**. Wgrywanie rozpoczyna się od początku; nie jest to automatyczny powrót do poprzedniej aplikacji. Nie zmieniaj kolejności przewodów ani ID podczas odzyskiwania. Zmienna **Status bramki** pokazuje niedokończoną aktualizację. Nie usuwaj instancji drivera w celu obejścia blokady.

Sprawdzono pełne obrazy Flash w symulatorze z rzeczywistym kodem bramki RTI i klientem TCP, utratę potwierdzeń, przerwę TCP i blokadę po restarcie. Odbiór na fizycznym procesorze RTI i rzeczywistych modułach wymaga osobnego testu instalacyjnego.

## Menu S0804 — pięć pozycji

Po ustawieniu typu modułu **S0804**, w jego gałęzi ID dostępne są wyłącznie:

| Funkcja | Parametry i akcje |
|---|---|
| **Steruj roletą** | Roleta 1–4 oraz OTWÓRZ, STOP, ZAMKNIJ, ZAMKNIJ-STOP, OTWÓRZ-STOP, STEP. **Bez pola czasu/procentu.** |
| **Steruj roletą (czas / procent)** | Roleta 1–4, akcja OTWIERAJ PRZEZ (dokładność 0,1 s), ZAMYKAJ PRZEZ (dokładność 0,1 s) albo USTAW POZYCJĘ %, oraz jedna wartość czasu/procentu. |
| **Ustaw czasy przejazdu rolety** | Roleta 1–4 oraz czasy pełnego otwierania i zamykania w sekundach co 0,1 s. |
| **Zapisz konfigurację do modułu** | Bez dodatkowych parametrów; zapis ustawień modułu w EEPROM. |
| **Ustaw flagę** | Flaga 1–8 oraz USTAW, SKASUJ albo PRZEŁĄCZ. |

Nazwy rolet i flag pochodzą z konfiguracji drivera, również po imporcie nazw z GRYFEXPERT. W drugiej funkcji wpisz np. `11,1` lub `11.1` dla 11,1 sekundy albo `50` dla 50% otwarcia. Czas ma zakres 0,1–655,3 s, krok 0,1 s; procent jest całkowity, 0–100%. **0% oznacza zamknięcie, 100% pełne otwarcie.** Wpis `11,11` nie spełnia kroku czasu.

Zmiana dotyczy wyłącznie menu poleceń S0804. Pozostałe typy modułów zachowują swoje funkcje i parametry. Z listy wyboru S0804 ukryto pełne listy zgodności, odczyt ręczny, osobne komendy otwierania/zamykania na czas i pozycję oraz polecenia komponentu. Zachowano ich identyfikatory i procedury wykonawcze dla wcześniejszych powiązań. Przy edycji makra wybierz jedną z pięciu pozycji powyżej. Po **Driver Utilities → Update Driver** sprawdź istniejące makra; nie usuwaj instancji drivera.

Zmienne stanu i automatyczne odczyty nadal są dostępne. Wersja firmware S0804 pozostaje **38**; jeśli moduł ma już tę wersję, nie trzeba ponownie wgrywać HEX.

## Ruch rolety przez zadany czas

Dla **OTWIERAJ PRZEZ** i **ZAMYKAJ PRZEZ** wpisz czas w sekundach co **0,1 s**, w zakresie **0,1–655,3 s**, np. `0,1`, `1,2` albo `1.2`. Czas odmierza moduł S0804; po jego upływie zatrzymuje napęd. Przerwa przy zmianie kierunku nie skraca zadanego czasu ruchu. Czasy ułamkowe i dłuższe niż 255 s wymagają **firmware S0804 38 lub nowszego**. Pełne sekundy 1–255 nadal używają dotychczasowego polecenia i działają także ze starszym firmware obsługującym te akcje. Dla USTAW POZYCJĘ wpisz całkowite 0–100%.

W funkcji **Steruj roletą (czas / procent)** wspólne pole wartości przyjmuje tekst. Wpis `10` nadal oznacza 10 sekund. Po aktualizacji istniejącego projektu sprawdź wartości parametrów zapisanych makr.

## Konfiguracja przez GRYFEXPERT — driver RTI 2.39 / GRYFEXPERT 0.5.89 lub nowszy

<!-- RTI-METADATA:BEGIN -->
**GRYF Driver v2.39** · Copyright: 29/12/2026 GRYF
<!-- RTI-METADATA:END -->

Połączenie: **GRYFEXPERT → adres IP procesora RTI + port TCP → RS232 → port 0 pierwszego modułu GRYF**. Odpowiedzi wracają tą samą drogą. Moduł ETH nie jest wymagany. RTI działa jako serwer ze stałym adresem IP; GRYFEXPERT inicjuje połączenie jako klient.

### Ustawienia drivera RTI

W Integration Designer zaktualizuj driver do **2.39**. Wybierz **RS-232**, port procesora połączony z GRYF i **115200, 8N1**. W osobnej sekcji **Konfiguracja przez GRYFEXPERT**:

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

Zmienne **Status bramki** oraz **Tryb programisty: GRYFEXPERT połączony** można umieścić na panelu RTI. Port i klucz są ustawieniami konkretnej instalacji. Używaj mostu w zaufanym LAN; transmisja nie jest szyfrowana i portu nie należy przekierowywać z Internetu.

**Zmiana względem 0.5.51 / 2.13:** kierunek zestawiania połączenia został odwrócony na GRYFEXPERT → RTI. Zaktualizuj obie strony. Stary klucz i numer portu można zachować, ale w projekcie GRYFEXPERT trzeba podać adres RTI i ponownie potwierdzić przypisanie modułów do połączenia. Testy obejmują symulację RTI i rzeczywiste połączenia TCP na komputerze; test instalacyjny na fizycznym RTI pozostaje do wykonania.

## Akcje rolet S0804 — RTI 2.39

Driver RTI oferuje dziewięć wspólnych akcji: OTWÓRZ, STOP, ZAMKNIJ, ZAMKNIJ-STOP, OTWÓRZ-STOP, STEP (OTWÓRZ → STOP → ZAMKNIJ → STOP), OTWIERAJ PRZEZ, ZAMYKAJ PRZEZ oraz USTAW POZYCJĘ %. Czas obu akcji czasowych podaje się w sekundach co 0,1 s (0,1–655,3 s). Pełny przejazd i STEP zatrzymują się po czasie ustawionym w S0804; STOP i ponowne wywołanie kierunku podczas ruchu zatrzymują napęd. Kod 6 jest zachowany jako zgodny alias STEP.

## Synchronizacja stanów

Po starcie driver wysyła zapytania co **0,1 s**. Każdy etap przechodzi od najwyższego skonfigurowanego ID do ID 1:

1. Wyjścia przekaźnikowe R0806T, R0808, ETH0606T i ETH-Mini-0404T (`GetOut`).
2. Rolety S0804: stan zbiorczy (`StanRol`) oraz szczegółowy stan czterech napędów (`GetRolState`).
3. PWM modułów R0806T i 12 kanałów każdego LED0812-STM (`GetPWM`).
4. Wejścia (`GetInputs`).
5. Flagi wirtualne (`GetFlags`) w obsługujących je modułach.
6. Temperatury wszystkich wyposażonych modułów (`ReadTemp`). R0806T, R0808 i R0808-STM korzystają z kanałów 1–2, ETH-Mini-0404T z kanałów 1–4, a ETH0606T z kanałów 1–5. Wymagane wersje firmware podano w tabeli odczytu temperatury.

Sekwencja korzysta z liczby i modeli modułów ustawionych w Driver Properties; nie wykrywa samoczynnie nowych ID. Dotyczy TCP i RS-232. Odczyty nie zmieniają wyjść. Polecenia użytkownika mają pierwszeństwo i mogą wydłużyć synchronizację. Odpytywanie w tle nie wtrąca zapytań do sekwencji startowej.

### Odświeżanie podczas pracy

Po zakończeniu sekwencji startowej działa **jeden cykl: co 10 sekund kolejny moduł**. Po 10 s odpytywany jest ID 1, po 20 s ID 2, następnie kolejne ID, a po ostatnim cykl wraca do ID 1. Pełny obieg N modułów trwa N × 10 s.

Dla wybranego ID driver kolejkuje odczyty wyjść (dla S0804 stan rolet), PWM dla R0806T, wejść oraz flag. Dla LED0812-STM odczytuje 12 kanałów PWM i 8 wejść. Komendy są wysyłane kolejno przez wspólną kolejkę transmisji. Usunięto wcześniejsze osobne cykle 8,1 s i 10,504 s. Raporty asynchroniczne modułów oraz szczegółowe odświeżanie rolet pozostają aktywne.

Brak odpowiedzi lub błąd pojedynczej transmisji nie blokuje następnych modułów. Wyświetlenie stanu wymaga odpowiedzi modułu. Restart drivera ponawia pełną sekwencję startową; samo ponowne połączenie TCP nie uruchamia osobnej sekwencji.

## Instalacja sterownika

Aktualna paczka ma nazwę **GRYF Driver**. Numer wersji w polu Version i nagłówku pomocy oraz data Copyright są synchronizowane przy budowaniu wydania. Zachowano poprawkę importu z wersji 2.17 oraz identyfikatory używane w projektach. Wersja 2.34 zmienia działanie dawnej akcji SendStatusMail. W Integration Designer wybierz istniejącą instancję **GRYF → Driver Utilities → Update Driver** i wskaż nowy `GRYF.rtidriver`. Nie usuwaj istniejącej instancji. Nazwa instancji zapisana wcześniej w projekcie może wymagać osobnej zmiany na **GRYF Driver**.


Stały adres bieżącej paczki: **[GRYF.rtidriver](https://raw.githubusercontent.com/GRYF-SMART/gryfsmart-firmware/main/RTI/GRYF.rtidriver)**.

1. Pobierz driver z linku na górze.
2. W Integration Designer dodaj go w sekcji **Drivers**. Przy aktualizacji istniejącej instancji wybierz **GRYF → Driver Utilities → Update Driver**.
3. W **Driver Properties** wybierz TCP/IP lub RS-232, parametry połączenia, liczbę modułów, ID i modele.
4. Przypisz funkcje i zmienne do panelu. Zapisz projekt i prześlij go do procesora RTI.

Obsługiwane moduły: R0806T, R0808, ETH0606T i S0804. Dostępne są osobne funkcje wyjść, flag i PWM; akcje czasowe co 0,1 s; rampa PWM; diagnostyka modułów; sterowanie i stany rolet, dziewięć akcji z parametrami czasu/pozycji, cel, ruch, pozostały czas oraz ważność danych.

## Gotowy komponent rolety

**[Pobierz komponent](https://raw.githubusercontent.com/GRYF-SMART/gryfsmart-firmware/main/RTI/GRYF-Komponent-Rolety.zip)** — jeden Viewport z przyciskami GÓRA, STOP, DÓŁ, NA PROCENT i STEP, procentem i stanem. Widoczność poszczególnych przycisków jest konfigurowalna. Przycisk procentowy wywołuje ustawiony preset. [Instrukcja komponentu](KOMPONENT-ROLETY.md).

## Import nazw z GRYFEXPERT

1. Zapisz nazwy wejść, wyjść, PWM i flag w projekcie GRYFEXPERT.
2. W RTI wybierz **Driver Utilities → Export Configuration** i zapisz `.driverconfig` dla właściwej instancji GRYF Driver lub GRYF ETH Driver. Każdą linię eksportuj oddzielnie.
3. W GRYFEXPERT użyj eksportu nazw RTI w menu **Plik**, wskaż wyeksportowany plik i zapisz wynik.
4. Zaimportuj wynik do tej samej instancji w RTI. Sprawdź zgodność ID, typów i liczby modułów.

[Pełna instrukcja: nazwy, stany S0804, komunikacja i diagnostyka](INSTRUKCJA.md).




## Zgodność integracji — 2026-11-28

RTI 2.23, HA 0.3.16 i GRYFEXPERT 0.5.87 obsługują osiem modeli i adresy 1–35. Poprawiono RulePulse w HA, odczyt histerezy 0 i walidację mieszanej magistrali. Firmware pozostaje bez zmian. [Pełna tabela komend, ograniczenia i instrukcja aktualizacji](https://github.com/GRYF-SMART/gryfsmart-firmware/blob/main/PROTOKOL/COMPATIBILITY.md).


## Aktualizacja S0804-OLD przez RTI (30.11.2026)

GRYFEXPERT 0.5.88 i GRYF Driver 2.24 umożliwiają aktualizację S0804-OLD z firmware 1 do 2 przez RTI, także w środku mieszanej linii. Wymagany bootloader v1-s0804-old. Istniejące pliki HEX aplikacji 2 i bootloadera pozostają bez zmian. Zaktualizuj driver w Integration Designer i prześlij projekt do procesora. Starszy driver zostanie wykryty przed rozpoczęciem zapisu. Testy programowe obejmują pełny obraz, utratę potwierdzenia, zerwanie TCP, odzyskiwanie i ochronę bootloadera; test fizycznej instalacji pozostaje do wykonania.


## Archiwalne projekty z ID 95

W instalacjach DUINO, w których adres lokalny wynika z ostatniej części adresu IP, np. ID 95, zachowaj [GRYF ETH0606T Driver 1.1](GRYF-ETH0606T.rtidriver) do czasu migracji. Przed przejściem na GRYF ETH Driver 2.2 sprawdź adresy urządzeń i przenieś powiązania paneli. W nowej linii bramka zajmuje ID 1.


[1. Aplikacja GRYFEXPERT](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/GRYFSMART) · [2. GRYFSMART-Programator](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/AKTUALIZATOR) · [3. Driver Home Assistant](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/HOME-ASSISTANT) · [4. Driver RTI](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/RTI) · [GRYF ETH Driver](https://github.com/GRYF-SMART/gryfsmart-firmware/blob/main/RTI/GRYF-ETH.md) · [5. Instalator Bootloader](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/BOOTLOADER) · [6. Protokół GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/PROTOKOL) · [7. System i moduły GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/SYSTEM)
