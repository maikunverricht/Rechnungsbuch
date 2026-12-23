# Rechnungsbuch

Macht aus gebuchter Zeit Rechnungen: Entwurf, Festschreibung, offene Posten, Druck und Factur-X.

Live: <https://maikunverricht.github.io/Rechnungsbuch/>, eingebettet im [Kontor](https://github.com/maikunverricht/Kontor).

## Aufbau

- Eine einzige `index.html` mit CSS und JavaScript darin. Kein Build, kein Paketmanager, kein Server.
- Daten bleiben im Browser des Geräts oder in einer Datei, die der Nutzer selbst verknüpft.

## Daten

- Eigener Bestand: `wb-rechnungsbuch-data`. Stammdaten kommen aus dem Auftragsbuch, Zeiten aus der Stempeluhr.
- Stundensatz: Es gilt der Satz, der heute im Auftragsbuch steht, erst der des Auftrags, dann der des Auftraggebers. Der beim Buchen gespeicherte Satz zählt nur, wenn das Auftragsbuch keinen kennt.
- Stunden × Stundensatz muss immer den angezeigten Betrag ergeben. Bei verschiedenen Sätzen getrennte Zeilen bilden. Siehe `satzVon`; die Stempeluhr rechnet genauso, Änderungen in beiden Repos machen.
- Neuer Speicherschlüssel oder neue Datenbank: in der Sicherung des Kontors eintragen (siehe `CLAUDE.md` im Kontor-Repo), sonst fehlen die Daten in „Alles sichern“.

## Aussehen

- Vor jeder Arbeit an der Oberfläche den Skill `werkbank-stil` lesen: im Kontor-Repo unter `.claude/skills/werkbank-stil/SKILL.md` ([online](https://github.com/maikunverricht/Kontor/blob/main/.claude/skills/werkbank-stil/SKILL.md)). Er ist die einzige Quelle für den gemeinsamen Stil, hier nichts davon wiederholen.
- Der CSS-Block „Werkbank-Leitstand · gemeinsamer Stil“ ist in allen Werkzeugen gleich. Eigenes gehört in den Teil „Anpassung für dieses Werkzeug“ darunter.

## Arbeitsweise

- Antworten, Oberflächentexte, Kommentare und Commits auf Deutsch.
- Vor jedem Merge Darstellung **und** Funktion im Browser testen: Rechner und iPhone-Breite, hell und dunkel. Das iPhone ist das wichtigste Handy. Wurde nur in Chromium getestet, das dazusagen, denn Safari verhält sich anders.
- `main` ist live: GitHub Pages liefert den Stand nach dem Merge aus, es dauert einige Minuten. Deshalb über Branch und Pull Request arbeiten.
- Das Repo ist öffentlich. Keine echten Kunden-, Personal- oder Lohndaten, Stundensätze, Schlüssel oder Zugänge einchecken, auch nicht als Beispiel.
- Bei größeren Wünschen zuerst die offenen Punkte klären, dann bauen.
