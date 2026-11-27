# LIVE – Firewall-Dashboard für IPFire

**Version 2.1 BETA | IPFire 2.29 | Unabhängiges Community-Projekt**

[English](README.md) · [Installer](install-LIVE.sh) · [CGI-Quellcode](LIVE.cgi)

LIVE ist ein browserbasiertes Monitoring- und Reporting-Dashboard für IPFire. Es visualisiert vorhandene Firewall-Protokolle auf einer animierten Weltkarte, in interaktiven Diagrammen und Ranglisten. Das Dashboard integriert sich in die originale IPFire-Weboberfläche und lässt sich alternativ eigenständig oder auf mehreren Monitoren anzeigen.

> [!WARNING]
> **BETA-SOFTWARE – INSTALLATION UND NUTZUNG AUF EIGENE VERANTWORTUNG**
>
> LIVE v2.1 befindet sich in der Beta-Phase und wird aktiv weiterentwickelt. Eine umfassende unabhängige Sicherheitsprüfung und die Freigabe für sämtliche IPFire-2.29-Core-Updates und Themes stehen aus. Programmfehler, unvollständige oder fehlerhafte Auswertungen, erhöhte CPU- und RAM-Auslastung, Datenverlust, Sicherheitsprobleme oder Störungen der Firewall und WebGUI können nicht ausgeschlossen werden.
>
> Installation, Updates und Nutzung erfolgen auf eigene Verantwortung und eigenes Risiko. Der Installer wird mit Root-Rechten ausgeführt: Quellcode und Download vor der Ausführung prüfen. Vor der Installation eine vollständige Systemsicherung erstellen und die Wiederherstellung testen. Zunächst ausschließlich in einer isolierten Testumgebung einsetzen; der Einsatz auf produktiven oder geschäftskritischen Systemen wird während der Beta-Phase nicht empfohlen.
>
> Die Software wird im vorliegenden Zustand ohne Zusicherung oder Garantie bereitgestellt, soweit gesetzlich zulässig. Eine Haftung wird nur im gesetzlich zulässigen Umfang ausgeschlossen; zwingende gesetzliche Ansprüche und Haftungstatbestände bleiben unberührt. LIVE ist ein unabhängiges Community-Projekt, kein offizielles IPFire-Add-on und kein Ersatz für IDS/IPS.

## Schnellinstallation mit einem Befehl (empfohlen)

**IPFire 2.29 · SSH · root**

1. Als `root` per SSH auf der IPFire anmelden.
2. Nach vollständiger Systemsicherung und Prüfung des [Installer-Quellcodes](install-LIVE.sh) den folgenden Befehl ausführen:

```bash
curl -fL --proto '=https' --proto-redir '=https' -o /root/install-LIVE.sh https://raw.githubusercontent.com/Lukasz-Wrobel/LIVE-for-IPFire/main/install-LIVE.sh && echo '5fbfa3b3f81f02e85f2b0f8d406ebe41da3badad3b7dd35814bba2bc1f6deb42  /root/install-LIVE.sh' | sha256sum -c - && bash -n /root/install-LIVE.sh && bash /root/install-LIVE.sh
```

Der Befehl lädt den Installer über HTTPS direkt von GitHub nach `/root/install-LIVE.sh`, prüft die feste SHA-256-Prüfsumme dieser Beta-Version sowie die Shell-Syntax und startet die Installation nur, wenn alle Prüfungen erfolgreich sind. Kein manuelles Hochladen auf die Firewall erforderlich.

Danach in der IPFire-WebGUI **Protokolle → LIVE** öffnen oder `https://IPFIRE-IP:444/cgi-bin/LIVE.cgi` aufrufen. Ein Neustart ist normalerweise nicht nötig.

Voraussetzungen: ausgehender HTTPS-Zugriff auf GitHub, `curl`, `sha256sum`, `bash` und ein öffentliches Repository mit `install-LIVE.sh` im Branch `main`. Bei HTTP 404 den Branch und Dateinamen prüfen. Bei abweichender Prüfsumme nicht ausführen; die zur gewünschten Version gehörende Prüfsumme aus vertrauenswürdiger Quelle prüfen. Die Prüfsumme bestätigt die Übereinstimmung mit dieser Version, nicht deren Sicherheit. Ohne Internetzugriff auf der Firewall die Offline-Installation unten verwenden.

