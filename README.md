# Pärchen

Selbst gemalt von romeomike: das Aufdeckspiel vom Küchentisch – Tierpaare finden, gegen die Rechenmaschine in drei Stufen oder zu zweit an einem Gerät. Ein einzelnes HTML-Dokument, ohne Server, ohne Tracking, ohne externe Abhängigkeiten.

**Live:** https://www.btm404.de/Paerchen/

---

## Was die Anwendung kann

| Bereich | Funktion |
|---------|----------|
| **Spiel** | 32 selbst gemalte Tiere; 12, 24 oder 32 Paare (24, 48 oder 64 Karten). Bei 12 und 24 Paaren werden die Tiere jedes Mal neu ausgelost. |
| **Gegner** | Rechenmaschine in drei Stufen oder zu zweit an einem Gerät |
| **Stufen** | Leicht merkt sich die Karten der letzten zwei Züge, Mittel die der letzten sechs, Schwer jede Karte, die einmal offen lag. |
| **Chef kommt!** | Der rote Not-Aus-Knopf zeigt sofort eine Tabelle; das Spiel steht still. „Zurück“ oder Esc führt zurück. |
| **Ambiente** | Küchentisch aus heller Buche mit bestickter Tischdecke; nachts dieselbe Buche im Lampenlicht. |

---

## Bedienung

Karten antippen oder mit Pfeiltasten wählen und mit Enter bzw. Leertaste aufdecken. Ein gefundenes Pärchen bleibt offen, und wer es gefunden hat, ist gleich noch einmal dran; sonst werden beide Karten nach kurzer Zeit (oder per Antippen) wieder umgedreht. Paare, Gegner und Stufe lassen sich jederzeit umstellen – dabei beginnt ein neues Spiel.
Das Spiel läuft ausschließlich im Browser; es wird nichts gespeichert und nichts übertragen.

---

## Annahmen & Grenzen

- Spielregeln: Wer dran ist, deckt zwei Karten auf. Gleiches Tier = Pärchen, ein Punkt und noch ein Zug. Sind alle Pärchen gefunden, gewinnt, wer mehr hat; gleich viele = unentschieden.
- Die Rechenmaschine hat ein fest begrenztes Gedächtnis (2 bzw. 6 Züge oder alles). Unbekannte Karten wählt sie zufällig.
- Zufallsquelle: `crypto.getRandomValues` mit Verwerfungsverfahren, Mischen nach Fisher–Yates.
- Bewusst ohne Uhr, Bestzeiten oder Bestenliste. Der Spielstand gilt nur, solange die Seite offen ist.
- Bei 32 Paaren werden die Karten auf sehr schmalen Handys klein; dafür gibt es 12 und 24 Paare.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Tierzeichnungen und Tischdecke als Inline-SVG; vollständig offline lauffähig.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- Strenge Content Security Policy: Die Seite darf nichts von außen nachladen.
- Hell- und Dunkelmodus (folgt der Geräteeinstellung, im Zahnrad umschaltbar).
- `index.html` ist minifiziert.

---

## Zeichnungen

Die Tierzeichnungen stammen von romeomike und werden mit Genehmigung verwendet; alle Rechte daran liegen bei romeomike.

---

## Schriften

Kalam – © 2014 Indian Type Foundry; Patrick Hand – © 2010–2012 Patrick Wagesreiter; SIL Open Font License 1.1.
Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten – auch an Logo, Favicon, Grafiken, Texten und Gestaltung sowie an den Zeichen „btm404“ und „tangomike“; jede Verwendung, auch auszugsweise oder zum Training von Software, nur mit schriftlicher Genehmigung. Siehe [LICENSE](LICENSE).
Privates, nicht kommerzielles Angebot. Kontakt, Lob und Tadel: operator@btm404.de
[Übersicht & Datenschutz](https://www.btm404.de/)
