# CHAIN2 w GRYFSMART

## Jak wybrać aktualizację

W GRYFEXPERT otwórz **Narzędzia → Aktualizacja firmware**. Odczytaj wersje, wybierz moduł lub całą linię i uruchom zapis. W sieci z ETH0606T do szybkiego zapisu przez TCP potrzebna jest aplikacja bramki 44 lub nowsza z tej serii. Dobierz właściwy profil sprzętowy. S0804 OLD 1284 korzysta z bootloadera S0804 i osobnego pliku aplikacji. S0804 OLD z ATmega644PA ma inny bootloader.

**Narzędzia → GRYFSMART-Programator** otwiera program obsługujący HEX i serwis linii. **Narzędzia → GRYFSMART-Instalator** służy do instalacji bootloadera. Oba okna są dostępne lokalnie w Windows. GRYFEXPERT zwalnia połączenie z modułami. Po zamknięciu narzędzia połącz się ponownie. Nie usuwaj katalogu programator, który zawiera wsady, AVRDUDE i sterowniki. Do obsługi ST-LINK potrzebny jest również STM32CubeProgrammer.

## Zgodność

- Nowy klient rozpoznaje rozszerzenie przed rozpoczęciem zapisu. Brak pozytywnej odpowiedzi oznacza pracę w CHAIN1 po potwierdzeniu tożsamości. Po rozpoczęciu programowania nie następuje zmiana protokołu.
- Nowe bootloadery zachowują identyfikatory zgodności rozpoznawane przez starsze programy. Sam numer w Discovery nie odróżnia obu wydań. O obsłudze szybkiego trybu świadczy potwierdzenie CHAIN2 w nowym programie. Wersję wsadu rozróżnia również SHA-256 z manifestu.
- W sieci mieszanej aktualizuj także aplikacje pośrednie. Porty RS232 pracują z 115200 8N1. Starsze trasy z małym buforem mogą wymagać aktualizacji modułów pośrednich przed skorzystaniem z przyspieszenia.
- Łącza RTI i HA wykorzystują CHAIN1 w zakresie już obsługiwanych modeli. ETH0606T i ETH Mini GATE obsługują własne protokoły. Instalacja nowych bootloaderów nie jest wymagana dla zwykłych aktualizacji aplikacji.
- Przed instalacją bootloadera zapisz projekt i wykonaj kopię konfiguracji. Instalacja przez USBasp kasuje aplikację AVR. Przy poprawnym odczycie instalator odtwarza EEPROM. Jeśli odczyt blokuje zabezpieczenie procesora, anuluj, gdy nie masz osobnej kopii. Instalator STM wykonuje kopię i sprawdza obszar poza bootloaderem. Nie ma funkcji zdalnego nadpisywania bootloadera.

## Transfer

Ramka zachowuje format AT+Chain, licznik pozycji i sekwencji oraz CRC16. Zapytanie Q przechodzi pełną trasę bez kasowania Flash. Po B wysyłane są cztery fragmenty P po 64 bajty, z kodowaniem Base64 wymaganym przez tekstowe łącza pośrednie. Ostatni fragment kończy stronę 256 bajtów i otrzymuje potwierdzenie. Przy utracie odpowiedzi klient ponawia całą stronę, maksymalnie trzy próby. F opisuje ciąg pustych stron do 4096 bajtów. Bootloader czyści stare dane z tych stron. W STM adresy wirtualne nie powodują zapisu do BASIC ani konfiguracji. C weryfikuje pełną sumę CRC32. Dopiero po potwierdzeniu klient poleca uruchomić aplikację i weryfikuje jej tożsamość.

## W razie przerwania

Przywróć stabilne zasilanie i łączność. Sprawdź obecność bootloadera na tej samej pozycji i powtórz zapis właściwego HEX od początku. Jeśli pośredni moduł pozostaje w trybie BOOT, przywróć najpierw jego aplikację. Nie zamieniaj wsadów podobnie nazwanych modeli.
