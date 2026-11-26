# Privacy Policy — Music-Mood

Data di efficacia: 26/11/2026

Music-Mood è un'app Android progettata per analizzare la libreria musicale locale dell'utente, classificare i brani per mood, generare statistiche personali, creare un profilo musicale e produrre riepiloghi degli ascolti per settimana, mese e anno.

Questa informativa descrive quali dati possono essere trattati dall'app, per quali finalità, dove vengono conservati e quali controlli sono disponibili all'utente.

## 1. Sviluppatore
Music-Mood è sviluppata come progetto personale da Luca Trombetta.

Contatto privacy: lucatrombetta090@mail.com

## 2. Dati trattati dall'app
Music-Mood può trattare dati relativi alla libreria musicale locale presente sul dispositivo, tra cui:
- titolo del brano
- artista
- album
- durata
- genere, se disponibile
- anno, se disponibile
- percorso o cartella del file audio
- copertina locale, se disponibile
- identificativo locale del brano

Questi dati sono usati per mostrare e cercare la libreria, organizzare i brani, riprodurre musica, analizzare i contenuti audio, generare statistiche e creare i riepiloghi degli ascolti.

## 3. Libreria locale, ricerca e rianalisi
L'utente può ricaricare manualmente la libreria dalle Impostazioni.

Quando il motore di analisi viene aggiornato, l'app può proporre di rianalizzare la libreria. La rianalisi parte solo con il consenso dell'utente e avviene interamente sul dispositivo. Né la ricarica né la rianalisi cancellano i mood scelti manualmente o i tag già letti.

Music-Mood esclude automaticamente podcast, audiolibri, registrazioni, suonerie, note vocali e audio delle app di messaggistica.

L'utente può escludere cartelle o singoli brani e reinserirli in seguito. I brani esclusi non vengono mostrati, riprodotti né analizzati e le loro analisi vengono cancellate dal dispositivo. Gli elenchi delle cartelle e dei brani esclusi (per i brani: identificativo locale, titolo e artista) sono salvati solo nelle preferenze locali dell'app.

La **ricerca** nella libreria lavora solo sui dati già presenti sul dispositivo: il testo cercato non viene salvato né inviato all'esterno.

## 4. Analisi mood
L'app può salvare localmente:
- mood stimato e confidenza della classificazione
- valenza, arousal, BPM stimato, tonalità e modo
- eventuale mood modificato manualmente dall'utente
- punteggi di tutti i mood, mood secondario e motore di analisi usato
- mood dedotto dai tag MusicBrainz e stato della lettura, se l'opzione è attiva
- indicazione se il brano è natalizio, ricavata da titolo, album, genere, tag o scelta manuale

Questi dati sono usati solo per le funzionalità interne dell'app: libreria, player, "Perché questo mood?", BubbleMap, statistiche, profilo, playlist e riepiloghi degli ascolti.

## 5. Valenza, arousal e BubbleMap
La valenza rappresenta la tendenza di un brano a essere percepito come più positivo o negativo; l'arousal il livello di intensità. Queste informazioni sono usate per la BubbleMap, le statistiche, il fingerprint del profilo e le playlist automatiche.

## 6. Classificazione YAMNet e DSP locale
Music-Mood usa un motore di analisi locale basato su DSP e, se abilitato, un classificatore YAMNet/TensorFlow Lite. L'analisi audio è eseguita interamente sul dispositivo: **i file audio non vengono mai inviati all'esterno**.

## 7. Mood manuale
L'utente può modificare manualmente il mood di un brano. Il mood scelto dall'utente ha priorità sul mood calcolato. L'utente può rimuovere la correzione in qualsiasi momento.

## 8. Eventi di ascolto e riepiloghi "Il tuo mood"
Music-Mood registra localmente gli eventi di ascolto (identificativo locale del brano, mood e orario) per generare i riepiloghi **Il tuo mood** per settimana, mese e anno. I riepiloghi possono includere:
- numero di ascolti e tempo di ascolto stimato
- mood dominante e distribuzione dei mood
- brani e artisti più ascoltati
- andamento per giorni, settimane o mesi
- confronto con il periodo precedente

