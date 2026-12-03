# Kraft Signatur

Lag en digital signatur som PNG med gjennomsiktig bakgrunn. Tegn den med finger eller penn, eller ta bilde av signaturen på papir, så fjernes bakgrunnen automatisk. Eksporter i riktig størrelse for Excel, skjema og PDF, og del den rett fra mobilen.

- **Nettside:** <https://ranheimkraft.no/signatur/>
- **Forhåndsvisning:** <https://ranheimgeriljatv.github.io/Kraft-Signatur/>
- **Teknologi:** HTML, CSS og JavaScript uten byggesteg. Installerbar app (PWA).

> **Status:** v1.1.0. Nettsiden henter nye versjoner innen 3 timer etter at de er pushet til `main`.

## Personvern

Alt skjer i nettleseren. Bilder og signaturer sendes ikke til noen server. Lagrede signaturer ligger bare i nettleseren på denne enheten. Bruk sikkerhetskopi (`.json`) for å flytte dem mellom PC og telefon. Siden teller sidevisninger med Umami når den ligger på ranheimkraft.no.

## Funksjoner

- **Tegn:** tykkelse, farge (svart, mørkeblå eller egen), hjelpelinje, «kun penn» (ignorerer håndflaten), angre og gjør om.
- **Fullskjerm:** hele skjermen blir tegneflate. I høydeformat roteres flaten 90° automatisk, og «Roter» bytter retning. «Ferdig», tilbake-knappen eller Esc lukker.
- **Importer bilde:** ta bilde eller velg fil, dra og slipp, eller lim inn med Ctrl+V. Bakgrunnen fjernes automatisk med styrke, kantmykhet og fjerning av småflekker, og du kan velge utsnitt, strekfarge og rotere.
- **Eksport:** PNG (gjennomsiktig) eller JPG (hvit bakgrunn). Størrelser: flat celle 600 × 60 (standard), Excel-celle 600 × 120, høy celle 600 × 200, skjema/PDF 900 × 300, stor 1600 × 500, full oppløsning eller egendefinert. Luft rundt signaturen kan justeres.
- **Del, last ned og kopier bilde.** Del-knappen (Quick Share, AirDrop m.fl.) krever `https://`.
- **Mine signaturer:** lagres lokalt, med sikkerhetskopi og gjenoppretting.
- **Installerbar og offline:** `manifest.webmanifest` og `sw.js` (nettverk først, cache som reserve).

## Filer

| Fil | Innhold |
| --- | --- |
| `index.html` | Siden |
| `style.css` | Stiler |
| `app.js` | Tegning, bildeimport, eksport, bibliotek og service worker-registrering |
| `manifest.webmanifest` | Appinformasjon for installasjon |
| `sw.js` | Offline-cache (nettverk først) |
| `icon.svg` | Ikon |
| `bjorn.webp` | Isbjørnen i toppen |

Alle stier er relative, så siden virker både på GitHub Pages og under `ranheimkraft.no/signatur/`.

## Søkeord

Søk siden skal vinne (brukt i tittel, overskrift, beskrivelse og «Spørsmål og svar», se `CLAUDE.md` avsnitt 2c):

1. lage digital signatur
2. signatur med gjennomsiktig bakgrunn
3. fjerne bakgrunn fra signatur
4. signatur til Excel
5. digital signatur på mobil

## Lokalt oppsett

```bash
# Python innebygd webserver (service worker krever http://localhost eller https)
python -m http.server 8000
```

Åpne [http://localhost:8000](http://localhost:8000).

## Publisering

Nettsiden ranheimkraft.no henter dette repoet fra `main` hver 3. time (og ved behov) og kopierer det til `signatur/`. Ikke rediger filene der. Se `CLAUDE.md` for arbeidsreglene.
