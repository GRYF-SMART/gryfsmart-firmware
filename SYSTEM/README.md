# System i moduły GRYFSMART



## System automatyki budynkowej



**GRYFSMART jest magistralnym systemem automatyki budynkowej. Każdy moduł ma własną logikę i może pracować autonomicznie.** System ma architekturę **multi-master**: każdy sterownik może inicjować komunikację i współpracować z innymi sterownikami w prawidłowo skonfigurowanej sieci.



Moduły realizują lokalnie zaprogramowane zależności między wejściami, wyjściami i zdarzeniami. Przykładowo przycisk może włączyć oświetlenie, uruchomić roletę albo wywołać działanie innego modułu. Konfigurację przygotowuje się w aplikacji [**GRYFEXPERT**](../GRYFSMART). Lokalne reguły nie wymagają stale uruchomionego komputera.



System umożliwia integrację i sterowanie instalacjami nowoczesnego budynku: oświetleniem, roletami, markizami, ogrzewaniem, nawadnianiem ogrodu, klimatyzacją, urządzeniami audio oraz bramą wjazdową i garażową. Współpracuje z systemem alarmowym, czujkami ruchu, zalania i dymu przez odpowiednie moduły i interfejsy integracyjne.



**GRYFSMART działa lokalnie i nie wymaga chmury. Projekt konfiguracji jest przechowywany lokalnie na dysku, a program sterowania wykonuje się w modułach. Serwer wizualizacji i integracji również działa lokalnie — na komputerze z Home Assistant lub procesorze RTI.**



Integracja z HA lub RTI pozwala obsługiwać połączone instalacje domu z jednej aplikacji. Udostępnia wizualizację, dodatkowe sposoby sterowania, harmonogramy i rozbudowane scenariusze współpracy urządzeń. **Lokalne reguły modułów działają także bez HA i RTI.** Automatyzacje utworzone w HA lub RTI wymagają pracy odpowiedniego lokalnego serwera lub procesora.





Komunikacja odbywa się przez **RS-232** lub przez **Ethernet TCP/IP z modułem bramki**, np. ETH0606T. Integrator korzysta z otwartego protokołu komend. [Protokół i przykłady](../PROTOKOL) · [Aplikacja konfiguracyjna](../GRYFSMART) · [Home Assistant](../HOME-ASSISTANT) · [RTI](../RTI).



## Wybierz moduł



Kliknij nazwę, aby zobaczyć zdjęcie, zastosowanie, opis peryferiów, złączy i funkcji.



| Moduł — szczegółowy opis | Zastosowanie | Wejścia | Wyjścia | Temperatura | Komunikacja |
|---|---|---|---|---|---|
| **[ETH-Mini-0404T](ETH-Mini-0404T.md)** | Bramka Ethernet z pomiarem temperatury | — | 4 przekaźniki | 4 × DS18B20 | Ethernet, RS-232 |
| **[ETH0606T](ETH0606T.md)** | Sterowanie lokalne i bramka Ethernet | 6 | 6 przekaźników | Do 5 × DS18B20 | Ethernet, RS-232, USB; sprzętowo RS-485 |
| **[ETH0812-STM](ETH0812-STM.md)** | Bramka Ethernet i sterownik lokalny STM32 | 8 | 12 przekaźników | 3 × DS18B20 + NTC na płytce | Ethernet, RS-232 J6, RTC, NTP, GRYF BASIC |
| **[R0806T](R0806T.md)** | Oświetlenie, obwody ON/OFF i regulacja LED | 8 | 6 przekaźników + 1 PWM | 1 × DS18B20 | 2 × RS-232 |
| **[R0808](R0808.md)** | Osiem obwodów ON/OFF | 8 | 8 przekaźników | 1 × DS18B20 | 2 × RS-232; sprzętowo 2 × RS-485 |
| **[R0808-STM](R0808-STM.md)** | Wariant STM32: te same funkcje i obsługa co R0808 | 8 | 8 przekaźników | 2 × DS18B20; NTC PCB | 2 × RS-232, 2 × RS-485 |
| **[S0804](S0804.md)** | Rolety, żaluzje, markizy | 8 | 4 kanały napędów, każdy góra/dół | — | 2 × RS-232 |
| **[S0804-OLD](S0804-OLD.md)** | Starszy sterownik rolet: 16 reguł, 1 slot, 5 akcji | 8 | 4 pary zasilanie/kierunek | — | 2 × RS-232 |
| **[S0804-OLD-1284](S0804-OLD-1284.md)** | Stare mapowanie PCB, ATmega1284P / 18,432 MHz; pełne funkcje S0804, 16 reguł i 4 sloty | 8 | 4 pary zasilanie/kierunek | — | 2 × RS-232 |