I riepiloghi sono calcolati sul dispositivo. Ogni lunedì l'app può mostrare una notifica con il riepilogo della settimana appena finita.

I riepiloghi settimanali salvati dalle versioni precedenti (Weekly Report) restano nel database locale ma non vengono più mostrati.

Mood Radio e Smart Mix conservano localmente l'elenco dei brani ascoltati nelle ultime 48 ore, per non riproporli subito. La cronologia "Ascoltati di recente" conserva localmente fino a 200 ascolti, compresi quelli da Android Auto. Questi elenchi contengono solo l'identificativo locale del brano e l'orario, non lasciano il dispositivo e la cronologia si può svuotare in qualsiasi momento.

## 9. Profilo musicale personale
Il profilo (archetipo, fingerprint emotivo, mood principali) è generato localmente. I brani natalizi non vengono usati per archetipo, fingerprint e mood principali.

## 10. Calibrazione del classificatore
La calibrazione usa valori medi della libreria (valenza, arousal, BPM, numero di brani analizzati) ed è eseguita sul dispositivo. L'utente può applicarla o resettarla dalle Impostazioni. Le impostazioni di calibrazione sono escluse dal backup Android.

## 11. Playlist
Le playlist automatiche sono create localmente. Le playlist create dall'utente (nome ed elenco degli identificativi locali dei brani) sono salvate solo sul dispositivo. Le playlist non vengono inviate a un backend.

## 12. Player, widget e Android Auto
Le preferenze audio (equalizzatore, crossfade, dissolvenza tra i brani, normalizzazione del volume) sono salvate solo sul dispositivo. Per la normalizzazione l'app legge il ReplayGain dai metadati del file oppure stima il volume del brano analizzandone 20 secondi sul dispositivo; il valore stimato viene salvato localmente per non ripetere il calcolo. Lo sleep timer non viene salvato.

Il **widget** mostra nella schermata Home titolo, artista, copertina e mood del brano in ascolto. Questi dati restano sul dispositivo.

Su **Android Auto** l'app mostra libreria, mood, playlist e informazioni dei brani. I dati passano dal telefono all'auto e non vengono inviati a server di Music-Mood. L'uso di Android Auto è regolato dalle condizioni e dalla privacy policy di Google.

## 13. Tag MusicBrainz (facoltativi)
Se l'opzione è attiva, Music-Mood può interrogare in background il servizio pubblico **MusicBrainz** per ciascun brano della libreria, inviando titolo del brano e nome dell'artista, per ricevere i tag della community associati.

L'app salva localmente soltanto:
- il mood dedotto dai tag
- l'indicazione se tra i tag sono presenti tag natalizi
- lo stato della lettura, usato per riprendere dai brani mancanti

I tag non vengono conservati. Non serve un account. L'utente può interrompere e riprendere la lettura da Impostazioni o dalla notifica; disattivando l'opzione, la lettura si ferma e i mood dedotti vengono cancellati.

