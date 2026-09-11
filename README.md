# PowerDot Air

<p align="center"><img src="images/powerdot-air.jpg" alt="PowerDot Air" width="640"></p>

**Luftqualitäts-Monitor mit rundem Touch-Display.**
PowerDot Air misst kontinuierlich CO₂, Feinstaub, Gase (VOC/NOx), Temperatur und
Luftfeuchte mit einem **Sensirion SEN66** und zeigt alles auf einem 1,46″-Rund­display,
in einer eingebauten **Web-Oberfläche** und direkt in **Home Assistant** an.

> ℹ️ Dieses Repository enthält **ausschließlich die öffentlichen Firmware-Releases**
> (kompilierte `.bin`-Dateien) für das Over-the-Air-Update. Der Quellcode der Firmware
> ist **proprietär** und nicht Teil dieses Repos.

🛒 **Gerät & Infos:** [energynexus.at](https://energynexus.at)

---

## Loxone

PowerDot Air lässt sich in Loxone einbinden – Luftwerte per UDP an den Miniserver **und** Display/Audio aus Loxone steuern (Helligkeit, Lautstärke, Timeout, Wechselzeit, Display an/aus). Fertige Vorlagen zum Import und eine Schritt-für-Schritt-Anleitung liegen im Ordner **[`loxone/`](loxone/)** → [Anleitung](loxone/LOXONE.md).

---

## Versionen / Changelog

### v1.13.0 - 2026-09-11

**Einstellungen, die dem Air gefehlt haben**

Der Air fuehrt denselben Logger und dieselbe Drehungs-Steuerung wie der PowerDot 146,
hatte dafuer aber nie eine Bedienung in der Weboberflaeche. Das ist jetzt nachgezogen:

- **Neuer Reiter "Verlauf"** — Aufzeichnung ein/aus, Anzahl der gespeicherten
  Datensaetze, freier Speicher und der CSV-Download an einer Stelle.
- **Auto-Drehung** unter Anzeige -> Display. Ohne erkannten Lagesensor ist der
  Schalter gesperrt und wird gar nicht erst mitgesendet.
- **Graph-Knopf je Seite** unter "Aktive Seiten": blendet den Hintergrund-Trend
  dieser Seite am Geraet ein und aus. Die Uebersicht hat keinen — sie zeigt ihr
  eigenes Diagramm, nicht einen Trend im Hintergrund.
- **Web-Knopf je Seite**: bestimmt, ob die Messwerte dieser Seite auf der
  Web-Hauptseite erscheinen. Vorgabe bleibt "an", es verschwindet also nichts.

Alle vier Schalter spiegeln sich zwischen Geraet und Weboberflaeche und liegen im
selben Speicher wie beim 146 — wer spaeter Geraete vergleicht, findet dieselben
Werte an denselben Stellen.

**Zahlen zaehlen statt springen**

Messwerte laufen beim Wechsel auf ihren neuen Stand zu, statt umzuspringen. Uebernommen
vom ViewDot 700.


### v1.12.0 - 2026-09-02

**Neuer Update-Weg.** Das Gerät holt Updates ab sofort über energynexus.at statt
über GitHub. Für Sie ändert sich nichts — der Knopf „Auf Updates prüfen" bleibt,
wo er war. Diese Fassung ist die Umstellung selbst: sie kommt noch über den
alten Weg, danach läuft alles über den neuen.

**Neu**
- Wortmarke ENERGY/NEXUS auf dem Startbild und unter jeder Seite der
  Weboberfläche. Der Firmenname servicepoint.st ist überall ersetzt.
- Speicherprüfung vor jedem Update. Reicht der Speicher nicht, sagt das Gerät
  das vorher, statt mitten im Schreiben abzubrechen.
- Die Fassung wird beim Herunterladen gegen eine Prüfsumme gehalten.

**Behoben**
- Bei zu wenig Speicher meldete das Gerät „Ungültiges Token" statt des echten
  Grundes.
- Ein Update ohne vorheriges Prüfen baute eine unvollständige Adresse.


### v1.11.0 - 2026-08-31

## Behoben

- **Home Assistant schrieb bei jeder Nachricht eine Warnung ins Log**, wenn ein
  Messwert angemeldet ist, aber gerade keinen Wert liefert — beim Air betrifft
  das VOC- und NOx-Index während der Aufwärmzeit des Sensors. Der Wert steht
  jetzt als „unbekannt" da, statt eine Warnung auszulösen.
- **Die Auswahl unter „Aktive Seiten" ging bei Stromausfall verloren**, wenn die
  einzige eingeschaltete Seite beim Start noch keinen Wert hatte. Die Auswahl
  bleibt jetzt erhalten.

  Achtung: bei betroffenen Geräten ist die alte Auswahl bereits überschrieben —
  nach dem Update einmal neu setzen.

## Neu

- **Systemkarte auf der Startseite ist zugeklappt.** Ein roter Punkt am
  Kartentitel zeigt an, wenn der Sensor nicht liefert.
- **Die Weboberfläche kommt aus der gemeinsamen Bibliothek** — Startseite,
  Einstellungen, Anleitung, Gewichtung und Alarme sehen auf allen Geräten gleich
  aus. Die Alarm- und Gewichtungsseiten haben dabei die gemeinsame Farbwelt
  übernommen.
- Regler sehen jetzt auch in Firefox richtig aus.

## Intern

- Der Firmenname steht an einer Stelle und ist bis zur Umbenennung ein
  Platzhalter.
- Eine tote Seite (`/desktop`, 125 Zeilen) entfernt — sie kam längst aus der
  Bibliothek.


### v1.10.0 - 2026-08-21

## Neue Zeichenbibliothek: LVGL 9.3

Der PowerDot Air laeuft ab dieser Fassung auf LVGL 9.3.0 statt bisher 8.3.10.
Das ist der Unterbau, der alles auf dem Display zeichnet. Der Wechsel bringt
keine neuen Bedienelemente, sondern setzt das Geraet auf einen aktuell
gepflegten Stand — die 8.3 stammt von 2023.

Am Zeichner fuer Ringe ist eine Aenderung eingebaut: er bearbeitete fuer jeden
Ring das gesamte quadratische Umfeld, auch das leere Loch in der Mitte und die
Bereiche, in denen gar kein Ring liegt. Jetzt wird nur der Ring selbst
bearbeitet.

Am Air selbst war dafuer genau eine Zeile Anpassung noetig — die Arbeit steckt
im gemeinsamen PowerDotCore.

## Gleicher Stand wie der 146

Der Air lief bisher auf PowerDotCore v0.22.0, der 146 seit dem 15.08. auf v0.23.
Beide stehen jetzt auf **v0.24.0**. Damit kennt der Air unter anderem die
Einstellung, welche Seiten in der Web-Oberflaeche gezeigt werden, die dem 146 mit
seiner Fassung 3.1.0 dazugekommen war.

## Hinweis

Von 1.9.0-beta auf 1.10.0 — der Beta-Zusatz faellt weg.


### v1.9.0-beta - 2026-08-04

- Neu: Sprachumschaltung Deutsch/Englisch. In der Web-UI unter dem Reiter "Gerät/Device" die Sprache waehlen (nach Bestaetigung startet das Geraet kurz neu). Display UND die gesamte Web-Oberflaeche werden umgeschaltet.
- Neu: QR-Code im WLAN-Setup-Screen. Handy scannt den Code und verbindet sich automatisch mit dem Hotspot "PowerDot Air" — kein manuelles WLAN-Tippen mehr.
- Fluessigere Seitenwechsel im Hochformat: Trend-Charts werden waehrend des Slides kurz ausgeblendet.
- Bewusst noch deutsch: die Diagramm-Metriknamen (dienen als Home-Assistant-Entity-IDs) und die Screen-Schema-Grafiken.


### v1.8.0-beta — 29.07.2026
**Neu**
- **Loxone-Anbindung (beide Richtungen).** Alle Luftwerte per UDP an einen Loxone Miniserver; Display + Audio (Helligkeit, Lautstärke, Display-Timeout, Wechselzeit, Display an/aus) aus Loxone per HTTP steuerbar. Fertige Vorlagen + Anleitung: [`loxone/LOXONE.md`](loxone/LOXONE.md).
- **Erweiterte Ansicht:** überarbeitete Zeitachse – runde Zeitpunkte bei jeder Zeitspanne, kein Fehler mehr ab der 24-Stunden-Anzeige, Datum an Tageswechseln hervorgehoben.

**Geändert / Verbessert**
- Stabilität & Sicherheit: Plausibilitätsgrenzen für Temperatur/Feuchte, Töne und Alarm laufen im Hintergrund (kein Ruckeln), kleinere Härtungen der Web-Oberfläche.
- Auf das gemeinsame **PowerDotCore v0.21.0** aktualisiert.

### v1.7.0-beta — 24.07.2026
**Neu**
- **Dot-Verbund** – mehrere Dots (PowerDot Air + PowerDot) in einem Dashboard: Netzwerk-Suche (mDNS), Live-Werte, Verlaufsgraphen je Dot, Werte ein-/ausblenden und „Alle Einstellungen übernehmen" bei gleichem Modell. Als dritte Kachel direkt auf der Startseite.

**Geändert / Verbessert**
- **Home Assistant:** benannte Sensoren und korrekte Nachkommastellen.
- **Unter der Haube:** auf das gemeinsame **PowerDotCore**-Fundament v0.20.0 migriert (geteilte Web-Shell, Einstellungen, Zeit, Modi, Home Assistant) – Basis für den Dot-Verbund und synchrone Updates beider Produkte.

### v1.2.3-beta — 18.07.2026
**Neu**
- **Hauptseiten umsortieren** – in der Web-UI unter Einstellungen → „Aktive Seiten" die Reihenfolge der Hauptseiten per **Drag & Drop** ändern (am Griff ☰ ziehen; Maus & Touch). Wirkt sofort am Gerät: Wischen, Auto-Wechsel und die Navigations-Punkte folgen der neuen Reihenfolge.

**Geändert / Verbessert**
- **Einheitliche Web-UI-Animation** – beim Öffnen jeder Seite (auch beim Tab-Wechsel) blendet sich der Inhalt sanft ein und die Karten gleiten dezent von unten herein.
- **Alle Emojis aus der Web-UI entfernt** – ruhigeres, klareres Bild (Text + farbige Punkte statt bunter Symbole).
- **Fix:** Der Seiten-Indikator am Gerät sprang nach Änderungen in der Web-UI (Reihenfolge oder Seiten an/aus) und stimmte erst nach einem Wisch wieder – jetzt sofort korrekt.

### v1.2.2-beta — 17.07.2026
**Neu**
- **Eigene Modi** – bis zu 5 zeitgesteuerte Modi (Uhrzeit + Wochentage) in der Web-UI unter dem Nachtmodus: je Modus optional **Alarme stumm**, **Helligkeit**, **Display-Timeout**, **Autoscroll** *oder* eine **feste Seite**. Der Nachtmodus hat Vorrang, danach gilt der oberste passende Modus; außerhalb aller Modi gelten wieder die normalen Einstellungen.
- **Deckkraft der Graphen** am Gerät einstellbar (Web → Diagramme), 0–100 %, wirkt live auf alle Graphen.
- **Luftqualitäts-Verlauf im Web-Dashboard** – derselbe Gesamt-Score-Graph wie am Gerät, hinter dem Status, gefärbt nach aktueller Bewertung.
- **Nachtmodus** schaltet das Display zusätzlich nach 30 s ab; danach gilt automatisch wieder der eingestellte Timeout.

**Geändert / Verbessert**
- **Animierte Umschaltung** zwischen „Live" und „Erweiterte Ansicht" – die Kacheln federn gestaffelt in ihre Position.
- Hero-Kachel: „Luftqualität" steht jetzt über dem Status; Label und Buttons bleiben über dem Graphen lesbar.
- **Fix:** Der Hover-Wert (Tooltip) saß in beiden Ansichten versetzt.
- **Intern:** Nachtmodus und Modi bestimmen ihren Zustand nur noch 1×/s statt bei jedem Loop-Durchlauf.

### v1.2.1-beta — 14.07.2026
**Neu**
- **Alarm-Profile** – 5 Speicherplätze auf der Alarm-Seite: komplette Alarm-Konfiguration (Zonen, Grenzen, Ton, Lautstärke, Intervall) als benanntes Profil sichern und mit einem Tipp wieder laden.
- **„Auf Standard zurücksetzen"** auf der Alarm-Seite – setzt alle Grenzwerte + Ton/Lautstärke/Intervall auf die Vorgaben zurück (An/Aus & „Alarm scharf" bleiben erhalten).

