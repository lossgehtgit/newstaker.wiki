# News-Taker — Sitzungsbericht

Zusammenfassung der gesamten Konversation, chronologisch, mit dem, was am Ende
tatsächlich läuft und was noch von lossgehtgit kommen muss. Geschrieben am Ende der
Bausitzung als Übergabedokument — kein Ersatz für `README.md` (die bleibt die
Bedienungsanleitung), sondern die Geschichte dahinter.

---

## 1. Auftrag

lossgehtgit hatte in Claude Design zwei Entwürfe für einen persönlichen Newstracker
gebaut (`News-Board.dc.html`, Varianten **1a Raster** und **1b Redaktion**)
und wollte daraus eine echte, funktionierende App machen:

- **Basis 1a**, mit vier Abweichungen: Wetterkarte aus 1b, Cluster-Übersicht
  aus 1b oben im Board, Themen-Pills aus 1b, **keine** Nummerierung vor den
  Meldungen, dafür **ein Bild bei jeder Schlagzeile**.
- **Deterministisch, kein KI-Agent** — keine Zusammenfassung, kein Ranking,
  keine Übersetzung durch ein Modell.
- **Pflichtquellen:** Handelsblatt, Tagesschau, Spiegel, dazu vergleichbar
  kreditible internationale Quellen.
- Aufklappbare Teaser, serverseitiger Gelesen/Gemerkt-Status, Volltextsuche.
- Betrieb: lokal auf dem Mac, mit automatischem Abruf.

## 2. Recherche vor dem Bau (Plan-Modus)

Bevor Code geschrieben wurde, wurde die Umgebung und jede Datenquelle live
geprüft, nicht angenommen:

- **Umgebung:** Python 3.14, `requests`+`certifi`, SQLite 3.50 mit FTS5 —
  aber **kein Node, kein npm, kein Docker**. Damit war der Stack
  vorgezeichnet: Python-Backend, statisches Frontend, kein Buildstep.
- **SSL-Falle gefunden:** `urllib.request` scheitert auf dieser Maschine an
  `CERTIFICATE_VERIFY_FAILED` (kein CA-Bundle verdrahtet). `requests`
  funktioniert. Ohne dieses Wissen hätte kein einziger Feed geladen.
- **47 Feeds über 21 Quellen einzeln getestet** (HTTP-Status, Item-Zahl,
  Bildquote): Handelsblatt, Tagesschau, Spiegel liefern zuverlässig; dazu
  FAZ, ZEIT, SZ, heise, BBC, NYT, Guardian, FT, WSJ, Al Jazeera, NPR,
  Economist, CNBC, Nature, Science, Quanta, Phys.org, Ars Technica.
  **Reuters und AP haben ihre öffentlichen RSS-Feeds abgeschaltet** (404/401)
  — anders als die Beispieldaten im Entwurf suggerierten.
- **Clustering-Schwelle kalibriert** an 484 echten Meldungen aus sieben
  deutschen Quellen: 0.34 ergab sich als der Wert, bei dem ausschließlich
  korrekte Mehr-Quellen-Gruppen entstehen.
- **Cross-Language-Clustering getestet und verworfen:** ein
  Eigennamen-Overlap-Verfahren über 302 deutsche und 247 englische Meldungen
  ergab 7 Kandidaten, davon nur 2 korrekt — der Rest Namenskoinzidenzen
  ("Donald Trump" an einem Tag in drei unabhängigen Geschichten). Deshalb
  clustert die App nur innerhalb einer Sprache.

Diese Rechercheergebnisse gingen unverändert in `config.py` und die
Code-Kommentare ein, damit die Begründung für jede Zahl nachvollziehbar
bleibt.

## 3. Backend (deterministische Pipeline)

Aufgebaut in `newstaker/`:

