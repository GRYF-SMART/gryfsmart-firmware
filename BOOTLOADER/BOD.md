ETH0812-STM • STM32F103RE • FW 3 • v2-stm32-eth • J6 CHAIN2/CHAIN1 • Ethernet GFN1 • CRC32 aplikacji 0x70000 bajtów 9F128B93. Szczegóły w ETH0812-STM.md.

# Kontrola zasilania w GRYFSMART-Instalatorze 2.0.43

Wybierz Narzędzia → GRYFSMART-Instalator. Przed serwisem zapisz projekt, zatrzymaj sterowane urządzenia i przygotuj stabilne zasilanie. Programator sprzętowy może zresetować moduł.

Na płytkach AVR z procesorem zasilanym napięciem 5 V pełna instalacja ustawia BOD na typowo 4,3 V i weryfikuje odczyt przed zapisem bootloadera. Kasuje aplikację. W działającym module wybierz „Tylko BOD 4,3 V”, aby przez USBasp ustawić sam próg bez kasowania Flash i EEPROM. Dla S0804-OLD-1284 wybierz S0804. Gdy układ jest zablokowany, tryb „Tylko BOD” zatrzyma się bez kasowania. Aktualizacja HEX przez RS-232 lub Ethernet nie ustawia fuse bitów.

R0808-STM i LED0812-STM mają stały sprzętowy próg resetu. Instalator sprawdza przed zapisem napięcie referencyjne ST-LINK. Dla tych płytek 3,3 V przyjęto zakres serwisowy 3,0–3,6 V. Odczyt spoza zakresu, uszkodzony lub sprzeczny blokuje zapis. Przy braku odczytu potwierdź własny pomiar albo anuluj. Kontrola dotyczy chwili instalacji. Program nie zmienia Option Bytes.

## Dobór profilu

| Model | Procesor | Profil instalatora | Kontrola |
|---|---|---|---|
| ETH0606T | ATmega2560 | ETH0606T | BOD 4,3 V |
| R0808 | ATmega2560 | R0808 | BOD 4,3 V |
| R0806T | ATmega1284P | R0806T | BOD 4,3 V |
| S0804 | ATmega1284P | S0804 | BOD 4,3 V |
| S0804-OLD-1284 | ATmega1284P | S0804-OLD-1284 (wspólny bootloader z S0804) | BOD 4,3 V |
| R0806T-OLD | ATmega644P | R0806T-OLD | BOD 4,3 V |
| S0804-OLD | ATmega644PA | S0804-OLD | BOD 4,3 V |
| ETH-Mini-0404T | ATmega328P | ETH-Mini-0404T | BOD 4,3 V |
| R0808-STM | STM32F103RE | R0808-STM | ST-LINK przed zapisem |
| LED0812-STM | STM32F103RE | LED0812-STM | ST-LINK przed zapisem |

## Działające moduły AVR

1. Zaplanuj przerwę w pracy urządzeń. Podłączenie ISP i odczyt mogą wywołać reset oraz zmianę stanu wyjść. Zapisz projekt i wykonaj kopię konfiguracji.
2. Sprawdź, czy procesor jest zasilany stabilnym napięciem 5 V. USBasp nie mierzy tego napięcia. Nie stosuj tych ustawień do płytki z AVR zasilanym napięciem 3,3 V. Użyj jednego źródła zasilania. Dla ETH-Mini-0404T użyj XS1 i wyłącz zasilanie z USBasp, ponieważ szyna +5MC jest osobna.
3. Podłącz USBasp do właściwego ISP, wybierz model i kliknij **Tylko BOD 4,3 V**. Instalator sprawdza sygnaturę, blokadę zapisu i EXTENDED. Przy prawidłowej wartości pomija zapis. Zmienia wyłącznie EFUSE, a następnie odczytuje go w nowej sesji. Zachowuje LOW, HIGH, blokady, bootloader, aplikację i EEPROM. Nie wyrażaj zgody na kasowanie pamięci w celu obejścia blokady.
4. Sprawdź komunikat potwierdzenia. Log jest w Dokumenty/GRYFSMART/Kopie-bootloadera. Odłącz USBasp zgodnie z instrukcją płytki. Sprawdź start programu, ustawienia i wyjścia.

