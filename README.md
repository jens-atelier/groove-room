# Groove Room

Groove Room plays your songs as vinyl records in a small, cozy room.

**[Try the demo](https://jenniferwxg-sketch.github.io/groove-room/)**

[![A turntable in evening light beside a box of record sleeves and a round lamp](groove-room-card.jpg)](https://jenniferwxg-sketch.github.io/groove-room/)

## What you can do

Pick up to three songs. You can use the suggested ones, paste a Spotify song link, or add audio files from your device. Each song you choose goes into the record holder with its album cover.

- Drag the record to turn it and move through the song.
- Drag the tonearm to start or stop playing.
- Click a sleeve to play that record.
- Click the lamp to switch between morning, golden hour and night.

Spotify songs play in Spotify's own player. If you aren't signed in to Spotify in your browser, you'll hear a short preview. Audio files you add stay on your device.

## How it's made

The room is a 3D scene rendered in Blender, once for each time of day. The page places the spinning record, the sleeves and the moving tonearm on top of those pictures. The tonearm has 18 rendered positions for each time of day.

It's plain HTML, CSS and JavaScript. `index.html` has all the code, and the `room-*.js` file holds the room pictures.

To run it on your own computer:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

Groove Room also exists as a Mac app that shows whatever is playing on Spotify. This repository only has the web demo.