| Datei | Zweck |
|---|---|
| `config.py` | Quellen-Registry, Themen, Ranking-Gewichte, Cluster-Schwellen, Marktkandidaten |
| `fetch.py` | HTTP über `requests`, conditional GET (ETag/Last-Modified), Höflichkeitspause pro Host |
| `feedparse.py` | RSS 2.0, Atom **und** RSS 1.0/RDF (für Nature/Science, nachträglich ergänzt, als der erste Test dort 0 Items lieferte) |
| `normalize.py` | Kanonische URL, Kicker-Strip, Umlautfaltung, leichte Endungsnormalisierung fürs Clustering |
| `cluster.py` | IDF-gewichtete Jaccard-Ähnlichkeit + Containment-Kriterium + Union-Find |
| `rank.py` | Fünf-Komponenten-Scoring (Quellen-Tier, Cluster-Größe, Feed-Position, Aktualität, Thema) |
| `images.py` | Dreistufige Bildgarantie: Feed-Bild → `og:image` → generierte SVG-Kachel |
| `weather.py` | Open-Meteo, WMO-Code → Symbol |
| `markets.py` | ETFs/Aktien-Kennzahlen (siehe Abschnitt 8) |
| `store.py` | SQLite-Schema, FTS5-Suche, Status-Persistenz |
| `pipeline.py` | Verdrahtet alles zu `refresh()`/`rebuild()`/`build_board()` |
| `server.py` | JSON-API + statische Auslieferung für die lokale Live-Version |
| `export.py` | Statischer Export nach `docs/` für die Cloud-Version (kam später dazu, siehe Abschnitt 7) |

**Zwei echte Bugs wurden während des Baus gefunden und behoben, nicht nur
behauptet:**

1. Dieselbe Meldung stand oft in mehreren Feeds einer Quelle (z. B.
   Tagesschau `index` und `ausland`) mit unterschiedlichem Thema. "Letzter
   Feed gewinnt" machte das Ergebnis von der Abrufreihenfolge abhängig —
   `fetch` und `rebuild` kamen zu verschiedenen Boards. Behoben durch einen
   festen `feed_rank` aus der Konfiguration statt Verarbeitungsreihenfolge.
2. `strip_kicker()` zerschnitt echte Inhalte: aus "Waldbrände in Frankreich:
   110.000 evakuiert" wurde "110.000 evakuiert", wodurch die Meldung ihre
   Geschwister im Clustering nicht mehr fand. Behoben, indem nur noch
   Ein-bis-Zwei-Wort-Präfixe (echte Ressortkürzel) abgeschnitten werden.

Beide Fehler wurden durch einen echten Determinismus-Test aufgedeckt
(`fetch` zweimal gegen `rebuild` verglichen), nicht durch Code-Lesen.

## 4. Frontend

`web/index.html` + `web/app.css` + `web/app.js`, vanilla JS ohne Buildstep.
Maße, Farben, Typografie 1:1 aus `News-Board.dc.html` (1a) übernommen:
Fläche `#f0eee9`, Karte `#fff`, Akzent `#2f5d3a`, Mono `IBM Plex Mono`.
Wetterkarte und Themen-Pills aus 1b übernommen. Bild bei jedem Aufmacher
(16:10) und jeder Kurzmeldung (72×72), keine Nummerierung.

Im Browser (Claude-Browser-Pane) durchgeklickt und dabei zwei
Layout-Bugs gefunden und behoben:
- `[hidden]` wurde von einer späteren `display:flex`-Regel überschrieben →
  Suchansicht blieb sichtbar. Fix: `[hidden]{display:none!important}` an
  den Anfang des Stylesheets.
- Die Kurzmeldungen-Zeile (86px Bild + zwei 36px-Aktionsspalten) ließ zu
  wenig Platz für die Schlagzeile. Fix: Aktionsknöpfe in die Metazeile
  verschoben, Bild auf 72px verkleinert.

## 5. Tests

`tests/test_newstaker.py`, aktuell 61 Tests, keine Netzabhängigkeit im
Testlauf. Deckt unter anderem ab: Reproduzierbarkeit des Boards (fester
`now=`-Zeitpunkt, da die Aktualitätskomponente sich sonst zwischen zwei
Läufen legitim ändert), die live kalibrierten Cluster-Positivfälle, den
Negativfall "zwei unabhängige Trump-Meldungen dürfen nicht verschmelzen",
die Bildgarantie, Vollständigkeit des WMO-Codes, Umlaut-Suche, und (später
ergänzt) die Dividenden-/Historie-Filter der Marktübersicht.

