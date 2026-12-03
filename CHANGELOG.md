# Endringslogg

Alle viktige endringer i dette prosjektet dokumenteres i denne filen.

Formatet er basert på [Keep a Changelog](https://keepachangelog.com/no/1.0.0/),
og prosjektet følger [Semantic Versioning](https://semver.org/lang/no/).

## [Unreleased]

## [1.1.0] - 2026-12-03

### Lagt til

- Signeringsmodus i fullskjerm med egen verktøylinje (angre, gjør om, slett, tykkelse, farge, roter og ferdig). I høydeformat roteres tegneflaten 90°, så signaturen får den lange siden av skjermen. Virker også på iPhone og med rotasjonslås.
- Størrelsene «Flat celle» 600 × 60 og «Excel-celle» 600 × 120, med tips om radhøyde i Excel.
- «Spørsmål og svar», sidetittel, beskrivelse, Open Graph og strukturerte data for søk.
- Lenke tilbake til ranheimkraft.no og isbjørnen i toppen.

### Endret

- Nytt utseende i samme stil som ranheimkraft.no: mørk bakgrunn, Syne og Plus Jakarta Sans, lime aksentfarge og nytt appikon.
- Standard størrelse er nå «Flat celle», og standard luft rundt signaturen er 0 %.
- Eksisterende streker sentreres (og krympes bare ved behov) når tegneflaten endrer størrelse.
- Biblioteket bygges uten `innerHTML`.

## [1.0.0] - 2026-12-02

### Lagt til

- Signaturverktøy: tegn signaturen med finger eller penn, eller importer et bilde av signaturen på papir.
- **Tegn:** tykkelse, farge (svart, mørkeblå og egen), hjelpelinje, «kun penn» som ignorerer håndflaten, angre og gjør om, og fullskjerm.
- **Importer bilde:** ta bilde eller velg fil (også dra og slipp, og lim inn med Ctrl+V). Bakgrunnen fjernes automatisk, med utsnitt, styrke, kantmykhet, fjerning av småflekker, strekfarge og rotering.
- **Eksport:** PNG med gjennomsiktig bakgrunn eller JPG med hvit bakgrunn, størrelser for Excel-celle, skjema/PDF og stor, full oppløsning eller egendefinert størrelse, og justerbar luft rundt signaturen.
- **Del** (Quick Share, AirDrop m.fl.), last ned og kopier bilde.
- **Mine signaturer:** lagring i nettleseren, med sikkerhetskopi og gjenoppretting som `.json`.
- Installerbar app (PWA) som virker uten nett etter første besøk.
- Prosjektoppsett med arbeidsregler (`CLAUDE.md`), `.gitignore` og `.gitattributes`.

[Unreleased]: https://github.com/RanheimGeriljaTV/Kraft-Signatur/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/RanheimGeriljaTV/Kraft-Signatur/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/RanheimGeriljaTV/Kraft-Signatur/releases/tag/v1.0.0
