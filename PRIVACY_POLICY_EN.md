# Privacy Policy — Music-Mood

Effective date: 09/11/2026

Music-Mood is an Android app designed to analyze the user's local music library, classify songs by mood, generate personal statistics, create a personal music profile and produce weekly reports.

This policy describes which data may be processed by the app, for which purposes, where it is stored and which controls are available to the user.

## 1. Developer

Music-Mood is developed as a personal project by Luca Trombetta.

Privacy contact:
lucatrombetta090@mail.com

## 2. Data processed by the app

Music-Mood may process data related to the local music library available on the device, including:

- song title
- artist
- album
- duration
- genre, if available
- year, if available
- file path or folder
- local artwork, if available
- local song identifier

This data is used to display the library, organize songs, play music, analyze audio content, generate statistics and create music reports.

## 3. Local library refresh and re-analysis

Music-Mood may let the user manually refresh the local music library from Settings, for example after new audio files are added.

When the analysis engine is updated, the app may offer to re-analyze the library. Re-analysis only starts with the user's consent ("Update now" or "Re-analyze library" in Settings) and runs entirely on the device.

Neither refresh nor re-analysis deletes the moods manually chosen by the user or the Last.fm data already collected.

Music-Mood automatically excludes podcasts, audiobooks, recordings, ringtones, voice notes and messaging app audio from the library.

From Settings, the user can choose which folders to include in the library. Songs in excluded folders are not shown, played or analyzed, and their analysis data is deleted from the device. The list of excluded folders is stored only in the app's local preferences.

The user can also remove single songs from the library and add them back later. Removed songs are not shown, played or analyzed, and their analysis data is deleted from the device. The list of removed songs (local identifier, title and artist, to show it to the user) is stored only in the app's local preferences.

## 4. Mood analysis

Music-Mood may analyze local songs to assign a musical mood.

The app may store locally:

- estimated mood
- classification confidence
- valence
- arousal
- estimated BPM
- musical key
- major or minor mode, if available
- optional mood manually changed by the user
- scores of all moods, secondary mood and analysis engine used
- mood inferred from Last.fm tags and Last.fm lookup status, if the option is enabled
- whether the song is a Christmas song, based on title, album, genre, Last.fm tags or the user's manual choice

This data is used only for internal app features, such as library, player, the "Why this mood?" explanation, BubbleMap, statistics, music profile, automatic playlists and Weekly Mood Report.

## 5. Valence, arousal and BubbleMap

Music-Mood may calculate and display emotional metrics such as valence and arousal.

Valence represents whether a song tends to be perceived as more positive or negative.

Arousal represents the intensity or activation level associated with the song.

These values may be used to position songs in the BubbleMap, generate aggregate statistics, create the emotional fingerprint of the profile and improve the coherence of automatic playlists.

## 6. YAMNet and local DSP classification

Music-Mood may use a local analysis engine based on DSP and, when enabled, an advanced YAMNet/TensorFlow Lite classifier.

These processing steps are used to estimate moods and music characteristics of songs.

Audio analysis runs entirely on the device: audio files are never sent outside the device.

## 7. Manual mood

The user may manually change the mood associated with a song.

The mood chosen by the user has priority over the automatically calculated mood and is used by statistics, profile, BubbleMap, playlists and reports.

The user may also remove the manual mood and return to the app-calculated result.

## 8. Listening events and Weekly Report

Music-Mood may locally record listening events to generate the Weekly Mood Report.

The report may include:

- number of songs listened
- dominant mood
- mood percentage distribution
- comparison with previous reports
- aggregated weekly data

Reports are stored locally on the device.

Mood Radio and Smart Mix keep locally the list of songs played in the last 48 hours, so they are not suggested again right away. The list only contains the local song identifier and the listening time and never leaves the device.

The "Recently played" history keeps locally the last songs played (up to 200), including those started from Android Auto, with the local song identifier and the listening time. The history never leaves the device and the user can clear it at any time.

## 9. Personal music profile

Music-Mood may generate a personal music profile based on analyzed songs.

The profile may include:

- dominant musical archetype
- emotional fingerprint
- top mood distribution
- top artist, if available
- analyzed song count
- daily music suggestions

This data is generated locally and used only for app features.

Christmas songs are not used for the profile archetype, emotional fingerprint and top moods.

## 10. Classifier calibration

Music-Mood may use locally available analysis data to calibrate the mood classifier on the user's library.

Calibration may use:

- average library valence
- average library arousal
- average BPM, if available
- number of analyzed songs

Calibration is performed locally on the device.

The user can apply or reset calibration from Settings. Resetting restores the original analysis moods and updates statistics, profile fingerprint, radar, top moods and archetype.

Calibration settings are excluded from Android backup and are not restored after a reinstall.

## 11. Automatic playlists

Music-Mood may generate automatic playlists based on mood, valence, arousal and BPM.

Playlists are created locally using music data already present in the app.

Playlists are not sent to a proprietary backend.

