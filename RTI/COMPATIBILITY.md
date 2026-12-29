# Zgodność GRYF Driver 2.39

Wersja 2.39 z 29/12/2026 zachowuje GUID sterownika oraz identyfikatory funkcji i zmiennych. W Integration Designer wybierz **Driver Utilities → Update Driver** dla każdej używanej instancji. Przed aktualizacją zapisz kopię projektu.

Od wersji 2.39 GRYF Driver i od wersji 2.2 GRYF ETH Driver dołączają pomiary CRC32 aplikacji do raportów GRYF360. Monitoring jest opcjonalny. Każda instancja wymaga własnego klucza. Zachowaj istniejące klucze i użyj nowego klucza dla każdej kolejnej bramki.

Od wersji **2.37** przy uruchomieniu driver przekazuje do RTI stan **ON** lub **OFF** ustawiony w polu **Stan regulatora (On/Off)**. Dzięki temu panel od razu pokazuje, czy regulator jest włączony, jeszcze przed pierwszym naciśnięciem przycisku. Samo przekazanie stanu nie wysyła dodatkowej komendy do przekaźnika.

Zmienna `Stan_Regulatora_N` informuje, czy regulator numer N jest włączony. Stan przekaźnika odczytasz osobno ze zmiennej **Stan Wy** danego modułu. Przykładowo `Stan_Regulatora_1` może mieć wartość **ON**, a przypisane wyjście `O3_ID2` pozostawać wyłączone, gdy pomieszczenie jest już nagrzane.

Dla ETH-Mini-0404T od firmware 10 wybierz typ 12 na ID 1. Ten sam profil obsługuje dawne odpowiedzi ETH-Mini-GATE od firmware 9 oraz ETH-Mini-4T w wersji 1. Dla starszego mostu bez lokalnych wyjść wybierz typ 10.

| Funkcja | Przykład ramki dla ETH-Mini-0404T |
|---|---|
| Odczyt stanu czterech wyjść | AT+GetOut=1 → O=1,0,1,0,0 |
| Włączenie wyjścia 2 | AT+SetOut=1,0,1,0,0,0,0 |
| Włączenie wyjścia 4 na 5,0 s | AT+Pulse=1,4,50,1 |
| Odczyt czujnika 3 | AT+ReadTemp=1,3,4 → T=1,3,214 |

SetOut zawsze wysyła sześć pól akcji. Dwa ostatnie są zerami. Temperatura może mieć postać T=1,3,-24 albo T=1,3,-2,4. Obie oznaczają −2,4 °C. Ułamek może mieć od 1 do 4 cyfr. Po odłączeniu TCP, przy braku raportu przez 36 s lub po wartości −127,0 °C albo 85,0 °C driver unieważnia odczyt i usuwa go z pamięci regulatora. Wznowienie obliczeń wymaga prawidłowego pomiaru. Driver obsługuje raporty bramki oraz osobny wybór czujników i regulatorów. Lokalnie nie obsługuje wejść, flag, PWM ani programowania Flash. Monitor GRYF360 pobiera identyfikację bramki przez Find.

**Zmiana w istniejących makrach od 2.34.** Akcja `SendStatusMail` zachowuje identyfikator, ale przestaje wysyłać e-maile. Po włączeniu monitoringu wywołuje raport do GRYF360. Przy wyłączonym monitoringu niczego nie wysyła. Sprawdź makra, które dotąd uruchamiały tę akcję.

Monitoring GRYF360 jest domyślnie wyłączony. Wymaga procesora z Runtime 15 lub nowszym, dostępu do Internetu oraz obsługi HTTPS. Dla każdej instancji w **Driver Properties → GRYF360** wprowadź klucz właściwej odnogi i zaznacz **Włącz monitoring**. Odnogi RS-232 i ETH jednej inwestycji używają osobnych kluczy, dzięki czemu moduły o tych samych ID mają oddzielne historie. Chroń projekt oraz jego kopie, ponieważ zawierają klucze.

Po przesłaniu projektu do procesora sprawdź dla każdej odnogi zmienne **Potwierdzono ostatni raport** i **Ostatni potwierdzony skan**. Potwierdzenie raportu z bramki nie gwarantuje, że wszystkie moduły odpowiedziały. Zweryfikuj ich stany w GRYF360.

