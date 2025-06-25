# GRANIX - Granulatore Ambisonico

GRANIX è un granulatore audio avanzato con spazializzazione ambisonicca, sviluppato in Csound con interfaccia Cabbage. Permette la manipolazione granulare di file audio con controllo spaziale tridimensionale in formato AmbiX.

## Indice

1. [Introduzione alla Granulazione](#introduzione-alla-granulazione)
2. [Introduzione agli Ambisonics](#introduzione-agli-ambisonics)
3. [Caratteristiche del Software](#caratteristiche-del-software)
4. [Interfaccia Utente](#interfaccia-utente)
5. [Controlli e Parametri](#controlli-e-parametri)
6. [Architettura del Codice](#architettura-del-codice)
7. [Installazione e Utilizzo](#installazione-e-utilizzo)
8. [Esempi Pratici](#esempi-pratici)

---

## Introduzione alla Granulazione

### Cos'è la Sintesi Granulare?

La **sintesi granulare** è una tecnica di elaborazione audio che scompone il suono in piccoli frammenti chiamati "grani" (grains), tipicamente della durata di 1-100 millisecondi. Ogni grano viene processato individualmente e poi ricombinato per creare nuove texture sonore.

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

Gli **Ambisonics** sono un sistema di registrazione e riproduzione audio che cattura informazioni sonore complete su una sfera tridimensionale. A differenza del suono stereo o surround tradizionale, gli ambisonics codificano il campo sonoro completo permettendo una riproduzione accurata su sistemi di altoparlanti di qualsiasi configurazione.

### Ambisonics di Primo Ordine (First Order - FOA)

Il sistema FOA utilizza 4 canali chiamati **componenti armoniche sferiche**:

#### **Formato AmbiX (utilizzato da GRANIX)**
- **W**: Componente omnidirezionale (0° ordine)
- **Y**: Componente figura-otto sinistra-destra (1° ordine)  
- **Z**: Componente figura-otto alto-basso (1° ordine)
- **X**: Componente figura-otto avanti-dietro (1° ordine)

### Coordinate Sferiche

#### **Azimuth (Azimut)**
- Angolo orizzontale: -180° a +180°
- 0° = davanti, +90° = sinistra, -90° = destra, ±180° = dietro

#### **Elevation (Elevazione)**
- Angolo verticale: -90° a +90°
- 0° = orizzonte, +90° = zenith, -90° = nadir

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

### Layout Principale

L'interfaccia è organizzata in sezioni logiche:

```
┌─────────────────────────────────────────────────────────┐
│ [Open File] [ON/OFF] [Play/Stop]                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│               WAVEFORM DISPLAY                          │
│          (con cursore di posizione)                     │
│                                                         │
├─────────────────────────────────────────────────────────┤
│  [AMP IN]  [AZIMUTH]  [% ELEVATION]  [ENVFORM]         │
├─────────────────────────────────────────────────────────┤
│ [FREQ] [DENS] [DENSRAND] [DUR] [DURRAND] [RATE] [SCRAB] │
└─────────────────────────────────────────────────────────┘
```

### Codifica Colori

- **Cyan (0, 255, 255)**: Controlli principali e tracker
- **Bianco (255, 255, 255)**: Testo e etichette
- **Blu scuro (0, 10, 160)**: Sfondo principale

---

## Controlli e Parametri

### Controlli di File e Transport

| Controllo | Funzione | Range |
|-----------|----------|-------|
| **Open File** | Selezione file audio | Tutti i formati supportati |
| **ON/OFF** | Attivazione granulatore | On/Off |
| **Play/Stop** | Controllo transport | Play/Stop |

### Controlli di Granulazione

| Controllo | Funzione | Range | Descrizione |
|-----------|----------|-------|-------------|
| **FREQ** | Frequenza di lettura | -2 to +2 | Controllo pitch: 1=normale, 2=ottava su, 0.5=ottava giù |
| **DENS** | Densità grani | 1-1000 grani/sec | Numero di grani generati per secondo |
| **DENSRAND** | Random densità | 0-1 | Variazione casuale della densità |
| **DUR** | Durata grani | 1-1000 ms | Durata di ogni singolo grano |
| **DURRAND** | Random durata | 0-1 | Variazione casuale della durata |
| **ENVFORM** | Forma inviluppo | 0.001-0.999 | Rapporto attacco/decadimento |

### Controlli di Riproduzione

| Controllo | Funzione | Range | Descrizione |
|-----------|----------|-------|-------------|
| **RATE PLAY** | Velocità riproduzione | -2 to +2 | Velocità e direzione: negativo=indietro |
| **SCRAB** | Posizione random | 0-1 | Variazione casuale della posizione di lettura |

### Controlli Ambisonici

| Controllo | Funzione | Range | Descrizione |
|-----------|----------|-------|-------------|
| **AZIMUTH** | Angolo orizzontale | -180° to +180° | Posizione sinistra-destra-dietro |
| **% ELEVATION** | Elevazione | 0-100% | Intensità del movimento verticale |

### Controlli Audio

| Controllo | Funzione | Range | Descrizione |
|-----------|----------|-------|-------------|
| **AMP IN** | Amplificazione | 0-1 | Volume di ingresso dei grani |

---

## Architettura del Codice

### Struttura degli Strumenti

Il codice è organizzato in 4 strumenti Csound principali:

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

    ; Encoding AmbiX
    a0 = aSig                                ; W
    a1 = aSig * sin(kAziRad) * cos(kElevRad) ; Y  
    a2 = aSig * sin(kElevRad)                ; Z
    a3 = aSig * cos(kAziRad) * cos(kElevRad) ; X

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

; Posizione finale
gkPOS = gkBeg + (gkScrab + gkndx) * gifilelen
```

#### **Spazializzazione Dinamica**
```csound
; Azimut rotante basato su posizione file
kaziout = gkkazi + (iPhase) * 360

; Elevazione random influenzata da densità
kelev = (rnd(180) - 90) * i(gkDensElev) * i(gkkelev)
```

---

## Installazione e Utilizzo

### Requisiti

- **Csound 6.10+** con supporto real-time
- **Cabbage 2.0+** per l'interfaccia grafica
- **File audio** in formato supportato (WAV, AIFF, etc.)

### Configurazione

1. Installare Csound e Cabbage
2. Aprire il file `.csd` con Cabbage
3. Configurare il sistema audio (ASIO raccomandato)
4. Impostare output a 4 canali per AmbiX

### Primo Utilizzo

1. **Caricare un file**: Click su "Open File"
2. **Attivare**: Toggle "ON/OFF" 
3. **Avviare**: Click "Play/Stop"
4. **Sperimentare**: Modificare parametri in tempo reale

---

## Esempi Pratici

### Esempio 1: Texture Atmosferica

```
FREQ: 0.5 (ottava sotto)
DENS: 50 grani/sec
DENSRAND: 0.3
DUR: 100ms  
DURRAND: 0.5
AZIMUTH: 0°
% ELEVATION: 80%
```

**Risultato**: Nuvola granulare grave con movimento verticale pronunciato.

### Esempio 2: Effetto Ritmico

```
FREQ: 1.0 (pitch normale)
DENS: 4 grani/sec
DENSRAND: 0.1
DUR: 50ms
DURRAND: 0.2  
RATE PLAY: 0 (fermo)
SCRAB: 0.8
```

**Risultato**: Pattern ritmico con salti casuali nella posizione.

### Esempio 3: Pitch Shifting Spaziale

```
FREQ: 1.5 (quinta sopra)
DENS: 200 grani/sec
DENSRAND: 0.0
DUR: 20ms
DURRAND: 0.0
AZIMUTH: variabile (automazione manuale)
% ELEVATION: 50%
```

**Risultato**: Pitch shifting continuo con controllo spaziale manuale.

### Esempio 4: Granular Clouds

```
FREQ: random (automazione)
DENS: 100-300 grani/sec (automazione) 
DENSRAND: 0.7
DUR: 30ms
DURRAND: 0.8
SCRAB: 0.9
% ELEVATION: 90%
```

**Risultato**: Nuvola granulare densa con massima randomizzazione spaziale.

---

## Tips e Tecniche Avanzate

### Controllo Espressivo

- **Mapping MIDI**: Assegnare controlli MIDI ai parametri principali
- **Automazione**: Registrare movimenti dei controlli per playback
- **Macro Controls**: Creare controlli che influenzano più parametri

### Ottimizzazione Performance

- **Buffer Size**: 128-256 campioni per latenza minima
- **Grain Density**: Limitare a <500 grani/sec per CPU meno potenti  
- **File Format**: Usare WAV 44.1kHz per compatibilità ottimale

### Routing Audio

- **Monitor**: Utilizzare decoder ambisonico per ascolto stereo/cuffie
- **Recording**: Registrare output AmbiX per post-produzione
- **Live**: Collegare a sistema di diffusione ambisonico

---

## Troubleshooting

### Problemi Comuni

**Nessun suono**
- Verificare ON/OFF attivato
- Controllare Play/Stop attivato  
- Verificare AMP IN > 0
- Controllare configurazione audio

**Audio distorto**
- Ridurre AMP IN
- Diminuire DENSITY
- Verificare formato file audio

**Performance scadenti**  
- Ridurre densità grani
- Aumentare buffer audio
- Chiudere applicazioni non necessarie

**File non caricato**
- Verificare formato file supportato
- Controllare percorso file valido
- Verificare permessi di lettura

---

## Riferimenti e Approfondimenti

### Bibliografia Granulazione
- Roads, Curtis. "Microsound" (2001)
- Truax, Barry. "Real-time Granular Synthesis with a Digital Signal Processor" (1988)

### Bibliografia Ambisonics  
- Malham, David. "Higher order Ambisonic systems" (2003)
- Daniel, Jérôme. "Représentation de champs acoustiques, application à la transmission et à la reproduction de scènes sonores complexes dans un contexte multimédia" (2000)

### Link Utili
- [Csound Community](https://csound.com/)
- [Cabbage Audio](https://cabbageaudio.com/)
- [AmbiX Format Specification](http://www.matthiaskronlachner.com/?p=2015)
- [IEM Plugin Suite](https://plugins.iem.at/) - Tools ambisonici gratuiti

---

*Documentazione creata per GRANIX v1.0*  
*Ultima revisione: 2025*