# ICS-Viewer

Ein einfacher Viewer für iCalendar-Dateien (`.ics`), bestehend aus einer einzigen HTML-Datei.
Er zeigt Termine übersichtlich an, ohne sie in einen Kalender zu importieren und ohne etwas hochzuladen.

## Direkt online nutzen

**[ICS-Viewer im Browser öffnen →](https://joergnapp.github.io/ICS-Viewer/ICS-Viewer.html)**

Auch online wird die `.ics`-Datei nur lokal in deinem Browser gelesen und nicht an den Server übertragen.

## Benutzung

1. `ICS-Viewer.html` herunterladen.
2. Per Doppelklick im Browser öffnen.
3. Eine oder mehrere `.ics`-Dateien in das Feld ziehen oder per Klick auswählen.

Es gibt keine Installation, keine Abhängigkeiten und keinen Build-Schritt. Der Viewer funktioniert auch offline.

## Funktionen

- Termine nach Tagen gruppiert, mit Uhrzeit, Ort, Beschreibung, Organisator, Teilnehmenden und Link
- Ganztägige und mehrtägige Termine
- Zeitzonen: Zeiten in UTC und mit IANA-Zeitzone (z. B. `TZID=Europe/Berlin`) werden in die lokale Zeit umgerechnet
- Wiederholungsregeln (`RRULE`) als lesbarer Text, z. B. „wöchentlich (Mo, Mi) bis 31.01.2027“
- Abgesagte (`CANCELLED`) und vorläufige (`TENTATIVE`) Termine werden markiert
- Volltextsuche sowie ein Filter „Vergangene ausblenden“
- Mehrere Dateien auf einmal
- Heller und dunkler Modus, je nach Systemeinstellung

## Datenschutz

Die Datei wird ausschließlich lokal im Browser gelesen (`File.text()`). Es gibt keine Netzwerkanfragen,
keinen Server, keine Cookies und kein Tracking. Das lässt sich in den Entwicklertools im Tab „Netzwerk“
nachprüfen.

Inhalte aus der `.ics`-Datei werden nur als Text eingefügt (`textContent`), nie als HTML.
Code aus einer manipulierten Datei kann daher nicht ausgeführt werden.

## Einschränkungen

- Wiederkehrende Termine werden nicht in einzelne Vorkommen aufgelöst. Die Regel wird als Text am ersten Termin angezeigt.
  Ausnahmen (`EXDATE`, `RECURRENCE-ID`) werden nicht berücksichtigt.
- Windows-Zeitzonennamen, wie Outlook sie teils verwendet (z. B. „W. Europe Standard Time“), kennt der Browser nicht.
  Solche Zeiten werden so angezeigt, wie sie in der Datei stehen, und mit der Zeitzone markiert.
- Es werden nur Termine (`VEVENT`) angezeigt, keine Aufgaben (`VTODO`) oder Journaleinträge (`VJOURNAL`).
- Erinnerungen (`VALARM`) werden ignoriert.

## Lizenz

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/deed.de): gemeinfrei, soweit gesetzlich möglich.
Der Code darf ohne Bedingungen und ohne Namensnennung genutzt, verändert und weitergegeben werden,
auch kommerziell. Die Software wird ohne jede Gewährleistung bereitgestellt. Details in [`LICENSE`](LICENSE).