## Screenshots

Die folgenden Screenshots wurden aus der Oberfläche von LIVE v2.1 mit **1.842 synthetischen Firewall-Ereignissen** und simulierten Länderzuordnungen gerendert. IP-Adressen wurden in den Bildern verpixelt. Die Bilder zeigen keine realen Firewall-Ereignisse und belegen keine geprüfte Installation auf physischer IPFire-Hardware.

### Weltkarte und Ranglisten

![Weltkarte und Ranglisten](screenshots/worldmap.png)

### Dashboard-Übersicht (Deutsch)

![Dashboard-Übersicht (Deutsch)](screenshots/dashboard-de.png)

### Analyse: Radar, Donut und Zeitverlauf

![Analyse: Radar, Donut und Zeitverlauf](screenshots/analytics.png)

### IP- und Regel-Ranglisten

![IP- und Regel-Ranglisten](screenshots/rankings.png)

### Firewall-Ereignisse

![Firewall-Ereignisse](screenshots/firewall-logs.png)

### Dashboard- und Standort-Einstellungen

![Dashboard- und Standort-Einstellungen](screenshots/settings.png)

### Dashboard-Übersicht (Englisch)

![Dashboard-Übersicht (Englisch)](screenshots/dashboard.png)

## Funktionen

- Animierte Weltkarte mit konfigurierbarem Standortnamen, Stadt und Koordinaten.
- LIVE-Ansicht des aktuellen Tages mit Schnellvorschau und vollständigem Nachladen.
- Historische Auswertung nach Tag, Kalenderwoche, Monat, freiem Zeitraum oder Gesamtarchiv.
- Spinnen-, Donut- und Zeitverlaufsdiagramme sowie aufklappbare Länder-, Port- und IP-Ranglisten.
- Vollständige IPv4- und IPv6-Adressen, Quell- und Zielports, Protokolle und Firewall-Regelbezeichnungen.
- Durchsuchbarer Log-Monitor mit Seitennavigation; kein festes Gesamtlimit für die Ereignisauswertung.
- PDF-Zusammenfassungen, PDF-Reports mit Ereignissen und CSV-Export.
- Einzelne Module als Popup oder im Vollbild für mehrere Monitore, mit gemeinsamer Datenquelle.
- Deutsch und Englisch, verschiedene Themes, speicherbare Layouts und Standortkonfiguration.
- Ladefortschritt, inkrementelle Logabfrage, optionaler Archivindex, ECO- und Schlafmodus.
- Lokale IPFire-Location-Datenbank und eingebettete Karten; keine externen APIs oder CDNs nötig.

## Voraussetzungen

- IPFire 2.29 mit funktionsfähiger WebGUI und den benötigten Perl-Modulen (u. a. JSON::PP, IO::Uncompress::Gunzip, Time::HiRes, Digest::SHA und File::Temp).
- SSH-Zugang als root zur Installation; authentifizierter WebGUI-Zugang zur Nutzung.
- Moderner Browser mit JavaScript, Fetch, localStorage und Vollbildunterstützung. Bei Bedarf Popups zulassen.
- Aktivierte Firewall-Protokollierung, Leserechte des tatsächlichen CGI-Benutzers für `/var/log/messages` und lokale Location-Datenbank für Länderzuordnung.
- Aktuelle Systemsicherung und ausreichend Arbeitsspeicher für die gewählten Logmengen.

## Variante A – Offline-Installation per Installer

Die Datei `install-LIVE.sh` enthält bereits die vollständige CGI-Datei. Ein separater Upload von `LIVE.cgi` ist nicht notwendig.

1. Installer aus dem Repository bzw. Release herunterladen. Vor Ausführung als root den Quellcode prüfen und gegebenenfalls die SHA-256-Prüfsumme mit der Release-Prüfsumme vergleichen.
2. Per SCP oder SFTP (z. B. WinSCP) nach `/root/` auf die IPFire kopieren. Unix-Zeilenenden (LF) beibehalten.
3. Per SSH als root anmelden und ausführen:

```bash
cd /root
bash -n install-LIVE.sh
bash install-LIVE.sh
```

Der Installer prüft die IPFire-Verzeichnisstruktur, Perl-Module sowie CGI- und Menüsyntax, sichert vorhandene LIVE-Dateien und installiert automatisch:

| Pfad | Funktion |
|---|---|
| `/srv/web/ipfire/cgi-bin/LIVE.cgi` | Dashboard (root:root, 0755) |
| `/var/ipfire/menu.d/75-live-dashboard.menu` | Separater Menüeintrag (root:root, 0644) |
| `/var/ipfire/live-dashboard-backups/` | Root-geschützte Sicherungen und Rollback-Status |

Danach in der WebGUI **Protokolle → LIVE** wählen (Englisch: **Logs → LIVE**). Ein Neustart ist normalerweise nicht erforderlich. Der Installer lädt keine Pakete herunter, ändert keine Firewall-Regeln und erweitert keine Logdateiberechtigungen.

## Variante B – Manuelle Installation

`LIVE.cgi` herunterladen und nach `/root/LIVE.cgi` auf die IPFire kopieren. Als root zunächst die Syntax prüfen:

```bash
perl -c /root/LIVE.cgi
```

Nur bei erfolgreicher Syntaxprüfung fortfahren:

```bash
if [ -f /srv/web/ipfire/cgi-bin/LIVE.cgi ]; then
  cp -p /srv/web/ipfire/cgi-bin/LIVE.cgi "/root/LIVE.cgi.backup.$(date +%Y%m%d-%H%M%S)"
fi
install -o root -g root -m 0755 /root/LIVE.cgi /srv/web/ipfire/cgi-bin/LIVE.cgi
```

Diese Variante installiert ausschließlich die CGI-Datei. Sie erzeugt weder den Menüeintrag noch den automatischen Rollback-Status. Für die vollständige Integration den Installer verwenden. Groß- und Kleinschreibung beachten.

## Dashboard öffnen

`IPFIRE-IP` durch die eigene Management-IP-Adresse ersetzen:

```text
https://IPFIRE-IP:444/cgi-bin/LIVE.cgi
https://IPFIRE-IP:444/cgi-bin/LIVE.cgi?standalone=1
```

Die erste Adresse verwendet die nativen IPFire-Header- und Footer-Funktionen und ein gleichursprüngliches IFrame. Die zweite Adresse öffnet LIVE eigenständig. Einzelne Module über Popup oder Vollbild auf weitere Monitore verschieben. Das Hauptdashboard muss für die Datenversorgung seiner Popups geöffnet bleiben.

## Bedienung

Unter Einstellungen lassen sich Sprache, Kartenstandort, Aktualisierungsintervall, Farbschema, Modulreihenfolge und Sichtbarkeit anpassen. Gespeicherte Einstellungen gelten für den jeweiligen Browser; Layouts können exportiert und importiert werden.

Für laufendes Monitoring **LIVE / Heute** wählen. Für historische Auswertungen den Zeitraum auswählen und den Ladefortschritt beachten. Die erste Anzeige ist eine Schnellvorschau, keine vollständige Tages- oder Zeitraumstatistik. PDF- und CSV-Exporte beziehen sich auf den geladenen Zeitraum. Bei sehr großen Archiven oder vollständigen PDF-Reports können Ladezeit und Speicherbedarf erheblich steigen.

## Fehlerbehebung

| Problem | Lösung |
|---|---|
| LIVE fehlt im Menü | Installation prüfen, WebGUI neu laden und doppelte Menüeinträge ausschließen. |
| 403 Forbidden | Über die authentifizierte WebGUI zugreifen. Authentifizierung nicht umgehen. |
| 503 / native Oberfläche fehlt | Standalone-Ansicht testen; IPFire-Core-Update und Header-Schnittstelle prüfen. |
| Keine Ereignisse | Firewall-Protokollierung und Leserechte des tatsächlichen CGI-Benutzers prüfen. |
| Keine Länder | Lokale Location-Datenbank und Funktionen prüfen. Private/unbekannte Adressen haben ggf. keine Zuordnung. |
| Popup blockiert | Popups für die vertrauenswürdige IPFire-WebGUI zulassen. |
| Hohe CPU- oder RAM-Last | Abfrageintervall verlängern, kürzeren Zeitraum wählen, pausieren oder schließen. |

Leichtgewichtige Diagnose per SSH:

```bash
perl -c /srv/web/ipfire/cgi-bin/LIVE.cgi
perl /srv/web/ipfire/cgi-bin/LIVE.cgi --check
```