Stany wyjść przekaźnikowych są dostępne dla ID 1–35. R0806T, R0806T-OLD i ETH0606T udostępniają 6 stanów, a R0808 i R0808-STM udostępniają 8. Poprawiono nazwy wyjść 7 i 8 oraz ich powiązania. W Tag Editor przypisz stan wyjścia do pola Reversed. Zachowano GUID, identyfikatory i polecenia. Aktualizacja nie wymaga zmiany firmware modułów.

**LED0812-STM** ma typ RTI 11. Wymaga firmware w wersji 1 lub nowszej i identyfikuje się jako `LED0812-STM`. Driver zachowuje dotychczasowy GUID, typy 1–10 oraz identyfikatory wcześniejszych funkcji, zmiennych i zdarzeń. Dodaje 12 kanałów PWM i stany 8 wejść dla każdego skonfigurowanego modułu LED. Nazwy kanałów można uzupełnić w Driver Properties.

Po rozpoznaniu modelu przez Find funkcja `Komenda protokołu` przyjmuje dla LED polecenia `Find`, `GetInputs`, `GetPWM`, `PWM` i `PWMGroup`. Podaj parametry bez identyfikatora modułu i sumy kontrolnej. Dla ID 2 polecenie `PWM` z parametrami `12,4,65,20` zada 65% na kanale 12 z przejściem 2 s. W poleceniach protokołu czas podaje się w dziesiątych częściach sekundy, a w standardowych akcjach panelu w sekundach. Odpowiedź `PWM=2,12,65,65,65,0,2000` zawiera ID, kanał, poziom bieżący, docelowy i zapamiętany, stan rampy i częstotliwość w Hz. Starszy format R0806T pozostaje bez zmian.

Wskazanie `LED12_VALID_ID2` dotyczy kanału 12 modułu 2. W normalnej pracy bez zmian próbka traci ważność po pełnym cyklu odpytywania modułów i 30 s zapasu. Po poleceniu albo podczas rampy bez odpowiedzi limit wynosi około 7–8 s. Po wejściu w tryb programisty i po utracie zdarzeń ważność jest zerowana. Kanały odświeżają się niezależnie.

## Wcześniejsza weryfikacja HA 0.3.16 / RTI 2.29 / GRYFEXPERT 0.5.87

Odczyt temperatury przy starcie RTI 2.29 wymaga firmware R0806T 40 oraz ETH0606T 38. Pozostałe firmware pozostają bez zmian. Wersje odczytaj z urządzeń; numer zapisany w projekcie może być nieaktualny.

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

## Magistrala i topologia

Komendy adresowane ID 1–35 przechodzą przez moduły przelotowe niezależnie od ich typu i kolejności, przy unikalnych adresach i powyższych firmware. Limit ramki: 199 znaków ASCII bez CR. RS-232: 115200, 8N1. Odwrócenie lub przebudowa łańcucha wymaga poprawnego połączenia par portów i ponownego odczytu pozycji przed aktualizacją CHAIN1.
ETH0606T i ETH-Mini-0404T są początkiem gałęzi, nie dowolnym elementem przelotowym. ETH0606T rezerwuje ID 1; skan CHAIN1 nie liczy bramki jako hop, a Search uwzględnia ją w numeracji. Mini ma jeden klient TCP, domyślnie port 5002. ETH0606T ma domyślnie port 5000 i serwisowy 5002. Dwie integracje nie powinny równocześnie zmieniać tej samej konfiguracji modułu.
Kolejność wykonywania poleceń nadal ma znaczenie (np. ON i toggle). Transport nie zapewnia bezstratnej obsługi dowolnego przeciążenia. Wymagane są kolejkowanie, potwierdzenia zapisu i odczyt kontrolny; po niepewnym wyniku nie powtarzaj automatycznie mutacji.

## Zmiany

- HA: RulePulse bez sumy kontrolnej, THERM z histerezą 0, aktualne modele i możliwości, timery przez mieszane modele, akcje rolety 9/8/10, pojedynczy slot S0804-OLD, odczyt GetOut w R0806T-OLD 11, flagi jako osobne encje oraz warunki flag i harmonogramy w edytorze reguł.
- RTI: 35 slotów z zachowanymi istniejącymi identyfikatorami i GUID; modele 7=R0806T-OLD, 8=S0804-OLD, 9=R0808-STM, 10=most TCP (FW 1–8), 11=LED0812-STM, 12=ETH-Mini-0404T. OLD nie dostaje komend lokalnego PWM/flag, S0804-OLD nie dostaje pozycji procentowej. Wybór modułu regulatora RTI obejmuje również ID 26–35.
- GRYFEXPERT: eksport nazw do RTI dla wszystkich modeli i ID 1–35; zachowane starsze mapowanie STM jako R0808 i typy RTI 2/3.

