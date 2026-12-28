# ETH Mini 0404T

**[Pobierz aktualny HEX aplikacji](https://raw.githubusercontent.com/GRYF-SMART/gryfsmart-firmware/main/ETH-Mini-0404T/ETH-Mini-0404T-firmware.hex)** · **[Pobierz bootloader v2](https://raw.githubusercontent.com/GRYF-SMART/gryfsmart-firmware/main/ETH-Mini-0404T/ETH-Mini-0404T-bootloader.hex)** · [Programator](../AKTUALIZATOR) · [Instalator bootloadera](../BOOTLOADER) · [Protokół](../PROTOKOL)

**ETH Mini 0404T zajmuje zawsze ID 1 w swojej linii.** Łączy Ethernet z RS-232, steruje czterema przekaźnikami i odczytuje cztery czujniki DS18B20. Do każdej linii pomiarowej podłącz jeden czujnik w trybie zasilania pasożytniczego. Numer kanału wynika z numeru zacisku na płytce 328_v10 z ATmega328P 16 MHz i W5500.

Każda bramka w tej samej sieci LAN musi mieć własny adres IPv4. Za każdą z nich nadaj sterownikom kolejne **ID 2–35**. Przykładowo urządzenie o ID 2 za bramką `192.168.1.201` i urządzenie o ID 2 za bramką `192.168.1.202` należą do dwóch odrębnych linii.

| Kanał | Wyjście | Czujnik na XS7 | Zmienna wyjścia w RTI |
|---|---|---|---|
| 1 | K1 · XS3 · D4 | pin 2 · A0 | `O1_ID1` |
| 2 | K2 · XS4 · D5 | pin 3 · A1 | `O2_ID1` |
| 3 | K3 · XS5 · D6 | pin 4 · A2 | `O3_ID1` |
| 4 | K4 · XS6 · D7 | pin 5 · A3 | `O4_ID1` |

**XS7 pin 1 to wspólna masa GND.** Po restarcie wszystkie cztery wyjścia są wyłączone. Informacja zwrotna potwierdza stan sterowania przekaźnikiem. Stan fizycznych styków nie jest mierzony.

## Uruchomienie i aktualizacja

1. Zapisz projekt i zanotuj parametry sieci. Sprawdź, czy żaden moduł za bramką nie używa już ID 1. Przy migracji zmień w projekcie odwołania do dawnych numerów, także w regułach i wizualizacjach.
2. W **GRYFSMART-Programatorze 2.0.39** wybierz **ETH Mini 0404T** i kliknij **Sprawdź bootloader**. Instalację bootloadera v2 przez USBasp wykonuj tylko przy pierwszym uruchomieniu bez bootloadera lub przy jego wymianie. **Instalacja bootloadera kasuje aplikację.** Po weryfikacji odłącz USBasp i wgraj aplikację.
3. Wybierz **GitHub — najnowszy HEX** albo wskaż plik z komputera. Do aktualizacji aplikacji służy plik `ETH-Mini-0404T-firmware.hex`. Instalator używa pliku `ETH-Mini-0404T-bootloader.hex`. Jeżeli moduł ma już firmware 10 i bootloader v2, sama zmiana nazw plików nie wymaga ponownego wgrywania. Przy wgrywaniu przez Ethernet naciśnij RESET na płytce. Przez RS-232 użyj XS2, ustaw SW1 na RS-UART i wybierz 115200, 8N1. Zapewnij ciągłość zasilania do zakończenia weryfikacji.
4. W **GRYFEXPERT 0.5.132** sprawdź IPv4 przez RS-232, następnie wybierz **TCP/IP** i połącz się z adresem bramki na porcie **5002**. Przed skanem zapisz projekt. **Rozpoznaj moduły tylko** pozostawia adresy sprzętowe bez zmian. **Rozpoznaj moduły i nadaj ID** zapisuje nowe numery w urządzeniach za bramką.
5. Wybierz ID 1 i sprawdź stany wyjść oraz temperatury. Bramka obsługuje **jednego klienta TCP**. Przed serwisem zwolnij połączenie RTI lub Home Assistant. Po zakończeniu rozłącz GRYFEXPERT.

| Tryb | Adres IPv4 | Port TCP |
|---|---|---|
| Sterowanie i konfiguracja | Adres zapisany w EEPROM, domyślnie `192.168.1.201` | 5002 |
| Bootloader v2 | Jak w aplikacji, przy braku poprawnej konfiguracji `192.168.1.201` | 5001 |
| Starszy bootloader v1 | Zawsze `192.168.1.201` | 5001 |

Bootloader v2 odczytuje dwa rekordy EEPROM i wybiera najnowszy poprawny adres, maskę oraz bramę. Używa tego samego adresu MAC co aplikacja. Jeżeli oba rekordy są puste lub uszkodzone, podłącz pojedynczy moduł w wydzielonej sieci `192.168.1.0/24`. Aktualizacja aplikacji przez Ethernet lub RS-232 pozostawia dotychczasowy bootloader. Obie wersje bootloadera zwracają identyfikator `GRYFMINI1`.

## Konfiguracja w RTI

Dodaj [GRYF ETH Driver 2.0](../RTI/GRYF-ETH.md) dla wybranej bramki. Wybierz **ETH Mini 0404T**, jej adres IP i port **5002**. Wlicz ID 1 do liczby modułów. Wybierz czujniki 1–4 dla ID 1 i przypisz stany wyjść z tabeli do podświetleń przycisków. Każda dodatkowa bramka wymaga własnej instancji drivera z osobnym IP.

## Zgodność z wcześniejszymi projektami

Firmware 9 obsługiwał te same cztery wyjścia i cztery czujniki pod wcześniejszym identyfikatorem. Wersje 1–8 działały jako most bez lokalnych wyjść i pomiarów. W dotychczasowych projektach [GRYF Driver 2.37](../RTI/README.md) ustawienie typu 12 odpowiada bramce z czterema wyjściami i czujnikami. Dla firmware 10 sprawdzaj identyfikację bezpośrednio w GRYFEXPERT.

## Diagnostyka

Komendy ASCII kończy znak CR. Przykłady dotyczą standardowego wariantu ID 1.

| Zapytanie | Oczekiwana odpowiedź |
|---|---|
| `AT+Find=1` | `AT+Find=1,10,ETH-Mini-0404T` dla firmware 10 |
| `AT+NetFind` przez RS-232 | Parametry sieci, w tym IP, maska, brama i stan W5500 |
| `AT+GetOut=1` | np. `O=1,1,0,0,0` przy włączonym pierwszym wyjściu |
| `AT+ReadTemp=1,1,2` | np. `T=1,1,215` dla 21,5 °C |
| `AT+ReadTemp=1,4,5` | temperatura czwartego czujnika, końcowa liczba jest sumą ID i numeru kanału |

Driver odczytuje cztery kanały po połączeniu. Bramka przekazuje pierwszy poprawny pomiar, zmiany i ponowne potwierdzenia co około 12 s. RTI rozpoznaje zarówno `T=1,1,215`, jak i wcześniejsze `T=1,1,21,5`. Odczyt przed pierwszym poprawnym pomiarem lub bez czujnika zwraca `RuleERROR=1`. Po utracie zgłaszanego wcześniej pomiaru bramka wysyła jednorazowo wartość diagnostyczną `-1270`. Driver wtedy wygasza wskazanie. Wartość rozruchowa +85,0 °C jest odrzucana, dlatego ten wariant nie służy do pomiarów wymagających wskazania dokładnie +85,0 °C.

Przed uruchomieniem automatyki zweryfikuj kanały i reakcję na utratę pomiaru na docelowej instalacji. ETH Mini 0404T nie udostępnia lokalnego PWM, wejść logicznych ani zapisu własnego firmware przez RTI.


[1. Aplikacja GRYFEXPERT](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/GRYFSMART) · [2. GRYFSMART-Programator](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/AKTUALIZATOR) · [3. Driver Home Assistant](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/HOME-ASSISTANT) · [4. Driver RTI](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/RTI) · [GRYF ETH Driver](https://github.com/GRYF-SMART/gryfsmart-firmware/blob/main/RTI/GRYF-ETH.md) · [5. Instalator Bootloader](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/BOOTLOADER) · [6. Protokół GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/PROTOKOL) · [7. System i moduły GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/SYSTEM)
