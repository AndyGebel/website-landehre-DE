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

Der Quellcode liegt auf `main`. GitHub Actions führt dort mit Node.js 24 einen
Clean-Install (`npm ci`) und `npm run build` aus und veröffentlicht ausschließlich
den Inhalt von `dist/` auf dem Branch `hostinger-static`.

Hostinger muss `hostinger-static` mit dem Root-Verzeichnis `public_html` deployen.
Der Branch `main` darf nicht direkt nach `public_html` kopiert werden: Er enthält
Astro-Quellcode, aber keine auslieferbare `index.html`.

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
