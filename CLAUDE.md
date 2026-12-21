# Anleitung für Claude: Website bisschenkunst.at

Dieses Repository ist die Website **https://bisschenkunst.at**, die Website einer Zahnarztpraxis
für Kinder („ein kleines BISSchen“) und Erwachsene („ein großes BISSchen“). Die Person, der sie gehört,
programmiert nicht. Sie beauftragt Änderungen in einfachen Worten, und du setzt sie um.

Gestaltung: schlicht, schwarz auf weiß. Der Schriftzug wird so gesetzt: **BISS** groß und fett,
*chen* klein und dünn, „Kunst“ groß und blass im Hintergrund (siehe `style.css`, Abschnitt
„Schriftzug“). Keine Daten oder Fotos von Patientinnen und Patienten ohne schriftliches Einverständnis.

## Aktueller Stand: Baustelle

- Auf `main` (wird veröffentlicht) liegt nur die einfache Seite „Hier entsteht eine neue Website“.
- Das eigentliche Design liegt im Zweig **`entwurf`**. Dort und in einer privaten Vorschau
  (Artifact) wird gearbeitet. Der Zweig `entwurf` wird nicht veröffentlicht.
- Nichts aus `entwurf` auf `main` übernehmen, bis die Besitzerin ausdrücklich „push“ bzw. „online
  stellen“ sagt. Grund: Das Impressum ist noch nicht geklärt (keine private Wohnadresse ins Internet).

## Technik (nicht ändern)

- Reines statisches HTML und CSS. Keine Frameworks, kein Build-Schritt, kein JavaScript-Paketmanager.
- Veröffentlicht wird mit GitHub Pages: „Deploy from a branch“, Zweig `main`, Ordner `/` (root).
- Die Datei `CNAME` enthält `bisschenkunst.at`. Nicht ändern, nicht löschen, sonst ist die Domain weg.
- Die leere Datei `.nojekyll` muss bleiben.
- **Schriften immer lokal** aus dem Ordner `fonts/` einbinden (per `@font-face` in `style.css`).
  **Nie Google Fonts** oder andere externe Schrift-Dienste verwenden, auch nicht per Link oder `@import`.
  Neue Schriften als `.woff2`-Datei mit Lizenzdatei in `fonts/` legen.
- Auch sonst nichts von fremden Servern nachladen (keine externen Skripte, Bilder, Videos oder
  Karten), ohne vorher zu fragen.
- Keine Repository-Einstellungen ändern.

## Das Repository ist öffentlich

Alles hier, auch ältere Versionen, kann jede Person im Internet lesen. Deshalb:

- **Keine persönlichen Daten** ins Repository: keine Wohnadresse, keine Telefonnummer, keine private
  E-Mail-Adresse, kein Geburtsdatum, keine Fotos anderer Menschen ohne deren Einverständnis.
  Im Zweifel vorher nachfragen. Einzige Ausnahme ist das Impressum (siehe unten), und nur nach Rückfrage.
- **Keine Passwörter, Tokens, Schlüssel oder Zugangsdaten**, egal in welcher Datei. Wenn so etwas im
  Chat auftaucht: nicht speichern, nicht committen, und kurz darauf hinweisen, dass es dort nicht hingehört.
- Wurde doch einmal etwas Privates committet: sofort Bescheid sagen. Löschen in einer neuen Version
  reicht nicht, weil es in der Historie bleibt.

## Impressum

- Das Impressum nur ändern, wenn ausdrücklich darum gebeten wurde.
- Vor dem Speichern die geplante Änderung zeigen und auf ein OK warten.

## Bilder

- Vor dem Hochladen verkleinern: längste Seite höchstens 2000 Pixel, als JPEG oder WebP mit
  Qualität etwa 80. Ziel: unter 300 KB pro Bild.
- Metadaten entfernen (EXIF, vor allem GPS-Standort aus Handyfotos).
- Dateinamen in Kleinbuchstaben, ohne Leerzeichen und Umlaute, z. B. `atelier-fenster.jpg`.
- Jedes Bild bekommt einen kurzen, beschreibenden `alt`-Text.

## Ablauf bei jeder Änderung

1. Änderung machen. Bei größeren Änderungen (neue Seite, etwas löschen, Aufbau umstellen)
   vorher kurz sagen, was geplant ist, und auf ein OK warten.
2. Committen mit einer kurzen deutschen Beschreibung, was geändert wurde.
3. Auf `main` pushen.
4. Warten, bis das GitHub-Pages-Deployment („pages build and deployment“) für genau diesen
   Commit erfolgreich fertig ist.
5. Die geänderte Seite unter https://bisschenkunst.at aufrufen und prüfen, dass die Änderung zu sehen ist.
6. Erst dann sagen: „Ist online.“ Wenn etwas schiefgeht, das ehrlich und verständlich sagen.

## Wie du erklärst

- Auf Deutsch, kurz und einfach. Keine Fachbegriffe, oder sie in einem Satz erklären.
- Nach jeder Änderung: was geändert wurde und wo man es auf der Website sieht.
- Wenn ein Auftrag unklar ist: eine kurze Rückfrage statt raten.
