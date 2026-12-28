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

## v0.6 — eksporter eksisterende bilder uten passord

I **Gallery Studio** kan du trykke **«Last ned publiseringspakke (.zip)»**. Dette lager en ZIP-fil med `gallery.json` og en `images/`-mappe av bildene som allerede ligger lokalt i nettleseren. Tittel, kategori og rekkefølge beholdes.

Pakk ut ZIP-filen. Last opp `images/`-filene og `gallery.json` til repository-roten på GitHub, og commit. **OBS:** Hvis du allerede har publiserte bilder, erstatter den eksporterte `gallery.json` listen med de lokale bildene; slå sammen listene manuelt før publisering dersom du vil beholde begge. ZIP-filen publiseres ikke automatisk, og inneholder ingen GitHub-tilgangsnøkler.

**Ingen passord eller GitHub-token i den offentlige nettsiden.** Direkte publisering fra nettsiden krever senere en sikker autentisert løsning. Bruk gjerne samme nettleser/enhet som du opprinnelig lastet bildene inn på.

ZIP-filen inneholder bilder konvertert til JPEG (maks 2000 px på lengste side fra eksisterende lokal forhåndsvisning), ikke originalfiler i full oppløsning. Behold originalfilene for fine-art prints.