Ein Satz Tests mit hartcodiertem Datum (`Sat, 25 Jul 2026`) fing an,
grundlos zu scheitern, als das reale Datum vier Tage weiterrückte (das
48-Stunden-Board-Fenster fiel aus dem Fixture-Zeitraum). Behoben, indem die
Feed-Fixtures ihr Datum relativ zur tatsächlichen Ausführungszeit erzeugen
statt es fest einzuprogrammieren.

## 6. Automatischer Abruf, lokal

`scripts/com.newstaker.fetch.plist` — launchd-Job, alle 30 Minuten,
`RunAtLoad`. lossgehtgit hat ihn selbst installiert (bestätigt über
`launchctl list` und den Zeitstempel in `var/fetch.log`).

## 7. Umstellung: Cloud-Aktualisierung

lossgehtgit fragte, ob sich die News auch aktualisieren, wenn der Mac schläft.
Nach Abwägung dreier Optionen (Mac wachhalten / eigener Server / GitHub
Actions) entschied sie sich für **GitHub Actions als Cron-Abruf**:

- `newstaker/export.py` — neues Modul, schreibt dieselbe deterministische
  Pipeline als statisches JSON (`docs/data/board.json`,
  `weather.json`, `markets.json`, `search.json`, `meta.json`) plus
  vorgerenderte SVG-Kacheln unter `docs/tiles/`. Prunet dabei alte Kacheln
  außerhalb des 7-Tage-Suchfensters, damit das Verzeichnis nicht über Monate
  unbegrenzt wächst.
- `docs/index.html` + `docs/app.css` + `docs/app.js` — funktional identische
  zweite Frontend-Variante, die statt API-Aufrufen die JSON-Dateien liest
  und Gelesen/Gemerkt in `localStorage` statt in einer Datenbank hält (**der
  bewusste Kompromiss:** Mac und iPhone zeigen auf der Cloud-Version nicht
  mehr denselben Status).
- `.github/workflows/update.yml` — Cron alle 30 Minuten + manueller Trigger
  + Trigger bei Code-Push, committet `docs/` zurück ins Repo, nur wenn sich
  etwas geändert hat.
- `requirements.txt` für den GitHub-Runner.

Beide Frontend-Varianten wurden im Browser gegeneinander geprüft (identisches
Bild, keine Konsolenfehler).

## 8. Marktübersicht (nachträgliche Anforderung)

Mitten im Bau kam ein neuer Wunsch: die "Themen des Tages"-Übersicht oben im
Board fand lossgehtgit unverständlich und wollte stattdessen eine kleine
Aktienübersicht — ETFs in einer Box, Einzelaktien in der anderen, mit Fokus
auf Wachstum, passend zu ihrem Anlagestil (langfristig, nicht-dividenden-
ausschüttend).

**Wichtige Einschränkung von mir aus, klar kommuniziert:** "vielversprechend
für die Zukunft" ist eine Prognose, die weder deterministisch berechenbar
noch etwas ist, das ich als Empfehlung aussprechen darf. Stattdessen: reine,
berechnete Kennzahlen aus echten Kursdaten (Tagespreis + Veränderung über
`MARKETS_LOOKBACK_YEARS`, aktuell 3 Jahre), **keine Bewertung, keine
Kaufempfehlung**.

- Datenquelle: die inoffizielle Yahoo-Finance-Chart-API (kein Key nötig,
  aber auch keine dokumentierte, garantierte Schnittstelle — ein
  `quoteSummary`-Endpunkt wurde zuerst versucht, verlangt inzwischen Auth
  (401) und wurde verworfen zugunsten des funktionierenden Chart-Endpunkts).
- **"Regelbasiert" heißt konkret:** `newstaker/markets.py` prüft bei jedem
  Abruf die tatsächliche Dividendenhistorie der letzten drei Jahre
  (`events=div`) gegen `config.CANDIDATE_ETFS`/`CANDIDATE_STOCKS` — zahlt
  ein Titel auch nur einmal Dividende, fliegt er automatisch raus. Live
  getestet: EQQQ, VFEM, ASML, BKNG, CRM und INTU wurden dadurch korrekt
  ausgeschlossen (sie zahlen inzwischen Dividende — reines Gedächtnis hätte
  das nicht zuverlässig erfasst, z. B. begannen Meta/Alphabet erst 2024
  damit).
