# Magic Image v5.8.1: QEMU und Zen-Test

Stand: 2026-12-03. Dieser Bericht betrifft **eine 5.8.1-Testkopie**, nicht die produktive v5.7.4-SSD.

## Bestätigter Test vom 2026-12-02

- QEMU startete die vollständige Debian-Live-Umgebung von der Testkopie. Der Agent bediente die Gastoberfläche über QMP ohne Übernahme der Windows-Maus.
- Für den Realtest war die vorhandene Config 8085 nach einer SHA-256-geprüften Sicherung aus dem kanonischen Ordner `#configs` genommen worden. QEMU schrieb in diesem Modus direkt auf die physische Testkopie; das virtuelle Installationsziel war ein separates QCOW2-Laufwerk.
- Magic Image erreichte Zen, lud 8085 und zeigte anschließend den Config-spezifischen Hardwarevergleich sowie „Zen: aktuell“. Das Zen-Protokoll verzeichnet um 20:17:05 „Config 8085 wurde von Zen atomar aktualisiert“.
- Nach dem Wechsel in HardwareCheck und dessen regulärem Herunterfahren endete QEMU. Die Testkopie kam unter Windows online zurück. `#configs/8085` enthielt wieder 54 Dateien. Die relativen Pfade und SHA-256-Hashes entsprachen der zuvor gesicherten 8085; Zen lieferte in diesem Test also inhaltlich dieselbe Version.
- `fsutil dirty query` meldete die Images-Partition nach diesem Lauf **nicht** als fehlerhaft.
- In diesem Durchlauf wurde kein Windows installiert. Frühere QEMU-Läufe hatten einen Windows-Gast und den Nachlauf separat erreicht.

## Einordnung des NTFS-Problems

Bei einem früheren Realtest war die Images-Partition unter Windows als prüfbedürftig markiert. `chkdsk /scan` verlangte damals eine Offline-Reparatur; `chkdsk /f /x` endete anschließend ohne verbleibende Dateisystemfehler und ohne defekte Sektoren. Ein weiterer QEMU-Hänger wurde beendet und die Testkopie mit einem verifizierenden Recovery-Skript wieder online gebracht. Der erfolgreiche Download vom 2. Dezember hinterließ dagegen **kein** Dirty-Flag. Daher ist „jeder Zen-Download setzt Scan needed“ nicht belegt; der Zusammenhang zwischen Schreibphase, NTFS-Mount und Gast-Shutdown ist noch offen.

## Nächster gezielter Versuch

Die allgemeine Startdatei ist lokal `virtual-linux-lab/vm/Magic-Image-Test-VM.exe`. Sie bietet einen Overlay-Modus und für die verifizierte Testkopie einen Realtest mit echter Schreibwirkung auf der Images-Partition. Vor und nach einem einzelnen Download den NTFS-Dirty-Status festhalten, im Gast den Mount-Typ und die Optionen sowie Rückgabecodes von Remount, `sync` und `umount` protokollieren und regulär herunterfahren. So lässt sich eingrenzen, ob das Flag beim Schreiben, beim erneuten Nur-Lesen-Mount oder beim Beenden entsteht.

Ein einzelner sauberer Lauf ist noch keine Freigabe für weitere Anwender-SSDs. Vor einer Vervielfältigung die gewünschte Referenzkopie eindeutig identifizieren und ihre Boot- und Runtime-Dateien sowie Partitionen anhand von Hashes prüfen.
