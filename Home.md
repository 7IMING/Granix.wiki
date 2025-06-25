# GRANIX - Granulatore Ambisonico

GRANIX è un granulatore audio avanzato con spazializzazione ambisonicca, sviluppato in Csound con interfaccia Cabbage. Permette la manipolazione granulare di file audio con controllo spaziale tridimensionale in formato AmbiX.

## Indice

1. [Introduzione alla Granulazione](#introduzione-alla-granulazione)
2. [Introduzione agli Ambisonics](#introduzione-agli-ambisonics)
3. [Caratteristiche del Software](#caratteristiche-del-software)
4. [Interfaccia Utente](#interfaccia-utente)
5. [Controlli e Parametri](#controlli-e-parametri)
6. [Esempi Pratici e Creative](#esempi-pratici-e-creative)
7. [Ambisonics Ragionato](#ambisonics-ragionato)
8. [Architettura del Codice](#architettura-del-codice)
9. [Installazione e Utilizzo](#installazione-e-utilizzo)
10. [Risoluzione Problemi](#risoluzione-problemi)

---

## Introduzione alla Granulazione

### Cos'è la Sintesi Granulare?

La **sintesi granulare** è una tecnica di elaborazione audio che scompone il suono in piccoli frammenti chiamati "grani" (grains), tipicamente della durata di 1-100 millisecondi. Ogni grano viene processato individualmente e poi ricombinato per creare nuove texture sonore.

L'etimologia del termine deriva dal latino *granulum*, diminutivo di *granum* (chicco, grano), indicando la natura particellare e frammentaria di questa tecnica di sintesi.

### Concetti Fondamentali

#### **Grano (Grain)**
- **Durata**: Generalmente 1-100ms
- **Inviluppo**: Ogni grano ha un inviluppo (envelope) che modella l'attacco e il decadimento
- **Posizione**: Punto nel file audio da cui viene estratto il grano
- **Frequenza**: Velocità di lettura del grano (controllo del pitch)

#### **Densità (Density)**
- Numero di grani generati per secondo
- Valori bassi (1-10 grani/sec): effetti ritmici
- Valori alti (100+ grani/sec): texture continue

#### **Parametri di Randomizzazione**
- **Density Randomization**: Variazione casuale nella generazione dei grani
- **Duration Randomization**: Variazione casuale nella durata di ogni grano
- **Position Randomization**: Variazione nella posizione di lettura (scrubbing)

### Applicazioni Creative

- **Time-stretching**: Allungare o accorciare l'audio senza cambiare il pitch
- **Pitch-shifting**: Cambiare l'altezza senza modificare la durata
- **Texture Creation**: Creare atmosfere e paesaggi sonori
- **Granular Clouds**: Nuvole di suono con movimento interno

---

## Introduzione agli Ambisonics

### Cos'è l'Audio Ambisonico?

Gli **Ambisonics** sono un sistema di registrazione e riproduzione audio che cattura informazioni sonore complete su una sfera tridimensionale. Il termine deriva dal greco *ambi* (intorno) e dal latino *sonus* (suono), letteralmente "suono che circonda".

A differenza del suono stereo o surround tradizionale, gli ambisonics codificano il campo sonoro completo permettendo una riproduzione accurata su sistemi di altoparlanti di qualsiasi configurazione.

### Ambisonics di Primo Ordine (First Order - FOA)

Il sistema FOA utilizza 4 canali chiamati **componenti armoniche sferiche**:

#### **Formato AmbiX (utilizzato da GRANIX)**

| Canale | Nome | Componente | Funzione |
|--------|------|------------|----------|
| 0 | **W** | Omnidirezionale | Presenza globale (come un microfono omnidirezionale) |
| 1 | **Y** | Figura-otto sinistra-destra | Posizionamento sinistra-destra |
| 2 | **Z** | Figura-otto alto-basso | Posizionamento sopra-sotto |
| 3 | **X** | Figura-otto avanti-dietro | Posizionamento fronte-dietro |

### Coordinate Sferiche

#### **Azimuth (Azimut)**
- Angolo orizzontale: -180° a +180°
- 0° = davanti, +90° = sinistra, -90° = destra, ±180° = dietro

#### **Elevation (Elevazione)**
- Angolo verticale: -90° a +90°
- 0° = orizzonte, +90° = zenith (direttamente sopra), -90° = nadir (direttamente sotto)

### Encoding Ambisonico

Il processo di **encoding** converte un segnale mono + coordinate sferiche nei 4 canali AmbiX:

```
W = Signal                                    (omnidirezionale)
Y = Signal × sin(azimuth) × cos(elevation)    (sinistra-destra)
Z = Signal × sin(elevation)                   (alto-basso)  
X = Signal × cos(azimuth) × cos(elevation)    (avanti-dietro)
```

---

## Caratteristiche del Software

### Abstract Concettuale

Il Granulatore AmbiX rappresenta un paradigma innovativo che trascende il concetto tradizionale di granulazione come semplice effetto audio. Come suggerito dalla filosofia di Maurice Merleau-Ponty sulla percezione spaziale, lo spazio diventa qui un elemento costitutivo dell'esperienza sonora, non un mero contenitore.

La dinamicità del buffer e la gestione ragionata dell'output spaziale trasformano il granulatore in uno strumento compositivo vero e proprio, dove elementi come densità, elevazione e distribuzione eventi diventano parametri espressivi fondamentali per la formalizzazione di uno spazio musicale.

### Funzionalità Principali

- **Granulazione Real-time**: Elaborazione granulare in tempo reale
- **Spazializzazione 3D**: Ogni grano è posizionato nello spazio ambisonico
- **Controllo Intuitivo**: Interface grafica con controlli slider e bottoni
- **Visualizzazione Waveform**: Display della forma d'onda con indicatore di posizione
- **Formato AmbiX**: Output compatibile con standard professionali
- **Automazione Spaziale**: Movimento automatico basato sulla posizione nel file

### Caratteristiche Avanzate

- **Dynamic Azimuth**: L'azimut ruota automaticamente seguendo la posizione di lettura
- **Density-driven Elevation**: L'elevazione varia in base alla densità dei grani
- **Envelope Shaping**: Controllo della forma dell'inviluppo di ogni grano
- **Bidirectional Playback**: Riproduzione avanti e indietro con controllo della velocità

---

## Interfaccia Utente

### Design e Estetica

L'interfaccia grafica presenta un design moderno e funzionale con:
- **Sfondo blu scuro** (RGB: 0, 10, 160) per ridurre l'affaticamento visivo
- **Elementi di controllo bianchi** (RGB: 255, 255, 255) per massima leggibilità
- **Slider illuminati turchese** (RGB: 0, 255, 255) per feedback visivo immediato
- **Waveform turchese su sfondo nero** per contrasto ottimale

### Layout Principale

L'interfaccia è organizzata in sezioni logiche seguendo principi di ergonomia cognitiva:

```
┌─────────────────────────────────────────────────────────┐
│ [Open File] [ON/OFF] [Play/Stop]                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│               WAVEFORM DISPLAY                          │
│          (con cursore di posizione bianco)              │
│                                                         │
├─────────────────────────────────────────────────────────┤
│  [AMP IN]  [AZIMUTH]  [% ELEVATION]  [ENVFORM]         │
├─────────────────────────────────────────────────────────┤
│ [FREQ] [DENS] [DENSRAND] [DUR] [DURRAND] [RATE] [SCRAB] │
└─────────────────────────────────────────────────────────┘
```

### Stati dell'Interfaccia

#### **Stato Iniziale**
- Buffer vuoto con messaggio "(No audio file loaded)"
- Tutti i controlli disponibili ma inattivi

#### **File Caricato**
- Waveform visibile nel buffer
- Controlli attivati

#### **Granulatore Attivo**
- Pulsante ON/OFF verde acido
- Granulazione attiva anche con playback fermo

#### **Playback Attivo**
- Pulsante Play/Stop verde acido
- Cursore bianco visibile che scorre nel buffer
- Movimento dinamico dell'azimut e elevazione

### Elementi Grafici Fondamentali

- **Pulsanti di Transport**: Open File, ON/OFF, Play/Stop
- **Buffer di Visualizzazione**: Rettangolo grande nero con waveform turchese
- **Controlli Rotativi**: Pomelli bianchi per parametri continui
- **Slider Verticali**: Controlli lineari con feedback visivo turchese

---

## Controlli e Parametri

### Controlli di File e Transport

| Controllo | Funzione | Range | Stato Visivo |
|-----------|----------|-------|--------------|
| **Open File** | Selezione file audio | Tutti i formati supportati | Pulsante nero |
| **ON/OFF** | Attivazione granulatore | On/Off | Verde acido quando attivo |
| **Play/Stop** | Controllo transport | Play/Stop | Verde acido quando attivo |

### Controlli di Granulazione

| Controllo | Funzione | Range | Descrizione Dettagliata |
|-----------|----------|-------|-------------------------|
| **FREQ** | Frequenza di lettura | -2 to +2 | Passo di lettura del campione. 1=normale, 2=ottava sopra, 0.5=ottava sotto, negativo=pitch down, positivo=pitch up |
| **DENS** | Densità grani | 1-1000 grani/sec | Quantità di eventi sonori per secondo. Valori bassi=effetti ritmici, valori alti=texture continue |
| **DENSRAND** | Random densità | 0-1 | Variazione casuale della densità. Rende la granulazione asincrona |
| **DUR** | Durata grani | 1-1000 ms | Lunghezza temporale di ogni grano |
| **DURRAND** | Random durata | 0-1 | Variazione casuale della durata. Aumenta la complessità timbrica |
| **ENVFORM** | Forma inviluppo | 0.001-0.999 | Controllo dell'inviluppo triangolare: modifica tempi di attacco e rilascio |

### Controlli di Riproduzione

| Controllo | Funzione | Range | Descrizione |
|-----------|----------|-------|-------------|
| **RATE PLAY** | Velocità riproduzione | -2 to +2 | Velocità e direzione: positivo=avanti veloce, negativo=reverse |
| **SCRAB** | Posizione random | 0-1 | Oscillazione del puntatore di lettura, strettamente legato al Rate Play |

### Controlli Ambisonici

| Controllo | Funzione | Range | Descrizione |
|-----------|----------|-------|-------------|
| **AZIMUTH** | Angolo orizzontale | -180° to +180° | Posizione base + rotazione automatica basata sulla fase del buffer |
| **% ELEVATION** | Controllo elevazione | 0-100% | Intensità percentuale del movimento verticale |

### Controlli Audio

| Controllo | Funzione | Range | Descrizione |
|-----------|----------|-------|-------------|
| **AMP IN** | Amplificazione | 0-1 | Volume generale dell'output |

---

## Esempi Pratici e Creative

### Combinazioni Frequenza-Rate per Letture Differenti

Per ottenere effetti creativi specifici, è essenziale combinare FREQ e RATE PLAY:

- **Frequenza positiva + Rate positivo**: Pitch up con avanzamento veloce
- **Frequenza negativa + Rate negativo**: Pitch down con reverse
- **Frequenza positiva + Rate negativo**: Pitch up con reverse (effetto "rewind acuto")
- **Frequenza negativa + Rate positivo**: Pitch down con avanzamento (effetto "rallentamento")

### Preset Creativi

#### **Texture Atmosferica Eterea**
```
FREQ: 0.5 (ottava sotto)
DENS: 50 grani/sec
DENSRAND: 0.3
DUR: 100ms  
DURRAND: 0.5
AZIMUTH: 0°
% ELEVATION: 80%
RATE PLAY: 0.1 (molto lento)
SCRAB: 0.2
```
**Risultato**: Nuvola granulare grave con movimento verticale pronunciato e lettura molto lenta.

#### **Effetto Ritmico Spaziale**
```
FREQ: 1.0 (pitch normale)
DENS: 4 grani/sec
DENSRAND: 0.1
DUR: 50ms
DURRAND: 0.2  
RATE PLAY: 0 (fermo)
SCRAB: 0.8
AZIMUTH: variabile manualmente
```
**Risultato**: Pattern ritmico con salti casuali nella posizione e controllo spaziale espressivo.

#### **Pitch Shifting Spaziale Dinamico**
```
FREQ: 1.5 (quinta sopra)
DENS: 200 grani/sec
DENSRAND: 0.0
DUR: 20ms
DURRAND: 0.0
AZIMUTH: automazione manuale
% ELEVATION: 50%
```
**Risultato**: Pitch shifting continuo con movimento spaziale fluido.

#### **Granular Clouds Caotiche**
```
FREQ: automazione random
DENS: 100-300 grani/sec (automazione) 
DENSRAND: 0.7
DUR: 30ms
DURRAND: 0.8
SCRAB: 0.9
% ELEVATION: 90%
RATE PLAY: 0.3
```
**Risultato**: Nuvola granulare densa con massima randomizzazione spaziale e temporale.

#### **Reverse Granular Wash**
```
FREQ: 0.8
DENS: 150 grani/sec
DENSRAND: 0.4
DUR: 80ms
DURRAND: 0.6
RATE PLAY: -0.5 (reverse lento)
SCRAB: 0.3
% ELEVATION: 70%
```
**Risultato**: Effetto "wash" con movimento all'indietro e texture spaziale complessa.

---

## Ambisonics Ragionato

### Gestione Dinamica dello Spazio

Il buffer di GRANIX è progettato per essere letto in radianti, creando una correlazione diretta tra la posizione temporale nel file e la distribuzione spaziale dei grani. Questa scelta progettuale trasforma il tempo in spazio, secondo una concezione quasi fenomenologica dell'ascolto.

### Algoritmi di Spazializzazione

#### **Azimuth Dinamico**
```
azimuth_finale = azimuth_utente + (fase_buffer × 360°)
```
L'azimut scelto dall'utente viene sommato alla fase del buffer (normalizzata tra 0 e 1) moltiplicata per 360°, creando una rotazione continua che segue la lettura del file.

#### **Elevation Controllata**
```
elevation = (random(0,180) - 90) × densità_normalizzata × percentuale_elevation
```
L'elevazione combina:
- Un valore random tra -90° e +90°
- La densità corrente dei grani (riscalata)
- La percentuale di controllo dell'utente
- L'ampiezza del segnale nel buffer

### Limitazioni del FOA e "Effetto Ciambella"

#### **Problema della Risoluzione Direzionale**
Gli Ambisonics di primo ordine presentano una limitazione intrinseca nota come "effetto ciambella" o risoluzione direzionale limitata. Questo fenomeno, descritto da ricercatori come Benjamin Bernschütz e Frank Zotter, deriva dalla natura matematica della codifica FOA.

**Cause tecniche:**
- Utilizzo di soli 4 canali W, Y, Z, X (ordine 1)
- Copertura a bassa risoluzione del campo sonoro sferico
- Impossibilità di focalizzare energia equamente in tutte le direzioni
- Formazione di zone di cancellazione parziale lungo archi curvi obliqui

**Manifestazione pratica:**
Durante la rotazione dell'azimut si osserva una curva priva di energia che si forma intorno ai grani, particolarmente visibile negli strumenti di visualizzazione come l'EnergyVisualizer IEM.

#### **Soluzioni Compensative**
Per mitigare queste limitazioni:
1. **Aumentare densità, durata e ampiezza** degli eventi
2. **Utilizzare percentuali elevate di elevation** per sfruttare meglio la componente Z
3. **Considerare l'upgrade a ordini superiori** per applicazioni critiche

### Correlazione Ampiezza-Densità-Spazio

La regola che gestisce la distribuzione dell'elevation è strettamente correlata all'informazione del file audio:

- **Lunghezza del file**: Determina la velocità del dinamismo di azimut ed elevation
- **Ampiezza del segnale**: Influenza direttamente la propagazione dell'elevation
- **Densità eventi**: Agisce come moltiplicatore spaziale

**Principio fondamentale**: *Più eventi = più spazio occupato*

Questa correlazione permette al contenuto musicale stesso di guidare la distribuzione spaziale, creando una sorta di "auto-spazializzazione" basata sul materiale sorgente.

---

## Architettura del Codice

### Struttura degli Strumenti

Il codice è organizzato in 4 strumenti Csound principali, seguendo un paradigma di separazione delle responsabilità:

#### **Instrument 100 - Main Controller**
- Gestisce i parametri GUI
- Coordina gli altri strumenti
- Attiva il caricamento file
- Controlla on/off del granulatore

#### **Instrument 99 - File Loader**
- Carica file audio in memoria
- Calcola parametri del file (lunghezza, durata)
- Configura il display waveform
- Gestisce file mono e multicanale

#### **Instrument 1 - Playback Engine & Grain Scheduler**
- Gestisce il transport (play/stop/rate)
- Genera trigger per i grani
- Controlla il playhead con phasor
- Implementa scrubbing e randomizzazione

#### **Instrument 2 - Grain Generator**
- Crea singoli grani audio
- Applica inviluppi dinamici
- Implementa spazializzazione ambisonicca
- Output formato AmbiX

### Opcode Personalizzato: AmbixFra

```csound
opcode AmbixFra, aaaa, akk
    aSig, kazi, kelev xin
    
    ; Conversione gradi → radianti  
    kElevRad = (kelev / 180) * iPi
    kAziRad = (kazi / 180) * iPi

    ; Encoding AmbiX secondo standard
    a0 = aSig                                ; W (omnidirezionale)
    a1 = aSig * sin(kAziRad) * cos(kElevRad) ; Y (sinistra-destra)  
    a2 = aSig * sin(kElevRad)                ; Z (alto-basso)
    a3 = aSig * cos(kAziRad) * cos(kElevRad) ; X (avanti-dietro)

    xout a0, a1, a2, a3
endop
```

### Algoritmi Chiave

#### **Calcolo Posizione Dinamica**
```csound
; Posizione base del playhead
gkndx phasor giphasfreq * gkRatePlay * gkPlayStop

; Aggiunta scrubbing random
gkScrab randomh -1*gkScrab, 1*gkScrab, kDens

; Posizione finale con wraparound
gkPOS = gkBeg + (gkScrab + gkndx) * gifilelen
```

#### **Spazializzazione Dinamica**
```csound
; Azimut rotante basato su posizione file
kaziout = gkkazi + (iPhase) * 360

; Elevazione random influenzata da densità e ampiezza
kelev = (rnd(180) - 90) * i(gkDensElev) * i(gkkelev) * amplitude_factor
```

---

## Installazione e Utilizzo

### Requisiti di Sistema

**Software necessario:**
- **Csound 6.10+** con supporto real-time audio
- **Cabbage 2.0+** per l'interfaccia grafica VST/AU
- **Sistema operativo**: Windows 10+, macOS 10.12+, Linux Ubuntu 18.04+

**Hardware raccomandato:**
- **CPU**: Processore multi-core 2.5GHz+ 
- **RAM**: 4GB minimo, 8GB raccomandato
- **Audio Interface**: ASIO compatibile per latenza minima
- **Storage**: 100MB per installazione

### Configurazione Audio

1. **Buffer Size**: 128-256 campioni per latenza minima in performance live
2. **Sample Rate**: 44.1kHz o 48kHz 
3. **Output Channels**: Configurare sistema a 4 canali per AmbiX
4. **Driver Audio**: ASIO raccomandato su Windows, CoreAudio su macOS

### Primo Utilizzo

1. **Caricare un file**: Click su "Open File" e selezionare audio (WAV, AIFF, etc.)
2. **Attivare il granulatore**: Toggle "ON/OFF" (diventa verde acido)
3. **Avviare il playback**: Click "Play/Stop" (diventa verde acido)
4. **Sperimentare**: Modificare parametri in tempo reale
5. **Monitoraggio**: Utilizzare decoder ambisonico per ascolto stereo/cuffie

### Workflow Tipico

1. **Preparazione materiale**: Selezione e caricamento file audio
2. **Configurazione base**: Impostazione FREQ, DENS, DUR iniziali
3. **Esplorazione spaziale**: Regolazione AZIMUTH e % ELEVATION
4. **Raffinamento timbrico**: Tuning di ENVFORM e parametri random
5. **Performance dinamica**: Controllo espressivo in tempo reale
6. **Registrazione**: Capture output AmbiX per post-produzione

---

## Risoluzione Problemi

### Problemi Comuni e Soluzioni

#### **Nessun suono in output**
**Cause possibili:**
- ON/OFF non attivato → Verificare stato verde acido
- Play/Stop non attivato → Verificare playback attivo
- AMP IN a zero → Aumentare volume di ingresso
- Configurazione audio errata → Controllare routing 4 canali

#### **Audio distorto o glitchato**
**Soluzioni:**
- Ridurre AMP IN per evitare clipping
- Diminuire DENSITY se CPU sovraccarica
- Aumentare buffer size dell'audio driver
- Verificare formato e qualità file sorgente

#### **Performance scadenti (dropouts, lag)**
**Ottimizzazioni:**
- Ridurre densità grani (<500 grani/sec)
- Aumentare buffer audio driver (256-512 campioni)
- Chiudere applicazioni non necessarie
- Utilizzare file audio non compressi (WAV vs MP3)

#### **File non caricato**
**Controlli:**
- Verificare formato file supportato (WAV, AIFF preferiti)
- Controllare percorso file valido (no caratteri speciali)
- Verificare permessi di lettura del file
- Testare con file di esempio noto funzionante

#### **Spazializzazione non percepita**
**Verifiche:**
- Controllare routing 4 canali AmbiX
- Utilizzare decoder ambisonico appropriato
- Verificare % ELEVATION > 0
- Testare con AZIMUTH in movimento

### Ottimizzazione Performance

#### **Per Uso Live**
- Buffer: 128-256 campioni
- Densità max: 300 grani/sec
- Pre-caricare file in session
- Monitoraggio real-time latenza

#### **Per Registrazione Studio**
- Buffer: 512-1024 campioni
- Densità: senza limiti
- Qualità file sorgente massima
- Backup parametri importanti

---

## Riferimenti e Approfondimenti

### Bibliografia Granulazione
- Roads, Curtis. *Microsound*. MIT Press, 2001
- Truax, Barry. "Real-time Granular Synthesis with a Digital Signal Processor." *Computer Music Journal*, 1988
- Wishart, Trevor. *On Sonic Art*. Harwood Academic Publishers, 1996

### Bibliografia Ambisonics  
- Malham, David. "Higher order Ambisonic systems." *Proceedings of the 26th AES Convention*, 2003
- Daniel, Jérôme. "Représentation de champs acoustiques, application à la transmission et à la reproduction de scènes sonores complexes dans un contexte multimédia." Université Paris 6, 2000
- Zotter, Frank & Frank, Matthias. *Ambisonics: A Practical 3D Audio Theory*. Springer, 2019
- Bernschütz, Benjamin. "Ambisonics formats: Comparison and transformation." *Proceedings of the 40th DAGA*, 2014

### Bibliografia Filosofica
- Merleau-Ponty, Maurice. *Phénoménologie de la perception*. Gallimard, 1945
- Schaeffer, Pierre. *Traité des objets musicaux*. Éditions du Seuil, 1966

### Link Utili
- [Csound Community](https://csound.com/) - Documentazione e tutorial
- [Cabbage Audio](https://cabbageaudio.com/) - Framework di sviluppo
- [AmbiX Format Specification](http://www.matthiaskronlachner.com/?p=2015) - Standard tecnico
- [IEM Plugin Suite](https://plugins.iem.at/) - Tools ambisonici gratuiti
- [Ambisonic Toolkit](http://www.ambisonictoolkit.net/) - Risorse e librerie

### Tools di Supporto
- **Decoder Ambisonici**: IEM AllRADecoder, Ambisonic Toolkit
- **Visualizzatori**: IEM EnergyVisualizer, IEM DirectivityShaper  
- **DAW Compatible**: Reaper, Logic Pro X, Pro Tools, Ableton Live

---

*Documentazione GRANIX v1.0 - Aggiornata 2025*  
*Sviluppato da Francesco Dicorato*