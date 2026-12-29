# 5. Instalator Bootloader

**[Pobierz najnowszą wersję 2.0.42](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.29-eth-0812/GRYFSMART-Instalator.zip)**

Instalacja ETH-0812 v1 przez ST-LINK. Aktualizacje przez CHAIN1, CHAIN2 i Ethernet GFN1. [Pełny opis wydania](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.29-eth-0812).

## Trzy ostatnie wersje

| Wersja | Data publikacji | Pobieranie | Zmiany |
|---|---|---|---|
| **2.0.42** | 2026-12-29 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.29-eth-0812/GRYFSMART-Instalator.zip) | Instalacja ETH-0812 v1 przez ST-LINK. Aktualizacje przez CHAIN1, CHAIN2 i Ethernet GFN1. [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.29-eth-0812) |
| **2.0.41** | 2026-12-29 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.29-rti-2.39/GRYFSMART-Instalator.zip) | Osobny wybór S0804-OLD-1284, nowe oznaczenia bootloaderów AVR i STM oraz zgodność z CHAIN1. [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.29-compat-0.5.135) |
| **2.0.40** | 2026-12-28 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.29-bramki-ethernet/GRYFSMART-Instalator.zip) | Produkcja ETH Mini 0404T i ETH0606T z rezerwacją i sprawdzeniem MAC w EEPROM. Bootloader v3 Mini korzysta z MAC nadanego w produkcji. [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.28-mini-udp-11) |

## GRYFSMART-Instalator 2.0.42 · GRYF ETH-0812

Pierwszą instalację [ETH-0812](../SYSTEM/ETH-0812.md) wykonaj przez ST-LINK i SWD. Wybierz dedykowany profil STM32F103RE z kwarcem 12 MHz. Bootloader v1-stm32-eth obsługuje J6 oraz Ethernet.

## GRYFSMART-Instalator 2.0.41 — ETH-Mini-0404T

1. Najpierw zaktualizuj GRYFEXPERT, Programator oraz Instalator do aktualnego wydania. Oba narzędzia 2.0.41 są też dostępne w menu Narzędzia. Przed zamknięciem poprzedniej wersji zapisz projekt.
2. Do szybkiego zapisu przez most zainstaluj GRYF Driver 2.38 w projekcie RTI albo integrację Home Assistant 0.3.27. Po zmianie sterownika RTI trzeba wysłać projekt do procesora. GRYF ETH 2.1 to osobny driver dla sterowania przez sieć.
3. Aktualizacja bootloadera jest opcjonalna. Starsze zgodne wersje pozostają obsługiwane. Starsze narzędzia z zamkniętą listą wersji mogą odrzucić nowy bootloader. Przy pierwszej instalacji użyj USBasp dla AVR lub ST-LINK dla STM32.
4. W obu programach wybieraj dokładny model płytki. S0804-OLD-1284 współdzieli bootloader z S0804, lecz aplikacja ma inne mapowanie przekaźników. Dla ETH-Mini-0404T zachowano starsze identyfikatory instalacji.
5. Osiem sterowników RS-232 obsługuje CHAIN2 z powrotem do CHAIN1 przed zapisem. Konfigurator sprawdza trasę oraz odpowiedź Q. Skrót CHAIN1 w Discovery zachowuje zgodność ze starszymi klientami. Po rozpoczęciu zapisu tryb pozostaje stały. Przerwaną aktualizację dokończ na tym samym module. Nie odłączaj zasilania podczas zapisu.
6. ETH0606T od FW 44 i ETH-Mini-0404T przekazują szybki zapis z TCP do kolejnych modułów. W programie Sieć wybierz właściwą bramkę. Dla aktualizacji samej Mini użyj osobnego trybu GFN1 przez RS-232 albo TCP 5001, port roboczy to TCP 5002. ETH0606T zachowuje STK500v2 i GFN1.
7. Zakładka Informacje pokazuje ostatnią potwierdzoną wersję bootloadera i tryb zapisu w bieżącym połączeniu. Brak danych nie wywołuje przełączenia urządzenia do bootloadera.


Wybierz profil [ETH-Mini-0404T](../SYSTEM/ETH-Mini-0404T.md). [Bootloader v4](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/latest/download/ETH-Mini-0404T-bootloader.hex) wgrywa się przez USBasp do ICSP J5. Przed instalacją zapisz projekt i zanotuj ustawienia sieci. **Instalacja bootloadera kasuje aplikację.** Po sprawdzeniu zapisu odłącz USBasp i wgraj aplikację [Programatorem](../AKTUALIZATOR).

Bootloader v4 odczytuje z EEPROM adres IP i produkcyjny MAC. Od wersji 11 aplikacja korzysta z tego samego adresu MAC. Bez zapisanego MAC Mini nadal wylicza go z IPv4. Bootloader v2 odczytuje IP, a MAC zawsze wylicza z IP. Wersje v2 i v3 przy braku poprawnej konfiguracji IP używają `192.168.1.201/24`. Wersja v1 zawsze używa tego IP. Wszystkie trzy odpowiadają `GRYFMINI1` na TCP 5001. Aktualizacja aplikacji zachowuje bootloader.

