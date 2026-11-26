# 🎵 Music-Mood

**Music-Mood** è un'app Android che analizza la libreria musicale locale e trasforma ogni brano in una piccola mappa emotiva: mood, BPM, tonalità, valenza, arousal, profilo musicale personale, BubbleMap e il riepilogo **Il tuo mood** per settimana, mese e anno.

L'obiettivo è semplice: **ascoltare la tua musica in modo più intelligente, personale e visivo**.

## ✨ Perché installarla
Music-Mood non è solo un player musicale. È un'app per scoprire **come suona emotivamente la tua libreria**.

Con Music-Mood puoi:
- 🎧 esplorare i tuoi brani locali e **cercarli** per brano, artista, album, genere e anno
- 🧠 classificare i brani in 10 mood musicali, compreso 🎄 Natale, con un mood secondario quando il brano ne ha due
- ℹ️ capire **perché** un brano ha quel mood
- 🤖 usare YAMNet come classificatore avanzato
- 📍 visualizzare i brani nella BubbleMap valenza/arousal
- 📊 generare statistiche aggregate ed esportarle in CSV
- 🧬 costruire il tuo profilo musicale personale
- 🎉 rivedere i tuoi ascolti con **Il tuo mood**: settimana, mese e anno
- 🖼️ condividere immagini del profilo e dei riepiloghi
- 🌍 usare l'app in italiano, inglese o spagnolo
- 📻 ascoltare musica senza fine con **Mood Radio** e **Smart Mix**
- 📡 ascoltare la **Radio Internet** scelta per mood
- 🎚️ usare equalizzatore, **crossfade**, dissolvenza, **normalizzazione del volume** e sleep timer
- 🧩 controllare la musica dal **widget** della schermata Home
- 🚗 usare l'app su **Android Auto**
- 🎶 creare le tue playlist
- 💾 fare backup e ripristino di analisi e playlist

## 🧠 Il cuore dell'app: mood, valenza e arousal
Music-Mood interpreta ogni brano usando un modello emozionale bidimensionale basato su **valenza** e **arousal**.

### 💜 Valenza
La **valenza** indica quanto un brano tende a essere percepito come positivo, piacevole, luminoso oppure negativo, cupo, malinconico.

```
negativo  ─────────────── positivo
```

### ⚡ Arousal
L'**arousal** rappresenta il livello di attivazione: quanto un brano è calmo e morbido oppure energico e intenso.

```
calmo  ─────────────── intenso
```

### 🫧 BubbleMap
La **BubbleMap** usa questi due assi per posizionare i brani in uno spazio emotivo continuo:

```
                    Arousal alto
                         ↑
       intenso/scuro     │   positivo/intenso
                         │
Valenza negativa  ───────┼───────  Valenza positiva
                         │
        triste/calmo     │   positivo/calmo
                         ↓
                    Arousal basso
```

Esempi intuitivi:
- 😔 un brano malinconico tende ad avere **valenza negativa** e **arousal basso**
- 🔥 un brano aggressivo tende ad avere **valenza negativa** e **arousal alto**
- ☀️ un brano positivo tende ad avere **valenza positiva**
- 🌿 un brano rilassato tende ad avere **arousal basso**

