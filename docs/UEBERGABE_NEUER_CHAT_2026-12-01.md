# Projektübergabe – Magic Image Suite
Stand: 2026-12-01

## Zweck dieser Übergabe

Diese Datei ergänzt die historische Übergabe vom 2026-05-29. Sie ersetzt sie nicht. Das Projekt hat sich seitdem deutlich weiterentwickelt: vom HardwareCheck/Acronis-Ablauf zum eigenständigen Magic-Image-Installer auf Debian Live.

## Projektgeschichte und heutiges Ziel

Der damalige Stand in den Dokumenten vom 2026-05-29 beschreibt diesen Ablauf:

Debian Live → HardwareCheck → Image-/Zielauswahl → Handoff → Acronis/Cyber Restore → Windows-Postinstall.

Der aktuelle produktive Live-Stand ist v5.7.4. Er startet schreibgeschützt, hat noch keine Zen-Integration und speichert Sprache bzw. persönliche Einstellungen nicht dauerhaft. Die neueren Stände v5.7.3 test und v5.8.1 sind separate Testversionen. Das Entwicklungsziel ist ein robustes Live-System, das Magic Image und die weiteren Werkzeuge (HardwareCheck und CompactCheck) direkt starten und zwischen ihnen wechseln kann. Es soll Zen-Konfigurationen herunterladen, Images auf der separaten Images-Partition finden und installieren, und persönliche Einstellungen wie Sprache dauerhaft speichern. Die Live-Umgebung soll dabei möglichst robust und unveränderlich bleiben, während genau definierte Nutzerdaten persistent geschrieben werden.

## Leitplanken

- Das System muss auf unterschiedlichen Asus-, HP- und Lenovo-Geräten zuverlässig starten.
- Magic Image, HardwareCheck und CompactCheck müssen erreichbar sein und der Wechsel zwischen ihnen muss zurück zum gemeinsamen Menü führen.
- Zen-Konfigurationen müssen schnell geladen werden. Heruntergeladene Konfigurationen müssen an den kanonischen Ort gelangen, den auch Windows-Handoff und Postinstall-Skripte erwarten.
- Sprache und ausgewählte persönliche Einstellungen sollen Neustarts überstehen.
- Der Live-Systemstart soll nicht von zufälligen Schreibzugriffen auf die Images-Partition abhängen.
- Daten auf der Images-Partition nur gezielt und atomar ersetzen; ein Mount- oder Dirty-FS-Fehler darf nicht den Programmstart verhindern.
- Keine produktiven Images, Lizenzen, Zugangsdaten, WLAN-Schlüssel oder sonstige Geheimnisse in dieses öffentliche Repository schreiben.
- Vor Änderungen an physischen Datenträgern Gerät, Modell, Seriennummer und Rolle der SSD eindeutig prüfen.

## Versions- und Teststand laut Nutzerberichten

### v5.7.4 – aktueller Live-Stand

v5.7.4 war die erste Version, die schreibgeschützt startet. Der Nutzer korrigiert die frühere Einordnung: Diese Version ist fehlerhaft; sie darf nicht als stabile oder funktionale Baseline gelten. Der Schreibschutz war neu gegenüber den Vorgängerversionen. Der Nutzer vermutet, dass die Sprachpersistenz bei v5.7.4 schlicht nicht getestet wurde; ob die Sprache dort gespeichert wird, ist daher offen und nicht als Fehler belegt. Nach jetzigem Kenntnisstand hat v5.7.4 keine Zen-Integration. Die davorliegenden Versionen starteten nicht schreibgeschützt. Ursache und genaue Fehler von v5.7.4 müssen anhand der SSD/Versionsdateien und Tests ermittelt werden.

### v5.8.1 – Referenzkandidat, noch weiter zu verifizieren

Der Nutzer berichtet, dass v5.8.1 auf mehreren Asus-, HP- und Lenovo-Geräten startete. In bisherigen Tests funktionierten Zen-Downloads (unter anderem Configs 8085 und 2222), Sprachspeicherung über Neustarts, der Wechsel zwischen den drei Tools sowie mindestens eine erfolgreiche Installation. Außerdem wurde die Verbindung zu Zen als schneller als bei der Testversion v5.7.3 erlebt.

Offener bekannter Verdacht: Ein Zen-heruntergeladener Config-Ordner wurde manuell gelöscht. Es ist noch zu testen, ob erneutes Herunterladen bzw. späterer Start dann zuverlässig funktioniert. Deshalb v5.8.1 zunächst als stärksten bekannten Funktionsstand behandeln, aber nicht als abschließend freigegeben oder fehlerfrei deklarieren.

### v5.7.3 test – isolierter Reparatur-/Vergleichsstand

Die SSD wurde vom Nutzer ausdrücklich als „5.7.3 test“ bezeichnet, damit sie nicht mit der ursprünglichen v5.7.3 verwechselt wird. Berichtet wurden wiederkehrende Mount-/Zugriffsfehler auf der Images-Partition bzw. dem Config-Repository (zum Beispiel „wrong fs type, bad option, bad superblock“), dadurch fehlende Persistenz und ausbleibende Config-Treffer. Außerdem gab es Startprobleme nach GRUB, bei denen Xorg meldete, die Verbindung zum X-Server sei verloren.

