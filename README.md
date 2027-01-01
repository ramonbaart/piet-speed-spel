# Piet Speed Spel

A 3D slot car race for up to six players in the browser.

| File | What it is |
|---|---|
| `index.html` | The whole game |
| `config.js` | Your Firebase settings |
| `database.rules.json` | Access rules, to paste into Firebase |
| `cijfers.html` | Private page with visitor numbers, behind a Google login |

## Online racing

1. In Firebase, switch on **Authentication > Anonymous**.
2. Create a **Realtime Database** in locked mode.
3. Paste `database.rules.json` into **Realtime Database > Rules** and publish.
4. Put your `firebaseConfig` values, including `databaseURL`, in `config.js`.

Without these settings the game still works for one player.

## Putting it online

In the repository, open **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
