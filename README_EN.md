# 🎵 Music-Mood

**Music-Mood** is an Android app that analyzes your local music library and turns each song into a small emotional map: mood, BPM, key, valence, arousal, personal music profile, BubbleMap and the **Your mood** summary by week, month and year.

The goal is simple: **listen to your music in a smarter, more personal and more visual way**.

## ✨ Why install it
Music-Mood is not just a music player. It's an app to discover **how your library sounds emotionally**.

With Music-Mood you can:
- 🎧 explore your local songs and **search** them by song, artist, album, genre and year
- 🧠 classify songs into 10 music moods, including 🎄 Christmas, with a secondary mood when a song has two
- ℹ️ understand **why** a song has that mood
- 🤖 use YAMNet as an advanced classifier
- 📍 see your songs on the valence/arousal BubbleMap
- 📊 generate aggregate statistics and export them to CSV
- 🧬 build your personal music profile
- 🎉 review your listening with **Your mood**: week, month and year
- 🖼️ share images of your profile and summaries
- 🌍 use the app in Italian, English or Spanish
- 📻 enjoy endless music with **Mood Radio** and **Smart Mix**
- 📡 listen to **Internet Radio** picked by mood
- 🎚️ use equalizer, **crossfade**, fade, **volume normalization** and sleep timer
- 🧩 control your music from the Home screen **widget**
- 🚗 use the app on **Android Auto**
- 🎶 create your own playlists
- 💾 back up and restore analyses and playlists

## 🧠 The heart of the app: mood, valence and arousal
Music-Mood reads each song with a two-dimensional emotional model based on **valence** and **arousal**.

### 💜 Valence
**Valence** indicates how positive, pleasant and bright, or negative, dark and melancholic a song tends to feel.

```
negative  ─────────────── positive
```

### ⚡ Arousal
**Arousal** is the level of activation: how calm and soft or energetic and intense a song is.

```
calm  ─────────────── intense
```

### 🫧 BubbleMap
The **BubbleMap** uses these two axes to place songs in a continuous emotional space:

```
                    High arousal
                         ↑
       intense/dark      │   positive/intense
                         │
Negative valence  ───────┼───────  Positive valence
                         │
          sad/calm       │   positive/calm
                         ↓
                    Low arousal
```

Intuitive examples:
- 😔 a melancholic song tends to have **negative valence** and **low arousal**
- 🔥 an aggressive song tends to have **negative valence** and **high arousal**
- ☀️ a positive song tends to have **positive valence**
- 🌿 a relaxed song tends to have **low arousal**