Przy pełnej instalacji po odczycie kopii BOD ma pierwszeństwo przed zmianą HIGH i LOW. AVRDUDE sprawdza zapis, a instalator ponownie odczytuje fuse bity przed programowaniem Flash. Wyjątkiem jest układ z blokadą. Wymaga osobnego potwierdzenia skasowania przed zmianą fuse bitów. Pełna instalacja bootloadera AVR wymaga następnie wgrania aplikacji. Opis EXTENDED w dawnych notach o JTAG dotyczy starych wydań.

BODLEVEL[2:0] = 100. Wartość zapisu EFUSE wynosi 0xFC. Odczyty 0xFC oraz 0x04 oznaczają te same trzy bity. Próg 4,3 V jest nominalny. Producent podaje zakres 4,1–4,5 V. Reset dotyczy zasilania mikrokontrolera. Nie potwierdza stanu szyny 12/24 V ani położenia styków przekaźników.

**Uwaga dotycząca R0808.** Projekt przewiduje 18,432 MHz, a producent ATmega2560 podaje do 16 MHz przy 4,5–5,5 V. BOD nie usuwa ryzyka pracy poza tym zakresem. Wydanie zachowuje dotychczasowe taktowanie. Zmiana kwarcu wymaga dopasowania czasów i transmisji w obu wsadach.

## STM32F103RE

Oba moduły STM mają sprzętowy POR/PDR o stałym progu, typowo 1,88 V przy spadku i 1,92 V przy wzroście. W Option Bytes tego modelu nie ma wyboru progu BOR. ST-LINK sprawdza napięcie odniesienia w trakcie przygotowania do zapisu. Nie jest to ochrona ciągła. Wewnętrzny detektor PVD przy najwyższej nastawie może zgłaszać spadek typowo przy 2,78 V i powrót przy 2,88 V. Wymaga obsługi w oprogramowaniu i sam nie resetuje układu. Ta wersja nie włącza PVD. Jeśli konieczny jest niezależny reset przy wyższym napięciu, należy ocenić zewnętrzny układ nadzorujący zasilanie.

## Odczyt zabezpieczenia i kontrola Flash

W GRYFEXPERT wybierz moduł → **Informacje** → **Sprawdź zasilanie** lub **Sprawdź Flash**. Po wykryciu niezgodności CRC, nieprawidłowej nastawy BOD lub niskiego napięcia na wejściu R0808-STM kliknij trójkąt obok modułu. Otworzy jego szczegóły. Po usunięciu przyczyny ponów odpowiedni odczyt. Wyniki dotyczą bieżącego połączenia. Kontrolę CRC uruchamiasz ręcznie.

| Zapytanie dla ID 1 | Przykład odpowiedzi | Znaczenie |
|---|---|---|
| `AT+Power=1` | `POWER=1,BOD=4300,EFUSE=FC` | AVR, próg w mV i nastawa EFUSE. Wartość 0 oznacza BOD wyłączony, −1 kod zarezerwowany. |
| `AT+Power=1` | `POWER=1,BOD=FIXED` | STM32 z fabrycznym progiem resetu. R0808-STM może dodać np. `,SUPPLY_MV=12000` dla wejścia zasilania płytki. |
| `AT+FlashCRC=1` | `FLASHCRC=1,FW=45,LEN=253952,CRC=0966A6E4` | R0808, wersja, liczba bajtów i CRC32 aplikacji. |

Każde polecenie zakończ CR. Podstaw ID 1–35, dla samej ETH-Mini-0404T użyj ID 1. Dopasuj odpowiedź po typie, ID, wersji i długości. Poczekaj na wynik do 20 s. W trakcie obliczeń mogą nadejść inne raporty.

CRC32 (wariant ZIP) obejmuje obraz aplikacji z pustymi bajtami 0xFF do rozmiaru LEN. Dla STM początek to 0x08008000, a zastrzeżone obszary użytkownika w zakresie transportowym są traktowane jak 0xFF. Bootloader, konfiguracja i programy BASIC nie podlegają kontroli. Porównuj wyłącznie z obrazem dokładnie tego samego modelu, wariantu i wersji po weryfikacji SHA-256. Niezgodność wskazuje różne dane. Do potwierdzenia fizycznej usterki potrzebne są dalsze testy.

Obsługa od wersji R0806T 46, R0808 44, S0804 i S0804-OLD-1284 45, R0806T-OLD 15, S0804-OLD 6, ETH0606T 45, ETH-Mini-0404T 10, R0808-STM 12 i LED 0812 STM 4.

