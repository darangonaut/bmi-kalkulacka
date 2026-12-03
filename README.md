# BMI Kalkulačka

A single-file BMI calculator drawn as a balance-beam scale, with a body-fat estimate. Live, reactive (no "calculate" button), installable as a PWA. UI in Czech.

**Live:** [bmi.markuska.cz](https://bmi.markuska.cz)

## Features

- **Live BMI** from height (cm) + weight (kg) — updates as you type
- **Balance-beam scale** — a brass poise slides along an enamel-coloured beam (15–40) to your BMI
- **WHO category** (Podváha / Normální váha / Nadváha / Obezita I.–III. stupně) with a short explanation
- **K normální váze** — how many kg up or down to the nearest normal BMI
- **Healthy weight range** for your height (BMI 18.5–25)
- **Body-fat estimate** (adults 18+ only; children get a note that BMI needs age percentiles) — optional sex + age inputs feed the **Deurenberg formula** (`%fat = 1.2·BMI + 0.23·age − 10.8·sex − 5.4`), with sex-specific ACE categories
- **Caveat for muscular people** — BMI can't tell muscle from fat, so it overestimates for bodybuilders / strength athletes; body-fat % or waist is more telling
- **PWA** — installable, works offline
- No backend, no build step

## Stack

Single `index.html` — vanilla JS + CSS, no dependencies or CDN; self-hosted Barlow + Barlow Condensed (`fonts/`, latin + latin-ext), light + dark mode (follows the system). Categories follow WHO (18.5 / 25 / 30 / 35 / 40). Look: an old shop scale — brass poise, enamel category colours, condensed numerals.

## File structure

- `index.html` — the whole app (markup, vanilla JS, styles)
- `manifest.json`, `sw.js` — PWA manifest + service worker (cache `bmi-v4`, includes the fonts; bump the version on every change)
- `fonts/` — self-hosted Barlow woff2 files
- `favicon.svg`, `favicon-16/32.png`, `apple-touch-icon.png`, `icon-192/512.png` — icon set (gauge motif)
- `bin/generate-favicons.php` — regenerates the PNG icons from the gauge motif (PHP GD, no external tooling)

## Development

```bash
git clone https://github.com/darangonaut/bmi-kalkulacka.git
cd bmi-kalkulacka
python3 -m http.server 8765   # then open http://localhost:8765
```
Edit `index.html` directly — no build, no dependencies to install.

## Deploy

Static deploy on the Oracle VM (git clone into `/var/www/bmi/public`, nginx vhost, certbot). Update = `git pull` on the server:

```bash
ssh markuska 'cd /var/www/bmi/public && sudo -u bmi git pull -q'
```

See `~/vyvoj/DEPLOY.md` section A.

## Note

BMI and the body-fat figure are **orientational estimates**, not a medical diagnosis.

## License

MIT