- Ranking: je Box die `MARKETS_TOP_N` (5) mit der größten 3-Jahres-Kurs-
  steigerung unter den verbliebenen, tatsächlich dividendenfreien Titeln.
- Die alte Cluster-Strip-UI (HTML/CSS/JS) wurde in **beiden** Frontend-
  Varianten vollständig entfernt und durch die zwei Markt-Boxen ersetzt; die
  "+N Quellen"-Badges pro Artikel blieben erhalten, nur die eigenständige
  Themen-Übersicht ganz oben ist weg.

## 9. Git-Repository

Lokal initialisiert, ein Commit (`d38a86e`, 296 Dateien), Branch `main`,
Arbeitsverzeichnis sauber. **Kein Remote gesetzt, nichts gepusht** — auf
diesem Mac sind keine GitHub-Zugangsdaten hinterlegt (kein `gh`, keine
SSH-Keys, kein Keychain-Eintrag für github.com; geprüft, nicht vermutet).
Das ist der aktuelle Stillstandspunkt: lossgehtgit hat ein Repo unter dem Namen
`livanderson-sketch` (bestätigt als ihr GitHub-Nutzername) angelegt, aber
weder den genauen Repo-Namen noch Öffentlich/Privat mitgeteilt — die
öffentliche GitHub-API listet unter diesem Nutzernamen aktuell keine
öffentlichen Repos.

## 10. Was fehlt, um vollständig zu funktionieren

Zwei Kategorien: was nur lossgehtgit erledigen kann, und was ein bekanntes,
akzeptiertes Restrisiko ist.

**Nur von lossgehtgit (kein Zugang, keine Berechtigung, die ich umgehen dürfte):**

1. Exakten Repo-Namen und Sichtbarkeit (öffentlich/privat) mitteilen, oder
   direkt selbst pushen:
   ```
   git remote add origin https://github.com/livanderson-sketch/<repo-name>.git
   git branch -M main
   git push -u origin main
   ```
2. **Settings → Pages** → Branch `main`, Ordner `/docs` — sonst liefert
   GitHub nichts aus.
3. **Settings → Actions → General** → "Read and write permissions" — sonst
   darf der Cron-Job `docs/` nicht zurückschreiben, jeder Lauf schlägt beim
   Push-Schritt fehl.
4. Falls das Repo privat ist: entweder auf öffentlich stellen (GitHub Pages
   und Actions sind dann kostenlos) oder einen bezahlten GitHub-Plan nutzen.

**Bekannte Restrisiken (bewusst in Kauf genommen, im README dokumentiert):**

- Die Yahoo-Finance-Chart-API ist inoffiziell — fällt sie aus, bleibt
  einfach der letzte erfolgreiche Marktstand stehen, kein Absturz, aber
  auch keine Garantie.
- Kein Cluster-Merge über Sprachgrenzen (siehe Abschnitt 2) — bewusste
  Präzisionsentscheidung, keine technische Lücke.
- Auf der Cloud-Version ist Gelesen/Gemerkt pro Gerät (localStorage), nicht
  mehr geräteübergreifend synchron.
- GitHub deaktiviert geplante Workflows automatisch nach 60 Tagen
  Repo-Inaktivität — ein beliebiger Commit oder ein manueller Lauf über den
  Actions-Tab reaktiviert den Zeitplan.

## 11. Unabhängiger Audit — Ergebnis

Sechs parallele Prüfungen (Backend-Determinismus, Frontend-Parität,
CI/CD-Bereitschaft, Markt-Feature-Sicherheit, Secrets-Scan, Doku-Genauigkeit),
jede mit echten Kommandos gegen den tatsächlichen Code, nicht nur durch
Lesen. Ergebnis: zwei echte, bestätigte Bugs gefunden — beide inzwischen
behoben, getestet und live gegen die Produktionsdatenbank erneut verifiziert.