**Geändert / Verbessert**
- **CO₂-Alarm startet bei 0** – kein Fehlalarm mehr bei Frischluft unter 400 ppm; ein bereits gespeicherter Tiefwert von 400 wird automatisch bereinigt.
- **Animierte Umschaltung** zwischen „Live" und „Erweiterte Ansicht" im Web-Dashboard (sanftes Einblenden, auf Chrome/Edge zusätzlich weicher Cross-Fade).
- **Übersichts-Graph** dezenter: Trendlinie mit 40 % Deckkraft, eckig ohne die dunklen Punkte an den Datenpunkten.

### v1.2.0-beta — 14.07.2026
**Neu**
- **Boot-Sound** beim Einschalten (aufsteigende Melodie).
- **Nacht-/Ruhezeiten** – im einstellbaren Zeitfenster (Von/Bis) werden die Alarme stummgeschaltet (Web-UI).
- **Lüften-Hinweis** – pulsierendes Badge auf der Geräte-Übersicht + Banner im Web-Dashboard, sobald CO₂ hoch ist.
- **Alarm-Ursache auf der Übersicht** – rotes Badge zeigt, welcher Messwert den Alarm auslöst.
- **Trend-Pfeile** ↑↓→ auf jeder Kachel im Web-Dashboard (steigt / fällt / stabil).
- **Auto-Drehung standardmäßig aktiv** (Lagesensor).

