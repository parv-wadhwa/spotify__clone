🎵 Spotify-Like Music Player (HTML, CSS, JavaScript)

A simple Spotify-style music streaming UI built using **HTML, CSS, and Vanilla JavaScript**, with a **local file server (Node / Live Server)** to stream MP3 audio files.
This project supports dynamic playlist loading, album cards, audio controls, and responsive UI.

---

 🚀 Features

✅ Spotify-like UI
✅ Local MP3 song playback
✅ Auto fetch playlists & songs from folders
✅ Play / Pause / Next / Previous controls
✅ Volume control & mute button
✅ Seek bar & live time update
✅ Responsive menu (Hamburger on mobile)
✅ Displays Album title, cover & songs from folder metadata (`info.json`)

---

📂 Project Structure

```
project/
│── index.html
│── README.md
│── /css
│   ├── style.css
│   └── utility.css
│── /js
│   └── script.js
│── /songs
│   ├── cs/
│   │   ├── song1.mp3
│   │   ├── song2.mp3
│   │   ├── cover.jpeg
│   │   └── info.json
│   └── ncs/
│       ├── ...
│── /img
│   ├── play.svg
│   ├── pause.svg
│   ├── nextsong.svg
│   ├── prevsong.svg
│   ├── volume.svg
│   ├── mute.svg
│   └── logo.svg
```

---

### 🖥️ Running the Project

#### ✅ Option 1: Using Live Server (VS Code)

1. Install **Live Server extension**
2. Right-click `index.html`
3. Click **Open With Live Server**

> ⚠️ Make sure your songs folder is inside the server root.

---

#### ✅ Option 2: Run with Node Static Server

Install a simple static server:

```bash
npm install -g serve
```

Run project:

```bash
serve .
```

Project will run here:

```
http://127.0.0.1:3000/
```

---

🎵 Folder Metadata (`info.json`)

Each album folder inside `/songs` requires an `info.json`:

```json
{
  "title": "Chill Beats",
  "description": "Relaxing chill lofi music"
}
```

Album cover must be named:

```
cover.jpeg
```

---

🛑 Common Errors & Fixes

| Error                    | Reason                  | Fix                            |
| ------------------------ | ----------------------- | ------------------------------ |
| `ERR_CONNECTION_REFUSED` | Backend not running     | Run `serve .` or Live Server   |
| Songs not loading        | Wrong folder path       | Place `/songs` inside project  |
| `Failed to fetch`        | Server not at 127.0.0.1 | Replace IP or update fetch URL |
| Play button not working  | No MP3 files            | Add songs in `/songs/...`      |

---

### ✨ Future Enhancements

* ✅ Playlist shuffle & repeat
* ✅ Dark / Light theme
* ✅ Add search bar
* ✅ Save last played song in localStorage
* ✅ Backend + DB (Express / MongoDB)

---

👤 Author

 **Parv Wadhwa**
 Front-end project inspired by Spotify UI

---

 ✔️ License

This project is for **learning + personal use only**.
All music files belong to their respective owners.


