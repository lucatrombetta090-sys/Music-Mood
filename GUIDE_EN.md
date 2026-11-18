# 📖 Music-Mood Guide

This guide explains how to get started with Music-Mood, how to choose the songs in your library and how to connect Last.fm.

## 1. First launch

1. Choose the language (Italian, English or Spanish).
2. Allow access to audio files: it is needed to read your music. The notification permission is optional, but it shows the analysis progress.
3. In the **Library**, tap **Analyze all** to classify all songs. Analysis runs only on your phone and may take a while with large libraries: you can keep using the app in the meantime.

## 2. Which songs are in the library

Music-Mood reads the music on your phone and automatically excludes:

- podcasts and audiobooks
- voice and call recordings
- ringtones, notifications and alarms
- voice notes and audio from WhatsApp, Telegram and other messaging apps

### Excluding a folder

If files you don't want show up in the library (for example a folder of podcasts or comedy clips):

1. Open **Settings** and go to the **Data** card.
2. Tap **Library folders**.
3. Untick the folders to exclude and tap **Save**.

Excluding a folder also excludes its subfolders.

### Removing a single song

1. Long-press the song in the Library.
2. Choose **Remove from library** and confirm. Right after, you can still tap **Undo**.

To add a removed song back, tap the counter at the top (**⋮**), choose **Removed songs** and select the songs to add back.

Excluded folders and removed songs are not shown, played or analyzed, on Android Auto too. Their analysis is deleted: when you add them back, the app analyzes them again on its own.

## 3. Library and moods

- Each song gets one of **10 moods**: Energetic, Positive, Aggressive, Melancholic, Romantic, Relaxed, Nostalgic, Focus, Party and **Christmas**.
- Tap a chip below the counter to see only the songs in that mood. The counter always shows the whole library.
- Long-press a song to: analyze it again, **change its mood**, read **"Why this mood?"**, start a **Smart Mix** or the **Radio** of its mood, or **remove it** from the library.
- The mood you choose always comes first. "Back to automatic mood" removes your correction.

> 💡 The mood filter also applies to Artists, Albums, Genres, Years and Folders. If you see fewer folders than expected, go back to **Songs** and select **All**.

## 4. 🎄 Christmas mood

- Christmas songs are recognized from title, album, genre and Last.fm tags, and stay in **Christmas all year round**.
- If a song is missing or ended up in Christmas by mistake, long-press it → **Change mood**.
- When the Christmas theme is on, the Christmas chip is shown first.
- Christmas songs do not count for profile, archetype and radar: seasonal songs don't change your profile.

## 5. 📻 Mood Radio and ♾️ Smart Mix

- **Mood Radio**: endless music in one mood. If a mood is selected it starts right away with it, otherwise it asks you which one. Now and then it adds a song from a nearby mood.
- **Smart Mix**: starts from the song playing (or the last one played) and slowly moves towards nearby moods. If you skip a song within 30 seconds, the mix changes direction.
- Both avoid songs played in the last 48 hours and the same artist several times in a row.
- You'll find them **at the top right of the Library**, next to the title: 📻 for Radio and ♾️ for Smart Mix. Long-press an icon to see its name.
- From the song menu (long-press) you can start a Smart Mix from that song or the Radio of its mood.
- Choosing a regular song or album stops the endless queue.

## 6. 🕘 History and "Play again"

- Tap the **🕘** icon at the top right of the Library: a panel opens from the bottom with recently played songs, grouped into **Today**, **Yesterday** and by date.
- Each song shows the color and emoji of its mood, the artist and when you played it ("Now", "5 min ago" or the time).
- Tap a song to **play it again**: playback continues with the other songs in the history. **Play all** starts from the most recent.
- Songs played in the car are recorded too. **Clear** deletes the history.

## 7. 😴 Sleep timer

1. Open the full-screen player and tap the menu at the top right.
2. Choose **Sleep timer**, then **15, 30, 45 or 60 minutes**, or **End of song**.