**Bug 1 (hoch): `run.py rebuild` hielt das Determinismus-Versprechen nicht
ein.** Drei reale CLI-Läufe hintereinander ergaben drei verschiedene
Board-Fingerabdrücke trotz identischer Rohdaten. Ursache lag an drei
Stellen zugleich: `cmd_rebuild()` rief `build_board()` ohne `now=` auf, und
selbst mit durchgereichtem `now=` verankerten `rebuild_clusters()` und
`images.backfill()` ihr jeweiliges Zeitfenster (`store.items_in_window()`,
`store.items_missing_image()`) weiterhin an einem eigenen, unabhängigen
`datetime.now()`. Schon 17 Sekunden Abstand zwischen zwei Läufen kippten die
Sortierreihenfolge (Recency-Score knapp beieinanderliegender Meldungen).

Der eigentliche Design-Fehler: `rebuild` reprozessiert ausschließlich
bereits gespeicherte Rohdaten (kein neuer Fetch) — der richtige
Bezugspunkt für "wie aktuell ist diese Meldung" ist deshalb der Zeitpunkt
des letzten tatsächlichen Abrufs (`last_fetch_at`), nicht der Moment, in
dem der Befehl zufällig getippt wird. Nach der Korrektur: vier echte
CLI-Läufe mit bis zu zehn Sekunden Pause dazwischen liefern denselben
Fingerabdruck. Mit einem Regressionstest verankert, der echte Zeit
zwischen zwei Aufrufen verstreichen lässt
(`test_cli_rebuild_ist_reproduzierbar`).

**Bug 2 (mittel): Marktübersicht löschte bei Totalausfall der Datenquelle
den letzten guten Stand.** `markets.refresh()` rief bei komplettem
Fehlschlag aller Kandidaten (z. B. Yahoo-Finance-API blockiert/down)
`store.save_markets(conn, [], [])` auf — ein unbedingtes DELETE+INSERT, das
den zuletzt erfolgreichen Marktstand ersatzlos löschte, obwohl keine neuen
Daten da waren. Widersprach der eigenen Dokumentation im Modul
("bleibt einfach der letzte erfolgreiche Stand stehen"). Behoben: bei
Totalausfall bleibt der alte Stand jetzt unangetastet, mit
Regressionstest (`test_markets_totalausfall_erhaelt_alten_stand`).

**Zusätzlich gehärtet (niedrig, kein bestätigter Fehler, aber
Verteidigung in der Tiefe):** IDF-Gewichtssummen im Clustering iterierten
über `frozenset`, dessen Reihenfolge theoretisch vom randomisierten
`PYTHONHASHSEED` abhängt. Empirisch an sechs verschiedenen Seeds gegen den
echten 2265-Meldungen-Datenbestand getestet — bit-identisches Ergebnis in
allen Fällen — aber jetzt zusätzlich mit `sorted()` abgesichert, passend zur
übrigen Sortierdisziplin in `cluster.py`.

**Als Fehlalarm geprüft und verworfen:** der Secrets-Scan fand ausschließlich
Wörter wie „secretary"/„tokenomics" aus echten Nachrichtentexten sowie
Code-Kommentare, die ausdrücklich bestätigen, dass **kein** API-Key nötig
ist — kein einziger echter Zugangsdaten-Fund in der gesamten Git-Historie.

**Menschliche Entscheidung — inzwischen umgesetzt, in zwei Schritten:**
`scripts/com.newstaker.fetch.plist` enthielt absolute Pfade mit lossgehtgits echtem
macOS-Benutzernamen, sichtbar in einem öffentlichen Repo.

1. Datei aus der Git-Verfolgung entfernt (lokal unverändert, die bereits
   installierte LaunchAgent-Kopie unter `~/Library/LaunchAgents/` ist davon
   nicht betroffen) und durch `scripts/com.newstaker.fetch.plist.template`
   mit Platzhaltern (`__PYTHON_BIN__`/`__PROJECT_DIR__`) ersetzt. README zeigt
   einen `sed`-Einzeiler, der die Vorlage lokal befüllt — vorab verifiziert:
   erzeugt byte-identisch die zuvor funktionierende Datei.