### Nadawanie adresu MAC w produkcji

W Instalatorze 2.0.41 wybierz **ETH-Mini-0404T** lub **ETH0606T** i zaznacz **Produkcja** przed pełną instalacją przez USBasp. Dla nowej płytki program losuje lokalny adres MAC typu unicast, rezerwuje go w rejestrze, zapisuje w EEPROM i sprawdza odczyt. Przy ponownej instalacji zachowuje prawidłowy adres. Na ETH0606T wspólny adres domyślny `02:47:52:06:06:01` jest w produkcji traktowany jako nieprzypisany. Po udanym zapisie sprawdź MAC w pliku `INSTALACJA-OK.txt`. Do zwykłego serwisu pozostaw opcję wyłączoną.

Domyślny rejestr to `%LOCALAPPDATA%\GRYFSMART\MAC`. Dla kilku stanowisk ustaw na wszystkich `GRYFSMART_MAC_REGISTRY` na pełną ścieżkę do tego samego istniejącego, zapisywalnego katalogu. Rejestr chroni przed ponownym przydzieleniem zapisanego adresu. Nie kopiuj pełnego EEPROM między płytkami, bo skopiujesz również MAC.

### Parowanie bramki z GRYFEXPERT

Do zmiany IP przez UDP użyj **ETH-Mini-0404T z firmware 12** lub **ETH0606T z firmware 46** z indywidualnym MAC. Funkcja działa w aplikacji modułu. Nie wymaga wymiany bootloadera. Po wgraniu aplikacji wybierz **Narzędzia → Bramki Ethernet → RS-232 / USB** w GRYFEXPERT 0.5.135. Podłącz jedną bramkę, odczytaj ustawienia i kliknij **Sparuj przez kabel**. Skopiuj klucz do menedżera haseł. Projekt go nie przechowuje. Chroń kopie EEPROM, które mogą zawierać ten klucz. [Konfiguracja bramek Ethernet](../GRYFSMART#bramki-ethernet).

## GRYFEXPERT 0.5.135 — kontrola zasilania

Wybierz Narzędzia → GRYFSMART-Instalator. Przed serwisem zapisz projekt, zatrzymaj sterowane urządzenia i przygotuj stabilne zasilanie. Programator sprzętowy może zresetować moduł.

Na płytkach AVR z procesorem zasilanym napięciem 5 V pełna instalacja ustawia BOD na typowo 4,3 V i weryfikuje odczyt przed zapisem bootloadera. Kasuje aplikację. W działającym module wybierz „Tylko BOD 4,3 V”, aby przez USBasp ustawić sam próg bez kasowania Flash i EEPROM. Dla S0804-OLD-1284 wybierz S0804. Gdy układ jest zablokowany, tryb „Tylko BOD” zatrzyma się bez kasowania. Aktualizacja HEX przez RS-232 lub Ethernet nie ustawia fuse bitów.

R0808-STM i LED0812-STM mają stały sprzętowy próg resetu. Instalator sprawdza przed zapisem napięcie referencyjne ST-LINK. Dla tych płytek 3,3 V przyjęto zakres serwisowy 3,0–3,6 V. Odczyt spoza zakresu, uszkodzony lub sprzeczny blokuje zapis. Przy braku odczytu potwierdź własny pomiar albo anuluj. Kontrola dotyczy chwili instalacji. Program nie zmienia Option Bytes.

[Szczegóły ustawień dla każdego procesora](https://github.com/GRYF-SMART/gryfsmart-firmware/blob/main/BOOTLOADER/BOD.md)

Przed rozpoczęciem zapisu GRYFEXPERT i Programator sprawdzają bootloader i drogę do modułu. CHAIN2 zmniejsza liczbę potwierdzeń i lokalnie czyści puste obszary aplikacji. Kontrola modelu i CRC całego obrazu pozostaje aktywna. Starsze bootloadery korzystają z CHAIN1. Instalacja nowego bootloadera jest opcjonalna.

Zmiana bootloadera wymaga programatora USBasp dla AVR lub ST-LINK dla STM. W AVR po instalacji wgraj ponownie aplikację. Przed serwisem zapisz projekt i kopię konfiguracji. Instalator ostrzega, jeśli nie może odczytać EEPROM. Nie wyłączaj zasilania w trakcie zapisu.

## LED0812-STM

Pierwsza instalacja na PCB LED v1 wymaga **GRYFSMART-Instalatora 2.0.41** oraz ST-LINK/SWD. Wybierz LED0812-STM. Plik [LED0812-STM-bootloader.hex](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/latest/download/LED0812-STM-bootloader.hex) zawiera bootloader v1-stm32-led. R0808-STM ma inny układ wyprowadzeń i osobny bootloader. Przygotuj kopię Flash. Sprawdź sygnały przy resecie bez zasilania sekcji LED.

W drugim kroku użyj **GRYFSMART-Programatora 2.0.41** i portu RS‑232 J5, 115200 8N1. Wybierz [LED0812-STM-firmware.hex](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/latest/download/LED0812-STM-firmware.hex). Aktualizacje przez CHAIN1 zachowują adres i reguły. [Instrukcja oraz ograniczenia płytki v1](../SYSTEM/LED0812-STM.md).

## Pierwsza instalacja bootloadera — GRYFSMART-Instalator

**Bootloader wgrywa się tylko raz — przy pierwszym uruchomieniu modułu, który jeszcze go nie ma. Nowy moduł GRYFSMART ma już zainstalowany bootloader.**

Bootloader umożliwia późniejsze wgrywanie najnowszych wersji oprogramowania modułu przez **RS-232 lub Ethernet**, zależnie od modelu i dostępnego połączenia. Nie trzeba go ponownie instalować przy zwykłej aktualizacji oprogramowania. Ponowne wgranie jest potrzebne jedynie przy aktualizacji samego bootloadera.

W modułach sygnalizujących tryb bootloadera diodami RUN i RX/TX obie diody świecą światłem ciągłym. W ETH-Mini-0404T sprawdź wynik weryfikacji w Instalatorze i użyj funkcji **Sprawdź bootloader** w Programatorze.

Paczka ZIP z linku na górze zawiera instalator, AVRDUDE i wsady bootloaderów. Rozpakuj całą paczkę, zachowując strukturę katalogów. Sam plik EXE może nie zawierać potrzebnych plików towarzyszących.

### R0808-STM — w tym samym instalatorze

Wybierz **R0808-STM**. Pierwsze wgranie wymaga **ST-LINK / SWD** oraz zainstalowanego STM32CubeProgrammer; AVR nadal używa USBasp / ISP. Instalator kontroluje STM32F103RE i 512 KiB Flash, zapisuje kopię pamięci i weryfikuje bootloader. Późniejsze aplikacje wgrywa ten sam GRYFSMART-Programator lub GRYFEXPERT przez RS232 J5. [Instrukcja STM](R0808-STM-v1-INSTRUKCJA.txt).

### Podłączenie programatora — przykład R0806T

![Podłączenie USBasp do dolnego złącza ISP modułu GRYF R0806T](../docs/assets/GRYF-R0806T-podlaczenie-USBasp.png)

Strzałka wskazuje złącze ISP na dole modułu, pomiędzy zaciskami **12V DC** i **INPUT 12–24 VDC**. Podłącz tam wtyk 6-pin programatora, zgodnie z oznaczeniami sygnałów na module. Ilustracja pokazuje miejsce podłączenia w R0806T; położenie złącza w pozostałych modelach może być inne.

### Kolejność instalacji

1. Zapisz konfigurację instalacji. Zapewnij właściwe zasilanie płytki.
2. Podłącz **USBasp do złącza ISP/ICSP** wybranego modułu: MISO, MOSI, SCK, RESET, GND i właściwe napięcie odniesienia według dokumentacji płytki. RS-232 nie zastępuje ISP przy pierwszej instalacji.
3. Uruchom **GRYFSMART-Instalator.exe**, wybierz dokładny model modułu i sprawdź rozpoznany mikrokontroler.
4. Wybierz wgranie bootloadera. Operacja zmienia Flash i ustawienia startu mikrokontrolera; istniejąca aplikacja może zostać skasowana. Zaczekaj na odczyt, zapis i weryfikację.
5. Odłącz programator ISP i wgraj aplikację odpowiednią dla modelu [aktualizatorem GRYF](../AKTUALIZATOR).

| Model | Mikrokontroler | Zegar | Sekcja bootloadera |
|---|---|---|---|
| ETH0606T | ATmega2560 | 16 MHz | 8 KiB |
| R0808 | ATmega2560 | 18,432 MHz | 8 KiB |
| R0806T / S0804 | ATmega1284P | 18,432 MHz | 8 KiB |
| R0808-STM | STM32F103RET6 | HSE 12 MHz / CPU 72 MHz | 32 KiB, SWD |
| ETH-Mini-0404T | ATmega328P | 16 MHz | 4 KiB |

Dla ETH-Mini-0404T użyj ICSP J5 i zasilania płytki przez XS1; wyłącz zasilanie celu z USBasp i połącz masy. Inne płytki mają własny układ złączy — nie przenoś pinów ETH-Mini-0404T na inny model.

Kolejne aktualizacje aplikacji wykonuj przez istniejący bootloader. Nie trzeba ponownie instalować go przy każdym wydaniu firmware.


[1. Aplikacja GRYFEXPERT](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/GRYFSMART) · [2. GRYFSMART-Programator](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/AKTUALIZATOR) · [3. Driver Home Assistant](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/HOME-ASSISTANT) · [4. Driver RTI](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/RTI) · [GRYF ETH Driver](https://github.com/GRYF-SMART/gryfsmart-firmware/blob/main/RTI/GRYF-ETH.md) · [5. Instalator Bootloader](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/BOOTLOADER) · [6. Protokół GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/PROTOKOL) · [7. System i moduły GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/SYSTEM)
