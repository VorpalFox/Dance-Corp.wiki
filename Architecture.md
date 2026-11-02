# Architecture

The app is built with **Angular** and **Ionic**, backed by **Firebase**. The desktop version wraps it in a **Tauri** shell written in Rust.

```mermaid
flowchart LR
    subgraph Client["Angular + Ionic app"]
        Pages["Pages<br/>browse · upload · options · profile"]
        Game["Game engine<br/>model · display · controller"]
        Cache["Cache services<br/>localStorage + memory"]
        Fire["Firestore services"]
        Pages --> Game
        Pages --> Cache --> Fire
    end

    subgraph Desktop["Tauri shell (Rust)"]
        FS["Local files"]
        RPC["Discord · Steam"]
        Pads["Gamepads plugged in"]
    end

    Fire <--> Firebase[("Firebase<br/>Auth · Firestore · Hosting")]
    Game --> Players["YouTube · SoundCloud<br/>local player"]
    Client <-. desktop only .-> Desktop
```

## Game engine

The engine follows an **MVC pattern**, with one instance of each part per player:

- **Model**: `GameRound` is the main game loop. It judges each arrow, keeps the score, the combo and the life gauge. `ArrowManager` builds the notes from the chart, and `BeatManager` converts time to beats through BPM changes and stops.
- **View**: `PlayerDisplayComponent` draws the arrows, the bars and the HUD on a canvas.
- **Controller**: an `IDancePad` implementation, for a gamepad or the keyboard. A gamepad pad follows its gamepad by id: unplugged, it gives no input; plugged back, it plays again.

A single `GameManager` runs the rounds, and a single `IMusicPlayer` plays the song, from YouTube, SoundCloud or a local file.

## Data layers

Pages never talk to Firestore directly:

**Firestore service** (remote access) → **cache service** (localStorage and memory) → **page**

Charts are stored in `musics/{id}/notes/{chartName}`, indexed by the `charts` field of the music, so that only their creator can change them. Firestore rules and indexes are versioned in [website/](https://github.com/Fx73/Dance-Corp/tree/master/website) and deployed by the CI: they are never edited in the Firebase console.

## Desktop shell

The Tauri shell gives the app access to local song files, and shows the current song in **Discord** Rich Presence and on **Steam**.

It also lists the gamepads plugged in (`gilrs`): the webview only shows a gamepad once one of its buttons is pressed, so the desktop app can already tell a player whether their gamepad is plugged in. The gamepad lists show these gamepads greyed until a button press, matched to the webview ids by vendor and product ids; a player's gamepad keeps its webview name in both the browser and the desktop app. The game still reads the inputs through the webview.

## Project structure

```
src/app/
├── game/            Game engine: model, display, controllers, music players
├── pages/           Welcome, browse, upload, options, player selection, profile, about
├── services/        Firestore, local cache, gamepad, sounds and announcers, presence
└── shared/          Header, guards, login, grade and radar components, utilities
src-tauri/           Desktop shell in Rust: local files, Discord, Steam, gamepads plugged in
website/             Firebase Hosting config, Firestore rules and indexes
tools/               Maintenance scripts for the database
Documentation/       Known issues, missing features, changes to verify
```
