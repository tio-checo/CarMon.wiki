# CarMon — dokumentace projektu

Vítejte ve wiki projektu **CarMon**, vlastního systému pro sledování a záznam provozních údajů vozidla. Projekt zahrnuje hardware OBD rozhraní, firmware, nástroje pro zpracování naměřených dat a aplikaci pro Android. Vedle původní platformy PIC32 vzniká verze založená na ESP32-S3.

Tato wiki slouží jako rozcestník pro návody, vysvětlení architektury a zkušenosti z vývoje a oživování. Zdrojové soubory, schémata, PCB a dokumentace vázaná na konkrétní verzi zůstávají v hlavním repozitáři.

## Kde začít

- [Repozitář CarMon](https://github.com/tio-checo/CarMon) — zdrojové soubory projektu.
- [README projektu](https://github.com/tio-checo/CarMon#readme) — základní přehled a postupy práce s daty.
- [Hardware ESP32-S3](https://github.com/tio-checo/CarMon/tree/master/hw/elektro/obdII_conv_esp32s3) — zveřejněné gEDA schéma a PCB.
- [Knihovny gaf](https://github.com/tio-checo/gaf) — vlastní symboly gEDA a footprinty PCB používané v CarMon; [návod k nastavení](https://github.com/tio-checo/gaf#using-the-libraries).

## Navržená struktura dokumentace

Následující kapitoly tvoří plán dalšího rozvoje wiki. Zatím jsou popsány na této úvodní stránce; samostatné stránky a jejich odkazy budou přibývat s obsahem.

### 1. Přehled projektu a architektura

- Účel CarMon a tok dat od vozidla až po zobrazení a analýzu.
- Rozdíly mezi původní verzí PIC32 a vznikající verzí ESP32-S3.
- Hlavní moduly firmwaru, periferie a vazby na hostitelské aplikace.
- Stav implementace a ověřené funkce jednotlivých verzí.

### 2. Hardware ESP32-S3

- Přehled desky, její revize a hlavní součástky.
- Napájení, ochrany, konektory a propojení s vozidlem.
- Přiřazení GPIO, LED, CAN a dalších periferií podle konkrétní revize.
- Poznámky k osazení a návaznost schématu na PCB.

### 3. Vývojové prostředí a firmware

- Instalace a nastavení používané verze ESP-IDF.
- Konfigurace projektu, sestavení a nahrání firmwaru.
- Sériová konzole, ladění a řešení běžných problémů.
- Organizace modulů, RTL, časování a rozdělení práce mezi jádra.
- Samostatný postup pro původní firmware PIC32.

### 4. Knihovny gEDA a PCB

- Klonování repozitáře gaf a registrace knihoven.
- Vyhledávání symbolů a footprintů používaných v CarMon.
- Pravidla pojmenování a úprav knihovních prvků.
- Kontrola číslování pinů, rozměrů a shody s konkrétní součástkou.

### 5. Komunikační protokol

- Přehled dostupných transportů pro jednotlivé verze firmwaru.
- Formát příkazů a odpovědí, chybové stavy a příklady relací.
- Diagnostické a konfigurační příkazy.
- Rozlišení implementovaných a dosud nepodporovaných příkazů.

### 6. Měření, logování a analýza dat

- Standardní OBD PID a specifické definice pro Toyota 1AD-FTV a 2AD-FTV.
- Převod surových hodnot na fyzikální veličiny.
- Skupiny a periody měření, časové značky a formát záznamů.
- SD záznamy, DLFS a extrakce dat u příslušné verze firmwaru.
- Převod CSV a vykreslení průběhů pomocí desktopových nástrojů.

### 7. Oživení desky a ověřování

- Kontroly před prvním zapnutím a postup prvního spuštění.
- Ověření napájení, konzole, LED a jednotlivých periferií.
- Samostatné testy komunikace a záznamu dat.
- Záznam výsledků: revize desky, verze firmwaru, podmínky měření a známá omezení.

## Jak dokumentaci udržovat

- U hardwarových postupů uvádět revizi desky; u firmwarových postupů verzi nebo commit.
- Rozlišovat plánovanou funkci, úspěšný překlad, softwarový test a ověření na skutečné desce.
- Postupy pro PIC32 a ESP32-S3 označovat samostatně, aby nebyly zaměňovány.
- Místo kopírování zdrojového kódu a knihoven odkazovat na příslušné soubory v CarMon nebo gaf.
- Do veřejné dokumentace neukládat Wi-Fi hesla ani jiné přístupové údaje.

Wiki se bude doplňovat postupně podle skutečného stavu projektu a výsledků ověřování.
