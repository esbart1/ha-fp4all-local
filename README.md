# FP4All Local voor Home Assistant

**Lokale, realtime Home Assistant-integratie voor FP4All PV-omvormerloggers — geen PVOutput vereist.**


[🇬🇧 English](#english) · [🇳🇱 Nederlands](#nederlands) · [Installation](#installation) · [Configuration](#configuration) · [Changelog](CHANGELOG.md) 


<a id="nederlands"></a>
## 🇳🇱 Nederlands

## Inhoud

- [Functies](#functies)
- [Installatie](#installatie)
- [Configuratie stap voor stap](#configuratie-stap-voor-stap)
- [Meerdere FP4All-loggers](#meerdere-fp4all-loggers)
- [Screenshots en sensoroverzichten](#screenshots)
- [Maximaal vermogen vandaag](#5-maximaal-vermogen-vandaag)
- [Bus-Low-Fail-vermogensbevestiging](#6-instelling-bus-low-fail-vermogensbevestiging)
- [Status-, fout- en vermogensinformatie](#status-fout-en-vermogensinformatie-vanaf-320)
- [Communicatieverlies en herstel](#communicatieverlies-en-herstel)
- [Opslag en problemen oplossen](#opslag)


FP4All Local maakt de lokaal beschikbare gegevens van een FP4All-logger rechtstreeks beschikbaar in Home Assistant. De integratie communiceert via het lokale netwerk met de webinterface van de logger. Een online dienst zoals PVOutput is hiervoor niet nodig.

De actuele gegevens kunnen worden gebruikt in dashboards, energieoverzichten en automatiseringen. Denk bijvoorbeeld aan het inschakelen van een elektrische verbruiker, laadpaal of warmtepomp wanneer er voldoende zonne-energie beschikbaar is. Houd bij het automatiseren rekening met de actualiteit en betrouwbaarheid van de gegevens.

De updatefrequentie is afhankelijk van de instellingen en mogelijkheden van de FP4All-logger. Deze kan variëren van realtime tot ongeveer iedere vijf minuten.

## Belangrijke voorwaarde bij het toevoegen van een logger

**De omvormer moet actief zijn en de FP4All-logger moet bereikbaar zijn wanneer je de logger aan Home Assistant toevoegt.**

Dit lukt normaal gesproken overdag, wanneer de omvormer actief is (meestal tussen zonsopkomst en zonsondergang). Als de omvormer niet actief is of de logger niet bereikbaar is, kan het toevoegen mislukken. Probeer het opnieuw zodra de omvormer actief is en de logger via het lokale netwerk bereikbaar is.

## Functies

- Rechtstreekse communicatie via het lokale netwerk met FP4All-loggers.
- Actuele omvormer- en energiegegevens in Home Assistant.
- Geen PVOutput-account of cloudverbinding nodig voor de lokale uitlezing.
- Meerdere FP4All-loggers kunnen worden toegevoegd.
- Herkenbare sensorvriendelijke namen met loggeradres en, indien beschikbaar, omvormertype en de laatste vier cijfers van het serienummer.
- Bestaande entity-ID's zijn bedoeld behouden te blijven bij verbeteringen aan Friendly Names.
- Laatst bekende geldige sensorwaarden blijven beschikbaar bij tijdelijke communicatiestoringen.
- Communicatiestatus geeft aan wanneer de logger niet bereikbaar is en wanneer verbinding is hersteld.
- Aanvullende status- en foutinformatie, waaronder Bus-Low-Fail-status en geregistreerde foutmeldingen.
- Registratie van het maximale vermogen van vandaag, inclusief het tijdstip waarop dit maximum is bereikt.
- Cachegegevens worden bewaard via Home Assistant Storage (`.storage`), in plaats van in een cachemap binnen de integratie.

## Installatie

### Via HACS

Als FP4All Local beschikbaar is in de standaardlijst van HACS:

1. Open HACS in Home Assistant.
2. Zoek naar **FP4All Local**. Als de integratie nog niet in jouw HACS-overzicht staat, voeg dan de repository als custom repository toe met categorie **Integration**.
3. Installeer FP4All Local.
4. Herstart Home Assistant als HACS daarom vraagt of nadat de installatie is afgerond.
5. Ga naar **Instellingen → Apparaten & diensten → Integratie toevoegen**.
6. Zoek naar **FP4All Local**.
7. Vul het lokale IP-adres van de FP4All-logger in.
8. Rond de configuratie af. Zorg dat de omvormer actief is en de logger bereikbaar is.

### Handmatige installatie

1. Maak eerst een back-up van Home Assistant.
2. Download het ZIP-bestand van de gewenste release.
3. Pak de inhoud uit. De map `fp4all` moet terechtkomen in:
   `config/custom_components/fp4all/`
4. Controleer dat `manifest.json` direct in die map staat.
5. Herstart Home Assistant.
6. Voeg **FP4All Local** toe via **Instellingen → Apparaten & diensten → Integratie toevoegen** en voer het lokale IP-adres van de logger in.

Vervang bij een upgrade de bestaande integratiemap zorgvuldig. Maak vooraf een back-up. Verwijder niet handmatig gegevens uit Home Assistant `.storage`.



### Configuratie stap voor stap

#### IP-adres van de FP4All-logger

Vul het lokale IP-adres in van de FP4All-logger die je aan Home Assistant wilt toevoegen. Zorg dat Home Assistant de logger via het lokale netwerk kan bereiken. De omvormer moet actief zijn en de logger moet bereikbaar zijn tijdens het toevoegen.

![Instellen van het IP-adres van de FP4All-logger](screenshots/setup-ip-address.png)

#### Scan-interval kiezen

Selecteer het gewenste scan-interval voor het ophalen van gegevens bij de logger. Een korter interval haalt vaker gegevens op; houd rekening met de mogelijkheden en belasting van de logger. De beschikbare keuzes worden bepaald door de integratieversie.

![Selecteren van het scan-interval](screenshots/scan-interval-selection.png)

#### Bus-Low-Fail-vermogensbevestiging instellen

Met deze instellingen bepaalt FP4All Local wanneer een herstel na een Bus-Low-Fail-melding als bevestigd wordt geregistreerd. De omvormer moet bedrijfsmodus 1 (Normal Operation) melden én gedurende de ingestelde tijd voldoende werkelijk vermogen leveren. De ingestelde vermogensgrens en bevestigingsduur bepalen samen wanneer het herstel wordt bevestigd. De integratie zet de bedrijfsmodus zelf niet; deze moet door de logger worden gemeld.

![Instelling Bus-Low-Fail-vermogensbevestiging](screenshots/Bus-Low-Fail-vermogensbevestiging.png)

## Meerdere FP4All-loggers

Je kunt meerdere FP4All-loggers toevoegen via het configuratiescherm van de integratie. Voeg iedere logger afzonderlijk toe met het bijbehorende lokale IP-adres.

De integratie gebruikt apparaatinformatie om loggers en sensoren herkenbaar te maken. In de apparaatinfo kan onder andere het type, de firmwareversie van de FP4All-logger en het serienummer van de omvormer staan.

### Sensorherkenning

Voor herkenning wordt het omvormertype gecombineerd met de laatste vier cijfers van het serienummer, indien die informatie beschikbaar is.

Voorbeeld:

- Omvormertype: `PV 2800`
- Laatste vier cijfers serienummer: `0505`
- Herkenning: `PV 2800 (0505)`
- Sensor: `Energy Today`
- Voorbeeldwaarde: `0,100 kWh`

De voorbeeldwaarde is uitsluitend ter illustratie.

## Screenshots

### 1. Configuratie en sensoroverzicht

![FP4All Local sensorenoverzicht en configuratie](screenshots/systeminfo.png)

Deze afbeelding toont de FP4All-sensoren in Home Assistant en het scherm waarmee je extra FP4All-loggers kunt toevoegen.

### 2. Statuspaneel en activiteit

![FP4All Local statuspaneel](screenshots/Statuspanel.png)

Het statuspaneel brengt de belangrijkste informatie bij elkaar: apparaatgegevens, bedrijfsmodus, Bus-Low-Fail-status, communicatiestatus en foutlogboek. Rechts staan gebeurtenissen zoals zonsopkomst, zonsondergang en de laatst geregistreerde fout- of herstelmelding. De getoonde waarden zijn voorbeelden van één meetmoment.

### 4. Sensoroverzichten van verschillende omvormers

![Sensoroverzicht SMA-omvormer](screenshots/Sensor.png)

Voorbeeld van apparaatinformatie en sensoren van een SMA-omvormer, waaronder AC-frequentie, AC-spanning, AC-stroom, bedrijfsuren, CO₂-besparing, energie vandaag en maximaal vermogen vandaag.

![Sensoroverzicht PHOENIXTEC-omvormer](screenshots/sensorinfo.png)

Voorbeeld van apparaatinformatie en actuele sensoren van een PHOENIXTEC PV 2800, waaronder AC-frequentie, AC-spanning, AC-stroom en bedrijfsuren.

![Aanvullende sensoren en energiegegevens](screenshots/Sensor1.png)

Dit vervolg toont onder andere opgewekte energie vandaag, PV-spanning, PV-startspanning, startvertraging, temperatuur, tijdstempel, tijdstip maximaal vermogen en totalen.

#### Grafieken en meetgeschiedenis

![AC-stroom met historische grafiek](screenshots/current.png)

Deze grafiek toont de gemeten AC-stroom en het verloop daarvan in Home Assistant.

![PV-spanning met historische grafiek](screenshots/pvvolt.png)

Deze grafiek toont de DC-spanning van de zonnepanelen (PV Voltage) in de tijd.

![Historie van opgewekte energie](screenshots/pwrhistory.png)

Voorbeeld van de historische weergave van de dagelijks opgewekte energie.

### 5. Maximaal vermogen vandaag

![Max Power Today met tijdstip](screenshots/max%20power.png)

De sensor **Maximum Power Today** toont het hoogste vermogen dat vandaag is gemeten. **Time reached** geeft het tijdstip waarop dit maximum is bereikt.

## Status-, fout- en vermogensinformatie (vanaf 3.2.0)

De integratie biedt aanvullende statusinformatie voor de logger en omvormer, waaronder de Bus-Low-Fail-status en beschikbare foutregistraties. De foutregistratie kan onder andere detectie- en hersteltijden, een foutcode, omschrijving, classificatie en aantal meldingen bevatten, voor zover deze gegevens door de logger worden aangeleverd.

FP4All meldt niet voor iedere storing een afzonderlijk herstelbericht. De integratie registreert daarom aanvullend herstel-/statusinformatie op basis van beschikbare gegevens. Dit is een aanvullende indicatie en geen gegarandeerd of officieel herstelbericht van FP4All. De bedrijfsmodustekst `status 1` kan erop wijzen dat de omvormer actief is, maar is op zichzelf geen sluitend bewijs dat een eerdere storing volledig is hersteld.

De sensor **Max Power Today** blijft een numerieke vermogenssensor, zodat de waarde bruikbaar blijft in grafieken. Het bijbehorende attribuut `time` bevat het tijdstip waarop het dagmaximum is bereikt. Daarnaast blijft de afzonderlijke sensor **Max Power Time** beschikbaar voor weergave van dat tijdstip.

Bij het opstarten in de ochtend worden **AC-spanning en AC-frequentie** bijgewerkt zodra de logger geldige, positieve meetwaarden doorgeeft. Hiervoor hoeft de omvormer nog niet in bedrijfsmodus 1 (Normal Operation) te staan. Tijdelijke nulwaarden of ongeldige waarden vervangen de laatst bekende geldige meetwaarden niet. **Totaaltellers en bedrijfsurentellers** worden wel pas bijgewerkt wanneer de omvormer bedrijfsmodus 1 meldt. Zo worden deze tellers niet onnodig bijgewerkt tijdens de opstartfase.

De totale energieteller wordt berekend door de hoge (`ETOTALH`) en lage (`ETOTALL`) tellerwaarde van de FP4All-logger bij elkaar op te tellen. Beide waarden kunnen tegelijk een waarde bevatten; de integratie telt ze samen op en toont het resultaat als `total`.

## Communicatieverlies en herstel

Wanneer de FP4All-logger tijdelijk niet bereikbaar is:

- blijven de laatst bekende geldige sensorwaarden beschikbaar voor zover ze zijn opgeslagen;
- geeft de integratie de communicatiestatus als verloren aan;
- kan de bedrijfsmodus als waarschuwing worden weergegeven.

Wanneer de verbinding terugkeert, haalt de integratie opnieuw actuele gegevens op en wordt de communicatiestatus hersteld.

De cache helpt bij tijdelijk communicatieverlies en bij een herstart van Home Assistant. De opgeslagen waarden zijn laatst bekende waarden en hoeven dus niet de actuele fysieke situatie weer te geven zolang communicatie ontbreekt.

## Opslag

Vanaf versie 3.1.12 gebruikt FP4All Local Home Assistant Storage (`.storage`) voor het bewaren van cachegegevens. De integratie gebruikt daarvoor de opslagvoorziening van Home Assistant. Cachebestanden worden niet langer als onderdeel van de integratiemap bijgehouden.

Maak bij updates altijd eerst een back-up. Verwijder of bewerk bestanden in `.storage` niet handmatig.


## Teststatus en hardwarecompatibiliteit

De integratie is oorspronkelijk ontwikkeld en getest met een oudere generatie FP4All-unit.

**Versie 3.2.0 is door de maintainer getest op zowel TEST als OPR.** De volgende controles zijn succesvol uitgevoerd:

- De integratie opnieuw laden (reload).
- Home Assistant volledig herstarten.
- De netwerkverbinding met de logger verbreken door de UTP-kabel los te nemen.
- Controleren dat de sensoren de communicatiestoring melden.
- De UTP-kabel opnieuw aansluiten en controleren dat de verbinding automatisch herstelt.
- Controleren dat de sensoren na herstel weer actuele gegevens ontvangen.

Tijdens deze tests kwamen de sensoren na reload, herstart en herstel van de netwerkverbinding weer beschikbaar en werden de updates hervat. Ook is gecontroleerd dat AC-spanning en AC-frequentie al vóór bedrijfsmodus 1 worden bijgewerkt zodra geldige positieve waarden beschikbaar zijn. De hoge en lage energietellerwaarden zijn beide aanwezig geweest en werden correct opgeteld in `total`.

**Nieuwere generaties FP4All-loggers zijn niet afzonderlijk getest.** De webpagina's en bediening lijken op basis van visuele vergelijking sterk op die van de geteste generatie, maar dat is op zichzelf geen bewijs van compatibiliteit. De werking op nieuwere hardware blijft daarom onbevestigd totdat iemand die uitvoering daadwerkelijk test.

## Nog niet beschikbare functies

Historische energiegegevens zijn momenteel niet als afzonderlijke historische downloadfunctie beschikbaar. De aanvullende status- en foutinformatie, waaronder Bus-Low-Fail en foutregistraties, is vanaf versie 3.2.0 wel opgenomen.

## Problemen oplossen

1. Controleer of Home Assistant en de FP4All-logger elkaar via het lokale netwerk kunnen bereiken.
2. Controleer het IP-adres dat bij het toevoegen is ingevuld.
3. Controleer bij het eerste toevoegen of de omvormer actief is en de logger bereikbaar is.
4. Bekijk **Instellingen → Systeem → Logboeken** op meldingen van FP4All Local.
5. Herstart Home Assistant pas nadat je de logboekmelding hebt genoteerd, indien je een probleem onderzoekt.

## Veiligheid en beperkingen

- FP4All Local is een onafhankelijke community-integratie en geen officiële integratie van de fabrikant.
- De beschikbaarheid en betekenis van gegevens zijn afhankelijk van de logger, firmware en netwerkverbinding.
- Gebruik de integratie niet als enige bron voor veiligheidskritische of beschermende besturing.
- Lokale uitlezing vereist dat Home Assistant de logger via het netwerk kan bereiken.

## Versie

**FP4All Local 3.2.0**

Local · Realtime · No Cloud Required

---
<a id="english"></a>
## 🇬🇧 English

## Contents

- [Features](#features)
- [Installation](#installation-1)
- [Step-by-step configuration](#step-by-step-configuration)
- [Multiple FP4All loggers](#multiple-fp4all-loggers)
- [Screenshots and sensor overviews](#screenshots-1)
- [Maximum power today](#5-maximum-power-today)
- [Bus-Low-Fail power confirmation](#6-bus-low-fail-power-confirmation-setting)
- [Status, fault and power information](#status-fault-and-power-information-from-320)
- [Communication loss and recovery](#communication-loss-and-recovery)
- [Storage and troubleshooting](#storage-1)



**Local, realtime Home Assistant integration for FP4All PV inverter loggers — no PVOutput required.**

FP4All Local makes data available from an FP4All logger directly accessible in Home Assistant. The integration communicates with the logger's web interface over the local network. No online service such as PVOutput is required.

The current data can be used in dashboards, energy views, and automations. For example, solar production data may be used to control an electrical load, EV charger, or heat pump when sufficient solar energy is available. Consider data freshness and reliability when building automations.

The update interval depends on the FP4All logger's settings and capabilities. It may range from realtime updates to approximately every five minutes.

## Important: the logger must be active during setup

**The inverter must be active and the FP4All logger reachable when adding it to Home Assistant.**

This is normally during daylight hours, when the inverter is active (usually between sunrise and sunset). Setup may fail if the inverter is inactive or the logger cannot be reached. Try again when the inverter is active and accessible over the local network.

## Features

- Direct local communication with FP4All loggers.
- Current inverter and energy data in Home Assistant.
- No PVOutput account or cloud connection required for local readings.
- Multiple FP4All loggers can be added.
- Readable sensor friendly names can include the logger address, inverter model, and last four digits of the serial number when available.
- Existing entity IDs are intended to remain unchanged when Friendly Names are improved.
- Last known valid sensor values remain available during temporary communication failures.
- Communication status indicates when the logger is unavailable and when communication is restored.
- Additional status and fault information, including Bus-Low-Fail status and recorded fault messages.
- Today's maximum power is recorded with the time at which the maximum was reached.
- Cache data is stored using Home Assistant Storage (`.storage`), not in a cache directory inside the integration folder.

<a id="installation"></a>
## Installation

### Via HACS

If FP4All Local is available in the HACS default store:

1. Open HACS in Home Assistant.
2. Search for **FP4All Local**. If it is not listed in your HACS view, add the repository as a custom repository with category **Integration**.
3. Install FP4All Local.
4. Restart Home Assistant if requested by HACS or after installation.
5. Go to **Settings → Devices & services → Add integration**.
6. Search for **FP4All Local**.
7. Enter the FP4All logger's local IP address.
8. Complete setup. Make sure the inverter is active and the logger is reachable.

### Manual installation

1. Create a Home Assistant backup first.
2. Download the ZIP file from the desired release.
3. Extract it. The `fp4all` directory must be placed at:
   `config/custom_components/fp4all/`
4. Verify that `manifest.json` is directly inside that directory.
5. Restart Home Assistant.

<a id="configuration"></a>
## Configuration

6. Add **FP4All Local** via **Settings → Devices & services → Add integration** and enter the logger's local IP address.

Before upgrading, create a backup. Carefully replace the existing integration directory. Do not manually delete Home Assistant `.storage` data.


## Step-by-step configuration

#### FP4All logger IP address

Enter the local IP address of the FP4All logger you want to add to Home Assistant. Make sure Home Assistant can reach the logger over your local network. The inverter must be active and the logger must be reachable while adding the integration.

![Setting the IP address of the FP4All logger](screenshots/setup-ip-address.png)

#### Choose the scan interval

Select the desired scan interval for retrieving data from the logger. A shorter interval retrieves data more frequently; take the logger's capabilities and workload into account. The available options depend on the integration version.

![Selecting the scan interval](screenshots/scan-interval-selection.png)

#### Configure Bus-Low-Fail power confirmation

These settings determine when FP4All Local records a recovery after a Bus-Low-Fail event as confirmed. The inverter must report operating mode 1 (Normal Operation) and deliver sufficient actual power for the configured duration. The recovery power threshold and confirmation duration together determine when recovery is confirmed. The integration does not set the operating mode itself; the logger must report it.

![Bus-Low-Fail power confirmation settings](screenshots/Bus-Low-Fail-vermogensbevestiging.png)

## Multiple FP4All loggers

You can add multiple FP4All loggers through the integration configuration screen. Add each logger separately using its local IP address.

Device information helps identify loggers and sensors. It may include the inverter type, FP4All logger firmware version, and inverter serial number.

### Sensor identification

When available, the inverter type is combined with the last four digits of the serial number.

Example:

- Inverter type: `PV 2800`
- Last four serial digits: `0505`
- Identifier: `PV 2800 (0505)`
- Sensor: `Energy Today`
- Example value: `0.100 kWh`

The value is illustrative only.

## Screenshots

### 1. Configuration and sensor overview

![FP4All Local sensor overview and configuration](screenshots/systeminfo.png)

This image shows the FP4All sensors in Home Assistant and the screen used to add additional FP4All loggers.

### 2. Status panel and activity

![FP4All Local status panel](screenshots/Statuspanel.png)

The status panel brings together key information: device details, operating mode, Bus-Low-Fail status, communication status and the error log. The activity panel shows events such as sunrise, sunset and the most recently recorded fault or recovery message. The displayed values are examples from one point in time.

### 4. Sensor overviews for different inverters

![SMA inverter sensor overview](screenshots/Sensor.png)

Example of device information and sensors for an SMA inverter, including AC frequency, AC voltage, AC current, operating hours, CO₂ savings, energy today and maximum power today.

![PHOENIXTEC inverter sensor overview](screenshots/sensorinfo.png)

Example of device information and current sensors for a PHOENIXTEC PV 2800, including AC frequency, AC voltage, AC current and operating hours.

![Additional sensors and energy data](screenshots/Sensor1.png)

This continuation shows, among other values, energy generated today, PV voltage, PV startup voltage, start delay, temperature, timestamp, the time maximum power was reached and cumulative totals.

#### Graphs and measurement history

![AC current history graph](screenshots/current.png)

This graph shows the measured AC current and how it changes over time in Home Assistant.

![PV voltage history graph](screenshots/pvvolt.png)

This graph shows the solar panels' DC voltage (PV Voltage) over time.

![Generated energy history](screenshots/pwrhistory.png)

Example of the historical view of energy generated during the day.

### 5. Maximum power today

![Max Power Today and time reached](screenshots/max%20power.png)

The **Maximum Power Today** sensor shows the highest power measured today. **Time reached** shows when that maximum was reached.

## Status, fault and power information (from 3.2.0)

The integration provides additional logger and inverter status information, including Bus-Low-Fail status and available fault records. Depending on the data supplied by the logger, a fault record may include detection and recovery times, a fault code, description, classification and occurrence count.

FP4All does not provide a separate recovery message for every fault. The integration therefore records supplementary recovery/status information based on the available data. This is an additional indication, not a guaranteed or official FP4All recovery message. The operating-mode text `status 1` may indicate that the inverter is active, but it is not conclusive proof that a previous fault has been fully cleared.

The **Max Power Today** sensor remains a numeric power sensor, preserving its usefulness in graphs. Its `time` attribute contains the time at which the daily maximum was reached. The separate **Max Power Time** sensor is also retained for displaying that time.

During morning startup, **AC voltage and AC frequency** are updated as soon as the logger provides valid, positive measurements. The inverter does not need to be in operating mode 1 (Normal Operation) for these live grid measurements. Temporary zero or invalid readings do not overwrite the last known valid measurements. **Cumulative counters and operating-hour counters**, however, are updated only when the inverter reports operating mode 1. This prevents those counters from being updated unnecessarily during startup.

The total energy counter is calculated by adding the FP4All logger's high (`ETOTALH`) and low (`ETOTALL`) counter values. Both values can contain a value at the same time; the integration adds them together and exposes the result as `total`.

## Communication loss and recovery

When the FP4All logger is temporarily unavailable:

- the last known valid sensor values remain available where stored;
- the integration reports communication loss;
- the operating mode may be displayed as a warning.

When communication returns, the integration retrieves current data and restores the communication state.

The cache helps during temporary communication loss and Home Assistant restarts. Cached values are the last known values and may not represent the current physical situation while communication is unavailable.


## Storage

Starting with version 3.1.12, FP4All Local uses Home Assistant Storage (`.storage`) to retain cache data. It uses Home Assistant's storage facility. Cache files are no longer maintained inside the integration directory.

Always create a backup before upgrading. Do not manually edit or remove files in `.storage`.

## Testing and hardware compatibility

The integration was originally developed and tested with an older generation FP4All unit.

**Version 3.2.0 has been tested by the maintainer on both TEST and OPR.** The following checks were completed successfully:

- Reloading the integration.
- Restarting Home Assistant completely.
- Disconnecting the logger from the network by unplugging the Ethernet cable.
- Confirming that the sensors report the communication loss.
- Reconnecting the Ethernet cable and confirming that communication is restored automatically.
- Confirming that the sensors receive current data again after recovery.

During these tests, the sensors became available again after reload, restart, and network recovery, and updates resumed. It was also verified that AC voltage and frequency update before operating mode 1 as soon as valid positive values are available. Both high and low energy counter values were present and were correctly added together in `total`.

**Newer FP4All hardware generations have not been tested separately.** Their web pages and controls appear visually similar to those of the tested generation, but visual similarity alone does not prove compatibility. Compatibility with newer hardware remains unconfirmed until that hardware is tested.

## Features not yet available

Historical energy data is not currently available as a separate historical download feature. Additional status and fault information, including Bus-Low-Fail and fault records, is included from version 3.2.0.

## Troubleshooting

1. Check that Home Assistant can reach the FP4All logger over the local network.
2. Verify the IP address entered during setup.
3. When adding the logger for the first time, make sure the inverter is active and the logger reachable.
4. Check **Settings → System → Logs** for FP4All Local messages.
5. If investigating an issue, note the log message before restarting Home Assistant.

## Safety and limitations

- FP4All Local is an independent community integration and is not an official manufacturer integration.
- Data availability and meaning depend on the logger, firmware, and network connection.
- Do not use this integration as the sole source for safety-critical or protective control.
- Local readings require Home Assistant to be able to reach the logger over the network.

## Version

**FP4All Local 3.2.0**

Local · Realtime · No Cloud Required
