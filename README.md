# Loodgietersbedrijf De Waterlijn — website

Statische one-pager. Geen build-stap, geen dependencies.

## Online zetten via Netlify

1. Ga naar [app.netlify.com](https://app.netlify.com) → **Add new site** → **Import an existing project**.
2. Kies **GitHub** en selecteer deze repo (`loodgieter-demo`).
3. Laat de instellingen staan zoals Netlify ze voorstelt:
   - Build command: *leeg*
   - Publish directory: `.`
   (Deze staan ook al in `netlify.toml`.)
4. **Deploy site**. Binnen een minuut staat de site live op een `*.netlify.app`-adres.
5. Eigen domein koppelen: **Domain settings** → **Add a domain**.

Elke `git push` naar `main` zet automatisch een nieuwe versie live.

## Aanpassen

- Teksten en contactgegevens: `index.html`
- Kleuren en opmaak: `css/`
- Het contactformulier gaat via [formsubmit.co](https://formsubmit.co) — pas het
  `action`-adres in `index.html` aan naar het e-mailadres van de klant.
