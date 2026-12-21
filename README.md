# Guido's Boomer Tetris

A small falling-block puzzle game. Plain HTML/CSS/JS, no build step, made for phones (iPhone first) and desktop.

- Best score is stored on the device (`localStorage`).
- Installable on the iPhone home screen (Share → **Add to Home Screen**) and playable offline.

## Controls

| Touch | Keyboard | Action |
|---|---|---|
| Tap board / A | ↑ or X | Rotate clockwise |
| B | Ctrl or Z | Rotate counter-clockwise |
| Drag sideways / D-pad ◀ ▶ | ← → | Move |
| Drag down / D-pad ▼ | ↓ | Soft drop |
| Flick down / D-pad ▲ | Space | Hard drop |
| Flick up / X / Y / tap Hold box | Shift or C | Hold |
| Start / ❚❚ button | P or Esc | Pause (Start also starts a game) |
| Select | – | Show or hide the next piece |

## Run locally

```bash
python3 -m http.server 8138
```

Then open http://localhost:8138.

## Deploy to GitHub Pages

1. Create an empty repository on GitHub (e.g. `classictetris`).
2. Push this folder:

   ```bash
   git init
   git add .
   git commit -m "Guido's Boomer Tetris"
   git branch -M main
   git remote add origin https://github.com/<your-user>/classictetris.git
   git push -u origin main
   ```

3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. After a minute the game is live at `https://<your-user>.github.io/classictetris/`.

Updates show up on the next refresh: the service worker always asks GitHub for the latest files (and keeps a copy for offline play). The home-screen app checks for a new version whenever it is reopened and reloads itself if one is found, unless a game is in progress.
