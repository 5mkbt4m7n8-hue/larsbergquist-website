# larsbergquist-website

Lars Bergquist — Photography, Fine Art & Print Store

## v0.5 — publiserbart bildegalleri

Nettsiden er en statisk HTML-side. De fire eksisterende designstilene (Nordic, Dark, Editorial, Immersive) er beholdt.

### Publiser fotografier

1. Legg optimaliserte JPEG-, WebP-, PNG- eller AVIF-bilder i mappen `images/` i GitHub (opprett mappen ved første bilde).
2. Åpne `gallery.json` og legg til ett objekt per fotografi i `images`-listen, for eksempel:

```json
{
  "version": 1,
  "images": [
    {
      "title": "Microverse No. 001",
      "category": "Microverse",
      "src": "images/microverse-001.webp"
    }
  ]
}
```

3. Commit filene. Etter at nettstedet er publisert med GitHub Pages, blir bildene synlige for alle besøkende. Stier må være relative og begynne med `images/` eller `assets/`. Støttede kategorier: `Microverse`, `Abstract details`, `Nature`, `Other`.

**Viktig:** `gallery.json` er tom inntil ekte fotografier er lagt til. Da vises de eksisterende demoplassholderne. Ingen bilder er lastet opp av denne endringen.

### Lokalt Gallery Studio

Opplasting via «Test bilder lokalt» er kun forhåndsvisning på den aktuelle enheten. Den lagrer bilder i IndexedDB, **ikke** i GitHub, og erstatter midlertidig det publiserte galleriet på denne enheten. «Fjern lokale testbilder» viser det publiserte galleriet igjen. Design Studio lagrer også innstillinger lokalt.

### Kontroll før lansering

- Kontroller alle fire designstilene og mobilvisning.
- Test bildefilter, stor bildeviser og lokale testbilder.
- Verifiser at `gallery.json` og bildefilene kan lastes fra den publiserte adressen.
- Butikk og betaling er fortsatt kun demo.
