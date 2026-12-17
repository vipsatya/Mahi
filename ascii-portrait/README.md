# Animated ASCII Portrait — Embedded Photo Gallery

Open `index.html` in a modern browser. The first portrait starts automatically.
Use **Next image →** at the bottom-right to cycle through all eight embedded photos.
The five newly added photos appear first, followed by the original three.
No upload picker, Node.js, server, or extra image files are required.

All photos are stored inside `gallery.js` as data URLs, so keep `gallery.js`
beside `index.html`. The original renderer and its interactive ASCII effects are retained.
Press `T` to switch theme, `R` to replay the reveal, `S` to save a frame, and `C`
to recalibrate eye tracking if needed.

Original project license: MIT. See `LICENSE`.


## Background music

Place your own audio file named `music.mp3` in this same folder, beside `index.html`.
The page attempts to autoplay it and repeats it continuously (`loop`). Some browsers
block audible autoplay until the visitor taps/clicks or presses a key; if blocked,
the page starts the music on the visitor's first interaction. Keep the filename
exactly `music.mp3`, or change the `src` in the audio element in `index.html`.
