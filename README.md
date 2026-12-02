# WienerLinienMonitor

Echtzeit-Abfahrtsmonitor für ein Fire-Tablet im Kiosk-Modus (Fully Kiosk Browser PLUS).
Kein Server: eine HTML-Seite, eine Einstellungsdatei, ausgeliefert über GitHub Pages.

Adresse: https://tax-web.github.io/WienerLinienMonitor/

## Installation auf neuem Gerät

1. **Fully Kiosk Browser installieren**
   - Android mit Play Store: [Fully Kiosk Browser im Play Store](https://play.google.com/store/apps/details?id=de.ozerov.fully)
   - Fire-Tablet ohne Play Store: APK von [fully-kiosk.com](https://www.fully-kiosk.com/) laden
     (Installation aus unbekannten Quellen erlauben)
2. **PLUS-Lizenz** in Fully aktivieren. Ohne PLUS fehlt die CORS-Freigabe und die Anzeige bleibt
   leer. Testen geht vorher kostenlos, dann mit Wasserzeichen.
3. **Einstellungen importieren**
   - Auf dem Gerät die [Download-Seite](https://tax-web.github.io/WienerLinienMonitor/einrichten.html)
     öffnen und `fully-settings.json` herunterladen
   - in Fully: Einstellungen, Other Settings, Import Settings, Datei wählen
   - Alternativ von Hand: Startseite `https://tax-web.github.io/WienerLinienMonitor/` und unter
     Advanced Web Settings, "Remove X-Frame, CSP and CORS protection" die vier Adressen aus dem
     Abschnitt [Fully Kiosk](#fully-kiosk) eintragen
4. **Von Hand nachstellen:** Hochformat, Bildschirm aus 0:00 bis 5:30 (Sleep Schedule), bei
   Bedarf Kiosk-Modus, aber erst nach dem Setzen einer PIN.
5. **Prüfen:** Nach dem Neuladen erscheinen Uhr, Wetter und Abfahrten.
6. **Optional, Einstellungen vom alten Gerät übernehmen:** am alten Gerät Uhr lange drücken,
   "Exportieren", Text kopieren und z. B. per Mail schicken. Am neuen Gerät Uhr lange drücken,
   "Importieren", einfügen, "Übernehmen", "Speichern".

In einem normalen Browser (Chrome am Handy) erscheint die Seite, Abfahrten aber nicht, weil der
Browser die Abfragen sperrt. Dafür braucht es Fully oder eine eigene App.

**iPhone und iPad:** Fully Kiosk gibt es nur für Android, nicht im App Store. Die Kiosk-Browser
für iOS bauen auf Safari auf und heben die Sperre nach bisherigem Stand nicht auf. Auf dem iPhone
funktioniert die Anzeige erst mit einem kleinen Weiterleitungsdienst (noch nicht eingerichtet).

## Haltestellen einstellen

**Nummer suchen (Wiener Linien)**
1. [till.mabe.at/rbl](https://till.mabe.at/rbl/) öffnen und den Haltestellennamen eingeben.
2. Die gewünschte Richtung wählen. Jede Richtung hat eine eigene Nummer.
3. Die Zahl bei "RBL/StopId" notieren, z. B. 1648.

**Neuen Kasten anlegen (nur dieses Gerät)**
1. Uhr lange drücken.
2. Unten im Feld "RBL" die Nummer eingeben, "Kasten Wiener Linien hinzufügen".
3. Im neuen Kasten Überschrift und Untertitel anpassen, z. B. "Eberstorferweg" und
   "58B Richtung Hietzing".
4. Zeilen und Abfahrten je Zeile wählen. Optional "Nur Linie" setzen, z. B. `^58B$`, wenn an
   der Haltestelle mehrere Linien halten und nur eine angezeigt werden soll.
5. Mit den Pfeilen an die gewünschte Stelle schieben, "Speichern".

**Bestehenden Kasten ändern:** Uhr lange drücken, die Nummer im Feld "Haltestellen (RBL)"
ersetzen. Mehrere Nummern mit Beistrich trennen, z. B. `1648, 1649`, dann zeigt der Kasten beide
Steige gemeinsam.

**Bahnhof (ÖBB):** Die Bahnhofsnummer (evaId) steht im S-Bahn-Kasten im Feld
"Bahnhofsnummer". Für einen anderen Bahnhof diese Adresse im Browser öffnen, am Ende den Namen
einsetzen und den Wert bei `extId` übernehmen:
`https://fahrplan.oebb.at/bin/ajax-getstop.exe/dn?REQ0JourneyStopsS0A=1&REQ0JourneyStopsB=12&js=true&S=Atzgersdorf`
Einen zusätzlichen ÖBB-Kasten gibt es nur über `config.js` (bestehenden Block kopieren).

**Für alle Geräte gleichzeitig:** Haltestellen in `config.js` auf GitHub ändern statt am Gerät.
Geräte mit eigenen Einstellungen übernehmen das erst nach "Auf config.js zurücksetzen".

## Dateien

| Datei | Inhalt | Ändern? |
|---|---|---|
| `config.js` | Grundeinstellung für alle Geräte: Haltestellen, Zeilen, Zeitfenster, Wetter | ja, oder am Gerät (siehe unten) |
| `index.html` | Anzeige und Programmlogik | nur bei neuen Funktionen |
| `fully-settings.json` | Einstellungen für Fully Kiosk zum Importieren | bei Bedarf |

## Kästen

| Kasten | Quelle | Steig |
|---|---|---|
| Am Spiegeln, Richtung Atzgersdorf, mit Anschluss an die S-Bahn | Wiener Linien | RBL 1648 |
| Atzgersdorf, S-Bahn | ÖBB Scotty-Liveticker (inoffiziell) | evaId 001192304 |
| Franz-Asenbauer-Gasse, Linie 60 Richtung Westbahnhof | Wiener Linien | RBL 1630 |
| Eberstorferweg, 58B Richtung Hietzing | Wiener Linien | RBL 3786 |

Kopfzeile: Uhr, Wetter (Open-Meteo, Symbol und °C), Status. Passen nicht alle Kästen auf den
Bildschirm, lässt sich die Seite scrollen, die Kopfzeile bleibt stehen.

## Einstellungen am Gerät

Die Uhr in der Kopfzeile knapp eine Sekunde gedrückt halten öffnet den Einstellungsbildschirm.
Alternativ die Adresse mit `#einstellungen` am Ende aufrufen.

- Kästen ein- und ausblenden, verschieben, löschen, neuen Kasten per RBL anlegen
- Überschrift, Zeilen, Abfahrten je Zeile, Filter, Störungsmeldungen
- Nachtruhe, Abrufintervall, Wetter
- Anschluss an die S-Bahn: Fußweg, Umstieg, Zeitfenster, Fahrzeiten

"Speichern" legt die Einstellungen im Browser-Speicher **dieses Geräts** ab und lädt die Anzeige
neu. Sie ersetzen dort `config.js` vollständig, auch wenn `config.js` später geändert wird.
"Auf config.js zurücksetzen" löscht den Gerätespeicher, danach gilt wieder `config.js`.

Übertragen auf ein anderes Gerät: "Exportieren", Text kopieren, am anderen Gerät "Importieren",
einfügen, "Übernehmen" und "Speichern".

In Fully Kiosk darf der Web-Speicher nicht beim Neuladen gelöscht werden
(`deleteWebstorageOnReload: false`, so in `fully-settings.json`).

## Einstellungen ändern

1. `config.js` im Repo öffnen (auf GitHub: Datei anklicken, Stift-Symbol).
2. Wert ändern, unten "Commit changes".
3. Nach einigen Minuten liefert GitHub Pages die neue Fassung aus. Am Tablet neu laden.

Ist `config.js` fehlerhaft (fehlender Beistrich, fehlendes Anführungszeichen), zeigt die Anzeige
"config.js fehlt oder enthält einen Fehler" statt der Abfahrten.

Haltestellennummern (RBL) der Wiener Linien: https://till.mabe.at/rbl/ - Haltestelle suchen,
Richtung wählen, die Zahl bei "RBL/StopId" übernehmen. Jeder Steig hat eine eigene Nummer, sie legt
die Richtung fest.

### Allgemeine Einstellungen

| Eintrag | Bedeutung | Aktuell |
|---|---|---|
| `refreshSeconds` | Abrufintervall in Sekunden | 30 |
| `hideBelowMinutes` | Abfahrten unter so vielen Minuten ausblenden | 1 |
| `quietHours` | Nachtruhe ohne Abrufe, `"SS:MM"` | 00:00 bis 05:30 |
| `staleMinutes` | Hinweis, wenn der letzte Abruf so lange her ist | 10 |
| `frozenMinutes` | Hinweis, wenn sich ein Kasten so lange nicht ändert | 45 |
| `weather` | Standort und Intervall fürs Wetter, `null` schaltet ab | Atzgersdorf, 10 min |
| `showRbl` | RBL je Zeile einblenden, nur zum Einrichten | false |
| `restBase` | Ausweichquelle der ÖBB, nicht ändern | |

### Einträge eines Kastens

| Eintrag | Bedeutung | Beispiel |
|---|---|---|
| `id` | interner Name, einmalig | `"spiegeln"` |
| `title` | Überschrift | `"Am Spiegeln"` |
| `tag` | kleiner Text daneben | `"Richtung Atzgersdorf"` |
| `source` | `"wl"` Wiener Linien, `"scotty"` ÖBB | `"wl"` |
| `stopIds` | RBL, eine oder mehrere (Wiener Linien) | `["1648"]` |
| `stop` | Haltestellenname statt RBL, fragt beide Richtungen ab | `"Am Spiegeln"` |
| `maxRows` | Anzahl Zeilen | `3` |
| `combine` | Abfahrten derselben Linie je Zeile | `2` |
| `rowsPerLine` | höchstens so viele Zeilen je Linie | `1` |
| `line` | Filter Liniennummer, `^` und `$` = genau diese | `"^58B$"` |
| `towards` | Filter Fahrtziel, `\|` = oder | `"atzgersdorf\|alterlaa"` |
| `hideBelowMinutes` | eigener Ausblendwert für diesen Kasten | `5` |
| `trafficInfo` | Störungsmeldungen einblenden | `true` |
| `planMark` | `false` = Fahrten ohne Echtzeit nicht als "Soll" kennzeichnen | `false` |

ÖBB-Kasten zusätzlich:

| Eintrag | Bedeutung |
|---|---|
| `stopId` | Bahnhofsnummer (evaId), leer = Suche über `query` |
| `query` | Bahnhofsname |
| `skip` | ausgeblendete Verkehrsmittel, z. B. Busse |
| `products` | Vorfilter der ÖBB, `"0000110000000000"` = S-Bahn und Regionalzüge |
| `fetchJourneys` | Rohdatenmenge vor dem Filtern |
| `outbound` | Ziele stadtauswärts (grüne Liniennummer), alle anderen blau |

### Anschluss Bus an S-Bahn (`connect`)

Markiert grün den spätesten Bus, mit dem der früheste Zug Richtung Süden erreicht wird, und
diesen Zug im S-Bahn-Kasten. Beim Zug steht die Umsteigezeit (Abfahrt Zug minus Ankunft Bus).

| Eintrag | Bedeutung | Aktuell |
|---|---|---|
| `panel` | id des S-Bahn-Kastens | `"atzgersdorf"` |
| `towards` | Zugziele, leer = `outbound` des S-Bahn-Kastens | leer |
| `walkMinutes` | Fußweg zur Bushaltestelle | 5 |
| `rideStopIds` | Ankunftshaltestellen, Fahrzeit wird live gemessen | 1734 (60A), 3754 (56A) |
| `rideMinutes` | geschätzte Fahrzeit, wenn die Messung nicht greift | 58B 5, 60A 3, 56A 3, sonst 4 |
| `transferMinutes` | Umstieg Bus zum Bahnsteig | 3 |
| `showFrom`, `showUntil` | Zeitfenster der Markierung | 00:00 bis 07:30 |

## Fully Kiosk

Startseite: https://tax-web.github.io/WienerLinienMonitor/

Advanced Web Settings, "Remove X-Frame, CSP and CORS protection":

```
https://www.wienerlinien.at/*
https://fahrplan.oebb.at/*
https://v6.oebb.transport.rest/*
https://api.open-meteo.com/*
```

Die Ausnahme verarbeitet keine POST-Anfragen, deshalb laufen alle Abrufe per GET.
`fully-settings.json` enthält diese und weitere Einstellungen zum Import.
