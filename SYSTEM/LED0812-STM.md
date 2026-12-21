# GRYF LED 0812 STM

## Firmware 3

Firmware 3 przyspiesza obsługę ramek CHAIN. Nowy bootloader LED obsługuje CHAIN2 i CHAIN1. O wyborze szybszego trybu decyduje próba przed rozpoczęciem zapisu.

Moduł zgłasza identyfikator `LED0812-STM`. Połącz port wyjściowy poprzedniego R0808 STM z J5, a J6 z portem wejściowym następnego R0808 STM. Oba złącza RJ45 przenoszą RS‑232 115200 8N1 i zasilanie. Nie podłączaj do Ethernetu. Każdy moduł potrzebuje unikalnego ID 1–35. Nowy LED ma domyślnie ID 1. Funkcja „Rozpoznaj moduły i nadaj ID” zmienia adresy według pozycji fizycznej. Sprawdź adresy w SLOT-ach po zmianie kolejności urządzeń.

1. W **Regułach** wybierz jedną z 16 pozycji. W **Kiedy?** zaznacz zdarzenia na wybranych wejściach. Zdarzenia działają niezależnie. Zaznaczenie zwarcia i PS może wykonać tę samą akcję dwa razy podczas jednego krótkiego naciśnięcia.
2. W **Wejściach** ustaw maksymalny czas PS i próg PL co 0,1 s. Domyślne wartości to 0,5 s i 1,5 s. PS następuje po zwolnieniu, PL raz po osiągnięciu progu. Pomiędzy progami działają tylko zbocza. Filtr wejścia trwa 22 ms.
3. W **W tym module** ustaw niezależne akcje kanałów 1–12. Kanały 1–4, 5–8 i 9–12 odpowiadają sekcjom J2, J7 i J10. Możesz pozostawić stan, przywrócić ostatni poziom, wyłączyć, przełączyć z pamięcią, ustawić 0–100% lub przełączać pomiędzy zerem a nastawą. Rampa 0–5 s z krokiem 0,1 s. W **Online** można też testować grupy RGBW i CCT.
4. W **Inne moduły** ustaw do czterech SLOT-ów. Obsługiwane cele to przekaźniki 6/8, rolety, PWM R0806T, impuls, timer oraz pojedynczy kanał PWM, grupę RGBW lub parę CCT innego modułu LED. Każda z tych trzech akcji pobiera jeden SLOT. Kilka SLOT-ów może wskazywać to samo ID.
5. Zapis projektu zachowuje również nazwy na komputerze. Po wysłaniu konfiguracji do sterownika zapis Flash obejmuje reguły, SLOT-y, progi i zapamiętane poziomy PWM z chwili zapisu. Wyjścia po restarcie są wyłączone. Czas, BASIC, termostaty i komunikacja z J14 nie są funkcjami tej wersji.

## Sterowanie barwą

W Regułach i Online wybierz **Sterowanie barwą**. Kolor na ekranie jest przybliżony. Fizyczna barwa zależy od taśmy i proporcji strumieni świetlnych. Zakres PWM nie jest pomiarem w kelwinach.

- **RGBW** używa kanałów 1–4 kolejno R, G, B, W. Wybierz kolor z palety i dodaj dowolny udział kanału białego. Jasność skaluje wszystkie cztery kanały. Aby użyć tylko białego, wybierz czarny RGB i ustaw W.
- **CCT** łączy pary 1–2, 3–4, 5–6, 7–8, 9–10 lub 11–12. Nieparzyste wyjście steruje zimną bielą, parzyste ciepłą. Przy jasności 80% i udziale ciepłej bieli 25% kanały dostają odpowiednio 60% i 20%. Możesz używać RGBW i jednocześnie czterech par CCT od kanału 5. Kanały zajęte przez RGBW obsługują jeden rodzaj taśmy w danej instalacji.
- **Wpisz do reguły** zastępuje akcje wybranych kanałów. W projekcie i sterowniku zapisują się poziomy PWM i rampy. Po odczycie poziomy można dalej edytować. **Wykonaj dla grupy** zmienia grupę na żywo jednym poleceniem. W zdalnym SLOT-cie ustawienie grupy wysyłane jest w jednej ramce z tą samą rampą dla wszystkich jej kanałów.

## Zdalne sterowanie z reguł

