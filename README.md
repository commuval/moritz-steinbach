# moritz-steinbach.de

Einseitige Landingpage für die KI-Beratung, auf Deutsch und Englisch. Statisches HTML,
keine Build-Pipeline, kein Framework.

Ausgeliefert wird der Branch `main` über **GitHub Pages** (daher die Datei `CNAME`);
davor hängt Cloudflare als Proxy für DNS und TLS. Wichtig: GitHub Pages wertet die Datei
`_headers` **nicht** aus — die Security-Header und die Cache-Regeln darin sind derzeit
wirkungslos. Sie stehen hier als Vorlage: entweder als Response-Header-Transformationsregel
in Cloudflare eintragen oder das Projekt auf Cloudflare Pages umziehen, wo `_headers`
direkt greift. Ändert sich das Hosting, muss Punkt 2 der Datenschutzerklärung in beiden
Sprachen mit geändert werden.

## Dateien

```
index.html          die Seite auf Deutsch        en/index.html          auf Englisch
impressum.html                                   en/legal-notice.html
datenschutz.html                                 en/privacy.html
danke.html          nach der Terminbuchung       en/thank-you.html

css/site.css        alle Stile für alle Seiten, einschließlich @font-face
js/site.js          Consent-Banner, Google-Tag, Terminfenster, Kampagnen-Parameter
js/reveal.js        Einblenden beim Scrollen
js/danke.js         meldet die Buchung, falls Calendly auf danke.html weiterleitet
favicon.svg
fonts/              Inter Tight, selbst gehostet, auf Latin und die Stärken 400 bis 600
                    reduziert (23 KB); Lizenz in OFL.txt
images/             Porträt (800 und 480 px), Kundenlogos in einer Farbe,
                    vorschau-de.jpg und vorschau-en.jpg für geteilte Links
images/moritz.webp  früheres Porträt, auf der Seite nicht mehr verwendet
_headers            Vorlage für Security-Header und Caching, siehe oben
CNAME               moritz-steinbach.de
```

Rund 140 KB für die erste Ansicht. Beim Laden geht keine Anfrage an einen fremden Server.

## Gestaltung

Schwarz, Weiß und zwei Grautöne. **Ocker (`--ocker`) ist der einzige Akzent** und steht nur
an drei Stellen: Buchungsknopf, erster Punkt in der schwarzen Kachel, 3 Minuten im
Zifferblatt. Kommt er öfter vor, verliert er seine Funktion.

Weil Farbe als Gliederung fehlt, übernehmen das andere Mittel: sehr große Überschriften,
schwarze Schrift für die Aussage und graue für die Erläuterung, ganze Abschnitte in Schwarz
oder Hellgrau, lange Erklärungen zum Aufklappen (`<details>`). Ausnahme: Der Text direkt
unter der Hauptüberschrift steht ganz in Schwarz und ist stattdessen in zwei Spalten geteilt.

Zusammensetzungen mit „KI-“ stehen in `<span class="nb">`, damit die Zeile nicht nach dem
Bindestrich umbricht.

## Zwei Sprachen

Jede deutsche Seite hat ein englisches Gegenstück unter `en/`. **Änderungen immer in beiden
Fassungen machen**, auch in den strukturierten Daten (`application/ld+json`) am Ende der
Startseiten. Der Umschalter DE/EN ist ein normaler Link; `js/site.js` hängt vorhandene
Kampagnen-Parameter an. Es gibt keine automatische Weiterleitung nach Browsersprache.
Rechtlich maßgeblich sind die deutschen Fassungen von Impressum und Datenschutzerklärung.

Die Angebote heißen auf Englisch: Initial assessment, AI Kick-off, One process, up and running
(Ein Ablauf bis zum Betrieb), AI Roadmap. Die letzten beiden sind Alternativen und stehen
deshalb beide unter Schritt 3. Preise und Dauer kommen auch in den häufigen Fragen vor.

## Zwei Dinge, die beim Ändern leicht kaputtgehen

**Der CSP-Hash.** In `_headers` steht unter `script-src` ein `'sha256-…'`. Er gehört zu
dem kleinen Skript im `<head>` beider Startseiten. Wird dieses Skript geändert, muss der
Hash neu berechnet werden, sonst blockiert der Browser es stillschweigend und die
Einblend-Effekte bleiben aus. Neuen Hash erzeugen:

```bash
python3 -c "import hashlib,base64,re,sys; s=re.search(r'<script>(.*?)</script>', open('index.html',encoding='utf-8').read(), re.S).group(1); print('sha256-'+base64.b64encode(hashlib.sha256(s.encode()).digest()).decode())"
```

**Die Cache-Stempel.** `/css/site.css?v=9`, `/js/site.js?v=8`, `/js/reveal.js?v=2`,
`/js/danke.js?v=3`. Nach einer Änderung die Zahl in allen HTML-Dateien erhöhen, die sie
einbinden, sonst sehen wiederkehrende Besucher die alte Fassung.

## Lokal ansehen

```bash
python3 -m http.server 8000
# http://localhost:8000 und http://localhost:8000/en/
```

## Veröffentlichen

`git push` auf `main`. GitHub Pages baut automatisch, nach etwa einer Minute ist die
Änderung live.

## Offen

- Impressum und Datenschutzerklärung juristisch prüfen lassen.
- Calendly kennt nur eine Sprache je Termin-Typ. Für ein englisches Buchungsfenster braucht
  es einen zweiten Termin-Typ und dessen Adresse in `en/index.html`.