## Polecenia zaawansowane

HA: akcja administratora `gryfsmart.protocol_command`, pola `entry_id`, `module_id`, `command`, `parameters` (lista). Opcjonalna odpowiedź zawiera wysłaną komendę i odebrane ramki. Integracja dodaje ID i właściwą sumę; użytkownik ich nie dopisuje. Funkcja wymaga firmware z tabeli.
RTI: funkcja `Komenda protokołu` / `ProtocolCommand(ID, nazwa, parametryCSV)`. Wcześniej musi zostać odebrane Find modułu. Zmienne `ProtocolLastCommand`, `ProtocolLastResponse`, `ProtocolCommandStatus` pokazują kolejkę i ostatnią odebraną ramkę. Przyjęcie do kolejki nie jest potwierdzeniem wykonania w module. Własne makra konfiguracyjne muszą czekać na potwierdzenie i sprawdzać odczyt.
Przykład HA: command `RulePulse`, module_id `1`, parameters `[1,1,2,1,5,0]` daje `AT+RulePulse=1,1,1,2,1,5,0`. Przykład RTI: `ProtocolCommand(1,"RTCSet","1795777200")`. RTC i harmonogramy są funkcją STM; zapis konfiguracji EEPROM jest osobnym poleceniem SaveConfig.
S0804-OLD ma jeden slot zdalny i nie ma procentowego pozycjonowania ani RolTimed. R0806T-OLD nie udostępnia odczytu reguł; konfiguracja przez GRYFEXPERT lub jawne komendy zapisu. Mini nie ma lokalnych wejść/wyjść. Lokalny regulator RTI i termostat zapisany w module to dwie różne funkcje; nie przypisuj obu do tego samego wyjścia bez świadomej koordynacji.

