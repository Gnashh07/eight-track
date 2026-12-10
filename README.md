# Eight-Track Scope Deck

A static website: one HTML page, one JavaScript library (three.min.js) and your audio files.
There is no server code and no build step.

## Put it online
Upload this whole folder to any static host. Drag-and-drop works on:
- Netlify Drop (app.netlify.com/drop)
- Cloudflare Pages
- GitHub Pages
- Vercel

To try it on your own computer, open a terminal in this folder and run `python3 -m http.server 8000`,
then visit http://localhost:8000. Double-clicking index.html also opens the deck, but browsers block the
albums folder from loading that way, so use the local server or a host.

## Add your albums
1. Make a folder inside `albums/` for each album and put the audio files in it (MP3, M4A or WAV).
2. List them in `albums/albums.json`. Copy `albums.example.json` as a starting point.
   Paths are relative to the `albums/` folder. Title and artist are cut to 22 characters on the tape label.
3. Upload or refresh. Each album becomes a tape in the row under the deck.

An eight-track has four programs. The songs of an album are spread over the four programs in order,
so a 12-song album plays as 3 + 3 + 3 + 3, and the Prog key steps through them.

Tips
- Keep a tape under about 40 minutes. The browser decodes it in memory (roughly 10 MB per minute).
- Only host music you have the right to share. A public site lets anyone download the files.

## Add albums from the page itself
The "Add an album from your audio files" button builds a tape from files on your device. Those tapes are
saved in that browser only (on that device); they are never uploaded.


## Cover art

Add an optional `"cover": "my-album/cover.jpg"` line to an album in `albums/albums.json` and the picture is printed on the tape label. Square images around 600 px work well.

## Moving between songs
- **Prev song / Next song** (the two wide keys under the button grid, or the Left and Right arrow keys) jump between songs on the tape.
  At the end of a program Next moves on to the first song of the next program, and Prev goes back to the last song of the previous one.
  Prev restarts the current song if it has been playing for more than 3 seconds.
- **Prog** still jumps straight to the next program of four.
- The tape label lists the songs (up to 8 on a plain label, 9 on a cover-art label), and the status line under the deck shows "Song 3 of 12: name".

## Scope a YouTube video

Press "Scope a YouTube video", paste a link and load it. The video plays in YouTube's own embedded player, so no music files are hosted here. After you press play in the video, press "Connect the scope", choose This Tab and tick Share tab audio. The scope and meters then draw the song live from the shared tab audio. This works in Chrome and Edge on a computer. The audio stays in the browser and is not saved. "Use microphone instead" listens through the mic, which also works on phones.

## Albums on the shelf

The row also holds tapes for Peter Cat Recording Co., Daft Punk, Tame Impala and Linkin Park. They hold no audio. Each tape loads that album's YouTube playlist in the embedded player. Play, Pause, Stop, Prev and Next on the deck drive the video. Press "Connect the scope" once per visit so the scope can draw it. To add another album, add a row to the `YT` list in `index.html` with its title, artist, colour, YouTube playlist id and song names.

## Live scope in Safari or Firefox

Safari and Firefox cannot share a tab's audio, so there the live scope listens to an audio input. With no setup it uses the microphone (play the song out loud). For clean stereo on a Mac, install the free BlackHole 2ch driver, open Audio MIDI Setup, create a Multi-Output Device with your speakers and BlackHole, and set it as the sound output. The site picks BlackHole automatically when you allow the microphone. On Windows, VB-Cable or "Stereo Mix" works the same way.

## Five decks

Swipe the deck area, use the arrows by the model name, or tap a deck at the side to switch between five decks: Phosphor ET-8, Aurora RT-80, Meridian HR-9, Heartwood 75 and Quadra QD-858. Each is an original design in the style of a classic 8-track machine (Akai CR-81D, Akai CR-80T, Pioneer H-R100, Wollensak 8075 and Technics RS-858US), with its own matching oscilloscope, meters, display and trace colour. The tape and the music carry over when you switch, every control works on every deck, and the page remembers your last deck.