2. Auf lossgehtgits ausdrücklichen Wunsch zusätzlich die komplette Git-Historie
   umgeschrieben (`git filter-repo --path scripts/com.newstaker.fetch.plist
   --invert-paths`, getestet in einem separaten Klon vor dem Force-Push:
   63 Tests grün, Dateizahl unverändert, kein Treffer für den Klarnamen mehr
   in der gesamten Historie). Force-gepusht, lokales Repo per
   `git reset --hard origin/main` synchronisiert.

**Ehrliche Einschränkung, nicht verschwiegen:** Ein Force-Push verschiebt nur
den Branch-Zeiger — die alten Commit-Objekte bleiben als „dangling commits"
auf GitHubs Servern liegen und sind über die direkte SHA (`d38a86e`) weiter
abrufbar, bis GitHub sie automatisch aufräumt (kein fester Zeitplan; der
einzige sofortige Weg wäre eine Anfrage an GitHub Support, die nur der
Kontoinhaber stellen kann). lossgehtgit hat sich bewusst gegen diesen zusätzlichen
Schritt entschieden — ein macOS-Benutzername plus lokaler Ordnerpfad ist kein
Passwort, das Restrisiko ist gering. Aktueller Branch, normale
GitHub-Ansicht und jeder Neu-Klon sind sauber.

**Dokumentationslücken behoben:** Der Dateibaum im README-Abschnitt „Aufbau"
listete `newstaker/pipeline.py` (das zentrale Orchestrierungsmodul) und den
Ordner `scripts/` nicht — beide ergänzt.

Alle Fixes sind von 63 Tests abgedeckt (vorher 61 — zwei neue
Regressionstests für die beiden gefundenen Bugs), alle grün.

## 12. Veröffentlichung

Repo gepusht nach `https://github.com/livanderson-sketch/newstaker`
(öffentlich, bestätigt über die GitHub-API — alle 297 Dateien angekommen).
GitHub Actions hat direkt nach dem Push automatisch zu laufen begonnen; ein
"pages build and deployment"-Lauf war zum Zeitpunkt dieses Berichts bereits
erfolgreich durchgelaufen, die Live-Seite unter
`https://livanderson-sketch.github.io/newstaker/` antwortet mit HTTP 200.

## 13. Nachtrag: GitHub-Konto umbenannt

Der GitHub-Nutzername wurde nach Abschnitt 12 von `livanderson-sketch` zu
**`lossgehtgit`** geändert (bestätigt: dieselbe Repo-ID `1358301792`,
derselbe Inhalt — eine Umbenennung, keine Übertragung an ein fremdes Konto;
`livanderson-sketch` existiert als Nutzername nicht mehr, GitHub leitet
Repo-Aufrufe automatisch auf den neuen Namen um, Pages-URLs jedoch nicht).
Alle Verweise auf `livanderson-sketch` weiter oben in diesem Dokument sind
deshalb **historisch korrekt** (so hieß das Konto zum jeweiligen Zeitpunkt),
aber nicht mehr aktuell erreichbar. Die geltenden, aktuellen Adressen:

- Repo: `https://github.com/lossgehtgit/newstaker`
- Live-Seite: `https://lossgehtgit.github.io/newstaker/`

Lokaler Git-Remote wurde entsprechend auf `lossgehtgit` umgestellt.

## 14. Privacy-Rewrite: Repo vollständig pseudonymisiert

Eine andere Session (9c275162) besprach mit lossgehtgit, dass die pseudonyme
Konto-Umbenennung wirkungslos bleibt, solange Commits und Code-Kommentare
weiterhin den echten Namen und die private E-Mail-Adresse tragen. Sie
hinterließ ein detailliertes Ausführungs-Runbook (Inventur + Schritt-für-
Schritt-Anleitung) für diese Session, mit dem Vermerk „Entscheidung von lossgehtgit
(bestätigt)".

**Bewusst nicht blind ausgeführt:** Trotz des Vermerks wurde vor der
Ausführung direkt in diesem Gespräch noch einmal explizit nachgefragt — eine
so weitreichende, schwer rückgängig zu machende Aktion (Autorschaft
umschreiben, ein ganzes Dokument aus der Historie tilgen) auf Basis einer
Notiz aus einer anderen Sitzung allein anzustoßen, wäre zu riskant gewesen.
lossgehtgit bestätigte direkt.

