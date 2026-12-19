# ArabicSync

[![ArabicSync. One app for everything you watch.](docs/cover.jpg)](https://vimeo.com/1253684861)

One app for everything you watch. It matches subtitles to the exact file you're playing, subtitles every new episode by itself, skips the scenes you marked, and shows big subtitles on your TV.

[Watch the one-minute film](https://vimeo.com/1253684861) or see [the whole project on Behance](https://www.behance.net/gallery/259663221/ArabicSync-one-app-for-everything-you-watch).

## Subtitles synced to your exact file

![How it syncs, step by step](docs/sync.gif)

A subtitle is made for one release of a film, and you may be playing another. ArabicSync starts with the closest release, then compares it with a reference subtitle, then with the file's own index. If the file has no index, it listens for speech. Every line lands on time.

The matching part is open: **[Subtitle Sync](https://github.com/ahmed-ghazi-dawood/subtitle-sync)** has the code, and [a page where you can try it](https://ahmed-ghazi-dawood.github.io/subtitle-sync/).

## Every new episode, by itself

Some series only have subtitles burned into the picture. For those, ArabicSync:

1. takes frames from the new episode and reads the text with optical character recognition on the graphics card,
2. reads every line more than once and lets the readings vote,
3. fixes spelling slips on the computer, against words it already knows, and sends only the lines it isn't sure about to an AI model,
4. matches the timing to the sound, and serves the finished subtitle to the TV.

An episode takes about 40 minutes, and nobody has to touch it.

## Family cut

![The app on a tablet, with the words Family cut](docs/family-cut.jpg)

Mark the scenes you want to skip once. They're gone every time you play the film, and nothing is re-encoded.

## Big subtitles on your TV

![The app on a tablet, with the words Big subtitles on your TV](docs/tv.jpg)

Readable from the sofa.

## Made with

Python, FFmpeg, NumPy, EasyOCR on CUDA and the Claude API. The control app is HTML, CSS and JavaScript, and an add-on brings the subtitles to Android TV.

The full code isn't public, because it's a personal setup tied to my own accounts and devices.

Designed and directed by [Ahmed Ghazi](https://www.behance.net/ahmedqi23ghazt), built with AI assistance. The film and the pictures are made in Blender. Movie and series clips shown in the app belong to their owners.
