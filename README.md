# Our house in 3D

A house you can walk through, fly through and play in, right in the browser. Works on computers, tablets and phones.

- **Free flight** and **Walk**: drag to look, W A S D or arrow keys to move
- **Mini plane**: fly a small plane through the rooms
- **Tour**: sit back and watch
- **Paint battle**: you are 10 cm tall, with a paint gun and a jetpack
- **Floors**: look down into each floor

The sun and moon slider changes the time of day.

## Older phones

The page checks the device and takes the best version that works there:

- **High**: all light effects and reflections (about 58 MB)
- **Lite**: simpler and lighter, the same house with the same brightness (about 13 MB)
- **Photo walk**: go from place to place and look around, works without 3D graphics

The **Quality** button switches by hand and has a brightness slider. Adding `#lite`, `#high` or `#photos` to the address opens a version directly.

`index.html` is the page. The `house-*.bin` files hold the model, `app-*.js` the program, `walk-*.json` and `w/` the photo walk; they must stay beside it. To try it on your own computer, start a small web server in this folder (for example `python3 -m http.server`) and open the address it shows.
