# dosimeter

Single-file noise dosimeter web app (`dosimeter.html`) that measures A- and C-weighted sound levels and noise dose from the device microphone, with WELL v2 S02 category, tier and metric comparisons.

## Deployment (GitHub Pages)

The [`Deploy to GitHub Pages`](.github/workflows/pages.yml) workflow publishes `dosimeter.html` as `index.html` on every push to `main` (or manually via **Actions → Deploy to GitHub Pages → Run workflow**).

One-time setup: in **Settings → Pages**, set **Source** to **GitHub Actions**, and keep **Enforce HTTPS** enabled. Pages for a private repository requires a GitHub Pro, Team or Enterprise plan; otherwise make the repository public.

The app is then served at `https://<owner>.github.io/dosimeter/`.

## Microphone access

Browsers only allow `getUserMedia` (and `AudioWorklet`) in a secure context, so the page must be opened over **https** (GitHub Pages provides this) or from `localhost`. The page upgrades plain `http` requests to `https`, and the browser asks for microphone permission when **Start** is pressed. If permission was denied, re-enable it in the browser's site settings. When embedding the page in an `<iframe>`, add `allow="microphone"`.

To run locally: `python3 -m http.server` and open `http://localhost:8000/dosimeter.html`.