| Komenda | Parametry po ID, przed sumą | Suma | Odpowiedź | Modele |
|---|---|---|---|---|
| Find | brak | none | AT+Find | R0806T, R0808, S0804, ETH0606T, R0806T-OLD, S0804-OLD, R0808-STM, ETH-Mini-GATE |
| RST | brak | none | ResetOK | R0806T, R0808, S0804, ETH0606T, R0806T-OLD, S0804-OLD, R0808-STM |
| ResetStats | brak | none | RESET | R0806T, R0808, S0804, ETH0606T, R0806T-OLD, S0804-OLD, R0808-STM |
| Info | brak | none | INFO | R0806T, R0808, S0804, ETH0606T, S0804-OLD, R0808-STM |
| Factory | brak | none | FACTORY | R0806T, R0808, S0804, ETH0606T, S0804-OLD, R0808-STM |
| Loop | brak | none | LOOP | R0806T, R0808, S0804, ETH0606T, S0804-OLD, R0808-STM |
| LoopReset | brak | none | LoopOK | R0806T, R0808, S0804, ETH0606T, S0804-OLD, R0808-STM |
| GetOut | brak | none | O | R0806T, R0808, ETH0606T, R0806T-OLD, R0808-STM |
| GetInputs | brak | none | I | R0806T, R0808, S0804, ETH0606T, S0804-OLD, R0808-STM |
| SetOut | akcja1,…,akcja6 lub akcja8 (0 bez zmian, 1 ON, 2 OFF, 3 toggle) | none | RuleOK | R0806T, R0808, ETH0606T, R0806T-OLD, R0808-STM |
| Pulse | wyjście,ticks_0.1s[,restart] | none | RuleOK | R0806T, R0808, ETH0606T, R0806T-OLD, R0808-STM |
| Timed | wyjście,tryb,opóźnienie_0.1s,czas_ON_0.1s,restart | none | RuleOK | R0806T, R0808, R0808-STM |
| Rule | nr_reguły,włączona,zdarzenia_wejść…,akcje_lokalne… (roleta: akcja,parametr) | sum | RuleOK | R0806T, R0808, S0804, ETH0606T, R0806T-OLD, S0804-OLD, R0808-STM |
| GetRule | nr_reguły | sum | Rule | R0806T, R0808, S0804, ETH0606T, S0804-OLD, R0808-STM |
| RuleRemote | nr_reguły,slot,ID_celu,typ,dane… | sum | RuleOK | R0806T, R0808, S0804, ETH0606T, R0806T-OLD, S0804-OLD, R0808-STM |
| GetRuleRemote | nr_reguły,slot | sum | RuleRemote | R0806T, R0808, S0804, ETH0606T, S0804-OLD, R0808-STM |
| RulePWM | nr_reguły,akcja,procent,rampa_0.1s | sum | RuleOK | R0806T |
| GetRulePWM | nr_reguły | sum | RulePWM | R0806T |
| RuleTemp | nr_reguły,tryb,źródło,czujnik,kierunek,próg_0.1C,histereza_0.1C,okres_0.1s | sum | RuleOK | R0806T, R0808, R0808-STM |
| GetRuleTemp | nr_reguły | sum | RuleTemp | R0806T, R0808, R0808-STM |
| RuleFlags | nr_reguły,tryb_AND_OR,flaga1,stan1,flaga2,stan2,flaga3,stan3,akcje_flag_1…8 | sum | RuleOK | R0806T, R0808, S0804, ETH0606T, R0808-STM |
| GetRuleFlags | nr_reguły | sum | RuleFlags | R0806T, R0808, S0804, ETH0606T, R0808-STM |
| RuleTime | nr_reguły,tryb,zdarzenie,maska_dni,rok,miesiąc,dzień,godzina,minuta,sekunda,offset_min+720 | sum16 | RuleOK | R0808-STM |
| GetRuleTime | nr_reguły | sum | RuleTime | R0808-STM |
| RulePulse | nr_reguły,slot,ID_celu,wyjście,ticks_0.1s[,restart] | none | RuleOK | R0806T, R0808, S0804, ETH0606T, R0806T-OLD, S0804-OLD, R0808-STM |
| GetRulePulse | nr_reguły,slot | none | RulePulse | R0806T, R0808, S0804, ETH0606T, S0804-OLD, R0808-STM |
| PWM | akcja,procent[,rampa_0.1s] | sum | RuleOK | R0806T |
| GetPWM | brak | none | PWM | R0806T |
| StanRol | brak | none | R | S0804, S0804-OLD |
| RolAct | roleta,akcja,parametr (7: procent; 8/10: sekundy; inne: 0) | sum | RuleOK | S0804, S0804-OLD |
| RolTime | roleta,otwieranie_0.1s,zamykanie_0.1s | sum | RuleOK | S0804, S0804-OLD |
| GetRolTime | roleta | sum | RolTime | S0804, S0804-OLD |
| GetRolState | roleta | sum | RolState | S0804, S0804-OLD |
| RolTimed | roleta,kierunek_1_open_2_close,ticks_0.1s | sum | RuleOK | S0804 |
| KeyTime | wejście,krótko_0.1s,długo_0.1s | sum | RuleOK | R0806T, R0808, S0804, ETH0606T, R0806T-OLD, S0804-OLD, R0808-STM |
| GetKeyTime | wejście | sum | KeyTime | R0806T, R0808, S0804, ETH0606T, S0804-OLD, R0808-STM |
| SaveConfig | brak | sum | SaveOK | R0806T, R0808, S0804, ETH0606T, R0806T-OLD, S0804-OLD, R0808-STM |
| Defaults | brak | sum | RuleOK | R0806T, R0808, S0804, ETH0606T, R0806T-OLD, S0804-OLD, R0808-STM |
| SetFlag | flaga,akcja_0_nic_1_set_2_clear_3_toggle | sum | RuleOK | R0806T, R0808, S0804, ETH0606T, R0808-STM |
| GetFlags | brak | sum | Flags | R0806T, R0808, S0804, ETH0606T, R0808-STM |
| ReadTemp | czujnik | sum | T | R0806T, R0808, ETH0606T, R0808-STM |
| TempScan | brak | sum | RuleOK | R0808, R0808-STM |
| SetTemp | termostat,tryb,chłodzenie,źródło,czujnik,zadana_0.1C,histereza_0.1C,liczba_wyjść,[ID,typ,nr_wyjścia]… | sum | RuleOK | R0806T, R0808, R0808-STM |
| GetTemp | termostat | sum | THERM | R0806T, R0808, R0808-STM |
| GetTempCfg | termostat | sum | TEMP | R0806T, R0808, R0808-STM |
| NameGet | slot_etykiety | none | Name | R0806T, R0808, S0804, ETH0606T, R0806T-OLD, S0804-OLD, R0808-STM |
| NameSet | slot_etykiety,tekst_HEX | crc16 | NameOK | R0806T, R0808, S0804, ETH0606T, R0806T-OLD, S0804-OLD, R0808-STM |
| RTC | brak | none | RTC | R0808-STM |
| RTCEnable | 0 lub 1 | none | RTC | R0808-STM |
| RTCSet | sekundy_UNIX_UTC | none | RTCSetOK | R0808-STM |
| Board | brak | none | BOARD | R0808-STM |
| BoardNTC | beta (0 lub 2000–6000) | none | BoardNTC | R0808-STM |
| Astro | lokalizacja_aktywna,szerokość_e4+900000,długość_e4+1800000,UTC_min+720,EU_DST,0 | sum16 | RuleOK | R0808-STM |
| GetAstro | brak | sum | Astro | R0808-STM |