## Wzorce CRC32 do wydania GRYFEXPERT 0.5.138

Te wartości dotyczą dokładnie aplikacji z tego wydania. W HA lub RTI integracja może porównać pole CRC ze wzorcem po zgodności modelu, wersji FW i długości LEN. Brak odpowiedzi albo właściwego wzorca oznacza brak wyniku. Do pamięci modułu zapisuj wyłącznie po świadomym potwierdzeniu operatora.

| Model | FW | LEN w bajtach | CRC32 |
|---|---:|---:|---|
| ETH0606T | 47 | 253952 | `C82D9F10` |
| R0808 | 45 | 253952 | `0966A6E4` |
| R0806T | 47 | 122880 | `B63ED197` |
| S0804 | 46 | 122880 | `86B3392E` |
| R0806T-OLD | 16 | 61440 | `C87D4FA5` |
| S0804-OLD | 6 | 57344 | `0F853164` |
| R0808-STM | 14 | 458752 | `C0F1CD19` |
| S0804-OLD-1284 | 45 | 122880 | `901572DB` |
| LED0812-STM | 6 | 458752 | `3F2AC0ED` |
| ETH-Mini-0404T | 13 | 28672 | `4C4E35A6` |
| ETH0812-STM | 3 | 458752 | `9F128B93` |

## Jak odróżnić błąd danych od awarii Flash

Na obsługiwanych modułach `AT+Info=1` podaje identyfikację, a `AT+ResetStats=1` historię resetów dla ID 1. R0808-STM udostępnia też `AT+Board=1` z pomiarem wejścia zasilania. Podstaw właściwe ID i zakończ polecenie znakiem CR. Historia resetów sama nie potwierdza stanu Flash.

Dla R0808 z dokładnie odpowiadającym mu plikiem aplikacji można wykonać samą weryfikację przez USBasp. W katalogu rozpakowanego Programatora w PowerShell użyj polecenia

```powershell
.\avrdude-8.3\avrdude.exe -C .\avrdude-8.3\avrdude.conf -N -p m2560 -c usbasp -B 10 -n -U flash:v:R0808-firmware.hex:i
```

Porównywane są adresy opisane w tym HEX-ie. Plik musi pochodzić z dokładnie tego samego wydania, modelu i wariantu. Starsza poprawna aplikacja będzie różna od najnowszej. Polecenie nie zapisuje pamięci, ale zatrzymuje pracę procesora. Gdy odczyt jest zablokowany, wynik jest nieznany. Nie zdejmuj blokady przez kasowanie w ramach diagnostyki.

Jeżeli stwierdzisz rozbieżność, sprawdź zasilanie, połączenie i plik wzorcowy. Powtórz odczyt, zabezpiecz konfigurację i dopiero po potwierdzeniu rozbieżności rozważ ponowne wgranie tego samego HEX-a. Zweryfikuj zapis i ponów odczyt po restarcie. Powtarzalny błąd tego samego bitu po zapisie przy stabilnym zasilaniu uzasadnia diagnostykę sprzętu. Samo niezgodne CRC nie dowodzi uszkodzenia komórki.

## Dokumentacja producentów

* [ATmega2560, tabela 31-6 i limity taktowania](https://ww1.microchip.com/downloads/en/devicedoc/atmega640-1280-1281-2560-2561-datasheet-ds40002211a.pdf#page=361)
* [ATmega1284P i ATmega644PA, tabela 28-13](https://ww1.microchip.com/downloads/en/devicedoc/atmel-8272-8-bit-avr-microcontroller-atmega164a_pa-324a_pa-644a_pa-1284_p_datasheet.pdf#page=326)
* [ATmega644P, tabela 25-7](https://ww1.microchip.com/downloads/en/DeviceDoc/ATmega164P-324P-644P-Data-Sheet-40002071A.pdf#page=328)
* [ATmega328P, tabela 29-12](https://ww1.microchip.com/downloads/en/DeviceDoc/ATmega48A-PA-88A-PA-168A-PA-328-P-DS-DS40002061A.pdf#page=314)
* [STM32F103RE, tabela 12](https://www.st.com/resource/en/datasheet/stm32f103re.pdf#page=45) i [Option Bytes w PM0075](https://www.st.com/resource/en/programming_manual/cd00283419-stm32f10xxx-flash-memory-microcontrollers-stmicroelectronics.pdf#page=20)
