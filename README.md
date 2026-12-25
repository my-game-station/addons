<p align="center">
  <img src="assets/logo.svg" width="112" alt="">
</p>

<h1 align="center">MyGS Extensions</h1>

<p align="center"><b>The official extension list of MyGS.</b></p>

Extensions add emulators and launchers to [MyGS](https://github.com/my-game-station). This list ships with the app, so
there is nothing to add: its extensions are in the app's Store.

<p align="center">
  <img src="assets/phone-library.jpg" width="270" alt="The MyGS library on a phone">
  <img src="assets/phone-game.jpg" width="270" alt="A game's page in MyGS on a phone">
</p>

<p align="center"><sub>MyGS on a phone. The games in these pictures are invented parodies.</sub></p>

| | Extension | What it adds |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/my-game-station/kytyps5-gs/main/assets/ags/icon.png" width="40" alt=""> | [KytyPS5](https://github.com/my-game-station/kytyps5-gs) | PlayStation 5 games, with an emulator that is still in development |

## How it works

- `index.json` lists the extensions, and `index.json.sig` is its signature. The app refuses a list whose signature does
  not match.
- The app reads both files from `https://files.mygamestation.app/extensions/`.
- This repository holds links and details only. Each extension is downloaded from its own repository and has its own
  licence.