In the last seconds the volume fades out, then the music pauses. The time left is shown at the top of the player. To turn the timer off, choose **Sleep timer → Turn off**. The timer keeps running even if you close the player.

## 8. 🎚️ Equalizer and fade

From the menu at the top right of the full-screen player:

- **Equalizer**:
  - *Off*: the sound is not changed (default);
  - *Automatic by mood*: each mood has its own light adjustment (for example more bass on Party, more mids on Romantic) and it changes on its own with every song;
  - the **phone presets** (Rock, Pop, Jazz…), with the names provided by Android.
- **Fade between songs**: *No*, *2*, *4* or *6 seconds*. The song fades out and the next one comes in gently. If you skip with "Next", the change is immediate.

Equalizer and fade also work on Android Auto. On supported formats (MP3 with correct metadata, AAC/M4A) the songs of an album play without gaps.

## 9. 🚗 Android Auto

- Open Music-Mood from the Android Auto audio apps.
- **Moods**: all moods, with **Radio** as the first item of each.
- **Playlists**: the automatic playlists.
- **More**: Smart Mix, Shuffle, Albums, Artists, Genres and Folders.

## 10. 🎨 Christmas look

In **Settings → Christmas** choose when to use the Christmas theme: *Automatic (Nov 15 – Jan 6)*, *Always* or *Never*. The same choice applies to the Santa-hat icon, which changes when you close the app, and to the position of the Christmas chip. Snow can be turned off separately.

> ℹ️ On some phones, when the icon changes, the home screen shortcut may disappear: add it again from the app drawer.

## 11. 🌐 Connecting Last.fm (optional)

Last.fm is used for two things: showing your scrobbles in the Weekly Report and using community tags as a second opinion on mood, including recognizing Christmas songs. If a song has no tags, the app uses the artist's tags, with a lower weight. The app works without Last.fm too.

### 11.1 Create the API key

1. Create a free account at [last.fm/join](https://www.last.fm/join), or log in if you already have one. Confirm your email address.
2. Open the [Create API account](https://www.last.fm/api/account/create) page.
3. Fill in the form:
   - **Contact email**: your email.
   - **Application name**: for example `Music-Mood personal`.
   - **Application description**: for example `Personal use with the Music-Mood app`.
   - **Callback URL** and **Application homepage**: leave them empty, they are not needed.
4. Tap **Submit**. Last.fm immediately shows the **API key** and **Shared secret**.
5. Copy only the **API key** (32 characters). The shared secret is not needed.

If you lose your API key, you can find it at [last.fm/api/accounts](https://www.last.fm/api/accounts).

### 11.2 Enter it in the app

1. Open **Settings** and go to the **Last.fm** card.
2. Enter your Last.fm **username** and the **API key**.
3. Tap **Save**. Tag lookup starts in the background and continues even if you close the app. You can stop and resume it from Settings or from the notification.

> 🔐 The API key is stored encrypted only on your phone and is excluded from backup. Music-Mood never asks for your Last.fm password.

## 12. FAQ

- **I added songs but can't see them** → Settings → Data → Refresh library.
- **I see podcasts or files that aren't music** → exclude the folder (Settings → Data → Library folders) or the single song (long-press → Remove from library).
- **I removed a song by mistake** → tap the counter (⋮) → Removed songs.
- **The sound has changed** → check the equalizer in the player menu: *Off* keeps the original sound.
- **The music stopped on its own** → the sleep timer was on: check the player menu.
- **A song has the wrong mood** → long-press it → Change mood.
- **Last.fm stops** → Last.fm limits the number of requests: the app pauses and resumes on its own from the remaining songs.
- **Moods changed after an update** → when the analysis engine improves, the app offers to re-analyze the library. Your manual corrections are kept.

Privacy: [Music-Mood Privacy Policy](https://lucatrombetta090-sys.github.io/Music-Mood/PRIVACY_POLICY_EN)