Questa impostazione si ispira al modello circomplesso delle emozioni. Approfondimenti: [Capire le emozioni per vivere meglio - Psicologia Contemporanea](https://www.psicologiacontemporanea.it/blog/capire-le-emozioni-vivere-meglio/), [Arousal - State of Mind](https://www.stateofmind.it/arousal/) e [Circumplex Model of Affect: Valence and Arousal Explained](https://psychologyfanatic.com/circumplex-model-of-arousal-and-valence/).

## 🤖 Classificazione avanzata con YAMNet
Music-Mood integra un approccio ibrido:
- **YAMNet** per la classificazione audio avanzata
- **DSP locale** per BPM, tonalità, valenza, arousal e fallback
- **regole musicali** per i casi difficili: i brani dance non finiscono tra i mood calmi e le ballate lente non vengono lette come energiche
- **tag MusicBrainz** come secondo parere opzionale
- **calibrazione personalizzata** per adattare il modello alla tua libreria
- **mood manuale** per correggere il risultato quando vuoi decidere tu

YAMNet è una rete neurale pre-addestrata che riconosce 521 classi audio del corpus AudioSet. Vedi: [Sound classification with YAMNet - TensorFlow Hub](https://www.tensorflow.org/hub/tutorials/yamnet) e [YAMNet README - TensorFlow Models](https://github.com/tensorflow/models/tree/master/research/audioset/yamnet).

In Music-Mood YAMNet è una parte del motore di classificazione, non l'unica fonte di verità.

## 🎭 I 10 mood supportati

| Mood | Significato |
|---|---|
| ⚡ Energico | alta attivazione, carica, movimento |
| ☀️ Positivo | luminoso, piacevole, good vibes |
| 🔥 Aggressivo | intenso, forte, impattante |
| 🌧️ Malinconico | cupo, delicato, introspettivo |
| 🕯️ Romantico | caldo, intimo, emotivo |
| 🌿 Rilassato | calmo, morbido, distensivo |
| 📼 Nostalgico | ricordi, memoria, sfumature |
| 🎯 Concentrazione | focus, equilibrio, ordine |
| 🎉 Festivo | party, entusiasmo, leggerezza |
| 🎄 Natale | brani natalizi, riconosciuti da titolo, album, genere e tag MusicBrainz; restano in Natale tutto l'anno |

## 📱 Funzionalità principali

### 🎧 Libreria musicale locale
- sezioni per brani, artisti, album, generi, anni e cartelle
- **ricerca** (lente sopra "Analizza tutto") per brani, artisti, album, generi e anni, senza distinzione di maiuscole e accenti
- ordinamento per titolo, BPM, valenza e arousal, con indice rapido laterale
- podcast, audiolibri, registrazioni, suonerie e note vocali esclusi automaticamente
- scelta delle cartelle da includere ed esclusione di singoli brani, gestibile anche da Impostazioni → Dati
- messaggio chiaro quando sul telefono non ci sono brani
- cronologia degli ultimi ascolti divisa per giorno

### ▶️ Player, mini-player e widget
- player a schermo intero e mini-player sempre visibile
- tocco sulla notifica per tornare al brano in riproduzione
- pausa automatica quando parte un altro audio e quando stacchi le cuffie
- **sleep timer**: 15, 30, 45, 60 minuti o fine del brano
- **equalizzatore**: disattivato, automatico per mood o preset del telefono
- **crossfade** di 3, 6 o 9 secondi: i brani si sovrappongono senza pause
- **dissolvenza tra i brani**: 2, 4 o 6 secondi
- **normalizzazione del volume** con ReplayGain o stima locale
- **widget** per la schermata Home con copertina, mood, controlli, Radio e Smart Mix
- gapless sui formati che lo supportano

### 📡 Radio Internet
- stazioni scelte per mood dall'archivio pubblico radio-browser.info
- Avanti/Indietro per passare tra le stazioni, anche da notifica, widget, Bluetooth e Android Auto

### 🧠 Analisi mood
- classificazione automatica del mood, con mood secondario quando il brano ne ha due vicini
- valenza, arousal, BPM stimato, tonalità e modo
- supporto a YAMNet e DSP fallback
- **"Perché questo mood?"**: i primi 3 mood in percentuale, i fattori audio che hanno pesato, la posizione nella BubbleMap e l'effetto dei tag MusicBrainz

### 🏷️ Mood manuale
**Il mood scelto da te ha sempre la precedenza**: statistiche, profilo, BubbleMap e playlist lo usano subito. Rimuovendo la correzione torni al mood calcolato.

### 🔄 Rianalisi della libreria
Quando il motore di analisi migliora, l'app propone di rianalizzare la libreria, subito o più tardi da Impostazioni. La rianalisi rifà solo la parte audio: **mood scelti da te e tag già letti restano salvati**.

### 📊 Stats e 🫧 BubbleMap
- distribuzione dei mood, BPM medio, valenza e arousal medi, tonalità più frequente, top artisti
- export CSV
- BubbleMap con tocco sulle bolle per vedere titolo, artista e mood

### 🧬 Profilo musicale personale
- archetipo musicale dominante
- fingerprint emotivo radar
- condivisione immagine profilo

### 🎉 Il tuo mood: settimana, mese e anno
- un'unica schermata con le viste **Settimana · Mese · Anno** e le frecce per i periodi precedenti
- mood dominante, distribuzione dei mood, ascolti, tempo di ascolto stimato, brani diversi e BPM medio
- grafico per giorni, settimane o mesi, con il periodo più ascoltato e quello più energico
- confronto con il periodo precedente
- brani e artisti più ascoltati, con copertina e foto dell'artista
- immagine da condividere per ogni periodo
- notifica del lunedì con il riepilogo della settimana appena finita
- sostituisce il Weekly Report delle versioni precedenti

### 🎶 Playlist
- playlist automatiche mood-safe: ogni preset usa mood ammessi, mood bloccati e filtri su arousal, BPM e valenza
- **Per te adesso**
- playlist create da te

### 🌐 MusicBrainz e ListenBrainz (facoltativi)
- **tag MusicBrainz** come secondo parere sul mood, senza account, con Interrompi/Riprendi
- **account ListenBrainz** per importare i tuoi ascolti con **Aggiorna ascolti** in Impostazioni; contano nei mood di "Il tuo mood"

### 💾 Backup e ripristino
- backup in un file di analisi, mood scelti da te e playlist
- ripristino ed export CSV da Impostazioni

### 🌍 Multilingua
🇮🇹 Italiano · 🇬🇧 English · 🇪🇸 Español

Al primo avvio l'app mostra la scelta della lingua **prima della richiesta dei permessi**. Il default è l'italiano.

## 🎯 Calibrazione personalizzata
La calibrazione usa la libreria già analizzata per adattare il classificatore al tuo profilo medio.
- 0.0 = nessuna calibrazione
- 0.5 = calibrazione bilanciata
- 1.0 = massima adattabilità

Il **reset della calibrazione** riporta ogni brano al mood originale dell'analisi. I mood scelti da te restano invariati.

## 📻 Mood Radio e ♾️ Smart Mix
- **Mood Radio**: coda infinita in un mood, con BPM coerente e ogni tanto un brano da un mood vicino
- **Smart Mix**: parte da un brano e si sposta piano tra mood vicini; se salti un brano entro 30 secondi il mix cambia direzione
- niente brani ascoltati nelle ultime 48 ore e niente stesso artista più volte di fila

## 🚗 Android Auto
- **Mood**: tutti i mood, con la Radio come primo elemento di ognuno
- **Playlist**
- **Altro**: Smart Mix, Mix casuale, Album, Artisti, Generi e Cartelle

## 🎄 Natale
- mood Natale tutto l'anno, escluso da profilo, archetipo e radar
- dal 15/11 al 6/1: chip Natale in testa, tema natalizio, neve nella Libreria e icona con il cappello
- tema e icona configurabili da Impostazioni → Natale; la neve si può spegnere a parte

## 📖 Guida
La guida è disponibile nell'app (⚙️ Impostazioni → Guida, oppure l'icona ❓ nella Libreria) e online: [Guida a Music-Mood](https://lucatrombetta090-sys.github.io/Music-Mood/GUIDE).

## 🔐 Privacy e dati locali
L'analisi audio avviene sul dispositivo e non esiste un backend proprietario. I servizi esterni contattati sono:
- **MusicBrainz**, per i tag dei brani, se l'opzione è attiva
- **ListenBrainz**, solo se colleghi il tuo account
- **Apple iTunes** e **Deezer**, per le copertine mancanti e le foto degli artisti
- **radio-browser.info** e le emittenti scelte, solo quando usi la Radio Internet

Privacy Policy: [Music-Mood Privacy Policy](https://lucatrombetta090-sys.github.io/Music-Mood/PRIVACY_POLICY).

## 🛠️ Stack tecnico
Kotlin · Android · Media3 · Room · WorkManager · Material Components · AppCompat (lingua per app) · Chaquopy · Python · NumPy / Mutagen · YAMNet / TensorFlow Lite / MediaPipe Tasks Audio

## 🚀 Build
Requisiti consigliati: Android Studio recente, JDK 17, Android SDK configurato.

```
./gradlew assembleDebug
```

## 📦 Stato attuale (1.7.0)
Novità della 1.7.0:
- ricerca nella libreria per brani, artisti, album, generi e anni
- **Il tuo mood** per settimana, mese e anno, al posto del Weekly Report
- Radio Internet per mood, con Avanti/Indietro tra le stazioni
- crossfade senza pause e normalizzazione del volume
- widget per la schermata Home
- "Aggiorna ascolti" ListenBrainz nelle Impostazioni
- gestione dei brani esclusi da Impostazioni
- messaggio corretto con libreria vuota

Dalla 1.6.0:
- tag MusicBrainz e ascolti ListenBrainz al posto di Last.fm
- barra in basso Libreria · Playlist · Stats · Profilo
- playlist create da te, backup e ripristino
- foto degli artisti nei riepiloghi

Restano tutte le funzioni delle versioni precedenti: analisi con YAMNet e DSP, mood manuale, BubbleMap, statistiche, profilo, calibrazione, playlist automatiche, Mood Radio e Smart Mix, Android Auto, Natale, cronologia, sleep timer ed equalizzatore.

## 🗺️ Roadmap
- migliorare ulteriormente playlist e raccomandazioni
- riconoscere meglio le ballate malinconiche
- aggiornare gli screenshot dello store

## 👤 Autore
**Luca Trombetta**

## 📄 Licenza
MIT