**Geändert / Verbessert**
- „Desktop"-Ansicht heißt jetzt **„Erweiterte Ansicht"**: Wert **über der Linie** beim Überfahren, **synchroner Cursor** über alle Graphen, plus **Verlauf-Zeitraum**-Schnellwahl (1 Std … Gesamt).
- Web-UI durchgehend mit **deutschen Umlauten**.
- Einstellungen werden beim Bearbeiten **nicht mehr automatisch überschrieben** (erst beim Speichern synchronisiert).
- **Alarm testen** nutzt die eingestellte Lautstärke; **Speichern** bleibt auf der Alarm-Seite.
- Uhrzeit stellen: **+/- mit Gedrückt-Halten** (Dauerlauf) + größere Buttons.
- **Live-Helligkeit** beim Ziehen, **Splash** ~3 s länger, **Slider** ohne Springen/Haken, Übersichts-Graph sauberer.

### v1.1.0-beta — 13.07.2026
- **Alarme & Sicherheitszonen** – pro Messwert eine Zone mit akustischem Signal, Wiederhol-Intervall & Tonauswahl.
- **Desktop-Ansicht** mit Detail-Graphen und frei wählbarem Zeitraum (Von/Bis).
- Web-UI überschreibt Eingaben beim Bearbeiten nicht mehr; Live-Helligkeit beim Ziehen; diverse Touch-/Slider-Verbesserungen.

