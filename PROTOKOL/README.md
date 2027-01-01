# 6. Protokół GRYFSMART — szybka integracja

**GRYFSMART wykorzystuje otwarty, tekstowy protokół komunikacyjny.** Polecenia mają postać ciągów znaków ASCII zakończonych znakiem powrotu karetki **CR (`0x0D`, zapisywanym jako `<CR>`)**. Protokół umożliwia wysyłanie komend sterujących, odczytywanie stanu i konfiguracji modułów oraz odbieranie **asynchronicznych raportów zdarzeń** — na przykład zmiany stanu wyjścia, aktywacji wejścia lub nowej wartości temperatury. Raporty te mogą docierać niezależnie od odpowiedzi na zapytania, dlatego integracja powinna stale obsługiwać odbiór danych.

System można skonfigurować i połączyć z innym systemem za pomocą złącza **RS-232** oraz **Ethernet TCP/IP**, podając adres IP bramki i numer portu TCP.

**[Pobierz przykład klienta TCP w Pythonie](https://raw.githubusercontent.com/GRYF-SMART/gryfsmart-firmware/main/PROTOKOL/przyklad_tcp.py)** · **[Pełny katalog komend](../docs/README.md)** · **[Przykłady konfiguracji instalacji](../docs/PRZYKLADY.md)**

Ten przewodnik pokazuje drogę od połączenia do sterowania i odbioru stanów w innym urządzeniu: kontrolerze, panelu, aplikacji lub systemie automatyki. Dotyczy nowego protokołu AT modułów GRYF. Przykładowe ID trzeba zastąpić adresami własnych modułów; pokazane odpowiedzi są ilustracjami, nie odczytami urządzeń.

## 1. Połączenie

### RS-232 — parametry komunikacji

| Parametr | Ustawienie |
|---|---|
| Prędkość | **115200 bit/s** |
| Liczba bitów danych | **8** |
| Parzystość | **Brak (N)** |
| Bity stopu | **1** |
| Kontrola przepływu | **Brak** — bez RTS/CTS i XON/XOFF |
| Typ interfejsu | **RS232** |
| Sygnały | TX, RX i masa sygnałowa GND; TX jednej strony połącz z RX drugiej według opisu złącza |
| Zakończenie komendy | CR, bajt `0x0D` |
| Zakończenie odpowiedzi | CR lub CRLF — odbiornik obsługuje oba warianty |

### Ethernet — adres IP i port

| Transport | Parametry | Zastosowanie |
|---|---|---|
| RS-232 | 115200 bit/s, 8N1, bez kontroli przepływu | Port logiczny 0 pierwszego modułu; kolejne moduły przez port 1 |
| ETH0606T | TCP do IP bramki; 5000 dla integracji, 5002 dla konfiguratora w aktualnym firmware | Ta sama składnia AT, bramka do RS-232 |
| ETH-Mini-0404T | Domyślnie `192.168.1.201:5002`, jeden klient | Most AT do RS-232, 4 wyjścia i 4 czujniki na ID 1 |

TCP 5001 jest portem bootloadera, **nie** portem normalnego sterowania. RS-232 wymaga właściwego interfejsu elektrycznego, nie bezpośredniego UART TTL.

Utrzymuj połączenie TCP zamiast otwierać nowe dla każdej komendy. Połącz moduły liniowo, nadaj unikalne ID 1–35 i przechowuj mapę ID → model. ID modułu nie jest adresem IP. Nie używaj `Search` jako odczytu: nadaje ID i zapisuje EEPROM. Do odczytu identyfikacji służy `Info`; szczegóły trasowania i Discovery opisuje [dokumentacja sieci](../docs/komendy-wspolne.md).

## 2. Ramki i sumy

Wysyłaj ASCII, bez spacji, zakończone **CR (0x0D)**. Przykład w kodzie: `b"AT+GetOut=2\r"`. Zapis `<CR>` poniżej oznacza bajt, nie tekst do wysłania.

Odbieraj linie zakończone CR z opcjonalnym LF. Akceptuj raporty przekaźników `O=` i `o=`. Odczyt z gniazda może zawierać pół ramki, kilka ramek lub końcówkę poprzedniej. Zachowuj bufor między odczytami i rozdzielaj dopiero po terminatorze.

Niektóre komendy mają **SUMA**: zwykłą sumę wcześniejszych pól liczbowych w zapisie dziesiętnym. To nie CRC ani suma znaków ASCII. Przykład: `AT+RolAct=4,1,7,50,62`, bo 4+1+7+50=62. Nie dopisuj sumy do komend, które jej nie mają (`SetOut`, `GetOut`, `Pulse`, `Timed`).

## 3. Komendy sterujące — wysyłanie poleceń

| Funkcja | Komenda | Moduły |
|---|---|---|
| Włącz / wyłącz / przełącz przekaźniki | `AT+SetOut=ID,A1,...,AN` | R0806T, R0808, ETH0606T, ETH-Mini-0404T |
| Włącz przekaźnik na czas | `AT+Pulse=ID,WY,CZAS,RESTART` | R0806T, R0808, ETH0606T, ETH-Mini-0404T |
| Wyłącz po czasie / impuls z opóźnieniem | `AT+Timed=ID,WY,TRYB,OPÓŹNIENIE,CZAS_ON,RESTART` | R0806T i R0808 FW33+ |
| Włącz po czasie i pozostaw ON | `AT+Timed=ID,WY,3,OPÓŹNIENIE,0,RESTART` | R0806T FW35+ |
| Poziom PWM i rampa | `AT+PWM=ID,AKCJA,WARTOŚĆ[,RAMPA],SUMA` | R0806T |
| Ustaw / skasuj / przełącz flagę | `AT+SetFlag=ID,NR,AKCJA,SUMA` | R0806T, R0808, ETH0606T, S0804 z obsługą flag |
| Otwórz / zamknij / STOP / STEP / procent | `AT+RolAct=ID,NR,AKCJA,PROCENT,SUMA` | S0804 |

W przykładach ID 2 oznacza R0808, ID 3 oznacza R0806T, a ID 4 oznacza S0804. ETH-Mini-0404T obsługuje lokalne polecenia dla ID 1 i przekazuje komendy do modułów o ID 2–35 przez RS-232. Po każdym poleceniu obsłuż odpowiedź przed wysłaniem następnego. `RuleOK=ID` potwierdza przyjęcie, `RuleERROR=ID` odrzucenie.

### 3.1. Przekaźniki i czas

`AT+SetOut=ID,A1,...,AN` — akcja 0 pozostawia stan, 1 włącza, 2 wyłącza, 3 przełącza. **0 nie oznacza OFF.**

```text
AT+SetOut=2,1,0,0,0,0,0,0,0<CR>  R0808: włącz WY1
AT+SetOut=3,2,0,0,0,0,0<CR>      R0806T: wyłącz WY1
AT+Pulse=3,1,25,1<CR>             R0806T: włącz WY1 na 2,5 s
AT+Timed=3,1,3,50,0,1<CR>         R0806T FW35+: włącz WY1 po 5 s
AT+Timed=3,1,2,50,7,1<CR>         R0806T: impuls 0,7 s po 5 s
```

Komentarze po `<CR>` są objaśnieniem — nie wysyłaj ich. `Timed=ID,WY,TRYB,OPÓŹNIENIE,CZAS_ON,RESTART` używa dziesiątych części sekundy: 25 = 2,5 s. Tryb 1 wyłącza po opóźnieniu, 2 wykonuje opóźniony impuls, 3 włącza po opóźnieniu (wymaga firmware z tą funkcją). W trybie 3 obecny stan jest zachowany podczas oczekiwania, a po zakończeniu wyjście pozostaje ON.

Nie zakładaj, że każdy model/firmware obsługuje każdy tryb `Timed`. W przykładach celowo użyto R0806T FW35. `Pulse` jest dostępne także dla przekaźników R0808 i ETH0606T; nie steruj nim napędami S0804. RESTART=1 pozwala odnawiać timer. W ETH-Mini-0404T RESTART=0 blokuje ponowienie trwającego impulsu. Bezpośrednie WŁĄCZ, WYŁĄCZ lub PRZEŁĄCZ kończy odliczanie tego kanału. [Szczegóły Pulse](../docs/wyjscia-czasowe.md) · [Wyjścia i raporty](../docs/wyjscia-komendy.md).

### 3.2. PWM — R0806T

`AT+PWM=ID,AKCJA,WARTOŚĆ[,RAMPA],SUMA`.

```text
AT+PWM=3,4,60,10,77<CR>   ustaw 60%, rampa 1 s
AT+PWM=3,2,0,5<CR>       wyłącz
AT+PWM=3,1,0,4<CR>       włącz zapamiętany poziom
AT+PWM=3,3,0,6<CR>       przełącz z pamięcią
AT+GetPWM=3<CR>          odczytaj stan
```

Akcje: 0 bez zmian, 1 włącz zapamiętany poziom, 2 wyłącz, 3 przełącz z pamięcią, 4 ustaw procent. Rampa 0–50 w jednostkach 0,1 s. Dla przełączania bez pamięci sprawdź poziom: jeśli jest niezerowy, wyślij OFF; jeśli zero, wyślij ustawienie żądanego procentu. Jest to sekwencja klienta, nie nowy numer akcji protokołu.

Raport: `PWM=ID,POZIOM,CEL,ZAPAMIĘTANY,RAMPA_AKTYWNA,CZĘSTOTLIWOŚĆ_HZ`. [Pełny opis R0806T](../docs/R0806T.md).

### 3.3. Flagi — zmienne wirtualne

Moduł ma osiem flag w firmware obsługującym `SetFlag/GetFlags`. Bieżące wartości są w RAM i po restarcie wracają do zera. Nie są lampkami ani wyjściami fizycznymi.

```text
AT+SetFlag=3,1,1,5<CR>   ustaw flagę 1
AT+SetFlag=3,1,2,6<CR>   skasuj flagę 1
AT+SetFlag=3,1,3,7<CR>   przełącz flagę 1
AT+GetFlags=3,3<CR>      odczytaj flagi
Flags=3,5,8<CR><LF>      przykład: maska 5 = flagi 1 i 3 ustawione
```

SUMA w zapytaniu GetFlags to ID; w odpowiedzi to ID+MASKA. Bit 0 maski oznacza flagę 1. Po zmianie odczytaj `GetFlags`, zamiast zakładać otrzymanie osobnego zdarzenia o zmianie flagi.

### 3.4. S0804 — pełna obsługa rolety

#### Ruch czasowy co 0,1 s — firmware 38

`AT+RolTimed=ID,NR,KIERUNEK,CZAS,SUMA<CR>`: ID=1–35, NR=1–4, KIERUNEK=1 otwieranie albo 2 zamykanie, CZAS=1–6553 w jednostkach 0,1 s. SUMA=ID+NR+KIERUNEK+CZAS. Przykłady:

```text
AT+RolTimed=4,1,1,12,18<CR>   otwieraj roletę 1 modułu 4 przez 1,2 s
AT+RolTimed=4,1,2,1,8<CR>     zamykaj tę roletę przez 0,1 s
```

Moduł potwierdza przyjęcie przez `RuleOK=ID`; błędne parametry lub sumę odrzuca przez `RuleERROR=ID`. Silnik zatrzymuje się po zadanym czasie odmierzanym lokalnie, także gdy RTI nie wysyła kolejnych poleceń. Przerwa 0,3 s przy zmianie kierunku poprzedza ruch i nie jest wliczana do CZAS. Komenda nie zmienia pełnych czasów przejazdu `RolTime` ani zapisanej konfiguracji EEPROM. Wymaga poprawnie ustawionych czasów przejazdu. STOP anuluje ruch. Odczyt stanu: `AT+GetRolState=ID,NR,SUMA`.

Dotychczasowe `RolAct` 8 (otwieranie) i 10 (zamykanie) nadal przyjmują pełne sekundy 1–255. Nowa komenda nie zmienia jednostek istniejących reguł. Moduły pośrednie z aktualnym firmware przekazują ją bez interpretowania parametrów; firmware 38 jest wymagane na docelowym S0804.



`AT+RolAct=ID,ROLETA,AKCJA,PROCENT,SUMA`. ROLETA=1–4. Akcje: 1 OPEN, 2 CLOSE, 3 STOP, 4 OTWÓRZ+STOP, 5 STEP, 6 starszy alias STEP, 7 procent, 8 otwieranie przez czas, 9 ZAMKNIJ+STOP, 10 zamykanie przez czas. Dla akcji 8 i 10 czwarte pole to pełne sekundy 1–255; dla 7 procent 0–100; dla pozostałych 0.

```text
AT+RolTime=4,1,200,220,425<CR>  pełny przejazd: 20 s w górę, 22 s w dół
AT+SaveConfig=4,4<CR>          utrwal konfigurację
AT+RolAct=4,1,1,0,6<CR>        otwórz
AT+RolAct=4,1,3,0,8<CR>        STOP
AT+RolAct=4,1,2,0,7<CR>        zamknij
AT+RolAct=4,1,6,0,11<CR>       STEP
AT+RolAct=4,1,7,50,62<CR>      otwórz do 50%
AT+GetRolState=4,1,5<CR>       szczegółowy stan
AT+GetRolTime=4,1,5<CR>        czasy przejazdu
```

Komendy pokazują składnię, nie scenę do wysłania jedna po drugiej. Czasy `RolTime` ustawiaj na postoju. W aktualnym S0804 zakres wynosi 1–6553 (0,1–655,3 s), starsze wersje ograniczały go do 6000. Zmiana czasów i restart unieważniają pozycję. Pełny przejazd do końca przywraca jej znajomość; dopiero wtedy używaj pośrednich 1–99%. **0% zamknięta, 100% otwarta.** Pozycja jest estymacją czasową.

Odpowiedź: `RolState=ID,NR,STAN,ZNANA,POZYCJA,CEL,POZOSTAŁO,SUMA`.

| Pole | Znaczenie |
|---|---|
| STAN | 0 postój, 1 zamykanie, 2 otwieranie, 3 przerwa zmiany kierunku |
| ZNANA | 0 brak ustalonej pozycji, 1 pozycja znana |
| POZYCJA | 0–100%; wartość nieznaną traktuj jako niedostępną |
| CEL | 0–100%; 255 oznacza brak celu |
| POZOSTAŁO | Czas w jednostkach 0,1 s |
| SUMA | Suma wcześniejszych pól odpowiedzi |

Przykład poprawnej ramki: `RolState=4,1,2,1,35,70,82,195` = otwieranie, znana pozycja 35%, cel 70%, pozostało 8,2 s. Postój z celem i dodatnim czasem może oznaczać oczekiwanie na start. Sam STAN=0 nie dowodzi zakończenia dojazdu. „Zatrzymano po otwieraniu” klient wyznacza z poprzedniego potwierdzonego kierunku; po utracie komunikacji usuń tę pamięć.

STEP to cykl ruch/STOP/kierunek przeciwny/STOP, nie skok o określony procent. Raport `R=ID,S1,S2,S3,S4` informuje skrótowo o ruchu; do procentów odczytuj `GetRolState`. [Pełna specyfikacja](../docs/rolety-komendy.md).

## 4. Komendy pobierające stan i konfigurację

### 4.1. Wspólne dla modułów wykonawczych

Poniższe komendy dotyczą R0806T, R0808, S0804 i ETH0606T z firmware obsługującym daną funkcję. **Nie oznacza to broadcastu** — podaj ID jednego modułu i powtórz zapytanie dla kolejnych ID. ETH-Mini-0404T jest bramką i ma osobne komendy lokalne w tabeli 4.3.

| Odczyt | Przykład wysłania | Odpowiedź / wynik |
|---|---|---|
| Model i wersja firmware | `AT+Info=3` | `ID=3,FW=...,MODEL=R0806T,...` |
| Stan wszystkich wejść jednego modułu | `AT+GetInputs=3` | `I=3,S1,...,SN`; 0 rozwarte, 1 zwarte |
| Osiem flag wirtualnych | `AT+GetFlags=3,3` | `Flags=3,MASKA,SUMA` |
| Minimum, średnia i maksimum pętli | `AT+Loop=3` | `LOOP=3,N=...,MIN_US=...,AVG_US=...,MAX_US=...,SAT=...` |
| Liczniki i przyczyny restartów | `AT+ResetStats=3` | Raport diagnostyczny; odczyt nie zeruje liczników |
| Progi naciśnięcia wejścia 1 | `AT+GetKeyTime=3,1,4` | `KeyTime=3,1,SHORT,LONG,SUMA` |
| Konfiguracja reguły 1 | `AT+GetRule=3,1,4` | `Rule=...`; liczba pól zależy od modelu |
| Konfiguracja zdalnego slotu 1 reguły 1 | `AT+GetRuleRemote=3,1,1,5` | `RuleRemote=...`; typ określa znaczenie danych |

GetRule odczytuje konfigurację, a nie informację o aktualnym wykonywaniu reguły. Wszystkie przykłady wysyłaj z końcowym CR.

### 4.2. Odczyty zależne od modelu

| Moduł / funkcja | Przykład wysłania | Odpowiedź / znaczenie |
|---|---|---|
| R0808 — 8 przekaźników | `AT+GetOut=2` | `O=2,S1,...,S8` |
| R0806T — 6 przekaźników | `AT+GetOut=3` | `o=3,S1,...,S6` |
| ETH0606T — 6 przekaźników, przykładowo ID 1 | `AT+GetOut=1` | `O=1,S1,...,S6`; akceptuj również raporty `o=` |
| R0806T — aktualny PWM | `AT+GetPWM=3` | `PWM=3,POZIOM,CEL,ZAPAMIĘTANY,RAMPA_AKTYWNA,HZ` |
| R0806T — akcja PWM reguły 1 | `AT+GetRulePWM=3,1,4` | Konfiguracja PWM reguły; nie bieżąca jasność |
| S0804 — ruch czterech rolet | `AT+StanRol=4` | `R=4,S1,S2,S3,S4` |
| S0804 — pełny stan rolety 1 | `AT+GetRolState=4,1,5` | `RolState=...`: ruch, ważność pozycji, procent, cel, pozostały czas i suma |
| S0804 — czasy rolety 1 | `AT+GetRolTime=4,1,5` | `RolTime=4,1,OPEN,CLOSE,SUMA`; czasy co 0,1 s |

Temperatury i regulatory mają dodatkowe odczyty zależne od modelu oraz konfiguracji czujników: [R0806T](../docs/R0806T.md), [R0808](../docs/R0808.md), [ETH0606T](../docs/ETH0606T.md). Nie odpytuj funkcji nieobecnej w danym module, np. GetPWM w S0804.

### 4.3. ETH-Mini-0404T — lokalny odczyt i sterowanie

| Komenda przez RS-232 | Wynik |
|---|---|
| `AT+Find=1` | `AT+Find=1,12,ETH-Mini-0404T` dla firmware 12 |
| `AT+GetOut=1` | `O=1,1,0,0,0` przy włączonym pierwszym wyjściu |
| `AT+ReadTemp=1,1,2` | `T=1,1,215` dla 21,5 °C na pierwszym kanale |
| `AT+ReadTemp=1,4,5` | Odczyt czwartego czujnika. Ostatnie pole to suma ID i numeru kanału |
| `AT+Net=1` lub `AT+NetFind` | Adres IP, maska, brama, DNS i stan W5500 |

Odczyt wyjść i temperatur działa też przez TCP 5002. Gdy czujnik nie dostarczył poprawnego pomiaru, `AT+ReadTemp` zwraca `RuleERROR=1`. Stan przekaźników i rolet za bramką odczytuj komendami do ich własnych ID.

Polecenie `AT+SetOut=1,1,0,0,0` włącza wyjście 1 i pozostawia pozostałe bez zmian. Polecenie `AT+Pulse=1,4,25,1` włącza wyjście 4 na 2,5 s. Każdy pomiar w ramce `T` jest wyrażony w dziesiątych częściach stopnia. Przy stałej temperaturze bramka ponawia poprawne raporty co około 12 s. Wartość `-1270` oznacza utratę wcześniej dostępnego pomiaru.

Polecenia `AT+NetFind` i `AT+Net=1` wyślij przez RS-232. [ETH-Mini-0404T](../SYSTEM/ETH-Mini-0404T.md) z bootloaderem v2 lub v3 korzysta z parametrów IP zapisanych w EEPROM. Portem bootloadera jest TCP 5001. Wersja 9 aplikacji zwracała wcześniejszy identyfikator modelu. Wersje 1–8 działają jako most bez lokalnych wyjść i czujników.

#### Powiązania między gałęziami przez UDP 5003

**Przykład**. Przycisk ID 10 z gałęzi A ma włączyć WY1 w R0808 o ID 5 w gałęzi B. Adresy bramek to `192.168.1.201` i `192.168.1.202`. Sterownik 10 zachowuje numer powiązania 27 w slocie reguły. Obie bramki muszą mieć zgodny wpis. Komputer może pozostać wyłączony po zakończeniu konfiguracji.

| Moduł i minimalny firmware | Funkcja |
|---|---|
| R0808 45, R0806T 47, S0804 46, R0808-STM 14, LED0812-STM 6 | Wywołanie powiązania ze slotu typu 10. OLD nie wysyłają takich akcji. |
| ETH0606T 47 i ETH0812-STM 3 | Do 64 wpisów TX i RX łącznie. GRYFEXPERT dopuszcza odpowiednio do 8 i 32 innych bramek. Źródłem może być również lokalna reguła bramki. |
| ETH-Mini-0404T 13 | Cztery wpisy łącznie i jedna druga bramka. Nadawcą jest sterownik RS-232. Gdy po którejkolwiek stronie jest Mini, wybierz wyłącznie włączenie albo wyłączenie przekaźnika. |

W GRYFEXPERT 0.5.141 wybierz **Inne moduły → Między gałęziami** w regule. Po dodaniu akcji zapisz projekt i wybierz **Podgląd i wyślij**. Po potwierdzeniu program sprawdzi bramki przez TCP, dopisze brakujące wpisy RX i TX i zweryfikuje je przed wysłaniem reguły. Zachowa istniejące wpisy. Przy konflikcie numeru zatrzyma wysyłkę. Odczyt samego sterownika zwraca jedynie numer powiązania. Ręczny zapis w **Narzędzia → Powiązania UDP** zastępuje całą tabelę i może usunąć wpisy spoza projektu.

Przykład ramek serwisowych dla powiązania 27, z sumą wszystkich poprzednich liczb dziesiętnych na końcu. Każde polecenie kończy się CR. Adres IP we wpisie należy do drugiej bramki.

| Transport | Ramka |
|---|---|
| TCP serwisowy bramki B, wpis odbiorczy 1 | `AT+Route=1,1,2,27,10,5,8,1,1,192,168,1,201,618` |
| TCP serwisowy bramki A, wpis nadawczy 1 | `AT+Route=1,1,1,27,10,5,8,1,1,192,168,1,202,618` |
| Odczyt wpisu 1 na każdej bramce | `AT+GetRoute=1,1,2` |
| Slot 1 w istniejącej regule 1 na sterowniku 10 | `AT+RuleRemote=10,1,1,1,10,27,50` |
| Sterownik 10 do bramki A po wystąpieniu zdarzenia | `AT+Link=1,10,27,38` |
| Bramka B do sterownika 5 | `AT+SetOut=5,1,0,0,0,0,0,0,0` |

Kolejność pól `AT+Route` to ID bramki 1, pozycja w tabeli, kierunek (1 TX lub 2 RX), numer powiązania 1–255, ID źródła, ID celu, kod operacji, kanał, wartość, cztery oktety IPv4 partnera i suma. Pozycje w dwóch tabelach mogą być różne. Aby usunąć wpis, wyzeruj pola od kierunku do ostatniego oktetu i oblicz sumę ponownie. Zapis potwierdza `RouteOK=1,pozycja`, odczyt zwraca `Route=...` z sumą.

| Kod operacji | Znaczenie |
|---|---|
| 4, 6, 8 lub 12 | Liczba wyjść przekaźnikowych odbiorcy. Wartość 1 włącza, 2 wyłącza, 3 przełącza. Docelowe ID 1 oznacza wyjście samej bramki. |
| 20 lub 21 | PWM 0–100% na R0806T (kanał 1) lub LED0812-STM (kanały 1–12). |
| 22 | Pozycja rolety 1–4, 0–100%. S0804 wymaga ustawienia czasu i znanej pozycji. |
| 23 | Flaga 1–8 zgodnego odbiorcy. Wartość 1 ustawia, 2 kasuje, 3 przełącza. |

Między bramkami płyną 16-bajtowe datagramy binarne UDP 5003. Zawierają kolejno dwa bajty ASCII `GU`, wersję 1, typ (1 żądanie, 2 odpowiedź odbiorcy, 3 wykonanie, 4 potwierdzenie), numer powiązania, ID źródła, ID celu, operację, kanał i wartość oraz trzy liczby 16-bitowe w kolejności sieciowej (generacja nadawcy, kolejny numer, generacja odbiorcy). Żądanie ma zerową generację odbiorcy. Odbiorca sprawdza adres partnera, kierunek i cały opis akcji, a na wykonanie czeka około 300 ms. Ponowienie po utracie potwierdzenia nie powtarza przyjętej akcji. Potwierdzenie dotyczy przyjęcia lokalnego polecenia lub umieszczenia go w kolejce RS-232. Stan urządzenia sprawdź osobnym odczytem. Przy braku łączności akcja może przepaść.

**Sieć instalacji**. Ruch UDP 5003 jest jawny i nie ma uwierzytelnienia. Kontrola adresu IP i zgodności wpisów nie chroni przed podsłuchem ani podszyciem się pod bramkę. Klucz konfiguracji UDP 5001 nie zabezpiecza tych akcji. Używaj wydzielonej sieci z zaufanymi urządzeniami. Nie wystawiaj portów sterujących i serwisowych do Internetu.

#### Wykrywanie i konfiguracja bramek Ethernet

[ETH-Mini-0404T](../SYSTEM/ETH-Mini-0404T.md) od firmware 11 i [ETH0606T](../SYSTEM/ETH0606T.md) z obsługą UDP odpowiadają na `GRYF-DISCOVER`. Wyślij ten datagram ASCII bez CR i LF na adres rozgłoszeniowy UDP 5001 w sieci lokalnej. Odbieraj odpowiedzi rozgłoszeniowe na porcie źródłowym zapytania. Uruchom aplikację bramki, ponieważ bootloader na TCP 5001 nie realizuje wykrywania UDP.

Przykład odpowiedzi Mini z firmware 12 i produkcyjnym MAC

```text
MINI=1,MODEL=ETH-Mini-0404T,FW=12,MAC=02:14:25:36:47:58,IP=192.168.1.201,MASK=255.255.255.0,GW=192.168.1.1,DNS=192.168.1.1,LINK=1,IP_OK=1,SAVED=0,TCP=5002,FACTORY=1,N=00000000
```

W Mini `FACTORY=1` oznacza MAC zapisany w EEPROM, a `FACTORY=0` adres wyliczany z IP. W ETH0606T odpowiedź zaczyna się od `NET=1,MAC=`. Pole `TCP` wskazuje port integracji, `SERVICE` port konfiguratora i `HTTP` pole zgodności ze starszym firmware. Od wersji 47 ETH0606T nie uruchamia serwera HTTP. Na obu bramkach `SAVED` informuje o zapisie konfiguracji w EEPROM, `IP_OK` o zastosowaniu IP i `LINK` o aktywnym łączu. Test TCP wysyła `AT+Find=0<CR>` na port konfiguratora i sprawdza model oraz ID 1.

**ETH-Mini-0404T od firmware 12 i ETH0606T od firmware 46** obsługują identyfikację diodą i autoryzowany zapis IP. Przed zapisem potwierdź, że bramka ma indywidualny, stały MAC. Dla Mini wymagane jest `FACTORY=1`, dla ETH0606T MAC inny niż wspólny `02:47:52:06:06:01`. Przy kolizji MAC podłączaj bramki pojedynczo.

| Transport | Polecenie | Wynik |
|---|---|---|
| UDP 5001 | `GRYF-BLINK,<MAC>` | Miganie diody przez 10 s. Stany wyjść pozostają bez zmian. |
| Kabel, komenda zakończona CR | `AT+NetSet=1,<IP>,<maska>,<brama>,<DNS>` | Lokalny zapis IPv4 bez klucza UDP. Po zapisie odczytaj `AT+Net=1`. |
| Kabel, komenda zakończona CR | `AT+NetPair=1,<klucz>` | `NETPAIR=1,OK` po zapisaniu klucza lub `NETERROR=1` po odrzuceniu. |
| UDP 5001 | `GRYF-SET,<MAC>,<IP>,<maska>,<brama>,<DNS>,<N>,<podpis>` | Zapis statycznych parametrów IPv4. Po zmianie adresu połączenia TCP zostaną przerwane. |
| UDP 5001, tylko ETH0606T | `GRYF-PORTS,<MAC>,<TCP>,<SERVICE>,<HTTP>,<N>,<podpis>` | W ETH0606T od wersji 47 trzecią wartość zachowaj z odczytu. Wszystkie trzy wartości muszą się różnić. Port 5001 jest zarezerwowany. |

Parowanie wykonaj bezpośrednio przez RS-232 lub w ETH0606T także przez USB. Użyj losowego klucza 16-bajtowego zapisanego jako 32 znaki szesnastkowe. Ponowne parowanie zastępuje poprzedni klucz. Klucz nie jest częścią datagramu. Chroń dostęp do złączy serwisowych i kopii EEPROM. [Parowanie w GRYFEXPERT](../GRYFSMART#bramki-ethernet).

**Zapis przez UDP**

1. Odczytaj bieżące `N` przez `GRYF-DISCOVER`. Pole zawiera osiem cyfr szesnastkowych. `N=00000000` oznacza brak aktywnego parowania. Każdy przyjęty zapis zużywa numer. Zmienia się on także po restarcie i co 30 s. Poprzedni niewykorzystany numer pozostaje ważny do następnej zmiany czasowej.
2. Zbuduj datagram ASCII bez CR i LF. MAC zapisz jako sześć par cyfr szesnastkowych rozdzielonych dwukropkami. Używaj wielkich liter A–F. Pola oddziel przecinkami bez spacji.
3. Oblicz HMAC-SHA-256 kluczem w postaci 16 bajtów dla tekstu od początku `GRYF-SET` lub `GRYF-PORTS` do końca pola `N` włącznie. Dopisz przecinek i pierwsze 16 bajtów wyniku jako 32 wielkie znaki szesnastkowe.
4. Wyślij jedną ramkę. Ponownie wykryj bramkę i porównaj MAC, parametry oraz stan zapisu. Dla IP sprawdź `SAVED=1` i `IP_OK=1`, dla portów `PORTSAVED=1`. Mini nie wysyła osobnego potwierdzenia UDP. Odpowiedź ETH0606T `NETSAVE=1,PENDING` oznacza rozpoczęcie zapisu. Przy braku potwierdzenia sprawdź ustawienia przez kabel przed kolejną próbą.

### 4.4. Przykładowa wymiana

```text
TX: AT+GetOut=2<CR>
RX: O=2,1,0,0,0,0,0,0,0<CR><LF>
TX: AT+GetInputs=2<CR>
RX: I=2,0,1,0,0,0,0,0,0<CR><LF>
TX: AT+GetFlags=3,3<CR>
RX: Flags=3,5,8<CR><LF>
TX: AT+GetRolState=4,1,5<CR>
RX: RolState=4,1,2,1,35,70,82,195<CR><LF>
```

Wynik: WY1 modułu 2 jest włączone, WE2 zwarte; flagi 1 i 3 modułu 3 są ustawione; roleta 1 modułu 4 otwiera się z pozycji 35% do 70%, zostało 8,2 s.

### Odczyt zabezpieczenia i kontrola Flash

W GRYFEXPERT wybierz moduł → **Informacje** → **Sprawdź zasilanie** lub **Sprawdź Flash**. Po wykryciu niezgodności CRC, nieprawidłowej nastawy BOD lub niskiego napięcia na wejściu R0808-STM kliknij trójkąt obok modułu. Otworzy jego szczegóły. Po usunięciu przyczyny ponów odpowiedni odczyt. Wyniki dotyczą bieżącego połączenia. Kontrolę CRC uruchamiasz ręcznie.

| Zapytanie dla ID 1 | Przykład odpowiedzi | Znaczenie |
|---|---|---|
| `AT+Power=1` | `POWER=1,BOD=4300,EFUSE=FC` | AVR, próg w mV i nastawa EFUSE. Wartość 0 oznacza BOD wyłączony, −1 kod zarezerwowany. |
| `AT+Power=1` | `POWER=1,BOD=FIXED` | STM32 z fabrycznym progiem resetu. R0808-STM może dodać np. `,SUPPLY_MV=12000` dla wejścia zasilania płytki. |
| `AT+FlashCRC=1` | `FLASHCRC=1,FW=44,LEN=253952,CRC=97AB96A7` | R0808 AVR, wersja, liczba bajtów i CRC32 aplikacji. |

Każde polecenie zakończ CR. Podstaw ID 1–35, dla ETH-Mini-0404T użyj ID 1. Dopasuj odpowiedź po typie, ID, wersji i długości. Poczekaj na wynik do 20 s. W trakcie obliczeń mogą nadejść inne raporty.

CRC32 (wariant ZIP) obejmuje obraz aplikacji z pustymi bajtami 0xFF do rozmiaru LEN. Dla STM początek to 0x08008000, a zastrzeżone obszary użytkownika w zakresie transportowym są traktowane jak 0xFF. Bootloader, konfiguracja i programy BASIC nie podlegają kontroli. Porównuj wyłącznie z obrazem dokładnie tego samego modelu, wariantu i wersji po weryfikacji SHA-256. Niezgodność wskazuje różne dane. Do potwierdzenia fizycznej usterki potrzebne są dalsze testy.

Obsługa od wersji R0806T 46, R0808 44, S0804 i S0804-OLD-1284 45, R0806T-OLD 15, S0804-OLD 6, ETH0606T 45, ETH-Mini-0404T 8, R0808-STM 12 i LED 0812 STM 4.

## 5. Szybkie przykłady — polecenia z zewnętrznego systemu

Polecenia wysyłasz z zewnętrznego kontrolera, terminala lub aplikacji przez RS-232 albo TCP bramki. **ID wskazuje moduł docelowy**; nie trzeba przełączać kabla do każdego modułu. Przykłady zakładają już nadane, unikalne adresy. Każdą komendę zakończ bajtem CR; po wysłaniu obsłuż odpowiedź przed kolejnym poleceniem. Nie wpisuj dosłownie oznaczeń TX, RX ani `<CR>`.

### 5.1. Zapal światło — moduł ID 3, wyjścia 1, 2 i 3

Dla **R0806T lub ETH0606T** z sześcioma przekaźnikami:

```text
TX: AT+SetOut=3,1,1,1,0,0,0<CR>
RX: RuleOK=3<CR><LF>
TX: AT+GetOut=3<CR>
```

Dla **R0808** z ośmioma przekaźnikami użyj zamiast tego:

```text
TX: AT+SetOut=3,1,1,1,0,0,0,0,0<CR>
RX: RuleOK=3<CR><LF>
TX: AT+GetOut=3<CR>
```

| Pole | Znaczenie |
|---|---|
| Pierwsze `3` | Adres modułu ID 3 |
| Pierwsze trzy akcje `1,1,1` | Włącz WY1, WY2 i WY3 |
| Pozostałe akcje `0` | Pozostaw pozostałe wyjścia bez zmian |

**Wybierz jedną wersję komendy zgodną z modelem**, nie wysyłaj obu. SetOut nie ma sumy kontrolnej. GetOut zwróci `O=3,...` lub `o=3,...`; pierwsze trzy stany powinny wynosić 1, pozostałe zależą od poprzedniego stanu. Aktywny chroniony timer może blokować zwykłe sterowanie — zawsze sprawdzaj odczyt. Do bieżącego włączenia światła nie używaj SaveConfig.

### 5.2. Ustaw PWM na 50% — R0806T, ID 3

```text
TX: AT+PWM=3,4,50,57<CR>
TX: AT+GetPWM=3<CR>
```

ID=3, akcja 4 oznacza ustawienie poziomu, wartość=50%, SUMA=3+4+50=57. To polecenie steruje wyjściem PWM modułu R0806T, a nie przekaźnikiem. Obsłuż potwierdzenie pierwszej komendy, następnie odczytaj raport `PWM=3,...` i sprawdź poziom docelowy 50%.

Wariant z rampą **1 s**:

```text
AT+PWM=3,4,50,10,67<CR>
```

RAMPA=10 oznacza 1 s, SUMA=3+4+50+10=67. Podczas rampy bieżący poziom może jeszcze różnić się od docelowego. SaveConfig nie jest potrzebne.

### 5.3. Otwórz rolety 1 i 2 na 50% — S0804, ID 5

Warunek: obie rolety mają ustawione rzeczywiste czasy pełnego otwierania/zamykania i znaną pozycję. Po restarcie albo zmianie czasów najpierw wykonaj pełny przejazd do końca. **0% oznacza zamknięcie, 100% pełne otwarcie.**

```text
TX: AT+RolAct=5,1,7,50,63<CR>
RX: RuleOK=5<CR><LF>
TX: AT+RolAct=5,2,7,50,64<CR>
RX: RuleOK=5<CR><LF>
```

| Roleta | ID | Akcja | Cel | Suma |
|---|---|---|---|---|
| 1 | 5 | 7 — pozycja procentowa | 50% | 5+1+7+50=63 |
| 2 | 5 | 7 — pozycja procentowa | 50% | 5+2+7+50=64 |

Są to dwie oddzielne komendy, nie jedna transakcja równoczesnego startu. Odczytuj stan każdej rolety:

```text
AT+GetRolState=5,1,6<CR>
AT+GetRolState=5,2,7<CR>
```

RuleOK potwierdza przyjęcie, a nie dojazd do 50%. Zakończenie potwierdź znaną pozycją 50%, postojem i brakiem oczekującego ruchu. Gdy roleta startuje powyżej 50%, dojedzie do celu w kierunku zamykania. Błąd lub nieznana pozycja nie oznacza osiągnięcia celu. Te komendy nie zmieniają czasów przejazdu ani EEPROM.

### 5.4. Wszystkie wejścia modułu ID 2 — krótkie 0,4 s, długie 2 s

Format: `AT+KeyTime=ID,WEJŚCIE,SHORT,LONG,SUMA`. Czasy mają jednostkę **0,1 s**: SHORT=4 to 0,4 s, LONG=20 to próg 2 s. SUMA=ID+WEJŚCIE+SHORT+LONG.

Dla **R0806T, R0808 albo S0804** ustaw wszystkie osiem wejść osobnymi komendami:

```text
AT+KeyTime=2,1,4,20,27<CR>
AT+KeyTime=2,2,4,20,28<CR>
AT+KeyTime=2,3,4,20,29<CR>
AT+KeyTime=2,4,4,20,30<CR>
AT+KeyTime=2,5,4,20,31<CR>
AT+KeyTime=2,6,4,20,32<CR>
AT+KeyTime=2,7,4,20,33<CR>
AT+KeyTime=2,8,4,20,34<CR>
```

Dla **ETH0606T** wykonaj tylko pierwsze sześć komend, ponieważ ten model ma sześć wejść. ETH-Mini-0404T nie ma takich wejść przyciskowych. Po każdej komendzie oczekuj `RuleOK=2`; jeżeli wystąpi RuleERROR, sprawdź model i numer wejścia. Po poprawnym ustawieniu wszystkich wejść zapisz konfigurację jednym poleceniem:

```text
TX: AT+SaveConfig=2,2<CR>
RX: SaveOK=2<CR><LF>
```

Sprawdzenie ustawień wejścia 1:

```text
TX: AT+GetKeyTime=2,1,3<CR>
RX: KeyTime=2,1,4,20,27<CR><LF>
```

Dla pozostałych wejść zmień numer WE i sumę zapytania na `2+WE`.

| Przytrzymanie | Raport |
|---|---|
| Do 0,4 s, następnie puszczenie | `PS=2,WE` — krótkie naciśnięcie po puszczeniu |
| Powyżej 0,4 s, ale krócej niż 2 s | Brak PS i PL; nadal są raporty zwarcia/rozwarcia `I=2,...` |
| Osiągnięcie progu 2 s i dalsze trzymanie | Jedno `PL=2,WE` — długie naciśnięcie podczas trzymania |

Firmware wyzwala LONG **po osiągnięciu progu**, więc potoczne „powyżej 2 sekund” przy ustawieniu 20 oznacza zdarzenie od 2 s. Jeśli wymagane jest ściśle więcej niż 2 s, najbliższy próg to **2,1 s (LONG=21)**; w każdej komendzie powyżej zwiększ LONG i SUMA o 1. Czasy liczone są od potwierdzonych stanów wejścia, z uwzględnieniem filtrowania styków. KeyTime ustawia rozpoznawanie naciśnięć; przypisanie akcji przekaźnika lub rolety wymaga osobnej reguły albo obsługi PS/PL w systemie zewnętrznym.

## 6. Odbiór, błędy i synchronizacja

| Ramka | Znaczenie / działanie klienta |
|---|---|
| `I=ID,...` | Stan wejść: 0 rozwarte, 1 zwarte |
| `PS=ID,WE`, `PL=ID,WE` | Krótkie / długie naciśnięcie; zdarzenie, nie stały stan |
| `O=ID,...` / `o=ID,...` | Aktualne stany sterowania przekaźnikami 0/1 |
| `RuleOK=ID` | Przyjęcie komendy; nie potwierdza fizycznego styku ani zakończenia ruchu |
| `RuleERROR=ID` | Niepoprawna składnia, suma, zakres lub stan modułu |
| `SaveOK=ID`, `SaveERROR=ID` | Wynik zapisu konfiguracji |
| `KEYERROR=ID,...`, `PWMERROR=ID,...` | Diagnostyka; zaloguj i ponownie odczytaj odpowiedni stan |

Odpowiedzi i zdarzenia mogą się przeplatać. Kojarz je według prefiksu i ID, a dla odczytów kanału także numeru wejścia/rolety. Protokół nie nadaje każdej komendzie unikalnego identyfikatora transakcji; kolejkuj operacje i unikaj kilku równoległych komend oczekujących na identyczne `RuleOK`.

Zalecenie dla klienta: rozpocznij od timeoutu 1–2 s i odstępu między zapytaniami, dobierz je do długości linii. To ustawienia klienta, nie gwarantowane czasy protokołu. Po timeoutach oznacz dane jako nieaktualne. Po ponownym połączeniu odczytaj stan na nowo. Nie ponawiaj automatycznie TOGGLE, STEP lub impulsu — powtórzenie może wykonać akcję drugi raz. Zwykłe odczyty można ponowić z ograniczeniem liczby prób.

Kontroluj długość ramki, liczbę pól, zakresy, ID i sumę tam, gdzie występuje. TCP nie zapewnia granic komend aplikacyjnych. Nie interpretuj pustej odpowiedzi, utraty połączenia ani nieznanej pozycji jako OFF/0%.

## 7. Zapis konfiguracji i dalsza dokumentacja

Konfigurację roboczą zapisuje `AT+SaveConfig=ID,ID`; wykonuj go po zmianach, nie w każdej pętli odświeżania. `Defaults`, `Search`, reset i BOOT mają skutki uboczne i nie należą do zwykłego odczytu stanu.

Diagnostyka: `AT+Info=ID`, `AT+Loop=ID`, `AT+ResetStats=ID`. Loop podaje minimum/średnią/maksimum czasu pętli; ResetStats odczytuje liczniki i przyczyny restartów. [Formaty odpowiedzi](../docs/komendy-wspolne.md).

- [Wejścia, PS/PL, KeyTime i odczyty](../docs/wejscia-komendy.md)
- [Reguły i różnice między modułami](../docs/reguly-porownanie.md)
- [R0806T, PWM i temperatury](../docs/R0806T.md)
- [R0808](../docs/R0808.md), [ETH0606T](../docs/ETH0606T.md), [S0804](../docs/S0804.md)

Starsze rozdziały szczegółowe wskazują wersję, dla której opisano daną funkcję. Nie traktuj ich starych numerów jako numerów najnowszego wydania; [bieżące HEX-y i wersje](../HEX) są zestawione osobno. Nową funkcję sprawdzaj w module docelowym i modułach pośrednich.


## Zgodność integracji — 2026-11-28

RTI 2.23, HA 0.3.16 i GRYFEXPERT 0.5.87 obsługują osiem modeli i adresy 1–35. Poprawiono RulePulse w HA, odczyt histerezy 0 i walidację mieszanej magistrali. Firmware pozostaje bez zmian. [Pełna tabela komend, ograniczenia i instrukcja aktualizacji](https://github.com/GRYF-SMART/gryfsmart-firmware/blob/main/PROTOKOL/COMPATIBILITY.md).


[1. Aplikacja GRYFEXPERT](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/GRYFSMART) · [2. GRYFSMART-Programator](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/AKTUALIZATOR) · [3. Driver Home Assistant](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/HOME-ASSISTANT) · [4. Driver RTI](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/RTI) · [GRYF ETH Driver](https://github.com/GRYF-SMART/gryfsmart-firmware/blob/main/RTI/GRYF-ETH.md) · [5. Instalator Bootloader](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/BOOTLOADER) · [6. Protokół GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/PROTOKOL) · [7. System i moduły GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/SYSTEM)
