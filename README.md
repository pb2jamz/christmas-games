# Paul's Christmas Games

Played at https://pb2jamz.github.io/christmas-games/ (GitHub Pages: Settings → Pages → Deploy from a branch → main / root).

Each game is a static web build in its own folder:

| Folder | Game |
|---|---|
| `rogue/` | ROGUE: The Power of Free Will (v1.3, Android) |
| `stacey-hermes/` | Stacey & Hermes: The True Love Quest (v1.3.2, Android) |
| `ry-and-nico/` | Ry and Nico: The Courage to Shine (v1.1.2, Android) |
| `out-of-office/` | Out of Office: A Palmcrest Resort Adventure (Android) |

To add a game: copy its web build (the folder holding `index.html`) into a new folder here, check that its asset paths are relative (`./assets/...`), and add a card for it in `index.html` at the `<!-- GAMES -->` marker.
