---
title: 'Progetti in corso'
date: 2026-03-19
weight: 4
---

Ogni progetto in corso richiede un luogo nel quale annotare idee, progetti, proposte e riflessioni. Chiunque prenda parte al processo di sviluppo di un progetto del reparto con qualcosa da dire è il benvenuto!
<!--more-->

---
# SV1: Controllo di volo

## 1. Obiettivo e Stato Attuale del Progetto

Il sistema **MothESPiC32** è il nodo di acquisizione telemetrica basato su **ESP32** (framework **ESP-IDF / FreeRTOS** in C puro, ambiente PlatformIO). L'obiettivo è acquisire in tempo reale i dati dai sensori di bordo e trasmetterli via Wi-Fi/UDP a un **Raspberry Pi 4**.

* **Stato attuale:** Integrazione multisensore completata e funzionante su architettura dual-core (`core/src/main3.c`).
  * **Ultrasuoni (AJ-SR04M):** Operativo tramite periferica RMT e Ring Buffer FreeRTOS.
  * **IMU (BNO08x):** Migrato da BNO055 a **BNO08x** (protocollo SHTP/SH-2 su driver `driver/i2c_master.h`). Implementato watchdog software (500 ms) e routine di auto-ripristino bus I2C + sensore (`bno08x_recover_bus_and_setup`) per gestire instabilità fisiche (breadboard) e reset spontanei.
  * **GPS (NEO-6M):** Operativo su UART2 con parser NMEA (`$GPRMC`/`$GNRMC`, `$GPGGA`/`$GNGGA`) e verifica checksum.
  * **Prossimo step:** Ottimizzazione fisica del cablaggio I2C (rimozione breadboard / aggiunta pull-up esterni) e integrazione dello stack Wi-Fi + trasmissione pacchetti **UDP** verso il Raspberry Pi 4 sul Core 0.

## 2. Configurazione Hardware e Pinout (ESP32)

> **Nota sulla massa e alimentazione:** Tutti i riferimenti di massa (`GND`) di ESP32, IMU, Ultrasuoni e GPS devono essere in comune.

| Periferica / Sensore | Pin Modulo | Pin ESP32 | Interfaccia / Parametri | Note Tecniche |
| :--- | :--- | :--- | :--- | :--- |
| **IMU (BNO08x)** | `VIN / VCC` | **3.3V** | Alimentazione | Evitare cali di tensione che causano reset SHTP |
| | `GND` | **GND** | Massa comune | — |
| | `SDA` | **GPIO 21** | `I2C_NUM_0` (50 kHz) | Consigliati pull-up esterni $2.2\text{--}4.7\text{ k}\Omega$ a $3.3\text{ V}$ |
| | `SCL` | **GPIO 22** | `I2C_NUM_0` (50 kHz) | Clock stretching max ESP32: $13107\ \mu\text{s}$ (`BNO08X_SCL_WAIT_US`) |
| | `DI / SA0` | **GND** / **3.3V** | Indirizzo I2C | `0x4A` (GND, default) o `0x4B` (VDD, rilevato automaticamente) |
| | `INT` / `RST` | `GPIO_NUM_NC` | Opzionali | Attualmente non collegati (polling SHTP a $100\text{ Hz}$) |
| **Ultrasuoni (AJ-SR04M)** | `VCC` | **5V (VIN)** / **3.3V** | Alimentazione | Se alimentato a $5\text{ V}$, usare partitore di tensione su `ECHO` ($5\text{ V} \rightarrow 3.3\text{ V}$) |
| | `GND` | **GND** | Massa comune | — |
| | `TRIG (RX)` | **GPIO 5** | GPIO Output | Impulso di trigger da $12\ \mu\text{s}$ |
| | `ECHO (TX)` | **GPIO 18** | Periferica **RMT RX** | Risoluzione $1\text{ MHz}$ ($1\ \mu\text{s}/\text{tick}$) |
| **GPS (NEO-6M)** | `VCC` | **3.3V** / **5V** | Alimentazione | Verificare regolatore onboard del modulo |
| | `GND` | **GND** | Massa comune | — |
| | `TX` | **GPIO 16** (`RX2`) | `UART_NUM_2` (9600 bps) | **Incrociato:** TX del GPS collegato a RX2 dell'ESP32 |
| | `RX` | **GPIO 17** (`TX2`) | `UART_NUM_2` (9600 bps) | **Incrociato:** RX del GPS collegato a TX2 dell'ESP32 |