Policy di MusicBrainz (MetaBrainz Foundation): [https://metabrainz.org/privacy](https://metabrainz.org/privacy)

## 14. Account ListenBrainz (facoltativo)
Se l'utente collega il proprio account **ListenBrainz**, l'app salva localmente il nome utente e il token dell'utente. Il token è cifrato con le API di sicurezza di Android ed escluso dal backup.

Quando l'utente preme **Aggiorna ascolti** nelle Impostazioni, Music-Mood chiede a ListenBrainz gli ascolti dell'utente degli ultimi 7 giorni (o, se non ce ne sono, gli ultimi 50). I dati ricevuti possono includere titolo, artista, album e orario di ascolto. L'app li confronta con la libreria locale, attribuisce un mood a ciascun ascolto e li salva come eventi di ascolto locali, usati nei riepiloghi "Il tuo mood".

Music-Mood non invia a ListenBrainz i propri ascolti e non chiede la password.

Policy di ListenBrainz (MetaBrainz Foundation): [https://metabrainz.org/privacy](https://metabrainz.org/privacy)

## 15. Copertine e foto degli artisti
Quando la copertina non è presente nei metadati del brano, Music-Mood può cercarla tramite:
- **Apple iTunes Search API** ([https://itunes.apple.com/search](https://itunes.apple.com/search)), fonte primaria
- **Deezer Search API** ([https://api.deezer.com](https://api.deezer.com)), fonte di riserva

Per le copertine vengono inviati solo titolo del brano e nome dell'artista. Per le **foto degli artisti** mostrate nei riepiloghi "Il tuo mood", l'app può interrogare Deezer inviando solo il nome dell'artista.

Nessun altro dato (identificativi del dispositivo o pubblicitari, mood, dati di ascolto) viene trasmesso. Le richieste avvengono tramite HTTPS e gli indirizzi delle immagini sono conservati nella cache locale. Senza connessione l'app mostra un segnaposto.

Policy: Apple [https://www.apple.com/legal/privacy/](https://www.apple.com/legal/privacy/) · Deezer [https://www.deezer.com/legal/personal-datas](https://www.deezer.com/legal/personal-datas)

## 16. Radio Internet
Quando l'utente apre la **Radio Internet**, Music-Mood chiede all'archivio pubblico **radio-browser.info** l'elenco delle stazioni associate al mood scelto. Quando l'utente avvia una stazione, l'app comunica a radio-browser.info l'identificativo della stazione, come previsto dal servizio per contare gli ascolti.

L'audio della stazione e il suo logo vengono scaricati direttamente dai server dell'emittente. Come per qualsiasi ascolto in streaming, l'emittente riceve l'indirizzo IP del dispositivo.

Le stazioni non vengono registrate nella cronologia né negli eventi di ascolto. Il trattamento dei dati da parte di radio-browser.info e delle emittenti è regolato dalle rispettive policy.

## 17. Backup, ripristino ed export
Su richiesta dell'utente, Music-Mood può creare un file di backup con analisi, mood scelti dall'utente e playlist, salvato nella posizione scelta dall'utente. Il backup non contiene token o credenziali. L'utente può ripristinare un backup o esportare le analisi in un file CSV. Queste operazioni avvengono solo dopo un'azione esplicita dell'utente.

## 18. Lingua e aspetto
L'app salva localmente la lingua scelta (italiano, inglese o spagnolo) e le preferenze sull'aspetto natalizio (tema, neve). In base a queste preferenze l'app può cambiare la propria icona; il cambio avviene sul dispositivo.

## 19. Finalità del trattamento
I dati sono trattati per:
- mostrare, cercare e organizzare la libreria musicale locale
- riprodurre musica, anche dal widget e su Android Auto
- classificare i brani per mood e spiegare il risultato
- permettere correzioni manuali dei mood
- calcolare valenza, arousal, BPM e tonalità e generare la BubbleMap
- calibrare il classificatore
- generare statistiche, profilo musicale e riepiloghi "Il tuo mood"
- creare playlist automatiche e playlist dell'utente
- proporre ascolti continui (Mood Radio e Smart Mix) e la Radio Internet
- usare facoltativamente i tag MusicBrainz e gli ascolti ListenBrainz
- recuperare copertine e foto degli artisti
- applicare equalizzatore, crossfade, dissolvenza, normalizzazione del volume e sleep timer
- consentire backup, ripristino, export e condivisione manuale

## 20. Conservazione dei dati
I dati sono conservati sul dispositivo dell'utente fino a quando l'utente li cancella con le funzioni dell'app, elimina i dati dell'app o la disinstalla. Possono essere conservati localmente:
- analisi mood, mood manuali e indicazione dei brani natalizi
- eventi di ascolto, compresi quelli importati da ListenBrainz
- report settimanali delle versioni precedenti
- cronologia (fino a 200 ascolti) e ascolti delle ultime 48 ore
- playlist dell'utente
- elenchi di cartelle e brani esclusi
- dati di calibrazione e del profilo
- nome utente e token ListenBrainz (cifrato)
- mood dedotti dai tag MusicBrainz e stato della lettura
- cache delle copertine, delle foto degli artisti e delle stazioni radio
- guadagni stimati per la normalizzazione del volume
- preferenze (lingua, aspetto, audio)

## 21. Condivisione dei dati
Music-Mood non vende i dati personali e non usa un backend proprietario. Le richieste verso servizi esterni sono solo quelle descritte nelle sezioni 13–16. Il trattamento da parte di questi servizi è regolato dalle loro policy.

## 22. Sicurezza
Music-Mood adotta un approccio di minimizzazione dei dati. Le funzioni principali sono eseguite sul dispositivo. Le richieste ai servizi esterni avvengono tramite HTTPS; i flussi audio delle stazioni radio usano il collegamento offerto dall'emittente. Il token ListenBrainz è cifrato ed escluso dal backup Android.

## 23. Permessi Android
Music-Mood può chiedere i permessi per accedere ai file audio e per mostrare notifiche. I permessi sono usati per leggere, mostrare, riprodurre e analizzare i brani e per mostrare l'avanzamento delle analisi e il riepilogo settimanale. L'utente può revocarli dalle impostazioni Android.

## 24. Condivisione manuale
L'utente può condividere manualmente un'immagine del profilo o di un riepilogo "Il tuo mood". La condivisione avviene solo dopo un'azione esplicita dell'utente.

## 25. Minori
Music-Mood non è progettata specificamente per bambini e non intende raccogliere consapevolmente dati personali di minori.

## 26. Controllo dell'utente
L'utente può:
- revocare i permessi Android, cancellare i dati dell'app o disinstallarla
- escludere e reinserire cartelle e singoli brani
- disattivare i tag MusicBrainz o interromperne la lettura
- non collegare ListenBrainz, oppure rimuovere account e dati salvati
- svuotare la cronologia
- rianalizzare la libreria e resettare la calibrazione
- disattivare equalizzatore, crossfade, dissolvenza e normalizzazione
- non usare la Radio Internet
- disattivare tema natalizio, icona e neve
- lavorare offline per evitare il recupero di copertine e foto degli artisti

## 27. Privacy Policy online
La Privacy Policy è disponibile online: [Privacy Policy online](https://lucatrombetta090-sys.github.io/Music-Mood/PRIVACY_POLICY). Una copia è visibile anche nella schermata Info app.

## 28. Modifiche a questa informativa
In caso di modifiche rilevanti, la data di efficacia sarà aggiornata.

**Versione 1.0.1:** rimossa l'analisi dei testi dei brani; l'app non contatta più LRCLIB.

**Versione 1.2.0:** mood Natale, Mood Radio e Smart Mix con memoria locale delle ultime 48 ore, Android Auto, tema e icona natalizi, esclusione di podcast e audiolibri e scelta delle cartelle.

**Versione 1.5.0:** esclusione di singoli brani, cronologia, sleep timer, equalizzatore e dissolvenza.

**Versione 1.6.0:** Last.fm sostituito da MusicBrainz (tag, senza account) e ListenBrainz (importazione facoltativa degli ascolti); playlist dell'utente; backup e ripristino; foto degli artisti da Deezer.

**Versione 1.7.0:** riepiloghi "Il tuo mood" per settimana, mese e anno al posto del Weekly Report; ricerca locale nella libreria; Radio Internet tramite radio-browser.info; crossfade e normalizzazione del volume; widget della schermata Home; aggiornamento degli ascolti ListenBrainz dalle Impostazioni.

## 29. Contatti
Per domande su questa Privacy Policy o sul trattamento dei dati: lucatrombetta090@mail.com
