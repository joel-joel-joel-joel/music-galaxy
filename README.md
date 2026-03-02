# 🌌 Music Galaxy

An interactive 3D visualization of your Spotify listening history. Your top artists rendered as a procedural galaxy — nodes sized by how much you listen, colored by genre, connected by sonic similarity.

![Music Galaxy](https://img.shields.io/badge/built_with-Three.js-black) ![Spotify](https://img.shields.io/badge/powered_by-Spotify_API-1DB954)

## Features

- **3D force-directed graph** — artists as glowing spheres in space
- **Procedural shaders** — each sphere has a unique animated texture based on its audio profile (energy, mood, danceability, acousticness)
- **Nebula particle systems** — genre clusters rendered as animated gas clouds
- **Orbital rings** — Núcleo / Órbita / Periferia / Descubrimiento zones based on your listening rank
- **Sonic connections** — artists linked by audio feature similarity, not just genre tags
- **Artist compare mode** — drag two artists to the VS arena and see their sonic profiles side by side
- **Artist detail panel** — followers, popularity, sonic profile bars, connected artists

## Setup

### 1. Create a Spotify App

1. Go to [Spotify Developer Dashboard](https://developer.spotify.com/dashboard)
2. Create a new app
3. Add your redirect URI to the app settings (e.g. `http://localhost:5173` for local dev, or your deployed URL)
4. Copy your **Client ID**

### 2. Configure the app

Open `index.html` and update these two lines near the top of the `<script>` tag:

```js
const CLIENT_ID = 'YOUR_SPOTIFY_CLIENT_ID';
const REDIRECT_URI = 'YOUR_REDIRECT_URI';
```

### 3. Run it

No build step needed — it's a single HTML file.

```bash
# Using any static server, e.g.:
npx serve .
# or
python3 -m http.server 5173
```

Then open `http://localhost:5173` in your browser.

### Deploy to Netlify

1. Drag the folder into [Netlify Drop](https://app.netlify.com/drop)
2. Copy the generated URL
3. Add it to your Spotify app's redirect URIs
4. Update `REDIRECT_URI` in `index.html` to match

## Tech Stack

- **Three.js r128** — 3D rendering, custom GLSL shaders
- **Spotify Web API** — top artists, audio features
- **PKCE OAuth** — no backend required, fully client-side auth
- **Vanilla JS** — no framework, single HTML file

## How connections work

1. Fetches your top N artists from Spotify
2. Gets audio features (energy, valence, danceability, acousticness, tempo) for each artist's top tracks
3. Calculates weighted Euclidean distance between all artist pairs
4. Connects each artist to their 3 most sonically similar neighbors
5. Guarantees no isolated nodes

## Galaxy zones

| Zone | Artists | Ring color |
|------|---------|------------|
| Núcleo | Top 1–10 | Gold |
| Órbita | Top 11–25 | Blue |
| Periferia | Top 26–50 | Green |
| Descubrimiento | Related artists | Gray |

## License

MIT
