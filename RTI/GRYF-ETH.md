# GRYF ETH Driver

**[Pobierz najnowszy GRYF ETH Driver 2.2](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.29-rti-2.39/GRYF-ETH.rtidriver)**

Jedna instancja obsługuje jedną gałąź Ethernet. Dla każdej kolejnej bramki dodaj oddzielną instancję i wpisz jej własny adres IPv4. ID modułów w różnych gałęziach mogą się powtarzać.

## Wersja 2.2 i GRYF360

W tej samej inwestycji możesz dodać np. ETH #1 i ETH Mini #2. Dla każdej bramki wybierz w GRYF360 właściwy typ odnogi i wygeneruj oddzielny klucz. W Integration Designer wklej go w polu „Klucz GRYF360” odpowiadającej jej instancji i włącz monitoring. Po przesłaniu projektu sprawdź w aplikacji czas ostatniego skanu i listę modułów każdej odnogi.

Przy włączonym monitoringu driver odczytuje w tle CRC32 aplikacji najwyżej jednego modułu na skan. Po przyjęciu raportu kolejny odczyt tego modułu przypada po około 24 godzinach. GRYF360 potwierdza „Flash spójny” wyłącznie po porównaniu pomiaru z wzorcem dla tej wersji i modelu. Brak odczytu lub wzorca pozostawia spójność niepotwierdzoną. Ta kontrola nie zapisuje pamięci ani nie restartuje modułu.

## Wersja 2.1

Model S0804-OLD-1284 można wybrać pod ID 2–35 jako typ 13. Dotychczasowy typ 1 nadal obsługuje komendy rolet w istniejących projektach. ETH-Mini-0404T zachowuje typ 12, a LED0812-STM typ 11. GRYF ETH Driver służy do sterowania przez TCP. Aktualizację własnej aplikacji bramki wykonuje się w GRYFEXPERT lub Programatorze po rozłączeniu RTI.

## Ustawienia w Integration Designerze

1. Dodaj plik GRYF-ETH.rtidriver jako nowy driver. W sekcji „Bramka Ethernet · ID 1” wybierz model, adres IPv4 i port aplikacji.
2. Dla ETH-Mini-0404T wybierz TCP 5002. Dostępne są cztery wyjścia i cztery czujniki T1–T4. Wersja firmware 10 zgłasza nazwę ETH-Mini-0404T. Driver rozpoznaje także wcześniejsze ETH-Mini-GATE z firmware 9 i wariant ETH-Mini-4T z ID 1.
3. Dla ETH0606T domyślny port to TCP 5000. Dostępnych jest sześć wejść, sześć wyjść i pięć czujników T1–T5. Wpisz port zgodny z ustawieniami tej bramki.
4. W „Strukturze systemu GRYF” podaj liczbę modułów łącznie z bramką. Moduły podłączone za nią zajmują kolejne ID od 2 do 35. Nadaj im adresy w GRYFEXPERT i wybierz te same modele w driverze. W czasie konfiguracji Mini zwolnij jego jedyne połączenie TCP, a po serwisie rozłącz GRYFEXPERT.
5. Stan połączenia i temperatury bramki są dostępne w zmiennych „Bramka Ethernet”. Do wyświetlania pomiaru wystarczy T1–T4 lub T5 dla ETH0606T. Regulatory i opcjonalne nazwy pomiarów konfiguruje się niezależnie. Podświetlenie przycisków powiąż ze stanem wyjścia odpowiedniego ID.
6. Driver przy każdym połączeniu sprawdza model i ID bramki, po czym odpytuje moduły o bieżące stany i temperatury. Przy błędnym ID, modelu lub braku identyfikacji sterowanie pozostaje zablokowane. W razie utraty łączności driver unieważnia temperatury i usuwa niewysłane akcje. Po powrocie połączenia odczytuje stany ponownie.

## Migracja

GRYF ETH Driver ma nowy identyfikator. Dotychczasowy GRYF ETH0606T Driver 1.1 może obsługiwać adres 95 oraz moduł ID 1 za bramką. Przed migracją wykonaj kopię projektu, sprawdź wersje firmware, numerację oraz przypisania akcji i stanów. Nie zastępuj automatycznie tych adresów. Dodaj nową instancję, przypisz funkcje, zweryfikuj projekt i dopiero potem usuń poprzednią instancję. Nie uruchamiaj dwóch driverów na tej samej gałęzi.

Gałęzie RS-232 obsługuje standardowy GRYF Driver. W GRYF ETH Driver serwis i aktualizacja urządzeń odbywają się bezpośrednio przez odpowiednie narzędzia GRYFSMART. Opcjonalny monitoring GRYF360 jest domyślnie wyłączony. Każda instancja z włączonym monitoringiem wymaga własnego klucza.
