# Music-Mood — Google Play Data Safety Draft

Last updated: November 26, 2026
Official Privacy Policy: [Music-Mood Privacy Policy](https://lucatrombetta090-sys.github.io/Music-Mood/PRIVACY_POLICY_EN)

This document is an operational draft for completing the **Data Safety** section in Google Play Console.
This is not legal advice. Final declarations must be verified against the actually published build, included libraries, active SDKs and enabled features.

> **What's new in this revision:** 10 moods (including Christmas), Spanish language support, new artwork rule (embedded artwork first, online search only when missing), Android Auto, Mood Radio and Smart Mix, manual and smart playlists, "Your mood" recap (week/month/year), **Internet Radio** (new external service, see §7-ter), Privacy Policy links fixed.

## 1. App overview

Music-Mood is an Android app that analyzes the user's local music library, classifies songs by mood and generates personal statistics, BubbleMap, music profile and listening recaps.
The app works mainly locally on the device.

Main features:
- local audio library access
- manual library refresh from Settings
- music player, mini-player and lock screen/notification controls
- Android Auto
- song mood analysis into 10 moods: Energetic, Positive, Aggressive, Melancholic, Romantic, Relaxed, Nostalgic, Focus, Party, Christmas
- on-device YAMNet / TensorFlow Lite classification
- local DSP analysis
- valence, arousal, BPM and key metrics
- valence/arousal BubbleMap
- aggregate statistics
- personal music profile (archetype and emotional fingerprint)
- "Your mood" recap by week, month and year
- calibration and reset calibration
- Mood Radio and Smart Mix
- automatic, manual and smart playlists
- Internet Radio (stations chosen by mood)
- optional Last.fm integration
- album artwork retrieval from iTunes/Deezer, only for songs without embedded artwork
- CSV export
- manual sharing of profile/report images
- seasonal Christmas theme (can be turned off)
- Italian/English/Spanish language support

## 2. Privacy Policy URL

To be entered in Google Play Console (same address throughout this document):
[Music-Mood Privacy Policy](https://lucatrombetta090-sys.github.io/Music-Mood/PRIVACY_POLICY_EN)

## 3. Data collection: general setting

Recommended cautious answer:

**Does the app collect or share any required user data types? Yes**, for three distinct feature categories:
- Last.fm integration, if included in the published build: the app may send username, API key and required request parameters to the Last.fm API when the user manually presses **Refresh Last.fm**
- album artwork retrieval: for songs **without artwork embedded in the file**, the app sends song title and artist to the Apple iTunes Search API and, as a fallback, to the Deezer Search API
- Internet Radio: when the user starts a station, the device connects to the station directory service and to the station's streaming server (see §7-ter)

**No**, for data that remains exclusively local on the device and is not sent to the developer's server or third parties.

Important note: Google Play requires the Data Safety form to accurately reflect the app's data collection, sharing and handling practices, including any third-party SDKs or services used by the app.

## 4. Local data processed but not sent to a proprietary backend

The following data may be used locally by the app:
- song title, artist, album, duration
- genre and year, if available
- local folder or path
- embedded or local artwork
- local song identifier
- estimated mood and confidence
- BPM, valence, arousal, key, major/minor mode
- manual mood selected by the user
- local listening events
- weekly, monthly and yearly recaps
- personal music profile and emotional fingerprint
- manual playlists and smart playlist rules
- chosen or recent radio stations, if saved by the app
- calibration data
- user preferences (including Christmas theme settings)
- selected app language

This data is stored locally on the device and is used for app functionality.

## 5. Library refresh

The app includes a **Refresh library** button in Settings.
This feature performs a new scan of the local audio library through MediaStore to detect songs added after installation.

It is not intended to delete mood analysis, manual moods, Last.fm cache, playlists, recaps or calibration data.

Data Safety: no new data category compared with local audio library access.

## 6. Mood analysis, YAMNet, DSP, valence and arousal

The app locally analyzes songs to estimate mood, confidence, valence, arousal, BPM, key and major/minor mode.

The app uses:
- local DSP engine
- on-device YAMNet/TensorFlow Lite classifier
- personalized calibration
- manual mood selected by the user

Audio files are not uploaded to any server.

Data Safety: do not declare audio upload.

## 6-bis. Android Auto, Mood Radio, Smart Mix, playlists and recaps

- **Android Auto:** the app exposes library, moods, Radio, Smart Mix and playlists to the connected car through Android media APIs. Nothing is sent to the developer or third parties.
- **Mood Radio and Smart Mix:** playback queues generated on the device from local songs.
- **Manual and smart playlists:** stored locally.
- **"Your mood" recap:** calculated from local listening events.

Data Safety: no additional collection or sharing.

## 7. Optional Last.fm integration

Last.fm integration is optional.

If the user configures Last.fm, the app may locally store:
- Last.fm username
- Last.fm API key (encrypted through Android EncryptedSharedPreferences)
- local Last.fm summary and its cache

When the user presses **Refresh Last.fm**, the app may call the Last.fm API.

Last.fm data retrieved or processed by the app: track title, artist, album, listening timestamp, Last.fm track URL, image, now playing status and music tags, if available.

Data potentially sent to Last.fm:
- Last.fm username
- Last.fm API key
- request parameters required by the API

Data Safety: cautiously declare sharing with Last.fm as long as the integration is included in the published build.

## 7-bis. Album artwork retrieval from Apple iTunes and Deezer

Current rule: **artwork embedded in the file always takes priority.** Online search starts only for songs that have no artwork in the file.

Services contacted:
- **Apple iTunes Search API** ([https://itunes.apple.com/search](https://itunes.apple.com/search)), primary source
- **Deezer Search API** ([https://api.deezer.com/search/track](https://api.deezer.com/search/track)), fallback source

Data sent:
- song title
- artist name

Data **not** sent: personal API keys, device or advertising identifiers, mood, valence, arousal, BPM, key, listening data, Last.fm credentials, user language and preferences.

Data received: album artwork image URL (any other returned metadata is ignored).

Local persistence:
- the artwork URL is stored in a local cache to avoid repeated requests
- the cache also records songs that already have embedded artwork, so they are not searched online
- the cache can be cleared by clearing app data

Transport: HTTPS.

Call initiation: automatic, when artwork is needed for a song without embedded artwork; does not happen offline.

Data Safety: cautiously declare sharing with Apple iTunes and Deezer.

## 7-ter. Internet Radio

The app lets users listen to online radio stations chosen by mood.

When the user opens the section or starts a station:
- the app downloads the station list from the directory service used by the app **[to verify: service name and endpoint]**
- the player connects directly to the streaming server of the chosen station

Data sent:
- search parameters (for example the station's mood or genre)
- the device's IP address and standard HTTP request data, visible to the directory service and the station server as with any internet connection

Data **not** sent: user's songs or audio files, library moods, local listening data, Last.fm credentials, advertising identifiers.

Call initiation: only on user action.

Data Safety: merely connecting to a streaming server, without sending user data, generally does not count as collection. However, if the directory service receives parameters tied to the user's choices, cautiously declare **App activity → Other actions** as shared, for App functionality. Also verify that the service does not require an app or device identifier.

## 8. Data types — Play Console draft

### Personal info
Possible cautious declaration:
- **User IDs**
  - Reason: Last.fm username, if configured by the user
  - Purpose: App functionality; Personalization
  - Optional: Yes
  - Shared: Yes, with Last.fm when the user uses Refresh Last.fm
  - Encrypted in transit: Yes (HTTPS)
- The app does not sell this data and does not use a proprietary backend.

### App activity
Possible cautious declaration:
- **Other actions**, if Play Console requires listening events, recaps or Internet Radio choices to be declared.
  - Purpose: App functionality; Personalization
  - Optional: Last.fm and Internet Radio yes
  - Shared: local events no; Last.fm yes, cautiously; Internet Radio only if the conditions in §7-ter apply

### Audio
- Do not declare as collected/uploaded: audio files stay on the device.
- The app sends only textual metadata (title and artist) to iTunes and Deezer, not audio content.
- Internet Radio receives streamed audio but does not send the user's audio.

### Music files and info
Possible cautious declaration:
- **Yes**, if Play Console distinguishes music metadata as a separate category
  - Reason: title and artist sent to iTunes and Deezer for missing artwork
  - Purpose: App functionality
  - Optional: No (on by default, only for songs without embedded artwork)
  - Shared: Yes, with Apple iTunes Search API and Deezer Search API
  - Encrypted in transit: Yes (HTTPS)

### Photos and videos
- Do not declare: the app does not access the photo/video gallery. Artwork is music metadata.

### Device or other IDs
- Do not declare, if the build includes no analytics/ads/crash reporting SDKs.
- To verify: Firebase Analytics, Crashlytics, AdMob, other SDKs reading Android ID or advertising ID, and the Internet Radio service.

### Location, Contacts, Financial info, Health and fitness, Messages
- No: the app does not access this data.

### Files and docs
- The app accesses audio files through media/audio permissions: use the specific audio/media entry.
- Do not declare generic documents.

## 9. Security practices

### Is all user data collected by your app encrypted in transit?
- Yes: calls to Last.fm, iTunes, Deezer and the radio directory service use HTTPS.
- **To verify:** some radio stations still stream over HTTP. The audio stream contains no user data, but if the app allows HTTP (cleartext) streams, this answer must be assessed carefully.

### Do you provide a way for users to request that their data is deleted?
- Yes. Available functions:
  - remove Last.fm configuration and cache
  - reset calibration
  - delete manual and smart playlists
  - clear app data from Android settings (includes artwork cache, recaps and listening events)
  - uninstall the app

### Are user credentials encrypted at rest?
- Yes. The Last.fm API key is stored in EncryptedSharedPreferences through Android Keystore (AES256-GCM).

## 10. Data sharing

Music-Mood does not sell user data.

The app transfers data to external services in the following cases:
- **Last.fm** — only when the user configures Last.fm and presses **Refresh Last.fm**.
  - Sent: username, API key, request parameters
  - Received: recent listens, metadata, images, music tags
- **Apple iTunes Search API** — automatically, only for songs without embedded artwork.
  - Sent: title, artist
  - Received: artwork URL
- **Deezer Search API** — as fallback when iTunes returns no results.
  - Sent: title, artist
  - Received: artwork URL
- **Internet Radio** — only on user action.
  - Sent: station search parameters
  - Received: station list and audio stream

## 11. Retention and deletion

Data stored locally:
- mood analysis and manual moods
- listening events and recaps
- manual and smart playlists
- preferences and selected language
- Last.fm configuration and cache
- artwork cache
- calibration data
- aggregated music profile data

Retention: until app data is cleared, the app is uninstalled or data is removed manually.

## 12. Pre-publication checklist

- [ ] Online Privacy Policy accessible in IT, EN and ES
- [ ] Privacy Policy linked inside the app
- [ ] Data Safety aligned with the published build
- [ ] No Ads, Analytics or device-identifier SDKs
- [ ] Last.fm optional and manual, API key encrypted
- [ ] iTunes/Deezer declared as recipients, only for missing artwork
- [ ] Internet Radio: directory service name, endpoint and HTTPS verified
- [ ] Audio files not uploaded to any server
- [ ] Mood analysis and YAMNet/TFLite performed on-device
- [ ] Android permissions aligned with audio features
- [ ] Privacy contact email included in the policy
- [ ] Italian, English and Spanish Privacy Policies aligned
- [ ] README/CHANGELOG updated

## 13. Recommended short answers

| Question | Answer |
|---|---|
| Privacy Policy | [Music-Mood Privacy Policy](https://lucatrombetta090-sys.github.io/Music-Mood/PRIVACY_POLICY_EN) |
| Ads | No |
| Data collected | Yes, cautiously: Last.fm username/API key (optional); title and artist for missing artwork; any Internet Radio parameters |
| Data shared | Yes, cautiously: Last.fm, Apple iTunes, Deezer, Internet Radio directory service |
| Encrypted in transit | Yes, HTTPS for all data calls |
| User deletion | Yes, through in-app functions and clearing app data |
| Purpose | App functionality; Personalization |
| Optional data | Last.fm and Internet Radio |
| Required data | Access to the local audio library |