Nadajniki LED0812-STM od FW 2 oraz R0808-STM od FW 10 obsługują trzy typy SLOT-ów LED. R0808 AVR, R0806T i ETH0606T po aktualizacji obsługują typ 7. LED0812-STM z FW 1 może już odbierać wszystkie trzy rodzaje poleceń, a jako nadajnik steruje pojedynczym kanałem. Na docelowym module LED wybierz lokalne akcje, jeśli chcesz sterować jego własnymi wyjściami.

| Typ RuleRemote | Pola danych w kolejności zapisu | Polecenie po wyzwoleniu |
|---|---|---|
| 7 | kanał 1–12, akcja, procent, rampa | `AT+PWM` |
| 8 | R, G, B, W, rampa | `AT+PWMGroup` dla kanałów 1–4 |
| 9 | pierwszy kanał nieparzysty 1–11, zimny, ciepły, rampa | `AT+PWMGroup` dla pary |

Poziomy zapisywane są w procentach. W CCT suma poziomów wynosi najwyżej 100%. Rampa 0–50 oznacza czas 0–5 s. Zostaje 16 reguł po cztery SLOT-y. Starsze zapisane konfiguracje zachowują swój układ.

Przykład dla ID 1, reguły 3 i SLOT-u 2 sterującego ID 4. Polecenie `AT+RuleRemote=1,3,2,4,9,5,60,20,10,114` ustawia CCT na kanałach 5–6 z rampą 1 s. Po zapisaniu SLOT-ów włącz regułę poleceniem `AT+Rule` i zapisz konfigurację. Przy wyzwoleniu moduł nada `AT+PWMGroup=4,5,2,10,60,20,101`.

## Wgrywanie

Pierwsza instalacja na PCB LED v1 wymaga **GRYFSMART-Instalatora 2.0.35** oraz ST-LINK/SWD. Wybierz GRYF LED 0812 STM. Plik [LED0812-STM-bootloader.hex](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.17-led0812-stm/LED0812-STM-bootloader.hex) zawiera bootloader v1-stm32-led. R0808 STM ma inny układ wyprowadzeń i osobny bootloader. Przygotuj kopię Flash. Sprawdź sygnały przy resecie bez zasilania sekcji LED.

W drugim kroku użyj **GRYFSMART-Programatora 2.0.36** i portu RS‑232 J5, 115200 8N1. Wybierz [LED0812-STM-firmware.hex](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/latest/download/LED0812-STM-firmware.hex). Aktualizacje przez CHAIN1 zachowują adres i reguły.

Po pierwszym uruchomieniu aplikacji w GRYFEXPERT wybierz moduł, otwórz **Informacje** i kliknij **Odczytaj wersję**. Następnie kliknij **Sprawdź i pobierz najnowszy wsad**. Program porównuje wersję i sprawdza sumę SHA-256, model, procesor, kwarc oraz obszar pamięci. Przycisk **Aktualizuj soft** pozwala przejść do nowszej wersji. Podczas aktualizacji wyjścia wygasną. Po starcie odczytaj wersję ponownie. W tej wersji aktualizacja LED działa przez COM i bramkę ETH, a RTI i HA pozwalają rozpoznać położenie modułu.

W trybie bootloadera obie diody portów świecą stale. Obraz aplikacji zaczyna się od 0x08008000. Po aktualizacji moduł uruchamia aplikację wyłącznie po pomyślnej kontroli CRC i zgodności modelu. Po przerwaniu zapisu połącz się jeszcze raz z bootloaderem i ponów pełną aktualizację. Zachowane są strony konfiguracji od 0x0807E000 oraz adres od 0x0807F000. Pełne kasowanie układu przez SWD usuwa też dane. Wersja aplikacji 2 wymaga prób stanowiskowych.

Testy ARM wymagają Unicorn, pyelftools i obrazu ELF R0808 STM do testu mieszanego. Uruchom skrypty `tests/regression.py`, `tests/mixed.py`, `tests/led_slots.py`, `tests/rules.py`, `tests/pwm.py` oraz `tests/pwm_hw.py` i `tests/boot.py`. Testy emulują peryferia. Na stanowisku zacznij bez zasilania J11–J13. Sprawdź wykrywanie, oba kierunki komunikacji, zapis i ponowny odczyt po restarcie. Potwierdź oscyloskopem częstotliwość i stan wszystkich wyjść przy starcie i resecie, szczególnie PB3 i PB4 pełniących wtedy funkcje JTAG.