## 3. Architettura Software (Dual-Core FreeRTOS)

Il firmware sfrutta entrambi i core dell'ESP32 per separare l'acquisizione ad alta frequenza (real-time) dalla gestione seriale/rete, sincronizzando i dati tramite una struttura globale protetta da **Mutex**.

```text
+-----------------------------------------------------------------------------------+
|                                    ESP32 (ESP-IDF)                                |
|                                                                                   |
|  +-----------------------------------+     +-----------------------------------+  |
|  |              CORE 1               |     |              CORE 0               |  |
|  |   task_us_imu_core1 (100 Hz)      |     |      task_gps_core0 (Event)       |  |
|  |                                   |     |                                   |  |
|  |  - SHTP/SH-2 I2C (BNO08x)         |     |  - UART2 RX (GPS NEO-6M)          |  |
|  |    * Rotation Vector -> Eulero    |     |  - Parser NMEA (RMC + GGA)        |  |
|  |    * Accelerometro (X, Y, Z)      |     |  - Log telemetria combinata       |  |
|  |    * Watchdog 500ms & Recovery    |     |  - [Futuro] Stack Wi-Fi & UDP TX  |  |
|  |                                   |     |                                   |  |
|  |  - RingBuf Read (Non-bloccante)   |     +-----------------+-----------------+  |
|  |    ^                              |                       |                    |
|  +----|------------------------------+                       |                    |
|       |                                                      v                    |
|  [RingBuffer NOSPLIT] <---+                 +----------------------------------+  |
|       ^                   |                 |   shared_data (telemetry_data_t) |  |
|       |                   |                 |   Protetta da Mutex (data_mutex) |  |
|  [acquisition_task] <-- [ISR RMT RX]        +----------------------------------+  |
+-----------------------------------------------------------------------------------+
```

### 3.1 Ripartizione dei Task e Sincronizzazione

* **Struttura Dati Condivisa (`telemetry_data_t shared_data`):** Contiene distanza ultrasuoni (`dist_mm`, `us_valid`), assetto IMU (`heading`, `roll`, `pitch`, `imu_valid`), accelerazioni (`accel_x`, `accel_y`, `accel_z`, `accel_valid`) e dati GPS (`gps_data_t`).
* **Mutua Esclusione (`data_mutex`):** Ogni lettura/scrittura su `shared_data` avviene tramite `xSemaphoreTake` con timeout breve ($5\text{--}10\text{ ms}$) per prevenire data race e deadlock tra i core.

### 3.2 Dettaglio Moduli Firmware

1. **Modulo Ultrasuoni (`us_acquisition.c` / `us_acquisition.h`):**
   * **Modello Produttore-Consumatore:** La periferica hardware RMT cattura l'impulso `ECHO` su GPIO 18 e scatena l'ISR `rmt_rx_done_callback`.
   * Il task interno `acquisition_task` calcola la durata del segnale alto ($\text{distanza in mm} = \frac{t_{\text{echo}} \cdot 0.343}{2}$) e inserisce la struct `us_sample_t` in un **Ring Buffer FreeRTOS (`RINGBUF_TYPE_NOSPLIT`)**. Se il buffer è pieno, i nuovi campioni vengono scartati incrementando il contatore `us_acquisition_dropped()`.