Moduły wymagają zasilania **12 V DC**. Zasilanie odbiorników, LED i napędów opisano na poszczególnych stronach. Funkcjonalność RS-485 zależy od wgranego oprogramowania; obecność złącza nie oznacza automatycznie obsługi dowolnego protokołu.



## Połączenie modułów RS-232



Połączenie modułów tworzy linię:



**Komputer RS-232 → PORT 0 R0806T → PORT 1 → PORT 0 R0808 → PORT 1 → PORT 0 S0804.**



| Żyła kabla OMY 3 × 0,5 mm² | Strona pierwsza | Strona druga |

|---|---|---|

| Niebieska | GND | GND |

| Brązowa | TX | RX |

| Szara | RX | TX |



Każdy odcinek łączy **PORT 1 poprzedniego modułu z PORT 0 następnego**. TX i RX są skrzyżowane, masa GND wspólna. Komputer podłącza się do PORT 0 pierwszego modułu przez interfejs RS-232 lub adapter USB–RS232. Parametry: **115200 bit/s, 8N1, bez kontroli przepływu**. [Szczegóły komunikacji](../PROTOKOL#1-połączenie).



Osobną parą doprowadź **+12 V i 0 V do wejścia 12V DC każdego modułu**. Trzyżyłowy przewód komunikacji nie zastępuje zasilania. Zasilacz dobierz do sumy poboru wszystkich podłączonych urządzeń i spadków napięcia. Nie łącz TX/RX z +12 V ani z UART TTL.



## Ethernet, konfiguracja i uruchomienie



ETH0606T łączy sieć komputerową z modułami RS-232: **komputer / HA / RTI → Ethernet → ETH0606T → RS-232 → PORT 0 pierwszego modułu → kolejne moduły**. Wpisz rzeczywisty adres IP i port zgodny z konfiguracją bramki. [Opis ETH0606T](ETH0606T.md).

[ETH-Mini-0404T](ETH-Mini-0404T.md) ma stałe **ID 1**. Moduły podłączone za bramką przez RS-232 mają **ID 2–35**. Dla każdej bramki ustaw osobny adres IP. Do sterowania i konfiguracji używaj TCP 5002. Port TCP 5001 służy do wgrywania aplikacji przez bootloader.



1. Podłącz zasilanie i komunikację zgodnie z oznaczeniami złączy.

2. Połącz aplikację GRYFEXPERT przez RS-232 lub Ethernet i zidentyfikuj moduły.

3. Nadaj unikalne ID, nazwy oraz skonfiguruj zdarzenia wejść i działania wyjść.

4. Zapisz konfigurację i sprawdź działanie lokalnych reguł.

5. Opcjonalnie uruchom integrację HA lub RTI, odczyt stanów i wizualizację.



Nowe moduły mają bootloader. Aktualizację aplikacji opisuje [GRYFSMART-Programator](../AKTUALIZATOR), a instalację lub aktualizację bootloadera przez ISP — [GRYFSMART-Instalator](../BOOTLOADER).



Szczegółowe funkcje oprogramowania opisano w [katalogu komend](../docs/README.md).



[1. Aplikacja GRYFEXPERT](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/GRYFSMART) · [2. GRYFSMART-Programator](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/AKTUALIZATOR) · [3. Driver Home Assistant](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/HOME-ASSISTANT) · [4. Driver RTI](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/RTI) · [GRYF ETH Driver](https://github.com/GRYF-SMART/gryfsmart-firmware/blob/main/RTI/GRYF-ETH.md) · [5. Instalator Bootloader](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/BOOTLOADER) · [6. Protokół GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/PROTOKOL) · [7. System i moduły GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/SYSTEM)