**Ograniczenie sprzętowe.** Na schemacie bocznik 10 mΩ i wzmocnienie 11 dają nominalnie 1,32 V przy 12 A. Dzielnik 4,7 kΩ / 4,7 kΩ z 5 V daje 2,5 V, czyli idealny próg ok. 22,7 A. Nie traktuj go jako zabezpieczenia 12 A. Wymagana oddzielna weryfikacja zabezpieczenia i poziomów logicznych na PCB przed podłączeniem obciążeń. Sygnały DISABLE są wejściami. Stan niski blokuje cztery kanały danej sekcji. Po ustąpieniu sygnału polecenie wyłączenia pozwala skasować blokadę. Powrót do świecenia wymaga nowej akcji.

## Protokół

Ramki ASCII do 199 znaków, zakończone CR, odpowiedzi CRLF. Komendy obcych ID i raporty przechodzą na drugi port. Search zwiększa licznik pozycji, a Discovery i CHAIN1 zmniejszają licznik przeskoków. Obsługiwany jest tranzyt aktualizacji kolejnych urządzeń. LED obsługuje CHAIN1 przez UART4 i przekazuje aktualizacje przez UART5. W sesji Cfg działa ochrona przed akcjami, z wygaśnięciem po 60 s i bez odtwarzania przytrzymanych wejść.

- `AT+PWM=2,12,4,65,20,103` ustawia kanał 12 w ID 2 na 65% z rampą 2 s. Ostatnie pole to suma wcześniejszych pól. `AT+GetPWM=2,12` zwraca ID, kanał, poziom, cel, pamięć, aktywność rampy i częstotliwość.
- `AT+PWMGroup=2,11,2,0,60,20,95` ustawia w ID 2 parę 11–12 bez rampy. Kolejne pola to ID, pierwszy kanał, liczba kanałów, czas w dziesiątych sekundy, poziomy oraz ich suma wraz z nagłówkiem liczbowym. RGBW wymaga pierwszego kanału 1 i czterech poziomów.
- Rule zachowuje 8 masek PS=1, PL=2, zwarcie=4, rozwarcie=8 oraz 8 zarezerwowanych zer. RulePWM przyjmuje numer kanału i trójkę akcja, procent, rampa lub kanał 0 i 12 kolejnych trójek. RuleRemote typu 7 przenosi kanał, akcję, procent i rampę. Zmiana PWM lub SLOT-u reguły wyłącza ją do ostatniego polecenia Rule.

## Płytka v1

Rewizja v1. Źródła właściciela to `GRYF LED 0812_v1.kicad_sch` i `GRYF LED 0812_v1.pdf`. Mapa sieci U3 (STM32F103RET6) z eksportu KiCad.

| Sekcja | Zasilanie | Wyjścia | PWM CH1–CH4 | Pomiar prądu | DISABLE |
|---|---|---|---|---|---|
| 1 | J11 | J2 | PB1, PB0, PC8, PB8 | PC1 | PB2 |
| 2 | J12 | J7 | PB9, PA0, PA3, PA1 | PC2 | PA4 |
| 3 | J13 | J10 | PB3, PB6, PB5, PB4 | PC3 | PC0 |

Na J2/J7/J10 lokalne kanały 1–4 odpowiadają stykom 4–1. Styk 5 to VCC. Stopień mocy ma 6 × TC4427A i 12 × XRS80N04D. PWM 2 kHz wykorzystuje TIM2, TIM3, TIM4, TIM5 i TIM8. Tablica w `src/pwm_hw.c` zawiera przypisania kanałów.

- J3 IN1–8 przez LTV-217 kolejno PB10–PB15, PC6, PC7.
- NTC 10 kΩ R7 na PA5, pomiar szyny +11,7 na PA2, detekcja zasilania J5 przez U23 na PA15.
- J5 i J6 RS-232 przez SP3232, UART4 PC10/PC11 i UART5 PC12/PD2. K11 przełącza linie komunikacyjne.
- J14 panel LED USART1 PA9/PA10. LED_INFO1–4 kolejno PA12, PA11, PA8, PC9.
- J1 i J9 SWD PA13/PA14. Oscylator główny PD0/PD1, RTC PC14/PC15, VBAT z C25.
- Założenia właściciela dla projektu do potwierdzenia na PCB v1 — 12 V elektronika, LED do 24 V, maks. 12 A na kanał i łącznie 12 A na sekcję, miedź 2 oz.
