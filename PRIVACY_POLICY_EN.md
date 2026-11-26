# Privacy Policy — Music-Mood

Effective date: 26/11/2026

Music-Mood is an Android app designed to analyze the user's local music library, classify songs by mood, generate personal statistics, build a music profile and produce listening summaries by week, month and year.

This policy describes which data the app may process, for what purposes, where it is stored and which controls are available to the user.

## 1. Developer
Music-Mood is developed as a personal project by Luca Trombetta.

Privacy contact: lucatrombetta090@mail.com

## 2. Data processed by the app
Music-Mood may process data about the local music library on the device, including:
- song title
- artist
- album
- duration
- genre, if available
- year, if available
- path or folder of the audio file
- local cover art, if available
- local song identifier

This data is used to show and search the library, organize songs, play music, analyze audio content, generate statistics and create listening summaries.

## 3. Local library, search and re-analysis
The user can manually reload the library from Settings.

When the analysis engine is updated, the app may offer to re-analyze the library. Re-analysis only starts with the user's consent and runs entirely on the device. Neither reloading nor re-analysis deletes moods chosen manually or tags already read.

Music-Mood automatically excludes podcasts, audiobooks, recordings, ringtones, voice notes and audio from messaging apps.

The user can exclude folders or single songs and bring them back later. Excluded songs are not shown, played or analyzed, and their analyses are deleted from the device. The lists of excluded folders and songs (for songs: local identifier, title and artist) are stored only in the app's local preferences.

Library **search** only works on data already on the device: the search text is not saved or sent anywhere.

## 4. Mood analysis
The app may store locally:
- estimated mood and classification confidence
- valence, arousal, estimated BPM, key and mode
- any mood changed manually by the user
- scores of all moods, secondary mood and analysis engine used
- mood derived from MusicBrainz tags and reading status, if the option is on
- whether the song is a Christmas song, derived from title, album, genre, tags or the user's choice

This data is used only for the app's internal features: library, player, "Why this mood?", BubbleMap, statistics, profile, playlists and listening summaries.

## 5. Valence, arousal and BubbleMap
Valence represents how positive or negative a song tends to feel; arousal its level of intensity. This information is used for the BubbleMap, statistics, the profile fingerprint and automatic playlists.

## 6. YAMNet classification and local DSP
Music-Mood uses a local DSP-based analysis engine and, if enabled, a YAMNet/TensorFlow Lite classifier. Audio analysis runs entirely on the device: **audio files are never sent anywhere**.

## 7. Manual mood
The user can manually change a song's mood. The mood chosen by the user takes priority over the calculated one. The user can remove the correction at any time.

## 8. Listening events and "Your mood" summaries
Music-Mood records listening events locally (local song identifier, mood and time) to generate the **Your mood** summaries by week, month and year. Summaries may include:
- number of plays and estimated listening time
- dominant mood and mood breakdown
- top songs and artists
- trend by days, weeks or months
- comparison with the previous period

Summaries are calculated on the device. Every Monday the app may show a notification with the summary of the week that just ended.

Weekly summaries saved by previous versions (Weekly Report) remain in the local database but are no longer shown.

Mood Radio and Smart Mix keep locally the list of songs played in the last 48 hours, so as not to repeat them right away. The "Recently played" history keeps locally up to 200 plays, including those from Android Auto. These lists contain only the local song identifier and the time, never leave the device, and the history can be cleared at any time.

## 9. Personal music profile
The profile (archetype, emotional fingerprint, main moods) is generated locally. Christmas songs are not used for archetype, fingerprint and main moods.

## 10. Classifier calibration
Calibration uses average values of the library (valence, arousal, BPM, number of analyzed songs) and runs on the device. The user can apply or reset it from Settings. Calibration settings are excluded from Android backup.

## 11. Playlists
Automatic playlists are created locally. Playlists created by the user (name and list of local song identifiers) are stored only on the device. Playlists are not sent to any backend.

## 12. Player, widget and Android Auto
Audio preferences (equalizer, crossfade, fade between songs, volume normalization) are stored only on the device. For normalization the app reads ReplayGain from the file's metadata or estimates the song's volume by analyzing 20 seconds of it on the device; the estimated value is saved locally to avoid repeating the calculation. The sleep timer is not saved.

The **widget** shows the title, artist, cover and mood of the song playing on the Home screen. This data stays on the device.

On **Android Auto** the app shows library, moods, playlists and song information. Data goes from the phone to the car and is not sent to Music-Mood servers. Use of Android Auto is governed by Google's terms and privacy policy.

## 13. MusicBrainz tags (optional)
If the option is on, Music-Mood may query the public **MusicBrainz** service in the background for each song in the library, sending the song title and artist name, to receive the associated community tags.

The app stores locally only:
- the mood derived from the tags
- whether the tags include Christmas tags
- the reading status, used to resume from the missing songs

Tags are not stored. No account is needed. The user can stop and resume reading from Settings or from the notification; turning the option off stops reading and deletes the derived moods.