### v1.0.1-beta — 10.07.2026
- **Temperatur-Offset** (Kalibrierung gegen Eigenerwärmung, Gerät + Web-UI).
- **Netzwerk-/Hotspot-Seite überarbeitet** (Netzwerk-IP dauerhaft sichtbar, Countdown-Zeitleiste, Hotspot „PowerDot Air").
- Mehrfarbiger & flüssiger Splash; weicher, kontinuierlicher Übersichts-Graph.

### v1.0.0-beta — Erst-Release
- Luftqualität (SEN66), rundes UI mit Verlaufsgraphen.
- Web-UI + Langzeit-Logger, Home-Assistant-Anbindung (MQTT-Discovery), OTA-Update.

> Status: **Beta** – aktive Weiterentwicklung.

---

## Projektbeschreibung

PowerDot Air ist ein kompaktes, eigenständiges Wandgerät für die **Raumluft­qualität**.
Im Kern sitzt ein ESP32-S3 mit einem runden 412 × 412-Touch­display und ein
Multi­gas-/Partikel­sensor **Sensirion SEN66**, der neun Messgrößen gleichzeitig erfasst.

Die Werte werden auf drei Wegen nutzbar gemacht:

1. **Am Gerät** – ein modernes, kreisrundes UI mit Übersichts­seite und je einer Detail­seite
   pro Messgröße, alles farbcodiert nach Luft­qualität und mit Live-Verlaufs­graphen.
2. **Im Browser** – jedes Gerät spannt bei Bedarf einen WLAN-Hotspot auf und liefert eine
   Web-Oberfläche mit Live-Werten, Langzeit-Diagrammen und allen Einstellungen.
3. **In der Smart-Home-Zentrale** – per **MQTT-Discovery** taucht PowerDot Air automatisch
   als Gerät in **Home Assistant** auf: alle Sensoren *und* die wichtigsten Einstellungen
   lassen sich dort ablesen bzw. fernsteuern.

Firmware-Updates laufen bequem **über WLAN (OTA)** direkt aus diesem Repository.

---

## Was gemessen wird

Alle Werte stammen aus **einem** Sensor (Sensirion SEN66) im Dauerbetrieb, 1 × pro Sekunde gepollt.

| Messgröße | Einheit | Hinweis |
|---|---|---|
| CO₂ | ppm | Frischluft ≈ 400, ab ~1000 lüften |
| Feinstaub PM1.0 / PM2.5 / PM4 / PM10 | µg/m³ | vier Partikelgrößen |
| VOC-Index | 1–500 | flüchtige org. Verbindungen, Basislinie ≈ 100 |
| NOx-Index | 1–500 | Stickoxide, Basislinie ≈ 1 |
| Temperatur | °C | Innenraum |
| rel. Luftfeuchte | % | Innenraum |

> VOC/NOx sind **Index-Werte** (kein absolutes ppb): der Sensor lernt im Dauerbetrieb seine
> Basislinie ein und schlägt bei Abweichungen aus. Direkt nach dem Einschalten läuft eine
> kurze Aufwärmphase, in der einzelne Werte noch als „–“ angezeigt werden.

---

## Funktionen

- 🟢 **Farbcodierte Live-Anzeige** – jeder Wert wird nach Qualität eingefärbt
  (grün → gelb → orange → rot, grau während der Aufwärmphase).
- 📈 **Verlaufs­graphen** direkt am Gerät und als Langzeit-Logger in der Web-UI
  (Werte werden lokal gespeichert und über Stunden/Tage dargestellt).
- 🕒 **Übersichts­seite** mit vollflächigem Gesamt-Luftqualitäts­graph hinter einer NTP-Uhr.
- 🌐 **Web-Oberfläche** über eigenen Hotspot oder im Heim-WLAN.
- 🏠 **Home-Assistant-Anbindung** per MQTT-Discovery – Sensoren *und* steuerbare Einstellungen.
- 🔄 **Online-Update (OTA)** über WLAN, direkt aus diesem Repo.
- 🔊 **Akustische Rückmeldung** (abschaltbar / Lautstärke einstellbar).
- 🔔 **Alarme / Sicherheitszonen** – pro Messwert eine Zone festlegen; verlässt der Wert die Zone, ertönt ein Signal (Ton & Wiederhol-Intervall wählbar).
- ⚙️ **Anpassbar** – Helligkeit, Display-Timeout, Seiten-Wechselzeit, aktive Seiten u. v. m.

---

## Am Gerät – Seiten & Bedienung

Gewischt wird **links/rechts** durch die Hauptseiten (kreisförmig) und **nach oben** in die
Einstellungen.

![Die 5 Hauptseiten](images/hauptseiten.png)

| Seite | Inhalt |
|---|---|
| **Übersicht** | Gesamt-Luftqualität als vollflächiger Verlaufsgraph hinter der Uhrzeit, plus Gesamtstatus & Datum |
| **CO₂** | großer ppm-Wert, Status (Frisch / Gut / Lüften / Schlecht), Trend-Graph |
| **Feinstaub** | PM2.5 groß, PM1.0 / PM4 / PM10 im Detail, Status, Trend-Graph |
| **Gase** | VOC- & NOx-Index, Status, Trend-Graph |
| **Klima** | Temperatur & Luftfeuchte, Status, Trend-Graph |

**Einstellungen** (Wisch nach oben): Display (Wechselzeit / Timeout / Helligkeit),
Audio (Lautstärke), Netzwerk (Web-Hotspot / WLAN), Gerät (Firmware-Version / Werksreset)
sowie „Aktive Seiten“ zum Ein-/Ausblenden einzelner Hauptseiten.

---

## Web-Oberfläche

Erreichbar über den Geräte-Hotspot oder – nach WLAN-Einrichtung – über die IP im Heimnetz.

| Bereich | Funktion |
|---|---|
| **Dashboard (Live)** | Gesamtstatus + alle Luftwerte live, farbcodiert, inkl. System-Infos |
| **Erweiterte Ansicht** | Detail-Graphen; beim Überfahren Wert über der Linie + synchroner Cursor über alle Graphen; frei wählbarer Zeitraum (Von/Bis + Verlauf-Schnellwahl) |
| **Alarme** | Pro Messwert eine Sicherheitszone; akustisches Signal bei Verlassen, mit Wiederhol-Intervall & Tonauswahl |
| **Einstellungen** | Display, Audio, Temperatur-Offset, Nachtmodus (Alarm-Ruhezeiten), aktive Seiten |
| **Setup** | WLAN-Einrichtung (Assistent) |
| **Home Assistant** | MQTT-Broker konfigurieren |
| **Firmware** | Online-Update (OTA) oder `.bin` per Drag & Drop |

Die **Uhrzeit** wird per NTP (Zeitzone Europe/Vienna) synchronisiert, sobald WLAN verbunden ist.

---

## Home Assistant

PowerDot Air spricht **MQTT-Discovery**: mit konfiguriertem MQTT-Broker (z. B. Mosquitto)
erscheint das Gerät automatisch unter *Einstellungen → Geräte & Dienste → MQTT* – ohne
manuelles YAML.

<p align="center"><img src="images/home-assistant.png" alt="PowerDot Air als Gerät in Home Assistant" width="440"></p>

- **Sensoren:** CO₂, PM1.0 / PM2.5 / PM4 / PM10, Temperatur, Luftfeuchte, VOC-Index,
  NOx-Index, WLAN-Signal (RSSI).
- **Steuerbar aus Home Assistant:** Display-Helligkeit, Lautstärke, Seiten-Wechselzeit,
  Display-Timeout, Diagramm-Zeitfenster sowie Ein/Aus je Hauptseite.

So lassen sich Automationen bauen (z. B. „Lüften“-Benachrichtigung bei hohem CO₂) und das
Gerät zentral konfigurieren.

---

## Firmware-Update (OTA)

Das Gerät aktualisiert sich **über WLAN** direkt aus diesem Repository:

1. Web-Oberfläche öffnen → **Firmware**.
2. **„Auf Updates prüfen“** – das Gerät vergleicht seine Version mit dem neuesten Release hier.
3. Ist eine **neuere** Version verfügbar, wird das Asset `PowerDot_Air.ino.bin` geladen und installiert.

Der Release-**Tag** entspricht der Firmware-Version (z. B. `v1.0.0-beta`). Es wird nur
aktualisiert, wenn der Tag **höher** ist als die installierte Version – gleiche Version
zeigt „Aktuell“.

Alternativ lässt sich in der Web-UI eine `.bin` auch **manuell per Drag & Drop** hochladen.

---

## Hardware

<p align="center"><img src="images/aufbau.png" alt="Aufbau – gedrucktes Gehäuse + Elektronik" width="680"></p>

Sauber gefügtes Gehäuse aus wenigen Teilen (geschraubt, kein Kleben) – STLs auf MakerWorld, Elektronik von der Stange.

| Komponente | Detail |
|---|---|
| Board | Waveshare ESP32-S3-Touch-LCD-1.46B (ESP32-S3R8, 16 MB Flash, 8 MB PSRAM) |
| Display | SPD2010, 412 × 412 px **rund**, QSPI, kapazitiver Touch |
| Sensor | **Sensirion SEN66** (CO₂, PM, VOC, NOx, Temp, Feuchte) |
| Audio | PCM5101A, I²S |
| Konnektivität | WLAN 2,4 GHz (Access-Point + Client), MQTT |

---

## Hinweise

- Die **Firmware ist proprietär**; dieses Repo veröffentlicht nur die kompilierten
  OTA-`.bin`-Assets. Kein Nachbau, keine Weitergabe des Firmware-Images.
- Gerät, Preis und Support: **[energynexus.at](https://energynexus.at)**.

---

## Lizenz und Nutzung

Copyright © 2026 EnergyNexus. Alle Rechte vorbehalten.

Erlaubt ist das Herunterladen der Firmware und das Aufspielen auf ein **eigenes, echtes
PowerDot-Gerät**. Nicht erlaubt sind Weitergabe, Bereitstellung an anderer Stelle,
Verkauf, Nutzung auf anderer Hardware sowie Zurückentwickeln oder Verändern der Firmware.
Die Dateien werden ohne Gewährleistung bereitgestellt.

Vollständiger Wortlaut: **[LICENSE](LICENSE)**.