`--check` prüft die Lesbarkeit für den ausführenden Benutzer, nicht zwingend für den Webserver. Logs nicht allgemein lesbar machen. `--check-full` ist eine vollständige Archivabfrage und für eine reine Syntaxprüfung nicht erforderlich.

## Update und Rücksicherung

Bei einer Installer-Installation genügt für ein Update die erneute Ausführung des neuen Installers. Die vorherigen Dateien werden gesichert. Rücksicherung:

```bash
cd /root
bash install-LIVE.sh --rollback
```

Rollback stellt den zuletzt gesicherten Zustand wieder her, gegebenenfalls den Zustand ohne LIVE. Browser-Einstellungen und optionaler Metadatenindex bleiben erhalten. Bei manueller Installation ist die manuelle Sicherung wiederherzustellen. Nach IPFire-Core-Updates die Funktion überprüfen.

## Sicherheit und Datenschutz

LIVE ist für authentifizierte Administratoren in einem vertrauenswürdigen Managementnetz vorgesehen. Die WebGUI nicht öffentlich im Internet freigeben. LIVE verwendet den authentifizierten WebGUI-Benutzer (`REMOTE_USER`), nicht eine eigene Anmeldung. Es wird kein permanenter Analysedienst installiert. Der optionale private Archivindex unter `/var/tmp/` enthält Dateimetadaten und Datumsgrenzen. Bereits laufende Abfragen können nach Schließen eines Fensters kurz weiterlaufen.

Firewall-Protokolle, IP-Adressen und Exporte können vertrauliche oder personenbezogene Informationen enthalten. Keine echten Logs, Zugangsdaten, Konfigurationsbackups oder ungeschwärzten Screenshots veröffentlichen. Für Fehlerberichte synthetische oder angemessen bereinigte Daten nutzen. Kartenpositionen sind ungefähre Länderzuordnungen, keine exakten Angreiferstandorte. Blockierte Pakete sind nicht automatisch nachgewiesene Angriffe. Statistiken beruhen auf erkannten Logbezeichnungen und bilden nicht den gesamten Netzwerkverkehr ab.

## Entwicklung

Die CGI-Datei ist im Shell-Installer eingebettet. Bei Änderungen müssen beide Quellstände synchron gehalten und anschließend geprüft werden. Bei den vorliegenden v2.1-Dateien ist der eingebettete CGI-Quellcode identisch mit der separaten Datei. Vor neuen Releases Authentifizierung, Installation, Rollback, Logparser und WebGUI-Integration testen.

## Lizenz und Danksagung

**Vorgeschlagene Projektlizenz: GNU General Public License v3.0 (GPL-3.0-only), vorbehaltlich Bestätigung durch den Projektverantwortlichen.** Vor einer Open-Source-Veröffentlichung Rechte und Lizenzwahl bestätigen, vollständigen Lizenztext als `LICENSE` hinzufügen, passende Hinweise im Quellcode ergänzen und diesen Abschnitt aktualisieren. Dieser Entwurf erteilt bis dahin keine zusätzlichen Nutzungsrechte an geschütztem Projektcode.

- [IPFire](https://www.ipfire.org/) ist ein eigenständiges Open-Source-Firewall-Projekt. LIVE verwendet die installierten WebGUI- und Location-Schnittstellen. Deren Lizenzen und Urheberrechtshinweise bleiben unberührt. Siehe [IPFire-Lizenzinformationen](https://www.ipfire.org/docs/legal/licenses).
- Die eingebettete Karte ist im Quellcode als Natural Earth ausgewiesen. Natural Earth stellt die Kartendaten gemeinfrei bereit: [Nutzungsbedingungen](https://www.naturalearthdata.com/about/terms-of-use/).
- LIVE wurde mit KI-Unterstützung entwickelt. Es ist ein unabhängiges, inoffizielles Community-Projekt ohne behauptete Verbindung, Empfehlung oder Unterstützung durch das IPFire-Projekt. Fremde Produktnamen dienen der Kompatibilitätsbeschreibung.

## Fehlerberichte

GitHub Issues mit LIVE-Version, IPFire-Version und Core Update, Browser, reproduzierbaren Schritten und bereinigten Fehlermeldungen nutzen. Keine Zugangsdaten oder sicherheitsrelevanten Logs veröffentlichen. Mögliche Sicherheitslücken zunächst vertraulich mit dem Projektverantwortlichen abstimmen.