MusicBrainz policy (MetaBrainz Foundation): [https://metabrainz.org/privacy](https://metabrainz.org/privacy)

## 14. ListenBrainz account (optional)
If the user connects their **ListenBrainz** account, the app stores locally the username and the user's token. The token is encrypted with Android security APIs and excluded from backup.

When the user taps **Refresh plays** in Settings, Music-Mood asks ListenBrainz for the user's plays from the last 7 days (or, if there are none, the last 50). The data received may include title, artist, album and play time. The app matches it with the local library, assigns a mood to each play and stores them as local listening events, used in the "Your mood" summaries.

Music-Mood does not send its own plays to ListenBrainz and does not ask for the password.

ListenBrainz policy (MetaBrainz Foundation): [https://metabrainz.org/privacy](https://metabrainz.org/privacy)

## 15. Covers and artist photos
When the cover is not in the song's metadata, Music-Mood may look for it through:
- **Apple iTunes Search API** ([https://itunes.apple.com/search](https://itunes.apple.com/search)), primary source
- **Deezer Search API** ([https://api.deezer.com](https://api.deezer.com)), fallback source

For covers, only the song title and artist name are sent. For the **artist photos** shown in the "Your mood" summaries, the app may query Deezer sending only the artist name.

No other data (device or advertising identifiers, moods, listening data) is transmitted. Requests use HTTPS and image addresses are kept in the local cache. Without a connection the app shows a placeholder.

Policies: Apple [https://www.apple.com/legal/privacy/](https://www.apple.com/legal/privacy/) · Deezer [https://www.deezer.com/legal/personal-datas](https://www.deezer.com/legal/personal-datas)

## 16. Internet Radio
When the user opens **Internet Radio**, Music-Mood asks the public **radio-browser.info** directory for the list of stations associated with the chosen mood. When the user starts a station, the app sends the station identifier to radio-browser.info, as the service requires to count plays.

The station's audio and logo are downloaded directly from the broadcaster's servers. As with any streaming, the broadcaster receives the device's IP address.

Stations are not recorded in history or listening events. Data processing by radio-browser.info and broadcasters is governed by their own policies.

## 17. Backup, restore and export
At the user's request, Music-Mood can create a backup file with analyses, the user's chosen moods and playlists, saved where the user chooses. The backup does not contain tokens or credentials. The user can restore a backup or export the analyses to a CSV file. These operations only happen after an explicit user action.

## 18. Language and appearance
The app stores locally the chosen language (Italian, English or Spanish) and the Christmas look preferences (theme, snow). Based on these preferences the app may change its icon; the change happens on the device.

## 19. Purposes of processing
Data is processed to:
- show, search and organize the local music library
- play music, also from the widget and on Android Auto
- classify songs by mood and explain the result
- allow manual mood corrections
- calculate valence, arousal, BPM and key and generate the BubbleMap
- calibrate the classifier
- generate statistics, music profile and "Your mood" summaries
- create automatic playlists and user playlists
- offer continuous listening (Mood Radio and Smart Mix) and Internet Radio
- optionally use MusicBrainz tags and ListenBrainz plays
- retrieve covers and artist photos
- apply equalizer, crossfade, fade, volume normalization and sleep timer
- allow backup, restore, export and manual sharing

## 20. Data retention
Data is kept on the user's device until the user deletes it with the app's features, clears the app's data or uninstalls it. The following may be stored locally:
- mood analyses, manual moods and Christmas indication
- listening events, including those imported from ListenBrainz
- weekly reports from previous versions
- history (up to 200 plays) and plays of the last 48 hours
- user playlists
- lists of excluded folders and songs
- calibration and profile data
- ListenBrainz username and token (encrypted)
- moods derived from MusicBrainz tags and reading status
- cache of covers, artist photos and radio stations
- estimated gains for volume normalization
- preferences (language, appearance, audio)

## 21. Data sharing
Music-Mood does not sell personal data and does not use a proprietary backend. Requests to external services are only those described in sections 13–16. Processing by these services is governed by their policies.

## 22. Security
Music-Mood follows a data-minimization approach. The main features run on the device. Requests to external services use HTTPS; radio audio streams use the connection offered by the broadcaster. The ListenBrainz token is encrypted and excluded from Android backup.

## 23. Android permissions
Music-Mood may ask for permissions to access audio files and to show notifications. Permissions are used to read, show, play and analyze songs and to show analysis progress and the weekly summary. The user can revoke them from Android settings.

## 24. Manual sharing
The user can manually share an image of the profile or of a "Your mood" summary. Sharing only happens after an explicit user action.

## 25. Children
Music-Mood is not specifically designed for children and does not knowingly collect personal data from minors.

## 26. User control
The user can:
- revoke Android permissions, clear the app's data or uninstall it
- exclude and bring back folders and single songs
- turn off MusicBrainz tags or stop reading them
- not connect ListenBrainz, or remove the account and saved data
- clear the history
- re-analyze the library and reset calibration
- turn off equalizer, crossfade, fade and normalization
- not use Internet Radio
- turn off the Christmas theme, icon and snow
- work offline to avoid retrieving covers and artist photos

## 27. Online Privacy Policy
The Privacy Policy is available online: [Online Privacy Policy](https://lucatrombetta090-sys.github.io/Music-Mood/PRIVACY_POLICY). A copy is also shown in the App info screen.

## 28. Changes to this policy
In case of significant changes, the effective date will be updated.

**Version 1.0.1:** song lyrics analysis removed; the app no longer contacts LRCLIB.

**Version 1.2.0:** Christmas mood, Mood Radio and Smart Mix with local memory of the last 48 hours, Android Auto, Christmas theme and icon, exclusion of podcasts and audiobooks and choice of folders.

**Version 1.5.0:** exclusion of single songs, history, sleep timer, equalizer and fade.

**Version 1.6.0:** Last.fm replaced by MusicBrainz (tags, no account) and ListenBrainz (optional import of plays); user playlists; backup and restore; artist photos from Deezer.

**Version 1.7.0:** "Your mood" summaries by week, month and year instead of the Weekly Report; local library search; Internet Radio via radio-browser.info; crossfade and volume normalization; Home screen widget; refresh of ListenBrainz plays from Settings.

## 29. Contact
For questions about this Privacy Policy or data processing: lucatrombetta090@mail.com
