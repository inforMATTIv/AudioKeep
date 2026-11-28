# AudioKeep 2.0

Temporary macOS workaround for ASTRO A50 X setups where pausing Spotify or YouTube silences unrelated Bluetooth audio. AudioKeep requires Apple Silicon, macOS 13 or later, and administrator authorization to activate the workaround. Its menu is in German. **System-wide media controls are limited while the workaround is active.**

AudioKeep ist eine native macOS-Menüleisten-App für Apple Silicon ab macOS 13. Im getesteten Aufbau mit dem ASTRO A50 X trat der Bluetooth-Tonausfall bei aktiviertem Workaround während eines mehrstündigen Livestreams nicht auf. AudioKeep hält dafür den macOS-Mediendienst `mediaremoted` vorübergehend an. Das Kopfhörer-Symbol wird grün, sobald der Prozessstatus das Anhalten bestätigt.

## Start und Bedienung

1. Entpacke den App-Download oder erstelle die App wie unten beschrieben. Öffne anschließend `AudioKeep.app` im Finder. Der Download ist lokal signiert und nicht von Apple notarisiert. Wenn macOS den Download blockiert, kannst du die App aus dem Quellcode lokal bauen.
2. Öffne AudioKeep über das Kopfhörer-Symbol. Unter **Mediendienst** steht der überprüfte Prozesszustand.
3. Verwende **Administratorautorisierung prüfen**, um die macOS-Abfrage zu testen. Diese Schaltfläche prüft die privilegierte Identität und sendet kein Signal an den Mediendienst.
4. Aktiviere **Bluetooth-Fix aktivieren**, wenn du den Fix testen möchtest. macOS fragt nach der Administratorautorisierung. Während der Fix aktiv ist, ist die systemweite Mediensteuerung eingeschränkt.
5. Schalte den Fix aus oder wähle **AudioKeep beenden**, um den Dienst fortzusetzen. Bei einem App-Absturz übernimmt der getrennte Watchdog.

**Bei Anmeldung starten** registriert die App über das Anmeldeobjekt von macOS. Der Fix bleibt bei jedem App-Start aus. Verschiebe die App vor der Registrierung an einen festen Ort.

## Dienststeuerung

AudioKeep prüft PID, Startzeit, Eigentümer, ausführbare Datei und Prozessstatus. Die privilegierte Aktion läuft über die macOS-Administratorabfrage und verwendet dieselben Signale wie `sudo kill -STOP` beziehungsweise `sudo kill -CONT`. Die App speichert keine Passwörter und ändert keine sudoers-Regeln. Der Watchdog startet vor dem STOP-Signal. Er überwacht die Lebensdauer der App und einer Kontrollverbindung und sendet CONT nur an die ursprüngliche Prozessinstanz. AudioKeep greift nicht in den Audiopfad ein.

Der Watchdog kann die Wiederherstellung nur ausführen, solange er selbst läuft und macOS die Signale zulässt. Wenn AudioKeep die Fortsetzung nicht bestätigt, zeigt es dies im Menü an. Die App sieht davon ab, einen bereits durch einen anderen Prozess angehaltenen Dienst zu übernehmen.

## Build und Tests

```sh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
xcodebuild -project AudioKeep.xcodeproj -list
xcodebuild -project AudioKeep.xcodeproj -scheme AudioKeep -configuration Debug \
  -destination 'generic/platform=macOS' -derivedDataPath .build/ServiceDerivedData build
sh Tests/run-service.sh
```

Der Watchdog-Test hält einen eigens gestarteten `sleep`-Prozess an und prüft die Fortsetzung nach normaler Freigabe und nach erzwungenem Absturz seines Besitzers. Der Menütest rendert SwiftUI in heller und dunkler Darstellung. Für beide Tests muss der Benutzer auf die lokale macOS-Sitzung und die Prozessliste zugreifen können. Der lokale Abnahmetest bestätigte STOP und automatische Fortsetzung derselben mediaremoted-Instanz. Der Dienst lief nach dem Test wieder. Der Workaround wurde auf einem Mac mit dem A50 X mehrere Stunden im Livestream getestet. Der Autostart nach einer echten Anmeldung und weitere macOS- und Firmware-Kombinationen sind offen.

## Deinstallation

Deaktiviere das Anmeldeobjekt, beende die App über ihr Menü und verschiebe sie in den Papierkorb. Informationen zum früheren MediaPlayer-Prototyp stehen in `CLI/README-1.x.md`.
