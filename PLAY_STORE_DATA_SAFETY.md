# Music-Mood — Bozza Google Play Data Safety

Data aggiornamento: 26 novembre 2026
Privacy Policy ufficiale: [Music-Mood Privacy Policy](https://lucatrombetta090-sys.github.io/Music-Mood/PRIVACY_POLICY)

Questo documento è una bozza operativa per compilare la sezione **Data Safety** di Google Play Console.
Non è consulenza legale. Le dichiarazioni finali devono essere verificate rispetto alla build effettivamente pubblicata, alle librerie incluse, agli SDK attivi e alle funzionalità abilitate.

> **Novità di questa revisione:** 10 mood (incluso Natale), supporto lingua spagnola, nuova regola copertine (prima quella del file, ricerca online solo se manca), Android Auto, Mood Radio e Smart Mix, playlist manuali e intelligenti, riepilogo "Il tuo mood" (settimana/mese/anno), **Radio Internet** (nuovo servizio esterno, vedi §7-ter), correzione dei link alla Privacy Policy.

## 1. Panoramica app

Music-Mood è un'app Android che analizza la libreria musicale locale dell'utente, classifica i brani per mood e genera statistiche personali, BubbleMap, profilo musicale e riepiloghi di ascolto.
L'app funziona principalmente in locale sul dispositivo.

Funzionalità principali:
- lettura della libreria audio locale
- ricarica manuale della libreria da Impostazioni
- player musicale, mini-player e controlli dalla schermata di blocco/notifica
- Android Auto
- analisi mood dei brani in 10 mood: Energico, Positivo, Aggressivo, Malinconico, Romantico, Rilassato, Nostalgico, Concentrazione, Festivo, Natale
- classificazione YAMNet / TensorFlow Lite eseguita sul dispositivo
- analisi DSP locale
- metriche valenza, arousal, BPM e tonalità
- BubbleMap valenza/arousal
- statistiche aggregate
- profilo musicale personale (archetipo e impronta emotiva)
- riepilogo "Il tuo mood" per settimana, mese e anno
- calibrazione e reset calibrazione
- Mood Radio e Smart Mix
- playlist automatiche, playlist manuali e playlist intelligenti
- Radio Internet (stazioni scelte per mood)
- integrazione opzionale Last.fm
- recupero copertine album da iTunes/Deezer, solo per i brani senza copertina nel file
- export CSV
- condivisione manuale di immagini profilo/report
- tema natalizio stagionale (disattivabile)
- supporto lingua Italiano/Inglese/Spagnolo

## 2. Privacy Policy URL

Da inserire in Google Play Console (stesso indirizzo in tutto il documento):
[Music-Mood Privacy Policy](https://lucatrombetta090-sys.github.io/Music-Mood/PRIVACY_POLICY)

## 3. Raccolta dati: impostazione generale

Risposta consigliata prudenziale:

**L'app raccoglie o condivide alcuni tipi di dati? Sì**, per tre categorie di funzionalità distinte:
- integrazione Last.fm, se inclusa nella build pubblicata: l'app può inviare username, API key e parametri necessari all'API Last.fm quando l'utente preme manualmente **Aggiorna Last.fm**
- recupero copertine album: per i brani **senza copertina incorporata nel file**, l'app invia titolo e artista ad Apple iTunes Search API e, come fallback, a Deezer Search API
- Radio Internet: quando l'utente avvia una stazione, il dispositivo si collega al servizio che fornisce l'elenco stazioni e al server di streaming della stazione (vedi §7-ter)

**No**, per i dati che restano esclusivamente locali sul dispositivo e non vengono inviati a server dello sviluppatore o a terze parti.

Nota importante: Google Play richiede che il Data Safety form rifletta in modo accurato raccolta, condivisione e gestione dei dati dell'app, inclusi eventuali SDK o terze parti usate dall'app.

## 4. Dati locali trattati ma non inviati a backend proprietario

Questi dati possono essere usati localmente dall'app:
- titolo brano, artista, album, durata
- genere e anno, se disponibili
- cartella o percorso locale
- copertina incorporata nel file o locale
- identificativo locale del brano
- mood stimato e confidenza
- BPM, valenza, arousal, tonalità, modo maggiore/minore
- mood manuale impostato dall'utente
- eventi di ascolto locali
- riepiloghi settimanali, mensili e annuali
- profilo musicale personale e impronta emotiva
- playlist manuali e regole delle playlist intelligenti
- stazioni radio scelte o recenti, se salvate dall'app
- dati di calibrazione
- preferenze utente (incluse quelle del tema natalizio)
- lingua scelta dall'utente

Questi dati sono conservati localmente nel dispositivo e sono usati per funzionalità dell'app.

## 5. Ricarica libreria

L'app include un pulsante **Ricarica libreria** nelle Impostazioni.
La funzione esegue una nuova lettura della libreria audio locale tramite MediaStore per rilevare nuovi brani aggiunti dopo l'installazione.

La funzione non ha lo scopo di cancellare analisi mood, mood manuali, cache Last.fm, playlist, riepiloghi o dati di calibrazione.

Data Safety: nessuna nuova categoria di dati rispetto all'accesso alla libreria audio locale.

## 6. Analisi mood, YAMNet, DSP, valenza e arousal

L'app analizza localmente i brani per stimare mood, confidenza, valenza, arousal, BPM, tonalità e modo maggiore/minore.

L'app usa:
- motore DSP locale
- classificatore YAMNet/TensorFlow Lite sul dispositivo
- calibrazione personalizzata
- mood manuale impostato dall'utente

I file audio non vengono caricati su alcun server.

Data Safety: non dichiarare upload di audio.

## 6-bis. Android Auto, Mood Radio, Smart Mix, playlist e riepiloghi

- **Android Auto:** l'app espone libreria, mood, Radio, Smart Mix e playlist all'auto collegata tramite le API multimediali di Android. Non viene inviato nulla allo sviluppatore o a terze parti.
- **Mood Radio e Smart Mix:** code di riproduzione generate sul dispositivo a partire dai brani locali.
- **Playlist manuali e intelligenti:** salvate localmente.
- **Riepilogo "Il tuo mood":** calcolato dagli eventi di ascolto locali.

Data Safety: nessuna raccolta o condivisione aggiuntiva.

## 7. Integrazione opzionale Last.fm

L'integrazione Last.fm è opzionale.

Se l'utente configura Last.fm, l'app può salvare localmente:
- username Last.fm
- API key Last.fm (cifrata tramite Android EncryptedSharedPreferences)
- riepilogo locale Last.fm e relativa cache

Quando l'utente preme **Aggiorna Last.fm**, l'app può chiamare l'API Last.fm.

Dati Last.fm recuperati o trattati dall'app: titolo, artista, album, timestamp di ascolto, URL Last.fm del brano, immagine, stato now playing e tag musicali, se disponibili.

Dati potenzialmente inviati a Last.fm:
- username Last.fm
- API key Last.fm
- parametri necessari alla richiesta API

Data Safety: dichiarare prudenzialmente la condivisione verso Last.fm finché l'integrazione è inclusa nella build pubblicata.

## 7-bis. Recupero copertine album da Apple iTunes e Deezer

Regola attuale: **la copertina incorporata nel file ha sempre la precedenza.** La ricerca online parte solo per i brani che non hanno una copertina nel file.

Servizi contattati:
- **Apple iTunes Search API** ([https://itunes.apple.com/search](https://itunes.apple.com/search)), fonte primaria
- **Deezer Search API** ([https://api.deezer.com/search/track](https://api.deezer.com/search/track)), fonte di fallback

Dati inviati:
- titolo del brano
- nome dell'artista

Dati **non** inviati: API key personali, identificativi dispositivo o pubblicitari, mood, valenza, arousal, BPM, tonalità, dati di ascolto, credenziali Last.fm, lingua e preferenze dell'utente.

Dati ricevuti: URL dell'immagine di copertina (altri metadati eventualmente restituiti vengono ignorati).

Persistenza locale:
- l'URL della copertina viene conservato in una cache locale per evitare richieste ripetute
- la cache registra anche i brani che hanno già la copertina nel file, così non vengono cercati online
- la cache può essere cancellata svuotando i dati dell'app

Trasporto: HTTPS.

Iniziativa della chiamata: automatica, quando serve la copertina di un brano che non ne ha una nel file; non avviene senza connessione.

Data Safety: dichiarare prudenzialmente la condivisione verso Apple iTunes e Deezer.

## 7-ter. Radio Internet

L'app permette di ascoltare stazioni radio online scelte per mood.

Quando l'utente apre la sezione o avvia una stazione:
- l'app scarica l'elenco delle stazioni dal servizio di directory usato dall'app **[da verificare: nome del servizio ed endpoint]**
- il player si collega direttamente al server di streaming della stazione scelta

Dati inviati:
- parametri della ricerca (per esempio mood o genere della stazione)
- l'indirizzo IP del dispositivo e i dati tecnici standard di una richiesta HTTP, visibili al servizio di directory e al server della stazione come per qualsiasi connessione internet

Dati **non** inviati: brani o file audio dell'utente, mood della libreria, dati di ascolto locali, credenziali Last.fm, identificativi pubblicitari.

Iniziativa della chiamata: solo su azione dell'utente.

Data Safety: la sola connessione a un server di streaming, senza invio di dati utente, in genere non costituisce raccolta. Se però il servizio di directory riceve parametri legati alle scelte dell'utente, dichiarare prudenzialmente **App activity → Other actions** come condivisa, per App functionality. Verificare anche che il servizio usato non richieda un identificativo dell'app o del dispositivo.

## 8. Data types — bozza Play Console

### Personal info
Possibile dichiarazione prudenziale:
- **User IDs**
  - Motivo: username Last.fm, se configurato dall'utente
  - Purpose: App functionality; Personalization
  - Optional: Sì
  - Shared: Sì, verso Last.fm quando l'utente usa Aggiorna Last.fm
  - Encrypted in transit: Sì (HTTPS)
- L'app non vende questi dati e non usa un backend proprietario.

### App activity
Possibile dichiarazione prudenziale:
- **Other actions**, se Play Console richiede di dichiarare eventi di ascolto, riepiloghi o scelte della Radio Internet.
  - Purpose: App functionality; Personalization
  - Optional: Last.fm e Radio Internet sì
  - Shared: eventi locali no; Last.fm sì, prudenzialmente; Radio Internet solo se valgono le condizioni del §7-ter

### Audio
- Non dichiarare come collected/uploaded: i file audio restano sul dispositivo.
- L'app trasmette a iTunes e Deezer solo metadati testuali (titolo e artista), non contenuto audio.
- La Radio Internet riceve audio in streaming, ma non invia audio dell'utente.

### Music files and info
Possibile dichiarazione prudenziale:
- **Sì**, se Play Console distingue i metadati musicali come categoria separata
  - Motivo: titolo e artista inviati a iTunes e Deezer per le copertine mancanti
  - Purpose: App functionality
  - Optional: No (attivo di default, solo per brani senza copertina nel file)
  - Shared: Sì, verso Apple iTunes Search API e Deezer Search API
  - Encrypted in transit: Sì (HTTPS)

### Photos and videos
- Non dichiarare: l'app non accede alla galleria foto/video. Le copertine sono metadati musicali.

### Device or other IDs
- Non dichiarare, se la build non include SDK analytics/ads/crash reporting.
- Da verificare: Firebase Analytics, Crashlytics, AdMob, altri SDK che leggono Android ID o advertising ID, e il servizio della Radio Internet.

### Location, Contacts, Financial info, Health and fitness, Messages
- No: l'app non accede a questi dati.

### Files and docs
- L'app accede ai file audio tramite permessi media/audio: usare la voce specifica audio/media.
- Non dichiarare documenti generici.

## 9. Security practices

### Is all user data collected by your app encrypted in transit?
- Sì: le chiamate a Last.fm, iTunes, Deezer e al servizio di directory radio avvengono tramite HTTPS.
- **Da verificare:** alcune stazioni radio trasmettono ancora in HTTP. Lo stream audio non contiene dati utente, ma se l'app consente stream HTTP (cleartext) la risposta va valutata con attenzione.

### Do you provide a way for users to request that their data is deleted?
- Sì. Funzioni disponibili:
  - rimozione configurazione e cache Last.fm
  - reset calibrazione
  - eliminazione playlist manuali e intelligenti
  - cancellazione dati app dalle impostazioni Android (include cache copertine, riepiloghi ed eventi di ascolto)
  - disinstallazione app

### Are user credentials encrypted at rest?
- Sì. L'API key Last.fm è conservata in EncryptedSharedPreferences tramite Android Keystore (AES256-GCM).

## 10. Data sharing

Music-Mood non vende dati utente.

L'app trasferisce dati a servizi esterni nei seguenti casi:
- **Last.fm** — solo quando l'utente configura Last.fm e preme **Aggiorna Last.fm**.
  - Inviati: username, API key, parametri della richiesta
  - Ricevuti: ascolti recenti, metadati, immagini, tag musicali
- **Apple iTunes Search API** — automaticamente, solo per i brani senza copertina nel file.
  - Inviati: titolo, artista
  - Ricevuti: URL della copertina
- **Deezer Search API** — come fallback quando iTunes non trova risultati.
  - Inviati: titolo, artista
  - Ricevuti: URL della copertina
- **Radio Internet** — solo su azione dell'utente.
  - Inviati: parametri di ricerca delle stazioni
  - Ricevuti: elenco stazioni e stream audio

## 11. Retention and deletion

Dati conservati localmente:
- analisi mood e mood manuali
- eventi di ascolto e riepiloghi
- playlist manuali e intelligenti
- preferenze e lingua selezionata
- configurazione e cache Last.fm
- cache copertine
- dati di calibrazione
- dati aggregati del profilo musicale

Durata: fino a cancellazione dati app, disinstallazione o rimozione manuale.

## 12. Checklist prima della pubblicazione

- [ ] Privacy Policy online accessibile in IT, EN ed ES
- [ ] Privacy Policy linkata dentro l'app
- [ ] Data Safety coerente con la build pubblicata
- [ ] Nessun SDK Ads, Analytics o che legge identificativi dispositivo
- [ ] Last.fm opzionale e manuale, API key cifrata
- [ ] iTunes/Deezer dichiarati come destinatari, solo per copertine mancanti
- [ ] Radio Internet: nome del servizio di directory, endpoint e HTTPS verificati
- [ ] File audio non caricati su server
- [ ] Analisi mood e YAMNet/TFLite eseguiti sul dispositivo
- [ ] Permessi Android coerenti con le funzionalità audio
- [ ] Email di contatto privacy compilata nella policy
- [ ] Privacy Policy italiana, inglese e spagnola coerenti
- [ ] README/CHANGELOG aggiornati

## 13. Risposte sintetiche consigliate

| Domanda | Risposta |
|---|---|
| Privacy Policy | [Music-Mood Privacy Policy](https://lucatrombetta090-sys.github.io/Music-Mood/PRIVACY_POLICY) |
| Ads | No |
| Data collected | Sì, prudentemente: username/API key Last.fm (opzionale); titolo e artista per le copertine mancanti; eventuali parametri della Radio Internet |
| Data shared | Sì, prudentemente: Last.fm, Apple iTunes, Deezer, servizio di directory della Radio Internet |
| Encrypted in transit | Sì, HTTPS per tutte le chiamate dati |
| User deletion | Sì, tramite funzioni in app e cancellazione dati app |
| Purpose | App functionality; Personalization |
| Optional data | Last.fm e Radio Internet |
| Required data | Accesso alla libreria audio locale |
