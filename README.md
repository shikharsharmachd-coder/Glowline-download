# Glowline

Music-reactive screen lights, synced lyrics and a player for Windows.

**[Download Glowline.exe](https://github.com/shikharsharmachd-coder/Glowline-download/raw/main/Glowline.exe)**

For Windows 10 (version 1809 or later) and Windows 11, 64-bit. Works with music apps such as Apple Music and Spotify, not with browsers.

Put it in a folder of its own, such as Documents\Glowline, and open it. It keeps itself up to date from this page.
To turn that off, open Settings > General > Update by itself.

Windows may say it doesn't know the app, because it isn't signed.

`version.txt` holds the newest version's number, size and SHA-256 checksum. Font and icon licenses are in `LICENSES.txt`.

## New in 3.3.2

- When a song has no synced lyrics, the message says so for five seconds and then fades away. The song card gets smaller, too.

## New in 3.3.1

- **Fits the song:** Glowline reads the whole lyrics, works out the mood (Love, Sad, Party, Power, Dreamy or Prayer) and changes colors, movement and lights to match. It isn't always right, so you can also choose the mood yourself.
- **Flow:** words arrive in 13 ways and 6 arrangements. Fast rap shows two lines at a time, so you can read ahead.
- **Mix and Spotlight:** five more screens in Mix, and Spotlight is now a stage with two beams that follow the singer.
- **Lyrics:** found faster, timed word by word where somebody has done that, and kept on your PC for the next time.
- **Timing:** Auto sync also works for fast songs, and the words land in the same place every time a song plays.
- **Player:** volume, and everything works with the keyboard.
- **Lights:** more colors from the cover, softer edges.

## Privacy

- Glowline reads the current song from Windows and listens to the sound your PC already plays, to follow the beat. It doesn't use the microphone and doesn't save or record sound.
- **Lyrics:** the song name, artist, album and length are sent to lrclib.net to find the words.
- **Mood:** the song name, artist and your country setting are sent to Apple's public music search (itunes.apple.com) to learn the genre. To turn this off: Settings > Lyrics > Fit the look to the kind of song.
- **Updates:** Glowline looks at this page every six hours. To turn this off: Settings > General > Update by itself.
- Like every website, these services see your internet address. With "Show lyrics" and "Update by itself" off, Glowline never goes online.
- **Kept on your PC:** settings and song timings, and in the folder "Glowline data" the lyrics you have seen and a rough curve of how loud each song is, which can't be turned back into sound. Settings > General > Delete saved lyrics removes the lyrics and curves.
- There is no account, no advertising and no usage tracking.

To remove Glowline: turn off "Start with Windows", click Quit, then delete `Glowline.exe` and the folder "Glowline data".
