# ETH-Mini-0404T

**[Pobierz aktualny HEX aplikacji](https://raw.githubusercontent.com/GRYF-SMART/gryfsmart-firmware/main/ETH-Mini-0404T/ETH-Mini-0404T-firmware.hex)** · **[Pobierz bootloader v4](https://raw.githubusercontent.com/GRYF-SMART/gryfsmart-firmware/main/ETH-Mini-0404T/ETH-Mini-0404T-bootloader.hex)** · [Programator](../AKTUALIZATOR) · [Instalator bootloadera](../BOOTLOADER) · [Protokół](../PROTOKOL)

**ETH-Mini-0404T zajmuje zawsze ID 1 w swojej linii.** Łączy Ethernet z RS-232, steruje czterema przekaźnikami i odczytuje cztery czujniki DS18B20. Do każdej linii pomiarowej podłącz jeden czujnik w trybie zasilania pasożytniczego. Numer kanału wynika z numeru zacisku na płytce 328_v10 z ATmega328P 16 MHz i W5500.

Każda bramka w tej samej sieci LAN musi mieć własny adres IPv4. Za każdą z nich nadaj sterownikom kolejne **ID 2–35**. Przykładowo urządzenie o ID 2 za bramką `192.168.1.201` i urządzenie o ID 2 za bramką `192.168.1.202` należą do dwóch odrębnych linii.

| Kanał | Wyjście | Czujnik na XS7 | Zmienna wyjścia w RTI |
|---|---|---|---|
| 1 | K1 · XS3 · D4 | pin 2 · A0 | `O1_ID1` |
| 2 | K2 · XS4 · D5 | pin 3 · A1 | `O2_ID1` |
| 3 | K3 · XS5 · D6 | pin 4 · A2 | `O3_ID1` |
| 4 | K4 · XS6 · D7 | pin 5 · A3 | `O4_ID1` |

**XS7 pin 1 to wspólna masa GND.** Po restarcie wszystkie cztery wyjścia są wyłączone. Informacja zwrotna potwierdza stan sterowania przekaźnikiem. Stan fizycznych styków nie jest mierzony.

## Akcje między gałęziami od firmware 13

Mini współpracuje z jedną inną bramką i ma cztery wpisy łącznie dla obu kierunków. W GRYFEXPERT 0.5.138 wybierz akcję włączenia lub wyłączenia przekaźnika. Ograniczenie obowiązuje przy Mini po dowolnej stronie. W gałęzi Mini regułę wysyła sterownik RS-232 z nowym firmware. Polecenie może trafić zarówno do sterownika RS-232, jak i do WY1–WY4 samej Mini. Funkcje lokalne sterowników pozostają dostępne.

W narzędziu **Powiązania UDP** zapisz najpierw tabelę odbiorcy, potem nadawcy. Na końcu wyślij regułę sterownika. Po tej operacji komputer może być odłączony. Udostępnij UDP 5003 w obu kierunkach tylko w zaufanej, wydzielonej sieci. Transmisja akcji jest jawna i nie uwierzytelnia nadawcy.

## Uruchomienie i aktualizacja

1. Zapisz projekt i zanotuj parametry sieci. Sprawdź, czy żaden moduł za bramką nie używa już ID 1. Przy migracji zmień w projekcie odwołania do dawnych numerów, także w regułach i wizualizacjach.
2. W **GRYFSMART-Programatorze 2.0.43** wybierz **ETH-Mini-0404T** i kliknij **Sprawdź bootloader**. Instalację bootloadera v3 przez USBasp wykonuj tylko przy pierwszym uruchomieniu bez bootloadera lub przy jego wymianie. **Instalacja bootloadera kasuje aplikację.** Po weryfikacji odłącz USBasp i wgraj aplikację.
3. Wybierz **GitHub — najnowszy HEX** albo wskaż plik z komputera. Do aktualizacji aplikacji służy plik `ETH-Mini-0404T-firmware.hex`. Instalator używa pliku `ETH-Mini-0404T-bootloader.hex`. Do identyfikacji diodą i zapisu IP przez UDP wgraj firmware 12 lub nowszy. Przy wgrywaniu przez Ethernet naciśnij RESET na płytce. Przez RS-232 użyj XS2, ustaw SW1 na RS-UART i wybierz 115200, 8N1. Zapewnij ciągłość zasilania do zakończenia weryfikacji.
4. Otwórz **GRYFEXPERT 0.5.138 → Narzędzia → Bramki Ethernet**. Sprawdź adres i połączenie według instrukcji poniżej. Przed skanem zapisz projekt. **Rozpoznaj moduły tylko** pozostawia adresy sprzętowe bez zmian. **Rozpoznaj moduły i nadaj ID** zapisuje nowe numery w urządzeniach za bramką.
5. Wybierz ID 1 i sprawdź stany wyjść oraz temperatury. Bramka obsługuje **jednego klienta TCP**. Przed serwisem zwolnij połączenie RTI lub Home Assistant. Po zakończeniu rozłącz GRYFEXPERT.

| Tryb | Adres IPv4 | Port TCP |
|---|---|---|
| Sterowanie i konfiguracja | Adres zapisany w EEPROM, domyślnie `192.168.1.201` | 5002 |
| Bootloader v4 i v2 | Jak w aplikacji, przy braku poprawnej konfiguracji `192.168.1.201` | 5001 |
| Starszy bootloader v1 | Zawsze `192.168.1.201` | 5001 |

Bootloader v4 odczytuje z EEPROM adres IP i produkcyjny MAC. Od wersji 11 aplikacja korzysta z tego samego adresu MAC. Bez zapisanego MAC Mini nadal wylicza go z IPv4. Bootloader v2 odczytuje IP, a MAC zawsze wylicza z IP. Wersje v2 i v3 przy braku poprawnej konfiguracji IP używają `192.168.1.201/24`. Wersja v1 zawsze używa tego IP. Wszystkie trzy odpowiadają `GRYFMINI1` na TCP 5001. Aktualizacja aplikacji zachowuje bootloader.

## Wykrywanie bramek i ustawianie IP

Mini z firmware 11 odpowiada na wyszukiwanie UDP. **Firmware 12** dodaje identyfikację diodą i zapis IP z kluczem. W GRYFEXPERT zapisz projekt, rozłącz aktywne połączenie i wybierz **Narzędzia → Bramki Ethernet**.

1. W zakładce **Wyszukiwanie UDP** wybierz kartę sieciową i kliknij **Wykryj bramki**. Rozgłaszanie na UDP 5001 musi działać w tym samym segmencie sieci. Możesz wykryć urządzenie z innej podsieci IPv4. Dla bramki z indywidualnym, stałym MAC wybierz **Identyfikuj · 10 s**. Dioda RUN_UDP miga przez 10 s. Stany przekaźników pozostają bez zmian.
2. Przy pierwszym uruchomieniu podłącz komputer bezpośrednio do XS2, ustaw SW1 na RS-UART i wybierz **RS-232 / USB** oraz port COM (115200 bit/s, 8N1). Odczytaj bramkę. Przez kabel możesz ustawić statyczny adres IP, maskę, bramę i DNS bez klucza.
3. Aby zapisywać IP przez UDP, Mini musi mieć produkcyjny MAC (`FACTORY=1`). Kliknij **Sparuj przez kabel** i skopiuj wygenerowany klucz do menedżera haseł. Klucz nie trafia do projektu. Po zamknięciu okna podaj go ponownie w polu **Klucz UDP**. Ponowne parowanie zastępuje poprzedni klucz. Przy `FACTORY=0` adres MAC zależy od IP. Wtedy konfiguruj IP przez RS-232.
4. W zakładce **Wyszukiwanie UDP** ponownie wykryj bramkę, wybierz ją po MAC i wybierz **Konfiguruj IP**, podaj parametry i kliknij **Zapisz IP i sprawdź**. Po zapisie połączenie TCP zostanie przerwane. Sprawdź nowy adres, **EEPROM**, **IP_OK** i **LINK**. Zwolnij połączenie RTI lub HA i użyj **Test połączenia**. Sprawdzenie TCP wysyła `AT+Find=0`.
5. Wybierz **Dodaj do projektu / aktualizuj gałąź** i potwierdź utworzenie gałęzi lub aktualizację istniejącej według stałego MAC. Program zachowuje moduły i reguły. Bez stałego MAC program zapisze IP i port. Po zmianie adresu wskaż gałąź ręcznie. Rozpoznawanie urządzeń za bramką i nadawanie ID uruchamiasz osobno. Po zmianie IP zaktualizuj także RTI lub HA.

**Każdej bramce nadaj osobny adres IP.** Przy jednakowych MAC podłączaj urządzenia pojedynczo. Dwie płytki o tym samym MAC i IP mogą być widoczne jako jeden wpis.

### Nadawanie adresu MAC w produkcji

Od wersji 2.0.44 **każda pełna instalacja bootloadera przez USBasp** w ETH0606T i ETH-Mini-0404T automatycznie nadaje nowy MAC z datą i godziną UTC. Dotyczy to również bramek z własnym adresem. Nie trzeba zaznaczać pola „Produkcja”. Instalator rezerwuje adres, sprawdza oba rekordy EEPROM i zapisuje wynik w `INSTALACJA-OK.txt`. W przypadku niespójnych danych zatrzymuje instalację. Sama kontrola BOD i zwykła aktualizacja firmware zachowują MAC. ETH0812-STM nadal korzysta z identyfikatora mikrokontrolera.

**Pełna instalacja AVR kasuje aplikację bez kopii Flash.** Po niej wgraj właściwy HEX. Ponownie wykryj bramkę, sprawdź przypisanie do gałęzi w projekcie, rezerwacje DHCP i reguły dostępu oparte na poprzednim adresie. Zapisany adres IP oraz porty pozostają bez zmian.

Nowy lokalny adres unicast ma format `D2:TT:TT:TT:TT:RR`. Cztery środkowe bajty to liczba sekund od 1 stycznia 2020, godz. 00:00:00 UTC, od najstarszego bajtu. Ostatni bajt jest losowany z kontrolą powtórzeń w rejestrze. Przykładowy `D2:0D:2B:B4:40:57` zawiera datę 1 stycznia 2027, godz. 12:00:00 UTC. W GRYFEXPERT sprawdź opis przy odczytanym MAC. Czas pochodzi z zegara komputera w chwili przydzielenia adresu. Sam prefiks D2 nie potwierdza pochodzenia. Ze starszych adresów nie można odtworzyć daty tym sposobem.

W jednej sekundzie rejestr pozwala nadać 256 różnych adresów. Po wyczerpaniu puli ponów próbę w następnej sekundzie. Kilka niezależnych rejestrów może przydzielić ten sam adres.

Domyślny rejestr to `%LOCALAPPDATA%\GRYFSMART\MAC`. Dla kilku stanowisk ustaw na wszystkich `GRYFSMART_MAC_REGISTRY` na pełną ścieżkę do tego samego istniejącego, zapisywalnego katalogu. Rejestr chroni przed ponownym przydzieleniem zapisanego adresu. Nie kopiuj pełnego EEPROM między płytkami, bo skopiujesz również MAC.

## Konfiguracja w RTI

Dodaj [GRYF ETH Driver 2.2](../RTI/GRYF-ETH.md) dla wybranej bramki. Wybierz **ETH-Mini-0404T**, jej adres IP i port **5002**. Wlicz ID 1 do liczby modułów. Wybierz czujniki 1–4 dla ID 1 i przypisz stany wyjść z tabeli do podświetleń przycisków. Każda dodatkowa bramka wymaga własnej instancji drivera z osobnym IP. W GRYF360 wybierz **Dodaj źródło → Dodaj ETH Mini** i użyj oddzielnego klucza dla każdej instancji. Przy włączonym monitoringu sprawdź stan Flash na karcie modułu.

## Zgodność z wcześniejszymi projektami

Firmware 9 obsługiwał te same cztery wyjścia i cztery czujniki pod wcześniejszym identyfikatorem. Wersje 1–8 działały jako most bez lokalnych wyjść i pomiarów. W dotychczasowych projektach [GRYF Driver 2.37](../RTI/README.md) ustawienie typu 12 odpowiada bramce z czterema wyjściami i czujnikami. Od firmware 10 sprawdzaj identyfikację bezpośrednio w GRYFEXPERT.

## Diagnostyka

Komendy ASCII kończy znak CR. Przykłady dotyczą standardowego wariantu ID 1.

| Zapytanie | Oczekiwana odpowiedź |
|---|---|
| `AT+Find=1` | `AT+Find=1,12,ETH-Mini-0404T` dla firmware 12 |
| `AT+NetFind` przez RS-232 | Parametry sieci, w tym IP, maska, brama i stan W5500 |
| `AT+GetOut=1` | np. `O=1,1,0,0,0` przy włączonym pierwszym wyjściu |
| `AT+ReadTemp=1,1,2` | np. `T=1,1,215` dla 21,5 °C |
| `AT+ReadTemp=1,4,5` | temperatura czwartego czujnika, końcowa liczba jest sumą ID i numeru kanału |

Driver odczytuje cztery kanały po połączeniu. Bramka przekazuje pierwszy poprawny pomiar, zmiany i ponowne potwierdzenia co około 12 s. RTI rozpoznaje zarówno `T=1,1,215`, jak i wcześniejsze `T=1,1,21,5`. Odczyt przed pierwszym poprawnym pomiarem lub bez czujnika zwraca `RuleERROR=1`. Po utracie zgłaszanego wcześniej pomiaru bramka wysyła jednorazowo wartość diagnostyczną `-1270`. Driver wtedy wygasza wskazanie. Wartość rozruchowa +85,0 °C jest odrzucana, dlatego ten wariant nie służy do pomiarów wymagających wskazania dokładnie +85,0 °C.

Przed uruchomieniem automatyki zweryfikuj kanały i reakcję na utratę pomiaru na docelowej instalacji. ETH-Mini-0404T nie udostępnia lokalnego PWM, wejść logicznych ani zapisu własnego firmware przez RTI.


[1. Aplikacja GRYFEXPERT](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/GRYFSMART) · [2. GRYFSMART-Programator](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/AKTUALIZATOR) · [3. Driver Home Assistant](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/HOME-ASSISTANT) · [4. Driver RTI](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/RTI) · [GRYF ETH Driver](https://github.com/GRYF-SMART/gryfsmart-firmware/blob/main/RTI/GRYF-ETH.md) · [5. Instalator Bootloader](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/BOOTLOADER) · [6. Protokół GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/PROTOKOL) · [7. System i moduły GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/SYSTEM)
