# Tsuru Launcher

> Tauri + Rust Minecraft Launcher als Lernprojekt, noch in Entwicklung, kein Cracked/Offline-Bypass.

Minimalistischer Minecraft-Launcher auf Tauri v2.

## Über dieses Projekt

Tsuru ist ein privates Lernprojekt, um Tauri, Rust und die Launcher-Abläufe von Minecraft (Versionsmanifest, Bibliotheken, Assets, Mod-Loader) zu verstehen. Es ist noch in Entwicklung, vieles ist unfertig und kann sich jederzeit ändern.

Das Projekt ist ausdrücklich **kein Cracked-Launcher oder Hack-Launcher** und enthält keine Funktionen, um den Kauf von Minecraft oder die Anmeldung bei Servern zu umgehen. Wer spielen will, braucht Minecraft: Java Edition.

## Discord Rich Presence
Der Launcher kann in Discord anzeigen, dass er geöffnet ist oder welche Instanz gerade gespielt wird. In den Einstellungen lässt sich das ein- und ausschalten.

## Was funktioniert
- Instanzen anlegen, starten, beenden, löschen, Ordner öffnen
- Release- und Snapshot-Versionen von Mojang
- Download von Client, Bibliotheken, Natives und Assets (parallel)
- Spielausgabe live im Protokoll
- Lokaler Offline-Modus (nach Verifikation), RAM und optional ein eigener Java-Pfad in den Einstellungen
- Java wird automatisch von Mojang geladen (passend zur Minecraft-Version, getrennt pro Runtime). Ein eigener Java-Pfad in den Einstellungen hat Vorrang
- Mod-Loader Fabric und Quilt (neueste stabile Loader-Version wird automatisch gewählt)
- Mods-Tab: installierte Mods ein-/ausschalten und entfernen, Mods über Modrinth suchen und installieren (Pflicht-Abhängigkeiten wie Fabric API kommen automatisch mit)
- Mod-Updates: installierte Mods werden über ihren Hash bei Modrinth erkannt, neuere Versionen einzeln oder alle auf einmal installiert
- Mod-Details: Beschreibung (README) anzeigen und jede beliebige Version installieren, auch ältere oder für andere Minecraft-Versionen
- Kompatibilitätsprüfung (Daten von Modrinth): vor jeder Installation oder Aktualisierung wird auf Inkompatibilitäten mit installierten Mods, fest verlangte Abhängigkeitsversionen und fehlende Pflicht-Abhängigkeiten geprüft, mit Rückfrage bei Problemen. Die Versionsliste zeigt Warnungen pro Version, die Mod-Liste Probleme des aktuellen Zustands und Konflikte durch ausstehende Updates. „Alle aktualisieren“ fragt bei riskanten Updates nach
- Reiter „Shader“: Shader-Pakete bei Modrinth suchen und installieren (passend zur Minecraft-Version und zu Iris), installierte Shader entfernen. Iris samt Sodium lässt sich mit einem Klick nachinstallieren
- Reiter „Optimierung“: Leistungs-Mods (Sodium, Lithium, FerriteCore, Particle Core, BadOptimizations, More Culling u. a.) mit Konfliktprüfung installieren, Arbeitsspeicher und Java-Argumente pro Instanz einstellen, Grafikprofile für die options.txt anwenden
- Discord Rich Presence (optional, abschaltbar)

## Noch nicht enthalten
- Microsoft-Login (aktuell nur lokaler Offline-Modus)
- Forge und NeoForge
- Modpacks
- SHA1-Prüfung der Downloads
- Sehr alte Versionen (vor 1.6) mit "virtual"-Assets

Die Kompatibilitätsprüfung kennt nur, was Autoren bei Modrinth eintragen. Konflikte, die dort fehlen, und Mods ohne Modrinth-Eintrag werden nicht erkannt.

## Daten
Alles liegt im App-Datenordner (z. B. `~/.local/share/app.tsuru.launcher`):
`instances/<id>/minecraft` ist das Spielverzeichnis, `versions`, `libraries` und `assets` sind geteilt.

## Rechtliches
Tsuru ist ein inoffizielles Projekt und steht in keiner Verbindung zu Mojang Studios, Microsoft, Modrinth oder Discord. „Minecraft“ ist eine Marke von Mojang Studios. Spieldateien werden direkt von den offiziellen Mojang-Servern geladen, Mods und Shader von Modrinth.