## 11-bis. Android Auto

If the user connects the phone to a compatible car, Music-Mood shows the library, moods, playlists and song information (title, artist, album, mood) on Android Auto.

This data goes from the phone to the car through Android Auto and is not sent to any Music-Mood server. Use of Android Auto is governed by Google's terms and privacy policy.

## 12. Optional Last.fm integration

Music-Mood may include optional Last.fm integration.

If the user configures Last.fm, the app may locally store:

- Last.fm username
- Last.fm API key entered by the user
- local summary of the last imported Last.fm data
- aggregated Last.fm statistics shown in the Weekly Report
- local Last.fm summary cache

When the user presses the Refresh Last.fm button, Music-Mood may call the Last.fm API to retrieve recent tracks or tracks related to the report period.

Data obtained from Last.fm may include:

- track title
- artist
- album
- listening time, if available
- Last.fm track URL, if available
- image or artwork URL, if available
- currently playing indicator, if available

Last.fm integration is optional.

If no Last.fm tracks are available for the Weekly Report period, the app may show recent tracks as informational fallback. This fallback does not modify the local weekly report.

Data processing by Last.fm is governed by Last.fm policies and terms of service, available at [https://www.last.fm/legal/privacy](https://www.last.fm/legal/privacy).

## 12-bis. Last.fm tags as a second opinion on mood

If the user has configured Last.fm and the "Use Last.fm tags" option is enabled (enabled by default), Music-Mood may call the Last.fm API in the background (track.getTopTags method) for each song in the library, sending the song title, artist name and the user's Last.fm API key.

If a song has no useful tags, the app may call the artist.getTopTags method, sending only the artist name and the API key. Each artist is requested at most once per lookup run. The mood inferred from artist tags has half the weight of the one inferred from song tags and is never used to recognize Christmas songs.

The app receives the community tags associated with the song (for example "melancholic", "party") and stores locally only:

- the mood inferred from these tags
- whether the tags include Christmas tags (for example "christmas")
- the lookup status (not yet read, read, mood from artist tags, no useful tags, error to retry), used to resume from the remaining songs

Tags are not stored.

With the update to version 1.2.0, the tags of songs already read are read again once, to determine whether they are Christmas songs.

With the update to version 1.5.0, the artist tags are requested once for songs already read without useful tags.

The user can stop and resume the lookup at any time, from Settings or from the progress notification. Turning the option off stops the lookup and deletes the moods inferred from Last.fm.

## 13. Album artwork from external services

To improve the visual experience in the library, player and mini-player, Music-Mood may retrieve song artwork from public external services when artwork is not available locally in the song metadata.

The external services contacted by the app are:

- **Apple iTunes Search API** (public endpoint [https://itunes.apple.com/search](https://itunes.apple.com/search)), used as the primary source
- **Deezer Search API** (public endpoint [https://api.deezer.com/search/track](https://api.deezer.com/search/track)), used as fallback source

When Music-Mood queries these services, only the minimum information required for the artwork search is sent:

- song title
- artist name

No other personal data, device identifier, advertising identifier, voluntarily provided IP address, estimated mood, valence, arousal or listening data is transmitted to these services.

Requests are made over HTTPS. The result used by the app is the artwork image URL, stored locally in the app cache to avoid repeated requests for the same song.

The user can implicitly disable this feature by working in offline mode: if the device has no connection, the app simply shows the local placeholder instead of the remote artwork.

Data processing by Apple and Deezer is governed by their respective policies:

- Apple: [https://www.apple.com/legal/privacy/](https://www.apple.com/legal/privacy/)
- Deezer: [https://www.deezer.com/legal/personal-datas](https://www.deezer.com/legal/personal-datas)

Music-Mood has no commercial or contractual relationship with Apple and Deezer and uses their public search endpoints exclusively for the purpose of displaying album artwork.

## 14. App language

Music-Mood may locally store the language selected by the user.

Supported languages are Italian, English and Spanish.

The selected language is stored in local app preferences and used to display the interface, texts, informational content and in-app documentation in the selected language.

Music-Mood also stores locally the Christmas look preferences (Christmas theme automatic, always or never; animated snow). Based on these preferences, the app may change its own icon in the device launcher. The change happens on the device and involves no data transfer.

Music-Mood also stores locally the audio preferences: equalizer preset (off, automatic by mood or phone presets) and fade length between songs. The equalizer uses Android system audio effects and works only on the device. The sleep timer is not stored: it resets when the system closes the app.

## 15. Purposes of processing

Data is processed to:

- display and organize the local music library
- play music
- classify songs by mood
- explain how a song's mood was calculated
- allow manual mood corrections
- calculate valence, arousal, BPM and key
- generate the BubbleMap
- calibrate the classifier
- generate music statistics
- generate the personal music profile
- generate Weekly Mood Reports
- create mood-coherent automatic playlists
- optionally integrate Last.fm data
- use Last.fm tags as a second opinion on mood classification
- retrieve album artwork from public external services
- improve user experience
- allow manual sharing of profile or report
- exclude podcasts, audiobooks and user-selected folders from the library
- offer continuous listening by mood or starting from a song (Mood Radio and Smart Mix)
- show the library and playback controls on Android Auto
- remove and add back single songs in the library
- show the listening history and let the user play songs again
- apply equalizer, fade between songs and sleep timer

## 16. Data retention

App data is mainly stored on the user device.

The app may locally store:

- song mood analysis
- user preferences
- selected app language
- Last.fm configuration
- Last.fm summary cache
- mood inferred from Last.fm tags and lookup status
- cache of album artwork URLs retrieved from iTunes or Deezer
- weekly reports
- listening events
- user manual mood changes
- calibration data
- aggregated music profile data
- Christmas song indication
- list of songs played in the last 48 hours (Mood Radio and Smart Mix)
- list of folders excluded from the library
- Christmas theme and snow preferences
- recently played history (up to 200 songs)
- list of songs removed from the library
- audio preferences (equalizer and fade)

Data remains on the device until the user deletes app data, uninstalls the app or uses available deletion features.

## 17. Data sharing

Music-Mood does not sell user personal data.

Music-Mood does not use a proprietary backend to process moods, reports, profile or personal statistics.

Some app features may involve requests to external services:

- **Last.fm**, only if the user configures the optional integration: when the user presses Refresh Last.fm and, if the "Use Last.fm tags" option is enabled, in the background to read song tags (title and artist) and, for songs without tags, artist tags (artist name only)
- **Apple iTunes Search API**, to retrieve album artwork, sending song title and artist
- **Deezer Search API**, as fallback to retrieve album artwork when iTunes returns no results, sending song title and artist

Data processing by these services is governed by their policies and terms.

## 18. Last.fm API key

The Last.fm API key entered by the user is stored locally on the device in encrypted form and used to call the Last.fm API.

The user is responsible for using the API key according to applicable Last.fm terms.

Music-Mood does not require the Last.fm password.

## 19. Security

Music-Mood follows a data minimization approach.

Main features are executed locally on the device.

Communications with external services, when present, use HTTPS.

Sensitive credentials stored locally, such as the Last.fm API key, are encrypted through Android security APIs and excluded from Android backup.

## 20. Android permissions

Music-Mood may request permissions required to access audio files or the media library on the device and to show notifications, depending on Android version and enabled features.

Permissions are used to:

- read songs available on the device
- display the music library
- play music
- analyze songs
- show analysis progress and the Weekly Mood Report in notifications
- generate statistics and reports

The user can revoke permissions from Android device settings.

## 21. Manual sharing of profile, report or export

The user may choose to manually share an image or summary of the music profile or Weekly Mood Report, or to export analysis data to a CSV file, using the device features.

Sharing and export only happen after an explicit user action.

## 22. Children

Music-Mood is not specifically designed for children and does not knowingly intend to collect personal data from children.

## 23. User control

The user can control data through device settings and available app features.

The user can:

- revoke Android permissions granted to the app
- clear app data from Android settings
- uninstall the app
- avoid configuring Last.fm
- remove or modify Last.fm credentials
- remove Last.fm cache
- stop and resume the Last.fm tag lookup
- turn off the "Use Last.fm tags" option, deleting the moods already inferred
- re-analyze the library
- reset classifier calibration
- avoid using profile or report sharing
- work in offline mode to avoid retrieving album artwork from external services
- choose which folders to include in the library
- turn off the Christmas theme, Christmas icon and snow
- remove single songs from the library and add them back
- clear the listening history
- turn off equalizer and fade

## 24. Online Privacy Policy

The official Music-Mood Privacy Policy is available online: [Privacy Policy online](https://lucatrombetta090-sys.github.io/Music-Mood/PRIVACY_POLICY_EN)

A copy of the Privacy Policy may also be viewed in the app Info screen.

The app Guide section explains how to use the main features and how to set up Last.fm.

## 25. Changes to this policy

This Privacy Policy may be updated to reflect changes to the app, features or legal requirements.

In case of relevant changes, the effective date will be updated.

**Version 1.0.1:** song lyrics analysis has been removed. The app no longer contacts the LRCLIB service and, with the update, lyrics scores calculated by previous versions are deleted from the device.

**Version 1.2.0:** new Christmas mood (recognized from title, album, genre, Last.fm tags or manual choice), Mood Radio and Smart Mix with a local record of the last 48 hours of listening, Android Auto section, Christmas theme and icon, automatic exclusion of podcasts and audiobooks and choice of the folders to include in the library. No new data is sent outside the device.

**Version 1.5.0:** removal of single songs from the library, recently played history, sleep timer, equalizer and fade between songs (preferences stored only on the device). For songs without Last.fm tags the app may read the artist tags, sending only the artist name; their effect on mood is halved.

## 26. Contact

For questions about this Privacy Policy or data processing:
lucatrombetta090@mail.com
