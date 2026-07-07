# Landehre Homepage landehre.de

Statische Astro-Website für `landehre.de` und den B2B-Relaunch von Landehre Christian Peschel.
Die Startseite ist auf Koriandersamen-Pulver Charge 4075 für Non-Food-B2B-
Anfragen ausgerichtet.

## Entwicklung

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Analytics

Microsoft Clarity wird zur Build-Zeit aktiviert, wenn
`PUBLIC_CLARITY_PROJECT_ID` in der Build-Umgebung gesetzt ist. Der Wert ist
öffentlich und wird in den Client-Bundle eingebettet.

Hostinger-Default:

- Framework: Astro
- Install command: `npm install`
- Build command: `npm run build`
- Output directory: `dist`
- Entry file: leer lassen

## Domain und Formular

Dieses Repository ist der Deploy-Stand für `https://landehre.de`. `landehre.com`
ist ein separater Webauftritt und darf in Canonicals, Sitemap, Formular-Redirects
und Kontaktlinks nicht als Ziel für diese Seite verwendet werden.

Das Anfrageformular nutzt FormSubmit:

- Formular-Empfänger: `info@landehre.de`
- Action: `https://formsubmit.co/info@landehre.de`
- Weiterleitung: `https://landehre.de/danke/`
- Zweck: B2B-Anfragen zu Muster, TDS, Laborprotokoll, Gebinde und Staffelpreis

## Kontakt

- E-Mail: `info@landehre.de`
- Telefon: `+49 1514 2495353`
- WhatsApp: `https://wa.me/4915142495353`
