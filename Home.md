# News-Taker

Persönlicher, deterministischer Newstracker — kein KI-Agent, keine
Zusammenfassung, keine Prognose. Dieselben Feeds ergeben dasselbe Board.

**Live:** https://lossgehtgit.github.io/newstaker/
**Repo:** https://github.com/lossgehtgit/newstaker

## Diese Wiki

- **[[Technische-Referenz]]** — wie das Board entsteht, Quellen, Befehle,
  Betrieb (lokal + Cloud), Architektur, Tests. Die Bedienungsanleitung.
- **[[Sitzungsverlauf]]** — die vollständige Chronik der Bausitzung: Auftrag,
  Recherche, gefundene und behobene Bugs, der unabhängige Audit, die
  Cloud-Umstellung, die Marktübersicht-Anforderung, das Security-Cleanup und
  die spätere Konto-Umbenennung. Ein Übergabedokument, keine Bedienungs-
  anleitung — für „was ist hier eigentlich passiert und warum".

## Kurzfassung für den eiligen Blick

- **Backend:** Python 3 + SQLite, RSS/Atom/RSS1-Einlesen aus 21 Quellen (47
  Feeds) — Pflicht erfüllt: Handelsblatt, Tagesschau, Spiegel. IDF-Jaccard-
  Clustering, fünfkomponentiges Ranking, dreistufige Bildgarantie,
  Open-Meteo-Wetter, FTS5-Volltextsuche.
- **Frontend:** Entwurf 1a (Raster) mit Wetterkarte und Themen-Pills aus 1b,
  ohne Nummerierung, Bild bei jeder Schlagzeile. Zwei Varianten: lokaler
  Live-Server (`web/`) und statische Cloud-Version (`docs/`, GitHub Pages).
- **Marktübersicht:** ETFs und Einzelaktien, Tagespreis + 3-Jahres-
  Veränderung — reine Kennzahlen, keine Anlageempfehlung. Automatische
  Dividendenprüfung gegen echte Kursdaten.
- **Automatisierung:** GitHub Actions holt alle 30 Minuten frische Feeds,
  unabhängig davon ob der Mac läuft oder schläft.
- **63 Tests**, keine Netzabhängigkeit im Testlauf.
