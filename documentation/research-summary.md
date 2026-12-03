# Logger CAN - podsumowanie  (27.11.2026)

## Wymagania (spotkanie 24.11)

- nagrywanie obu magistral naraz: CAN1 Main i CAN2 Powertrain, cały ruch z czasem
- BLF bez kompresji, osobny plik na każde uruchomienie (data z RTC + numer sesji), kasowanie najstarszych plików gdy brakuje miejsca
- dziś klasyczny CAN 1 Mbit/s, ale sprzęt ma przyjąć CAN FD na obu magistralach (zmiana tylko w firmware)
- 0 zgubionych ramek do 80 % obciążenia (nasz limit)
- logger tylko słucha, zero ingerencji w Powertrain
- zasilanie z LV 24 V, LVMS odcina prąd od razu, więc plik nie może się wtedy zepsuć

## Co wyszło z logów z 24.11

| | CAN_M | CAN_PT |
|---|---|---|
| bitrate | 1 Mbit/s | 1 Mbit/s |
| obciążenie | ok. 11 % | do 43,7 % |
| ramki/s | ok. 850-960 | 1800 postój, 3600 szczyt |
| error frames | 0 | 0 |

Z tego policzyłem, ile danych logger musi zapisać i jaki bufor RAM musi mieć. Bufor jest potrzebny, bo karta SD potrafi przy zapisie "zawiesić się" do 250 ms (SDHC; SDXC do 500 ms, dlatego karta max 32 GB). Policzyłem też wariant z zapasem x2.

| Scenariusz | Zapis | Bufor na 250 ms (x2) |
|---|---|---|
| dzisiejszy ruch (szczyt) | 0,22 MB/s | 27 KB (53 KB) |
| obie magistrale 80 %, klasyczny CAN | 0,65 MB/s | 79 KB (159 KB) |
| obie magistrale 80 %, CAN FD 64 B, 5 Mbit/s | 1,21 MB/s | 204 KB (407 KB) |

Do tego karta po włączeniu LV startuje do ok. 1 s i ramki z tego czasu też muszą czekać w RAM (przy dzisiejszym ruchu ok. 107 KB).

## Nośnik

| | A: microSD (SDMMC) | B: SD NAND (wlutowana) | C: eMMC | D: SPI NAND |
|---|---|---|---|---|
| przykład | karta przemysłowa 32 GB | CSNP32GCR01-BOW (4 GB) | Kingston EMMC08G-MV28 (8 GB) | W25N04KVZEIR (512 MB) |
| pojemność | 32 GB = ok. 40 h przy dzisiejszym ruchu | 0,5-4 GB | 8-64 GB | do 512 MB |
| zgrywanie logów | wyjmujesz kartę, czytnik w PC | tylko przez USB | tylko przez USB | tylko przez USB |
| montaż | gniazdo, ręcznie | LGA-8 | BGA153, tylko fabryka | ręcznie |
| firmware | system plików gotowy | jak A | gotowy, ale BGA | trzeba pisać własną obsługę pamięci |
| cena (26.11-02.12) | karta 157 $ (DigiKey) / 175 $ (TME) | 4,56 $ (LCSC) | od 4,19 $ | 9,85 € (DigiKey) |

Odrzucone od razu: pendrive (USB host, słabe mocowanie), SSD (rozmiar, pobór, przesada).

**Wybór: A, przemysłowa microSD SDHC 32 GB po SDMMC 4-bit.**
- szybkie zgrywanie (karta do czytnika) i najprostszy firmware
- karta przemysłowa pSLC ma ochronę przed zanikiem zasilania (Kingston SDCIT2/32GB, SanDisk SDSDQAF3 jest już niedostępny)
- gniazdo z zatrzaskiem (Hirose DM3D-SF) zamiast push-push, bo w aucie są wibracje
- B jako wariant zapasowy: ten sam protokół, ten sam firmware

## MCU

| | STM32G484RET6 | STM32H573RIT6 / H563RIT6 | STM32H723VGT6 |
|---|---|---|---|
| u nas | 5 płytek | AMS_MASTER (H573) | brak |
| RAM | 128 KB | 640 KB | 564 KB |
| FDCAN | 3 | 2 | 3 |
| karta SD | tylko SPI | SDMMC 4-bit | SDMMC |
| obudowa | LQFP64 | LQFP64 | LQFP100 |
| dostępność 02.12 (DigiKey) | - | H573: 150 szt., 7,81 $; H563: 0 szt. | 0 szt. |

**Wybór: STM32H573RIT6** (H563RIT6 ma te same piny, więc jest zamiennikiem).
- przy CAN FD na obu magistralach i 80 % sam bufor to 204 KB, a G484 ma 128 KB RAM na wszystko
- karta po SDMMC zamiast SPI, dużo zapasu na prędkość zapisu
- arkusz MCU mogę wzorować na AMS_MASTER
- G484 ma sens tylko, jeśli zrezygnujemy z CAN FD przy 80 %. Wtedy wracam do G4.
- H723 jako plan B, gdyby H5 gubił ramki w teście (FDCAN w H5 ma kolejkę tylko na 3 ramki, sprawdzę to na Nucleo przy 80 %)

## Gotowe rozwiązania

| | Za | Przeciw |
|---|---|---|
| CANedge1 / CANedge2 | 2x CAN FD, karta SD, 330 / 480 € netto | zapis MF4, nie BLF; nazwy plików i licznik sesji nie po naszemu |
| Kvaser Memorator Pro 2xHS v2 | spełnia wymagania | 1557 $ |
| Vector GL | spełnia wymagania | cena na zapytanie, drogo |
| Raspberry Pi + MCP2518FD | Linux, python-can | start ok. 7 s, czyli ok. 32 tys. ramek straconych po każdym włączeniu; nagły zanik psuje zapis |
| ESP32-S3 | znamy (logger ESP) | brak CAN FD |

## Pozostałe założenia

- transceiver ADM3057E jak na reszcie płytek, część CAN z TIRE_TEMP v3.0
- SILENT sprzętowo: na CAN_PT na stałe (regulamin T11.9, setpointy momentu to sygnały krytyczne), na CAN_M przez pin MCU
- terminacja na zworce, domyślnie rozłączona
- zasilanie jak na naszych płytkach (TPS54202 + LDO) + małe podtrzymanie na superkondensatorze i wykrywanie zaniku LV, żeby po LVMS zamknąć plik; podtrzymanie zasila tylko logger i trwa poniżej 1 s (T11.3.1)
- RTC w MCU z baterią CR2032 (T11.1.8 na to pozwala)
- firmware bez RTOS, plik BLF zapisywany kontenerami, ucięty plik nadal się otwiera, więc przy zaniku tracę najwyżej ostatnią sekundę

