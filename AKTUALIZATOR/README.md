# 2. GRYFSMART-Programator

**[Pobierz najnowszą wersję 2.0.33](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.03-rti-2.31/GRYFSMART-Programator.exe)**

Aktualizacja Flash R0806T-OLD przez RTI oraz nowy transport RTI w samodzielnym GRYFSMART-Programatorze. GRYF Driver 2.31: jawne potwierdzenie obsługi R0806T-OLD, 240 stron aplikacji (0x0000–0xEFFF), ochrona bootloadera od 0xF000. Trwała blokada celu, CRC obrazu, potwierdzenie aplikacji i ponowne rozpoznanie modułu przed zakończeniem sesji. Zachowane GUID i… [Pełny opis wydania](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.03-rti-2.31).

## Trzy ostatnie wersje

| Wersja | Data publikacji | Pobieranie | Zmiany |
|---|---|---|---|
| **2.0.33** | 2026-12-03 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.03-rti-2.31/GRYFSMART-Programator.exe) | Aktualizacja Flash R0806T-OLD przez RTI oraz nowy transport RTI w samodzielnym GRYFSMART-Programatorze. GRYF Driver 2.31: jawne potwierdzenie obsługi R0806T-OLD, 240 stron aplikacji (0x0000–0xEFFF), ochrona bootloadera od 0xF000. Trwała blokada celu, CRC obrazu, potwierdzenie aplikacji i ponowne rozpoznanie modułu przed zakończeniem sesji. Zachowane GUID i… [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.03-rti-2.31) |
| **2.0.32** | 2026-11-26 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.11.26-programator-2.0.32/GRYFSMART-Programator.exe) | Programator / aktualizator modułów GRYFSMART 2.0.32. Po poprawnym zapisie i weryfikacji firmware komunikat głosowy „Moduł R0806T został zaprogramowany”, z nazwą rzeczywistego modelu. Wszystkie osiem obsługiwanych modeli: ETH0606T, ETH Mini GATE, R0808, R0806T, S0804, R0806T-OLD, S0804-OLD i R0808 STM. Pole „Komunikaty głosowe” wyłącza mowę i przerywa… [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.11.26-programator-2.0.32) |
| **2.0.31** | 2026-11-26 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.11.26-r0808-stm-1/GRYFSMART-Programator.exe) | R0808 STM — pierwszy firmware dla STM32F103RET6, kwarc 12 MHz, CPU 72 MHz. Takie same funkcje i obsługa w GRYFEXPERT jak R0808: 8 wejść, 8 przekaźników, 16 reguł, 4 SLOT-y na regułę, timery, flagi, nazwy, 2 czujniki DS18B20, 4 regulatory i Online. Komendy AT zachowują format R0808; osobna identyfikacja sprzętu chroni przed pomyleniem wsadów AVR/STM. Kod… [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.11.26-r0808-stm-1) |

## Aktualizacja aplikacji modułu

**GRYFSMART-Programator** służy do wgrywania najnowszej wersji oprogramowania do pamięci Flash modułów. Program automatycznie pobiera najnowszy firmware z GitHuba lub pozwala ręcznie wybrać plik z komputera.

Przed rozpoczęciem aktualizacji wybierz **typ modułu**, a następnie **wsad oprogramowania (plik Flash/HEX)** przeznaczony dla wybranego modelu. Przy dostępie do internetu, po wybraniu źródła **GitHub — najnowszy HEX**, program automatycznie łączy się z repozytorium i pobiera najnowszy wsad dla tego modułu. Alternatywnie wybierz **Plik z komputera** i wskaż wsad ręcznie.

Jeżeli w module znajduje się tylko bootloader, bez aplikacji, program rozpoznaje bootloader i nie pokazuje wersji firmware aplikacji, ponieważ nie jest ona wgrana. Można wtedy wgrać wsad pobrany z GitHuba lub wybrany z komputera.

1. Pobierz program z linku na górze. Wybierz dokładny model, z uwzględnieniem osobnych wariantów R0806T-OLD i S0804-OLD. Modele OLD mają inne procesory i rozmiary pamięci niż nowsze moduły.
2. Wybierz źródło **GitHub — najnowszy HEX** albo **Plik z komputera**. [Ręczne pobieranie HEX](../HEX).
3. Wybierz port COM dla RS-232/USB. Parametry aktualizacji: 115200, 8N1. Zamknij inne aplikacje zajmujące port.
4. Kliknij **Sprawdź bootloader**. Dopiero po zgodnym rozpoznaniu modelu wybierz **Wgraj aplikację** i zaczekaj na zakończenie weryfikacji.
5. Sprawdź wersję i działanie modułu po ponownym uruchomieniu.

