ETH0812-STM • STM32F103RE • FW 2 • v2-stm32-eth • J6 CHAIN2/CHAIN1 • Ethernet GFN1 • CRC32 aplikacji 0x70000 bajtów 09658023. Szczegóły w ETH0812-STM.md.

GRYFEXPERT 0.5.135 · CHAIN2 i zgodność dziesięciu modeli

1. Najpierw zaktualizuj GRYFEXPERT, Programator oraz Instalator do aktualnego wydania. Oba narzędzia 2.0.41 są też dostępne w menu Narzędzia. Przed zamknięciem poprzedniej wersji zapisz projekt.
2. Do szybkiego zapisu przez most zainstaluj GRYF Driver 2.38 w projekcie RTI albo integrację Home Assistant 0.3.27. Po zmianie sterownika RTI trzeba wysłać projekt do procesora. GRYF ETH 2.1 to osobny driver dla sterowania przez sieć.
3. Aktualizacja bootloadera jest opcjonalna. Starsze zgodne wersje pozostają obsługiwane. Starsze narzędzia z zamkniętą listą wersji mogą odrzucić nowy bootloader. Przy pierwszej instalacji użyj USBasp dla AVR lub ST-LINK dla STM32.
4. W obu programach wybieraj dokładny model płytki. S0804-OLD-1284 współdzieli bootloader z S0804, lecz aplikacja ma inne mapowanie przekaźników. Dla ETH-Mini-0404T zachowano starsze identyfikatory instalacji.
5. Osiem sterowników RS-232 obsługuje CHAIN2 z powrotem do CHAIN1 przed zapisem. Konfigurator sprawdza trasę oraz odpowiedź Q. Skrót CHAIN1 w Discovery zachowuje zgodność ze starszymi klientami. Po rozpoczęciu zapisu tryb pozostaje stały. Przerwaną aktualizację dokończ na tym samym module. Nie odłączaj zasilania podczas zapisu.
6. ETH0606T od FW 44 i ETH-Mini-0404T przekazują szybki zapis z TCP do kolejnych modułów. W programie Sieć wybierz właściwą bramkę. Dla aktualizacji samej Mini użyj osobnego trybu GFN1 przez RS-232 albo TCP 5001, port roboczy to TCP 5002. ETH0606T zachowuje STK500v2 i GFN1.
7. Zakładka Informacje pokazuje ostatnią potwierdzoną wersję bootloadera i tryb zapisu w bieżącym połączeniu. Brak danych nie wywołuje przełączenia urządzenia do bootloadera.

Firmware R0806T-OLD 16 usuwa błędny drugi znacznik modelu. R0808-STM 13 i LED0812-STM 5 uwzględniają nowe oznaczenia bootloaderów. Import HEX odrzuca sprzeczne modele, kontroluje granice Flash, MCU i dostępne oznaczenia zegara. Gdy AVR nie zawiera częstotliwości w pliku, użyj wsadu z manifestu GitHub z potwierdzonym zegarem i SHA-256. Wersje R0806T-OLD 1–15 z podwójnym znacznikiem są identyfikowane po sumie oryginalnego obrazu i przeznaczone wyłącznie dla R0806T-OLD.
