# 5. Instalator Bootloader

**[Pobierz najnowszą wersję 2.0.35](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.20-led-slots-0.5.118/GRYFSMART-Instalator.zip)**

GRYFEXPERT 0.5.110 i GRYF LED 0812 STM v1 — 12 kanałów PWM, 16 reguł i 4 SLOT-y GRYFEXPERT rozpoznaje moduł LED w środku łańcucha, obsługuje nadawanie adresu, dodawanie offline i zapis pozycji w projekcie. W układzie R0808 STM → GRYF LED 0812 STM → R0808 STM można przesyłać polecenia w obie strony i zapisywać konfigurację kolejnych sterowników. LED… [Pełny opis wydania](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.17-led0812-stm).

## Trzy ostatnie wersje

| Wersja | Data publikacji | Pobieranie | Zmiany |
|---|---|---|---|
| **2.0.35** | 2026-12-17 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.20-led-slots-0.5.118/GRYFSMART-Instalator.zip) | GRYFEXPERT 0.5.110 i GRYF LED 0812 STM v1 — 12 kanałów PWM, 16 reguł i 4 SLOT-y GRYFEXPERT rozpoznaje moduł LED w środku łańcucha, obsługuje nadawanie adresu, dodawanie offline i zapis pozycji w projekcie. W układzie R0808 STM → GRYF LED 0812 STM → R0808 STM można przesyłać polecenia w obie strony i zapisywać konfigurację kolejnych sterowników. LED… [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.17-led0812-stm) |
| **2.0.34** | 2026-12-06 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.09-configuration-mode/GRYFSMART-Instalator.zip) | GRYF BASIC w R0808 STM — cztery niezależne programy R0808 STM firmware 7 oraz GRYFEXPERT 0.5.97: Dokładnie cztery zakładki programowania, maksymalnie 14 000 znaków źródła na program. Kompilator sprawdza również limit 32 704 bajtów kodu wynikowego, stosu i zmiennych. [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.12.06-gryf-basic) |
| **2.0.32** | 2026-11-26 | [Pobierz](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.06-solar-events/GRYFSMART-Instalator.zip) | Programator / aktualizator modułów GRYFSMART 2.0.32. Po poprawnym zapisie i weryfikacji firmware komunikat głosowy „Moduł R0806T został zaprogramowany”, z nazwą rzeczywistego modelu. Wszystkie osiem obsługiwanych modeli: ETH0606T, ETH Mini GATE, R0808, R0806T, S0804, R0806T-OLD, S0804-OLD i R0808 STM. Pole „Komunikaty głosowe” wyłącza mowę i przerywa… [Pełny opis](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/tag/v2026.11.26-programator-2.0.32) |

## GRYF LED 0812 STM

Pierwsza instalacja na PCB LED v1 wymaga **GRYFSMART-Instalatora 2.0.35** oraz ST-LINK/SWD. Wybierz GRYF LED 0812 STM. Plik [LED0812-STM-bootloader.hex](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.17-led0812-stm/LED0812-STM-bootloader.hex) zawiera bootloader v1-stm32-led. R0808 STM ma inny układ wyprowadzeń i osobny bootloader. Przygotuj kopię Flash. Sprawdź sygnały przy resecie bez zasilania sekcji LED.

W drugim kroku użyj **GRYFSMART-Programatora 2.0.36** i portu RS‑232 J5, 115200 8N1. Wybierz [LED0812-STM-firmware.hex](https://github.com/GRYF-SMART/gryfsmart-firmware/releases/download/v2026.12.17-led0812-stm/LED0812-STM-firmware.hex). Aktualizacje przez CHAIN1 zachowują adres i reguły. [Instrukcja oraz ograniczenia płytki v1](../SYSTEM/LED0812-STM.md).

## Pierwsza instalacja bootloadera — GRYFSMART-Instalator

**Bootloader wgrywa się tylko raz — przy pierwszym uruchomieniu modułu, który jeszcze go nie ma. Nowy moduł GRYFSMART ma już zainstalowany bootloader.**

Bootloader umożliwia późniejsze wgrywanie najnowszych wersji oprogramowania modułu przez **RS-232 lub Ethernet**, zależnie od modelu i dostępnego połączenia. Nie trzeba go ponownie instalować przy zwykłej aktualizacji oprogramowania. Ponowne wgranie jest potrzebne jedynie przy aktualizacji samego bootloadera.

**Po wgraniu bootloadera obie diody — RUN oraz RX/TX — świecą światłem ciągłym.** Jest to informacja, że bootloader został wgrany i moduł jest gotowy do wgrania aplikacji. Zaczekaj również na zakończenie weryfikacji w instalatorze.

Paczka ZIP z linku na górze zawiera instalator, AVRDUDE i wsady bootloaderów. Rozpakuj całą paczkę, zachowując strukturę katalogów. Sam plik EXE może nie zawierać potrzebnych plików towarzyszących.

### R0808 STM — w tym samym instalatorze

Wybierz **R0808 STM**. Pierwsze wgranie wymaga **ST-LINK / SWD** oraz zainstalowanego STM32CubeProgrammer; AVR nadal używa USBasp / ISP. Instalator kontroluje STM32F103RE i 512 KiB Flash, zapisuje kopię pamięci i weryfikuje bootloader. Późniejsze aplikacje wgrywa ten sam GRYFSMART-Programator lub GRYFEXPERT przez RS232 J5. [Instrukcja STM](R0808-STM-v1-INSTRUKCJA.txt).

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
| R0808 STM | STM32F103RET6 | HSE 12 MHz / CPU 72 MHz | 32 KiB, SWD |
| ETH Mini GATE | ATmega328P | 16 MHz | 4 KiB |

Dla Mini użyj ICSP J5 i zasilania płytki przez XS1; wyłącz zasilanie celu z USBasp i połącz masy. Inne płytki mają własny układ złączy — nie przenoś pinów Mini na inny model.

Kolejne aktualizacje aplikacji wykonuj przez istniejący bootloader. Nie trzeba ponownie instalować go przy każdym wydaniu firmware.


[1. Aplikacja GRYFEXPERT](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/GRYFSMART) · [2. GRYFSMART-Programator](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/AKTUALIZATOR) · [3. Driver Home Assistant](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/HOME-ASSISTANT) · [4. Driver RTI](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/RTI) · [5. Instalator Bootloader](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/BOOTLOADER) · [6. Protokół GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/PROTOKOL) · [7. System i moduły GRYFSMART](https://github.com/GRYF-SMART/gryfsmart-firmware/tree/main/SYSTEM)