2. **Task Core 1 — Acquisizione Real-Time (`task_us_imu_core1`, Stack: 6144 B, Priorità: 5):**
   * Temporizzato rigorosamente a **$100\text{ Hz}$ ($10\text{ ms}$)** tramite `vTaskDelayUntil` per svuotare continuamente la coda SHTP del BNO08x senza overflow.
   * **Protocollo SHTP / SH-2:** Legge pacchetti sul canale `SHTP_CH_INPUT_NORMAL` (`0x03`), decodifica i report `0x05` (Rotation Vector in formato Q14 $\rightarrow$ conversione Quaternione-Eulero con Heading normalizzato in $[0^\circ, 360^\circ)$) e `0x01` (Accelerometro in formato Q8 $\rightarrow \text{m/s}^2$).
   * **Resilienza e Fault Recovery:**
     * Se non arrivano pacchetti validi per $>500\text{ ms}$ o viene intercettato un reset spontaneo (`SHTP_CH_EXECUTABLE`), invalida subito i flag `imu_valid` e `accel_valid` evitando di propagare dati congelati.
     * Dopo $>2\text{ s}$ di blocco o $5$ errori I2C consecutivi, esegue `bno08x_recover_bus_and_setup()` ogni $3\text{ s}$: dealloca bus/device I2C, esegue 9 impulsi di clock su SCL per sbloccare eventuali linee SDA tenute basse (`i2c_bus_recovery`) e reinizializza il sensore.
   * Legge il Ring Buffer ultrasuoni con timeout $0$ (non bloccante) per non alterare la cadenza a $100\text{ Hz}$ dell'IMU.
3. **Task Core 0 — GPS e Comunicazione (`task_gps_core0`, Stack: 6144 B, Priorità: 5):**
   * Legge i byte da `UART_NUM_2` con timeout di $50\text{ ms}$ e ricostruisce le sentenze NMEA verificando il checksum XOR (`nmea_check_checksum`).
   * Estrae posizione, velocità ($\text{km/h}$), data/ora UTC da `$GPRMC`/`$GNRMC` e numero satelliti, qualità del fix e altitudine da `$GPGGA`/`$GNGGA`.
   * Ad ogni ricezione RMC ($1\text{ Hz}$), aggiorna `shared_data.gps`, acquisisce uno snapshot atomico dell'intera telemetria e produce il log seriale. *Nota: su Core 0 girerà nativamente anche lo stack Wi-Fi/UDP di ESP-IDF.*

## 4. Struttura File e Configurazione Build (`core/`)

In ESP-IDF può esistere una sola funzione `app_main()`. Il file `core/src/CMakeLists.txt` deve registrare esplicitamente solo i sorgenti attivi escludendo i file di backup/test (`main.c`, `main2.c`, `bno055.c`):

```cmake
idf_component_register(
    SRCS "main3.c" "us_acquisition.c"
    INCLUDE_DIRS "."
)
```

---

## DEPRECATED - I2C (e IMU nello specifico)

### Generalità

- I2C è un protocollo seriale, multi-master, multi-slave, che richiede due linee dati:
	 - SCL (serial clock): linea di clock, gestita dal master
	 - SDA (serial data): linea dati, bidirezionale (master <-> slave)
- Ogni dispositivo/sensore slave è dotato di un proprio indirizzo a 7 o 10 bit, non noto a priori al master.
- Ogni sensore ha il suo modo di comunicare lungo il bus i2c, le alternative variano dalla comunicazione a stringhe di testo di "Stile-Seriale" alla lettura diretta di registri del sensore in questione.
- Ogni sensore I2C è inizializzato in un modo quasi-unico, alcune librerie prendono in inizializzazione l'indirizzo e il bus e fanno tutto autonomamente, mentre altre prevedono che venga creato un oggetto "bus I2C" e che gli venga passato come parametro.
- Potrebbero esserci eventuali problemi nel caso in cui le interfacce di molteplici sensori I2C (ognuna gestita da un thread dedicato) vogliano accedere al bus contemporaneamente. Un'eventuale soluzione sarebbe l'utilizzo del meccanismo dei "mutex" già presenti nel modulo "threading" di python.
  Verrà svolto un breve test per verificare che questo tipo di esclusività non avvenga già a livello del kernel linux nei termini di accesso al bus hardware. 