![UWAGA: Podczas konfiguracji i wgrywania oprogramowania nie można odłączać zasilania. Należy zapewnić ciągłe zasilanie przez cały czas operacji.](../docs/assets/uwaga-zasilanie.svg)

### Aktualizacja przez RTI

Od wersji **GRYFSMART-Programator 2.0.33** wybierz **Sieć — RS232 / ETH / RTI**, a następnie **Bramka RTI**. Podaj adres IP procesora RTI, port konfiguracji (domyślnie **4211**, edytowalny), identyfikator oraz klucz parowania zapisane w driverze. Podczas tej sesji rozłącz GRYFEXPERT, aby oba programy nie zajmowały bramki równocześnie.

1. W Integration Designer zaktualizuj istniejącą instancję do **GRYF Driver 2.31** i prześlij projekt do procesora RTI. Sama podmiana pliku na komputerze nie aktualizuje procesora.
2. W programatorze wykryj moduły przez CHAIN1. Wybierz pojedynczy moduł albo aktualizację całej sieci. Dostępny jest najnowszy wsad z GitHuba oraz ręczny plik HEX dla pojedynczego modułu.
3. Program sprawdza model, pozycję w linii, bootloader i obsługę modelu przez driver przed zapisem. Seria jest wykonywana od końca linii. Zakończenie wymaga poprawnego CRC oraz potwierdzenia uruchomienia właściwego modułu.
4. Jeśli połączenie zostanie przerwane, połącz ponownie i dokończ aktualizację tego samego modułu. RTI zachowuje blokadę niedokończonego celu; nie przechodź do następnego urządzenia.

Flash przez RTI obsługuje **R0806T, R0808, S0804, S0804-OLD i R0806T-OLD** ze zgodnym bootloaderem CHAIN1. R0806T-OLD wymaga drivera 2.31 i bootloadera **v12–v15-old644p**; aplikacja zajmuje 240 stron (0x0000–0xEFFF), a bootloader pozostaje chroniony od 0xF000. S0804-OLD ma osobny obszar aplikacji kończący się na 0xDFFF. ETH0606T, R0808-STM i ETH Mini GATE nie są obsługiwane w tym trybie aktualizacji.

Alternatywnie te same moduły można aktualizować przez RTI w **GRYFEXPERT 0.5.91 lub nowszym**, korzystając z zapisanego połączenia i zakładki Aktualizacja firmware. Nie trzeba instalować obu programów, jeżeli używasz tylko jednego z nich. Instalator bootloaderów nie wymaga aktualizacji w ramach tego wydania.

### Ethernet i sieć modułów

Dla ETH0606T użyj **ETH przez Ethernet (v12)**. Port aplikacji i port bootloadera to różne usługi: programowanie ETH korzysta z TCP 5001. W oknie **Sieć — RS232 / ETH / RTI** dostępne są wykrywanie CHAIN1 i aktualizacja obsługiwanej linii; wybierz transport i sprawdź wykryte modele przed zapisem.

ETH Mini ma osobny wybór RS-232/Ethernet. Bootloader Mini używa `192.168.1.201:5001`; przez Ethernet uruchom go przyciskiem RESET. AUTO przez RS-232 jest obsługiwane od aplikacji Mini v2. Nie myl portu bootloadera 5001 z portem aplikacji Mini 5002.

Jeżeli bootloader nie jest zainstalowany, zacznij od [instrukcji ISP/USBasp](../BOOTLOADER). Wybór niewłaściwego modelu lub brak komunikacji wymaga wyjaśnienia przed zapisem.


[1. Aplikacja GRYFEXPERT](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/GRYFSMART) · [2. GRYFSMART-Programator](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/AKTUALIZATOR) · [3. Driver Home Assistant](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/HOME-ASSISTANT) · [4. Driver RTI](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/RTI) · [5. Instalator Bootloader](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/BOOTLOADER) · [6. Protokół GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/PROTOKOL) · [7. System i moduły GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/SYSTEM)
