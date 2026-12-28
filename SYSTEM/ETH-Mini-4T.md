# ETH-Mini-4T

**[Pobierz HEX aplikacji 4T](https://raw.githubusercontent.com/GRYF-SMART/gryfsmart-firmware/main/HEX/ETH-Mini-4T-firmware.hex)** · [Driver RTI i instrukcja](../RTI/README.md)

Moduł łączy sieć Ethernet z linią RS-232. Na płytce 328_v10 z ATmega328P 16 MHz i W5500 steruje czterema przekaźnikami i odczytuje cztery czujniki DS18B20. Każdy czujnik pracuje na oddzielnej linii w trybie zasilania pasożytniczego. Numer kanału wynika z numeru zacisku.

| Kanał | Wyjście | Czujnik na XS7 | Zmienna wyjścia w RTI |
|---|---|---|---|
| 1 | K1 · XS3 · D4 | pin 2 · A0 | `O1_ID1` |
| 2 | K2 · XS4 · D5 | pin 3 · A1 | `O2_ID1` |
| 3 | K3 · XS5 · D6 | pin 4 · A2 | `O3_ID1` |
| 4 | K4 · XS6 · D7 | pin 5 · A3 | `O4_ID1` |

**XS7 pin 1 to wspólna masa GND.** Po restarcie wszystkie cztery wyjścia są wyłączone. Informacja zwrotna potwierdza stan sterowania przekaźnikiem. Stan fizycznych styków nie jest mierzony.

## Uruchomienie

1. Sprawdź wersję płytki i obecność bootloadera GRYF ETH Mini GATE dla ATmega328P. W GRYFSMART-Programatorze użyj funkcji **Sprawdź bootloader**. Programowanie bez rozpoznanego, zgodnego bootloadera wymaga osobnego przygotowania sprzętu.
2. Wybierz rodzinę sprzętową **ETH Mini GATE**, następnie **Plik z komputera** i pobrany plik **ETH-Mini-4T**. Użyj ręcznego RESET. Przez Ethernet bootloader używa `192.168.1.201:5001`. Zwykła automatyczna aktualizacja GATE pobiera wariant bez lokalnych wyjść i czujników. Zachowaj ciągłość zasilania w trakcie zapisu.
3. Po starcie aplikacji sprawdź adres IP. Domyślnie jest to `192.168.1.201`, a zapisana konfiguracja sieci w EEPROM ma pierwszeństwo. **Port aplikacji to TCP 5002.** Polecenie `AT+NetFind` przez port szeregowy zwraca konfigurację sieci. Bramka obsługuje jednego klienta TCP.
4. W Integration Designer wybierz **GRYF Driver 2.35 lub nowszy → Driver Properties → TCP/IP**. Wprowadź IP aplikacji i wybierz **ETH-Mini-4T** dla **ID 1**. Kolejne sterowniki mają ID od 2 do 35. Linie RS-232 pracują z parametrami 115200, 8N1.
5. Nadaj nazwy wyjściom. Wybierz akcję włączenia, wyłączenia, przełączenia lub włączenia na czas. W polu **Reversed** przypisz zmienną odpowiadającą wyjściu. W sekcji **Czujniki temperatury** włącz wybrane wskazania, nadaj im nazwy i wybierz ID 1 oraz kanały 1–4. Tych samych źródeł możesz użyć w regulatorach.

## Diagnostyka

Komendy ASCII kończy znak CR. Przykłady dotyczą standardowego wariantu ID 1.

| Zapytanie | Oczekiwana odpowiedź |
|---|---|
| `AT+Find=1` | `AT+Find=1,1,ETH-Mini-4T` dla firmware 1 |
| `AT+GetOut=1` | np. `O=1,1,0,0,0` przy włączonym pierwszym wyjściu |
| `AT+ReadTemp=1,1,2` | np. `T=1,1,215` dla 21,5 °C |
| `AT+ReadTemp=1,4,5` | temperatura czwartego czujnika, końcowa liczba jest sumą ID i numeru kanału |

Driver odczytuje cztery kanały po połączeniu. Bramka przekazuje pierwszy poprawny pomiar, zmiany i ponowne potwierdzenia co około 12 s. RTI rozpoznaje zarówno `T=1,1,215`, jak i wcześniejsze `T=1,1,21,5`. Odczyt przed pierwszym poprawnym pomiarem lub bez czujnika zwraca `RuleERROR=1`. Po utracie zgłaszanego wcześniej pomiaru bramka wysyła jednorazowo wartość diagnostyczną `-1270`. Driver wtedy wygasza wskazanie. Wartość rozruchowa +85,0 °C jest odrzucana, dlatego ten wariant nie służy do pomiarów wymagających wskazania dokładnie +85,0 °C.

Przed uruchomieniem automatyki zweryfikuj kanały i reakcję na utratę pomiaru na docelowej instalacji. Wariant 4T nie udostępnia lokalnego PWM, wejść logicznych ani zapisu własnego firmware przez RTI.


[1. Aplikacja GRYFEXPERT](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/GRYFSMART) · [2. GRYFSMART-Programator](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/AKTUALIZATOR) · [3. Driver Home Assistant](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/HOME-ASSISTANT) · [4. Driver RTI](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/RTI) · [5. Instalator Bootloader](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/BOOTLOADER) · [6. Protokół GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/PROTOKOL) · [7. System i moduły GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/SYSTEM)