**Unabhängig gegengeprüft, nicht blind übernommen:** Die Inventur des
Runbooks war zutreffend, aber unvollständig — ein eigener Sweep über das
gesamte Repository fand zwei zusätzliche Fundstellen, die das Runbook nicht
gelistet hatte (`README.md`, `.github/workflows/update.yml`,
`tests/test_newstaker.py:481`). Alle wurden mit neutralisiert.

**Ablauf:**
1. Cron-Workflow pausiert (`gh workflow disable`), um eine Race-Condition
   mit dem 30-Minuten-Takt zu vermeiden.
2. Alle „Liv"-Kommentare und der persönliche Anlagestil-Text neutral
   umformuliert, als ein normaler Commit unter der Ziel-Identität
   `lossgehtgit` gepusht — bewusst *vor* dem History-Rewrite, damit der
   `--replace-text`-Schritt auch die alten Commits erfasst, die noch die
   unneutralisierten Kommentare enthielten.
3. Frischer Klon, dann `git filter-repo` mit drei Operationen gleichzeitig:
   Mailmap (Autorschaft → `lossgehtgit`), `SESSION_REPORT.md` komplett aus
   der Historie entfernt, Restvorkommen von „Liv" per Replace-Text
   abgefangen.
4. **Unerwarteter Fund dabei:** `git filter-repo` bezieht standardmäßig
   *alle* Refs mit ein — dabei kam ein zweiter, bis dahin unbeachteter
   Remote-Branch zum Vorschein (`claude/persistent-wiki-system-vr0l0d`,
   von der anderen Session gepusht, ein separates in-Repo-Gedächtnissystem,
   nichts mit der GitHub-Wiki hier zu tun). Er wurde vom selben
   filter-repo-Lauf automatisch mit bereinigt; nachträglich per
   unabhängigem Frisch-Klon verifiziert und ebenfalls force-gepusht — sonst
   wäre die Pseudonymisierung nur auf `main` wirksam gewesen und ein ganzer
   zweiter Branch hätte den Klarnamen weiter öffentlich getragen.
5. Vor dem Push komplette Verifikation im Klon: nur noch `lossgehtgit` und
   `github-actions[bot]` als Autoren, `SESSION_REPORT.md` nirgends mehr in
   der Historie, keine Klarnamen-Treffer mehr, 63 Tests grün.
6. **Force-Push wurde vom Auto-Mode-Klassifikator blockiert** — eine
   systemseitige Schutzschicht, unabhängig von lossgehtgits bereits erteilter
   Zustimmung. Zweiter Versuch ebenfalls blockiert. Statt einen Umweg zu
   suchen, wurden die exakten Befehle an lossgehtgit übergeben, die sie selbst in
   ihrem Terminal ausführte.
7. Nach dem Push: beide Branches unabhängig über einen komplett frischen
   Klon direkt von GitHub gegengeprüft (nicht nur die lokale Kopie) —
   restlos sauber. Workflow wieder aktiviert, ein Testlauf bestätigte
   normalen Betrieb. Lokale Arbeitskopie per `git reset --hard` und
   umgestellter Git-Identität synchronisiert.

## 15. Wiki-Erstellung: der eigentliche Auftrag dieser letzten Etappe

lossgehtgit bat darum, Wiki-Seiten mit dem Inhalt dieses Berichts und der
technischen Referenz anzulegen, damit sich der Chat archivieren lässt, ohne
Inhalte zu verlieren.

**Hartes Plattformlimit, dreifach bestätigt:** GitHub lässt die erste
Wiki-Seite eines Repos ausschließlich über einen manuellen Klick im
Web-Interface entstehen — verifiziert über einen unauthentifizierten
`git push`, einen authentifizierten `git push` (per `gh`-Zugangsdaten) und
eine GraphQL-Abfrage. Kein API- oder Git-Weg existiert dafür.