This approach is inspired by the circumplex model of affect. Further reading: [Circumplex Model of Affect: Valence and Arousal Explained](https://psychologyfanatic.com/circumplex-model-of-arousal-and-valence/).

## 🤖 Advanced classification with YAMNet
Music-Mood uses a hybrid approach:
- **YAMNet** for advanced audio classification
- **local DSP** for BPM, key, valence, arousal and fallback
- **music rules** for tricky cases: dance tracks don't end up in calm moods and slow ballads aren't read as energetic
- **MusicBrainz tags** as an optional second opinion
- **personal calibration** to adapt the model to your library
- **manual mood** to correct the result when you want to decide

YAMNet is a pre-trained neural network that recognizes 521 audio classes from the AudioSet corpus. See: [Sound classification with YAMNet - TensorFlow Hub](https://www.tensorflow.org/hub/tutorials/yamnet) and [YAMNet README - TensorFlow Models](https://github.com/tensorflow/models/tree/master/research/audioset/yamnet).

In Music-Mood, YAMNet is one part of the classification engine, not the only source of truth.

## 🎭 The 10 supported moods

| Mood | Meaning |
|---|---|
| ⚡ Energetic | high activation, drive, movement |
| ☀️ Positive | bright, pleasant, good vibes |
| 🔥 Aggressive | intense, strong, powerful |
| 🌧️ Melancholic | dark, delicate, introspective |
| 🕯️ Romantic | warm, intimate, emotional |
| 🌿 Relaxed | calm, soft, soothing |
| 📼 Nostalgic | memories, nuances |
| 🎯 Focus | concentration, balance, order |
| 🎉 Party | fun, enthusiasm, lightness |
| 🎄 Christmas | Christmas songs, recognized from title, album, genre and MusicBrainz tags; they stay in Christmas all year round |

## 📱 Main features

### 🎧 Local music library
- sections for songs, artists, albums, genres, years and folders
- **search** (magnifier above "Analyze all") for songs, artists, albums, genres and years, ignoring capitals and accents
- sort by title, BPM, valence and arousal, with a side fast-scroll index
- podcasts, audiobooks, recordings, ringtones and voice notes excluded automatically
- choose which folders to include and exclude single songs, also manageable from Settings → Data
- clear message when the phone has no songs
- history of recent plays grouped by day

### ▶️ Player, mini player and widget
- full-screen player and always-visible mini player
- tap the notification to return to the song playing
- automatic pause when other audio starts and when you unplug headphones
- **sleep timer**: 15, 30, 45, 60 minutes or end of song
- **equalizer**: off, automatic by mood or phone presets
- **crossfade** of 3, 6 or 9 seconds: songs overlap with no gap
- **fade between songs**: 2, 4 or 6 seconds
- **volume normalization** with ReplayGain or on-device estimate
- Home screen **widget** with cover, mood, controls, Radio and Smart Mix
- gapless on supported formats

### 📡 Internet Radio
- stations picked by mood from the public radio-browser.info directory
- Next/Previous to move between stations, also from notification, widget, Bluetooth and Android Auto

### 🧠 Mood analysis
- automatic mood classification, with a secondary mood when a song has two close ones
- valence, arousal, estimated BPM, key and mode
- YAMNet support and DSP fallback
- **"Why this mood?"**: the top 3 moods in percent, the audio factors that weighed most, the BubbleMap position and the effect of MusicBrainz tags

### 🏷️ Manual mood
**The mood you choose always wins**: statistics, profile, BubbleMap and playlists use it right away. Removing the correction brings back the calculated mood.

### 🔄 Library re-analysis
When the analysis engine improves, the app offers to re-analyze the library, now or later from Settings. Re-analysis only redoes the audio part: **your chosen moods and tags already read are kept**.

### 📊 Stats and 🫧 BubbleMap
- mood breakdown, average BPM, average valence and arousal, most frequent key, top artists
- CSV export
- BubbleMap: tap the bubbles to see title, artist and mood

### 🧬 Personal music profile
- dominant music archetype
- emotional fingerprint radar
- profile image sharing

### 🎉 Your mood: week, month and year
- one screen with **Week · Month · Year** views and arrows for previous periods
- dominant mood, mood breakdown, plays, estimated listening time, distinct songs and average BPM
- chart by days, weeks or months, with the busiest and the most energetic period
- comparison with the previous period
- top songs and artists, with cover and artist photo
- shareable image for each period
- Monday notification with the summary of the week that just ended
- replaces the Weekly Report of previous versions

### 🎶 Playlists
- mood-safe automatic playlists: each preset uses allowed moods, blocked moods and filters on arousal, BPM and valence
- **For you now**
- playlists you create

### 🌐 MusicBrainz and ListenBrainz (optional)
- **MusicBrainz tags** as a second opinion on mood, no account needed, with Stop/Resume
- **ListenBrainz account** to import your plays with **Refresh plays** in Settings; they count towards the moods in "Your mood"

### 💾 Backup and restore
- back up analyses, your chosen moods and playlists to a file
- restore and CSV export from Settings

### 🌍 Languages
🇮🇹 Italiano · 🇬🇧 English · 🇪🇸 Español

On first launch the app shows the language choice **before asking for permissions**. The default is Italian.

## 🎯 Personal calibration
Calibration uses the already analyzed library to adapt the classifier to your average profile.
- 0.0 = no calibration
- 0.5 = balanced calibration
- 1.0 = maximum adaptation

**Resetting calibration** brings every song back to its original analysis mood. Your chosen moods are not changed.

## 📻 Mood Radio and ♾️ Smart Mix
- **Mood Radio**: endless queue in one mood, with consistent BPM and now and then a song from a nearby mood
- **Smart Mix**: starts from a song and slowly moves between nearby moods; if you skip a song within 30 seconds the mix changes direction
- no songs played in the last 48 hours and no same artist several times in a row

## 🚗 Android Auto
- **Moods**: all moods, with the Radio as the first item of each
- **Playlists**
- **More**: Smart Mix, Shuffle mix, Albums, Artists, Genres and Folders

## 🎄 Christmas
- Christmas mood all year round, excluded from profile, archetype and radar
- from 15/11 to 6/1: Christmas chip first, Christmas theme, snow in the Library and icon with a Santa hat
- theme and icon configurable in Settings → Christmas; snow can be turned off separately

## 📖 Guide
The guide is available in the app (⚙️ Settings → Guide, or the ❓ icon in the Library) and online: [Music-Mood Guide](https://lucatrombetta090-sys.github.io/Music-Mood/GUIDE).

## 🔐 Privacy and local data
Audio analysis runs on the device and there is no proprietary backend. The external services contacted are:
- **MusicBrainz**, for song tags, if the option is on
- **ListenBrainz**, only if you connect your account
- **Apple iTunes** and **Deezer**, for missing covers and artist photos
- **radio-browser.info** and the chosen broadcasters, only when you use Internet Radio

Privacy Policy: [Music-Mood Privacy Policy](https://lucatrombetta090-sys.github.io/Music-Mood/PRIVACY_POLICY).

## 🛠️ Tech stack
Kotlin · Android · Media3 · Room · WorkManager · Material Components · AppCompat (per-app language) · Chaquopy · Python · NumPy / Mutagen · YAMNet / TensorFlow Lite / MediaPipe Tasks Audio

## 🚀 Build
Recommended: recent Android Studio, JDK 17, configured Android SDK.

```
./gradlew assembleDebug
```

## 📦 Current status (1.7.0)
New in 1.7.0:
- library search for songs, artists, albums, genres and years
- **Your mood** by week, month and year, replacing the Weekly Report
- Internet Radio by mood, with Next/Previous between stations
- gap-free crossfade and volume normalization
- Home screen widget
- ListenBrainz "Refresh plays" in Settings
- excluded songs management from Settings
- correct message with an empty library

Since 1.6.0:
- MusicBrainz tags and ListenBrainz plays instead of Last.fm
- bottom bar Library · Playlists · Stats · Profile
- your own playlists, backup and restore
- artist photos in summaries

All features of previous versions are still there: YAMNet and DSP analysis, manual mood, BubbleMap, statistics, profile, calibration, automatic playlists, Mood Radio and Smart Mix, Android Auto, Christmas, history, sleep timer and equalizer.

## 🗺️ Roadmap
- further improve playlists and recommendations
- better recognition of melancholic ballads
- update store screenshots

## 👤 Author
**Luca Trombetta**

## 📄 License
MIT