`none`: bez sumy; `sum`: suma liczb; `sum16`: suma modulo 65536; `crc16`: CRC16-CCITT tekstu pól. Szczegółowe ograniczenia wartości nadal sprawdza firmware; interfejsy encji i edytor reguł zapewniają dodatkową walidację. Tabela obejmuje komendy aplikacyjne, nie równoważne aliasy historyczne.

## Operacje w osobnej sesji

Search, Discovery, ModuleInfo, Chain, BOOT oraz Net/NetFind/NetSet/NetMAC/NetPorts/NetSave należą do adresowania, konfiguracji sieci i serwisu. Pozostają w obsłudze GRYFEXPERT (HA używa Discovery i Find podczas wykrywania). Nie są zwykłymi poleceniami adresowanymi z dowolnego makra. Dostępne ścieżki aktualizacji opisuje tabela modeli.

## Wdrożenie

1. Zainstaluj HA 0.3.16, uruchom HA ponownie i odśwież przeglądarkę.
2. W RTI Integration Designer użyj Driver Utilities → Update Driver dla GRYF 2.23, sprawdź modele i prześlij zapisany projekt do procesora.
3. Uruchom GRYFEXPERT 0.5.87 po zapisaniu bieżącego projektu. Odczytaj identyfikację modułów. Aktualizuj tylko moduły ze starszym firmware; nie zmieniaj samego numeru wersji w pliku projektu.
4. Na sprzęcie sprawdź reprezentatywne wyjścia, rolety, flagi i reguły między odległymi modułami. Testy programowe nie zastępują sprawdzenia okablowania ani rzeczywistych wersji urządzeń.


## Aktualizacja S0804-OLD przez RTI (30.11.2026)

GRYFEXPERT 0.5.88 i GRYF Driver 2.24 umożliwiają aktualizację S0804-OLD z firmware 1 do 2 przez RTI, także w środku mieszanej linii. Wymagany bootloader v1-s0804-old. Istniejące pliki HEX aplikacji 2 i bootloadera pozostają bez zmian. Zaktualizuj driver w Integration Designer i prześlij projekt do procesora. Starszy driver zostanie wykryty przed rozpoczęciem zapisu. Testy programowe obejmują pełny obraz, utratę potwierdzenia, zerwanie TCP, odzyskiwanie i ochronę bootloadera; test fizycznej instalacji pozostaje do wykonania.

## Aktualizacja R0806T-OLD przez RTI (03.12.2026)

GRYF Driver 2.31, GRYFEXPERT 0.5.91 oraz Programator 2.0.33 dodają R0806T-OLD z bootloaderem v12–v15-old644p. Granica aplikacji to 0xF000 (240 stron), odrębna od 0xE000 dla S0804-OLD. Starszy driver odrzucany jest przed zapisem. Nie zmieniono GUID ani istniejących identyfikatorów makr/zmiennych. Od 2.38 most obsługuje również R0808-STM, LED0812-STM i S0804-OLD-1284.