Ein Windows-Handoff nach einer Installation wurde geschrieben und die Windows-Postinstall-Skripte liefen. Ein späterer Screenshot zeigte jedoch, dass der Handoff 8085 zurückwies, weil der erwartete Config-Ordner auf dem Medium fehlte. Das ist ein eigener, reproduzierbarer Pfadfehler: Eine im Live-Tool verfügbare/abgerufene Config muss auch am kanonischen Config-Pfad auf der Images-Partition liegen, bevor Windows-Handoff/Postinstall sie verwenden.

### Partitionen und Persistenz

Das sichtbare Layout eines Datenträgers umfasste MISODEBIAN (FAT32), einen 2-GB-RAW-Bereich, MISOLOIMAGES (NTFS) und MISOLBOOT (FAT32). Der 2-GB-RAW-Bereich wurde als unbenutzt/ohne FAT- oder NTFS-Dateisystem beschrieben. Er könnte als eigener Persistenzbereich geeignet sein, aber das ist noch nicht durch Code- und Datenträgerprüfung belegt. Nicht formatieren oder verändern, bevor Inhalt, Rolle, exakte Partition und Ziel-SSD nachweislich feststehen.

Wichtig: Ein erfolgreicher Windows-Handoff beweist, dass der Handoff-Pfad zur Laufzeit beschreibbar war. Er beweist allein nicht, dass die Images-Partition stets beschreibbar ist oder dass Configs an ihrem kanonischen Ort gespeichert wurden.

## Arbeitsmodell für Stabilität

Bevor eine Config aktualisiert wird, zuerst die Images-Partition gezielt erkennen und read-only bzw. kontrolliert einhängen. Schreibzugriffe sollen nicht parallel oder nebenläufig auf dieselben Dateien erfolgen. Eine neue Config zunächst in eine temporäre Datei/einen temporären Ordner auf demselben Dateisystem schreiben, Inhalt validieren und danach atomar an den kanonischen Pfad verschieben. Bei fehlgeschlagenem Mount, Dateisystemfehler oder nicht erfolgreicher Validierung: vorhandene Dateien erhalten, den Downloadfehler klar anzeigen und das Tool weiter benutzbar lassen.

Persönliche Einstellungen sollten getrennt von Images und Configs gespeichert werden (idealerweise auf einem dedizierten, klar identifizierten Persistenzbereich oder als gezielt gemounteter Speicher). Beim Boot zunächst Live-System stabil starten, Persistenz unabhängig einhängen und erst danach Einstellungen laden. Ein nicht erreichbarer Persistenzbereich soll höchstens dazu führen, dass Änderungen nur für diese Sitzung gelten.

## Nächste Tests, in dieser Reihenfolge

1. **Referenzstand absichern:** v5.8.1 und „5.7.3 test“ anhand von Datenträgerkennung, Partitionen und Versionsdateien eindeutig dokumentieren. Keine SSD nur anhand des Labels zuordnen.
2. **v5.8.1 Lösch-/Neudownloadtest:** eine entbehrliche, bekannte Config nach Sicherung/Prüfung entfernen; erneut über Zen laden; prüfen, ob sie am kanonischen Config-Ordner auf MISOLOIMAGES landet und nach Neustart wieder lesbar ist.
3. **Handoff-Kette:** dieselbe Config-Auswahl durch Magic Image → Handoff → Windows-Postinstall verfolgen; Pfad und Config-Ordner auf jedem Schritt protokollieren.
4. **5.7.3 test Fehler erfassen:** Mount-Kommando, erkannte Dateisystemsignatur, Kernel-/dmesg-Fehler, Mount-Optionen und die tatsächlich verwendete Config-Pfadvariable protokollieren. Erst danach Ursache zwischen Dateisystemzustand, falscher Partition, Mount-Optionen und abweichendem Pfad unterscheiden.
5. **Toolwechsel:** Magic Image → HardwareCheck → zurück; CompactCheck → zurück; jeweils auch Neustart prüfen.
6. **Persönliche Einstellungen:** Sprache DE/CZ/EN einzeln ändern und nach Neustart verifizieren. EN-Absturz separat mit Log erfassen.
7. **Bootstabilität:** GRUB → Kernel/Live-Image laden → Xorg/GUI → Magic Image. Bei Abbruch letzte Kernelzeilen, Xorg-Log und Startprotokoll sichern.

## Mindestprotokoll für jeden Test

- SSD-Rolle: v5.8.1 Referenz / 5.7.3 test / disposable clone
- Hersteller, Modell, Seriennummer, Kapazität
- Partitionstabelle: Nummer, Start/Größe, Typ/Label, Dateisystem
- Versionsanzeige und Build-/Dateihashes, soweit verfügbar
- Zeitstempel und konkrete Aktion
- Status: Netzwerk, Zen, Config-ID, Config-Quell- und Zielpfad
- Mount-Quelle, Mount-Ziel, Optionen und Rückgabecode
- Ergebnis nach Neustart
- Handoff-/Windows-Postinstall-Config-Pfad
- relevante Logs, aber ohne Zugangsdaten/WLAN-Schlüssel

## Historische Dokumente

Die Übergabe vom 2026-05-29, das alte Acronis-Sicherheitsprotokoll und die damaligen Test-/Hashlisten bleiben als historische Dokumentation erhalten. Ihre Acronis-spezifischen nächsten Schritte sind nicht automatisch die aktuellen Projektaufgaben.