In linea di massima, è possibile costruire una dorsale di comunicazione (bus) che connette tutti i sensori con il master. Esso dovrà procedere a:
 - ottenere gli indirizzi di tutti gli slave manualmente (inseriti dall'utente), o automaticamente con strumenti come `i2cdetect`
 - emettere la condizione di start e inviare a tutti i dispositivi la richiesta di lettura/scrittura corredata dell'indirizzo dello slave di interesse
 - ottenere l'`ACK` dal dispositivo con l'indirizzo corretto e leggere/scrivere i registri dello stesso
 - emettere la condizione di stop.

### Design del bus

Scrittura di un'unica interfaccia `I2CInterface`, sottoclasse di `BaseInterface`, che durante l'inizializzazione si adatti al tipo di sensore dichiarato nei file di configurazione.

Questo viene ottenuto tramite la creazione del modulo `i2c_modules.py` contenente:

- Una nuova classe base: `I2CModuleBase`, incaricata di modellare un generico "oggetto I2C". Essa definisce i metodi standard necessari alla manipolazione del sensore, in particolare `setup()`, `read()` e `cleanup()`.
- Un insieme di sottoclassi di `I2CModuleBase` (come `MPU6050Module`, `DPS310Module` e `BNO08xModule`), ognuna delle quali gestisce con del codice ad-hoc l'interazione hardware con il sensore specifico.

L'adattabilità a molteplici sensori è gestita tramite un pattern di registrazione: all'interno del modulo è definito il dizionario `i2c_module_registry` che mappa i nomi dei sensori (es. "mpu6050") alle relative classi. In base al tipo di sensore indicato nella configurazione, `I2CInterface` interroga questo registro per istanziare dinamicamente la classe corretta. L'interazione successiva del ciclo di lettura avviene in maniera totalmente agnostica, utilizzando unicamente i metodi polimorfici standard (`setup()` e `read()`) esposti dalla classe base.

### Interfaccia per Communicator

L'approccio più congruo alle scelte di design del codice richiede la creazione di un'interfaccia unica, `I2CInterface`. Essa agirà da *master*, con i vari sensori I2C del bus come *slaves*. I suoi compiti sono
 1. interfacciarsi *con il metallo*, *i.e.* con i pin I2C-enabled dei GPIO del RasPi
 2. acquisire gli indirizzi dei sensori sul bus
 3. interrogare periodicamente i vari sensori connessi al bus per acquisirne i dati
 4. tradurre i dati per renderli utili e fruibili ai livelli superiori di Mothics (`Aggregator`, ..., utente finale)

### Interazione con i GPIO

Il RasPi offre i pin

 - GPIO 2 (SDA), GPIO 3 (SCL) come principali pin I2C
 - GPIO 0 (SDA), GPIO 1 (SCL) come pin I2C abilitabili via software.

## UART (e GPS nello specifico)

Per facilità di implemetazione, si è deciso di utilizzare il protocollo seriale anche per la comunicazione con l'IMU, si lascia un approfondimento per la connessione Raspberry e GPS, anche se non più usata

### Generalità

La porta UART del Raspberry Pi è accessibile come qualsiasi altra porta seriale di sistema, all'indirizzo `/dev/ttyS0`; è quindi sufficiente riutilizzare il codice di `SerialInterface` per collegarsi a tale porta.  
Da notare che il suddetto canale di comunicazione, salvo nostra ignoranza, non è un "bus" inteso nel senso comune (un canale di comunicazione al quale possono "agganciarsi" molteplici sensori), ma è semplicemente un collegamento tra raspberry ed una sola periferica. 

### GPS

>Fra i sensori GPS a disposizione è presente l'Arduino MKR GPS, basato su u-blox SAM-M8Q GNSS. Fortunatamente, è disponibile la [schematica](https://docs.arduino.cc/resources/schematics/ASX00017-schematics.pdf). Il sensore verrà usato quasi esclusivamente per la prototipazione e il debugging; è ideale se utilizzato con un Arduino MKR, mentre non è la soluzione ottimale in qualunque altro caso.
>
>Da quanto emerge dalla [documentazione](https://docs.arduino.cc/resources/pinouts/ABX00023-full-pinout.pdf) del microcontrollore associato (famiglia Arduino MKR), la porta di comunicazione alternativa alla modalita HAT è un connettore JST-PH a 5 pin che fornisce alimentazione a 5V e GND, i due pin I2C canonici e un terzo pin corrispondente al pin D7 dell'header.
>
>L'altro sensore attualmente disponibile è il GY-NEO6MV2, basato su u-blox NEO-6M.  
Il testo sopra è superfluo alla attuale attività di progettazione, verrà tenuto in questa forma ai puri fini della preservazione, e in futuro rimosso  

#### `GPSInterface`

**Descrizione** Interfaccia dedicata alla ricezione e decodifica dei dati GPS in formato NMEA via connessione UART. Estende direttamente `SerialInterface`, riutilizzandone la logica di connessione e la gestione asincrona dei thread, e specializzandone esclusivamente il metodo di lettura continua (`_run_loop()`).

**Architettura e Flusso Dati**

1. **Lettura e Filtraggio:** Il ciclo di lettura intercetta il traffico seriale, isolando e processando unicamente le stringhe che iniziano con il carattere `$` (identificativo standard NMEA).
2. **Parsing:** La decodifica delle stringhe è delegata al modulo esterno `pynmea2`, che trasforma la stringa raw in un oggetto strutturato.
3. **Gestione Errori:** La fase di parsing è protetta da un blocco `try-except` per intercettare l'eccezione `pynmea2.ParseError`. Questo garantisce che eventuali artefatti o pacchetti corrotti sulla seriale vengano scartati senza causare l'interruzione irreversibile del thread di ascolto.
4. **Inoltro Messaggi:** I dati estratti vengono passati al sistema centrale tramite la funzione `on_message_callback()`, associandoli a specifici indirizzi di topic.

**Protocolli Supportati (Sentenze NMEA)** Attualmente l'interfaccia esegue il parsing selettivo di due tipologie di messaggi:

- **GGA (Global Positioning System Fix Data):**
    - Estrae: Latitudine, Longitudine, Numero di Satelliti.
    - Topic di destinazione: `gps/position/lat`, `gps/position/lon`, `gps/status/sats`.
- **RMC (Recommended Minimum Specific GNSS Data):**
    - Estrae: Latitudine, Longitudine, Validità del segnale (Status).
    - Topic di destinazione: `gps/position/lat`, `gps/position/lon`, `gps/status/valid`.

### Nota:

Per il futuro, si può pensare ad implementare un modulo del software, con lo stesso identico comportamento degli attuali `preprocessor`, ma dedicato invece a fare il parsing dei dati da varie interfacce particolari. Questo renderebbe superflua la creazione di una nuova classe ad-hoc per ogni sensore che intendiamo collegare all'unità centrale, permettendoci invece di usare le classi già presenti (serial, mqtt, gpio, ecc..) con un "parser" dedicato associato ad ogni interfaccia.  
Questo approccio tuttavia comporta un dispendio di risorse che il nostro reparto in questo momento non può permettersi.  
Verrà quindi studiato l'approcio indicato sopra e questa alternativa verrà indicata come "To do".

### Parsing dei dati

Il parsing può essere effettuato sfruttando due librerie di Python

 - [`pynmea2`](https://github.com/Knio/pynmea2) per il parsing dei dati del GPS (protocollo NMEA 0183)
 - una libreria stile-`smbus` per il parsing dei dati degli altri sensori.

---

# AU1: Anemometro

### Obiettivo

Realizzare un anemometro a coppette e banderuola affidabile che possa comunicare con l’unità centrale tramite [inserire protocollo].  
Il design utilizza tecnologia a sensori ad effetto Hall per rilevare il movimento dei componenti mantenendo comunque la tenuta stagna.

### Stato attuale

Effettuati i primi test con la comunicazione MQTT.  
MQTT non sembra promettente per questa applicazione, il tempo tra i messaggi è lungo e alcuni si perdono.  
Necessario valutare e approfondire le alternative a MQTT  