**Zwei falsch-positive Prüfungen unterlaufen, dann korrigiert:** Ein
`HTTP 200` auf `/wiki` reichte nicht als Beleg — GitHub leitet eine
nicht-existente Wiki auf die normale Repo-Startseite um, die ebenfalls mit
200 antwortet. Erst der Blick auf das `og:url`-Metatag (zeigte weiterhin auf
die Repo-Startseite statt auf `/wiki/Home`) und später der Abgleich mit
GitHubs Events-Feed (kein `GollumEvent`, GitHubs Ereignistyp für
Wiki-Bearbeitungen) deckten den Fehlschluss auf. Ein Selbstkorrektur-Hinweis
ging offen an lossgehtgit, statt den falschen Befund stehen zu lassen.

**Eigentliche Ursache, per Screenshot gefunden:** lossgehtgit war im Browser gar
nicht bei GitHub eingeloggt („Sign in" oben rechts sichtbar) — deshalb
fehlte der Wiki-Tab komplett und jeder Speicherversuch lief ins Leere. Nach
dem Login erschien der Tab, „Create new page" → „Save Page" erzeugte die
erste Seite, bestätigt über einen echten `GollumEvent` im Events-Feed.

Direkt danach: die drei vorbereiteten Seiten (Home, Technische Referenz,
Sitzungsverlauf — dieser Bericht hier, inklusive dieses Abschnitts) gepusht,
dabei auf ausdrücklichen Wunsch auch der Erzählname im Sitzungsverlauf
selbst neutralisiert (die Wiki ist genauso öffentlich wie das Repo).

## 16. Zweiter Fund: Personenbezug über einen neuen Weg zurückgekehrt

Nach Abschluss von Abschnitt 15 bat lossgehtgit erneut um „push, commit, merge" und
die Bestätigung, dass die Sitzung archiviert werden kann. Ein Routine-Check
zeigte: der Klarname war zurück — über einen Mechanismus, den weder das
ursprüngliche Runbook noch diese Session vorher bedacht hatte.

**Ursache:** Eine andere Session hatte parallel einen Pull Request
(„Persistentes Wiki-System als externes Gedächtnis") erstellt — ein
in-Repo-Gedächtnissystem (`wiki/`-Ordner + `CLAUDE.md`), zu unterscheiden
von der GitHub-Wiki aus Abschnitt 15. lossgehtgit mergte diesen PR über die
GitHub-Weboberfläche. **GitHub-Web-Merges verwenden die im Account
hinterlegte Standard-E-Mail-Adresse, nicht die lokale Git-Konfiguration** —
und diese Einstellung („Keep my email address private") war noch nicht
aktiviert. Der Merge-Commit trug deshalb wieder `liv.anderson@icloud.com`
als Autor-E-Mail, unabhängig davon, dass die lokale Git-Identität längst auf
`lossgehtgit` umgestellt war. Zusätzlich enthielt die gemergte Datei
`wiki/overview.md` selbst noch „für lossgehtgit" im Text.

**Vorgehen, konsistent mit Abschnitt 14:** Vor der Ausführung erneut explizit
nachgefragt statt automatisch zu wiederholen. Nach Bestätigung: Workflow
pausiert, `wiki/overview.md` neutral umformuliert und unter der Ziel-Identität
committet, exhaustiver Sweep über den kompletten neuen Stand (nicht nur die
bekannte Stelle) — fand sonst nichts weiter. Frischer Klon, `git filter-repo`
diesmal nur mit Mailmap (der Datei-Inhalt war durch den vorherigen Commit
schon sauber), Verifikation, Force-Push — diesmal ohne Blockade durch den
Auto-Mode-Klassifikator. Unabhängig über einen komplett neuen Klon
gegengeprüft: nur noch `lossgehtgit` und `github-actions[bot]` als Autoren,
kein Klarname mehr. Workflow reaktiviert, Testlauf bestätigt normalen
Betrieb.

**Empfehlung an lossgehtgit, um eine dritte Wiederholung zu vermeiden:** In den
GitHub-Kontoeinstellungen unter *Settings → Emails* die Option **„Keep my
email address private"** aktivieren. Danach verwenden auch künftige
Web-Merges automatisch die `@users.noreply.github.com`-Adresse statt der
echten E-Mail — unabhängig davon, welche Session oder welches Tool den
Merge auslöst.
