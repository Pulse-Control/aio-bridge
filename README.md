# AIO Bridge

**English** · [Deutsch](#deutsch)

AIO Bridge is a dual-pane explorer for Visual Studio Code. Each pane has its own tabs and can show local folders, SFTP servers, HashiCorp Vault, Kubernetes, AWS CloudWatch, Sentry, KeePass databases or Microsoft Entra ID. You browse, compare and copy between both sides without leaving the editor – with the keyboard workflow of a classic twin-panel commander: function key bar, marking, packing and unpacking, file search and quick view.

> The user interface and the built-in manual are available in English and German. AIO Bridge follows the display language of VS Code; the setting `aioBridge.language` selects a language explicitly.

![AIO Bridge with a local project folder on the left and an SFTP server on the right](https://raw.githubusercontent.com/Pulse-Control/aio-bridge/main/docs/screenshots/en/files-sftp.png)

*Screenshots show example data.*

## Features

**Two panes, many tabs**

- Independent tabs per side with their own connection and path. Tabs can be pinned, renamed and reordered, and are restored with the window.
- Adjustable splitter, keyboard navigation (Tab switches panes, Escape closes view and edit tabs), type-to-select, multi-selection and context menus.
- All tables offer resizable and reorderable columns and sorting by any column.

**Local files and SFTP**

- View files read-only or edit them in the VS Code editor. Remote changes are written back on save.
- Copy and move files and whole folders between local folders and SFTP servers, or between two servers, also with cut, copy and paste (Ctrl+X/C/V).
- Calculate folder sizes on demand (Shift+Alt+Enter). On Windows: **This PC** with all drives, and file attributes in the **Mode** column.
- Function key bar F1–F10 as in classic twin-panel commanders (with Shift and Alt layers), and a footer per pane with the number and size of files, folders, the selection and the free space of the drive.
- Commander keys: mark with Insert, Space and Num +/−/*, pack to ZIP (Alt+F5) and unpack (Alt+F9) to the other side, find files by name and content (Alt+F7), quick view of text, images and binaries in the other pane (Ctrl+Q), swap sides (Ctrl+U), same folder in the other pane (Alt+=), favorites (Ctrl+D).
- Version display in the toolbar with a one-click update as soon as the Marketplace has a newer version.
- Tools menu with recycle bin, drag and drop, renaming several entries with masks and a live preview, recursive folder comparison and sync, file mask, hidden files, back/forward and favorites.
- Archives open like read-only folders: ZIP, RAR, 7z, TAR, TAR.GZ and more – locally, on SFTP servers and nested inside other archives.
- Viewer for binary files (hex view) and images, paging through the images of a folder, including SVG.
- **SQLite** databases (`.db`, `.sqlite` …) in their own tab: tables and views, content with a filter, structure, your own SQL queries and CSV export, read-only.
- Create, rename, duplicate and delete entries, show properties and permissions, compare two files in the diff editor.
- Sign in with a password, the SSH agent or a private key (OpenSSH or PuTTY PPK).

**HashiCorp Vault**

- KV v1 and v2 with namespaces and mounts selected directly in the pane.
- Sign in with a token or with OIDC in the browser.
- Recursive search for secret paths, keys and optionally values.
- Secrets open as a key-value table. Values stay hidden until revealed and can be copied or edited as JSON.

![Vault folder next to a secret shown as a key-value table with hidden values](https://raw.githubusercontent.com/Pulse-Control/aio-bridge/main/docs/screenshots/en/vault-secret.png)

**Kubernetes**

- kubeconfig contexts per tab, navigation through namespaces, workloads, pods and cluster resources.
- Status, events, read-only YAML, CPU and memory metrics, manifest comparison.
- Container and workload logs, live or from the previous instance, with filters and export.
- Search across namespaces and contexts.
- Operations with preview and confirmation: start, stop, scale, restart, pause rollouts, run CronJobs, cordon nodes.
- Container terminals and managed port forwarding.

![Kubernetes pod list with resource warnings next to live container logs](https://raw.githubusercontent.com/Pulse-Control/aio-bridge/main/docs/screenshots/en/kubernetes.png)

**AWS CloudWatch**

- Profiles, SSO sign-in, role assumption and region per tab.
- Log sources with error overview, log search and Live Tail.
- Logs Insights with query templates, metrics charts, alarms and dashboards.
- API workspace for 13 AWS observability services. Write actions are disabled until you enable them for a connection.

![CloudWatch error overview next to the log view with an expanded entry](https://raw.githubusercontent.com/Pulse-Control/aio-bridge/main/docs/screenshots/en/cloudwatch-logs.png)

**Sentry**

- Projects, issues, events with stack traces, breadcrumbs and tags, releases and deployments.
- Open a stack frame in GitHub or in a local checkout. Link a project to a Kubernetes deployment.
- Issue changes such as resolve, mute or assign are optional and disabled by default.

![Sentry issue list next to an issue with its stack trace](https://raw.githubusercontent.com/Pulse-Control/aio-bridge/main/docs/screenshots/en/sentry-issues.png)

**KeePass**

- Open KDBX 3 and KDBX 4 databases with password and/or key file.
- Groups, search, entry editor, protected fields, attachments, history and TOTP.
- Use entries as credentials for SFTP and Vault connections. Automatic locking after inactivity.

![KeePass group next to an entry with protected fields, attachments and TOTP](https://raw.githubusercontent.com/Pulse-Control/aio-bridge/main/docs/screenshots/en/keepass.png)

**Microsoft Entra ID**

- Sign in with your Microsoft account. What you see depends on your read permissions.
- Users, groups, memberships, app registrations, enterprise applications and role assignments.
- Expiry dates of certificates and client secrets, sign-in and audit logs.

**Backup**

- Export and import connections, settings and optionally stored passwords and tokens as a single file, encrypted with a passphrase if you want.

## Getting started

1. Install the extension and click the **AIO Bridge** icon in the editor title bar, or run **AIO Bridge: Open or activate** from the Command Palette. Both panes start with local folders. On the first start, five short hint bubbles point out the most important controls.
2. Run **AIO Bridge: Add connection** or use the connection selector in a pane to add SFTP, Vault, Kubernetes, CloudWatch, Sentry, KeePass or Entra ID.
3. Use **＋** in the tab bar for more tabs and the arrows on entries to copy to the other side.
4. **AIO Bridge: Open manual** shows the complete manual inside VS Code; **AIO Bridge: Show introduction** repeats the hint bubbles.

## Requirements

- Visual Studio Code 1.90 or newer on the desktop (macOS, Windows or Linux).
- Kubernetes: `kubectl` and any sign-in helpers referenced by your kubeconfig must be installed.
- AWS CloudWatch: an AWS profile in your local AWS configuration. SSO profiles are set up with AWS CLI v2.
- Sentry: an API token for your organization. Opening source in GitHub uses the GitHub sign-in of VS Code.
- Vault with OIDC: the Vault role must allow the redirect URI `http://localhost:8250/oidc/callback`.

## Security and privacy

- Passwords, tokens and passphrases are stored only in the secret storage of VS Code and only if you choose to save them. Connection settings contain no secrets.
- AIO Bridge talks directly to the systems you configure. It does not send your data to the publisher or to any other third party.
- Error reporting is off by default. It only becomes active when you enter the DSN of your own Sentry project and enable it; reports can be previewed before sending.
- Changing actions on Kubernetes, AWS and Sentry show what will happen and ask for confirmation.

## License

AIO Bridge is free to use, for private and for commercial purposes. Copying, modifying and redistributing the software or its source code is not permitted. The full terms are in the license file shipped with the extension.

HashiCorp Vault, Kubernetes, Amazon Web Services, Sentry, KeePass, GitHub and Microsoft Entra ID are trademarks of their respective owners. AIO Bridge is an independent project and is not affiliated with or endorsed by them.

## Support

Questions, bug reports and feature requests: [github.com/Pulse-Control/aio-bridge/issues](https://github.com/Pulse-Control/aio-bridge/issues)

## Legal notice

Information according to § 5 DDG (Germany):

Ralf Sommer<br>
c/o POSTFLEX PFX-854-949<br>
Emsdettener Straße 10<br>
48268 Greven<br>
Germany

E-mail: pulsecontrol.support@gmail.com

---

## Deutsch

AIO Bridge ist ein Zwei-Fenster-Explorer für Visual Studio Code. Jede Seite hat eigene Tabs und zeigt lokale Ordner, SFTP-Server, HashiCorp Vault, Kubernetes, AWS CloudWatch, Sentry, KeePass-Datenbanken oder Microsoft Entra ID. Durchsuchen, Vergleichen und Kopieren zwischen beiden Seiten gelingt, ohne den Editor zu verlassen – mit der Tastaturbedienung klassischer Zwei-Fenster-Dateimanager: Funktionstastenleiste, Markieren, Packen und Entpacken, Dateisuche und Schnellansicht.

![AIO Bridge mit lokalem Projektordner links und SFTP-Server rechts](https://raw.githubusercontent.com/Pulse-Control/aio-bridge/main/docs/screenshots/files-sftp.png)

*Die Bildschirmfotos zeigen Beispieldaten.*

> Oberfläche und Handbuch gibt es auf Deutsch und Englisch. AIO Bridge richtet sich nach der Anzeigesprache von VS Code; die Einstellung `aioBridge.language` legt die Sprache fest.

### Funktionen

**Zwei Fenster, viele Tabs**

- Unabhängige Tabs je Seite mit eigener Verbindung und eigenem Pfad. Tabs lassen sich anpinnen, umbenennen und sortieren und werden mit dem Fenster wiederhergestellt.
- Verschiebbarer Splitter, Tastaturnavigation (Tab wechselt das Fenster, Escape schließt Ansehen- und Bearbeiten-Tabs), Auswahl beim Tippen, Mehrfachauswahl und Kontextmenüs.
- Alle Tabellen bieten verstellbare Spaltenbreiten, verschiebbare Spalten und Sortierung über jeden Spaltenkopf.

**Lokale Dateien und SFTP**

- Dateien schreibgeschützt ansehen oder im VS-Code-Editor bearbeiten. Änderungen an entfernten Dateien werden beim Speichern zurückgeschrieben.
- Dateien und ganze Ordner zwischen lokalen Ordnern und SFTP-Servern oder zwischen zwei Servern kopieren und verschieben, auch über Ausschneiden, Kopieren und Einfügen (Strg+X/C/V).
- Ordnergrößen auf Knopfdruck berechnen (Umschalt+Alt+Enter). Unter Windows: **Dieser PC** mit allen Laufwerken und Dateiattribute in der Spalte **Mode**.
- Funktionstastenleiste F1–F10 wie in klassischen Zwei-Fenster-Dateimanagern (mit Umschalt- und Alt-Belegung) und je Fenster eine Fußzeile mit Anzahl und Größe von Dateien, Ordnern, Auswahl und dem freien Speicher des Laufwerks.
- Commander-Tasten: Markieren mit Einfg, Leertaste und Num +/−/*, Packen als ZIP (Alt+F5) und Entpacken (Alt+F9) auf die andere Seite, Dateisuche nach Name und Inhalt (Alt+F7), Schnellansicht von Text, Bildern und Binärdateien im anderen Fenster (Strg+Q), Seiten tauschen (Strg+U), gleicher Ordner im anderen Fenster (Alt+=), Favoriten (Strg+D).
- Versionsanzeige in der Symbolleiste mit Update per Klick, sobald im Marketplace eine neuere Version steht.
- Werkzeugmenü mit Papierkorb, Drag-and-drop, Mehrfach-Umbenennen mit Masken und Live-Vorschau, rekursivem Ordnervergleich und -abgleich, Dateimaske, versteckten Dateien, Zurück/Vor und Favoriten.
- Archive öffnen sich wie schreibgeschützte Ordner: ZIP, RAR, 7z, TAR, TAR.GZ und weitere – lokal, auf SFTP-Servern und verschachtelt in anderen Archiven.
- Ansicht für Binärdateien (Hex) und Bilder mit Blättern durch die Bilder eines Ordners, auch SVG.
- **SQLite**-Datenbanken (`.db`, `.sqlite` …) im eigenen Tab: Tabellen und Ansichten, Inhalte mit Filter, Struktur, eigene SQL-Abfragen und CSV-Export, nur lesend.
- Einträge anlegen, umbenennen, duplizieren und löschen, Eigenschaften und Rechte anzeigen, zwei Dateien im Diffeditor vergleichen.
- Anmeldung mit Passwort, SSH-Agent oder privatem Schlüssel (OpenSSH oder PuTTY-PPK).

**HashiCorp Vault**

- KV v1 und v2 mit Namespaces und Mounts direkt im Fenster.
- Anmeldung mit Token oder per OIDC im Browser.
- Rekursive Suche nach Secret-Pfaden, Keys und optional Values.
- Secrets öffnen sich als Key-Value-Tabelle. Werte bleiben verdeckt, bis sie eingeblendet werden, und lassen sich kopieren oder als JSON bearbeiten.

![Vault-Ordner neben einem Secret als Key-Value-Tabelle mit verdeckten Werten](https://raw.githubusercontent.com/Pulse-Control/aio-bridge/main/docs/screenshots/vault-secret.png)

**Kubernetes**

- kubeconfig-Kontexte je Tab, Navigation durch Namespaces, Workloads, Pods und Cluster-Ressourcen.
- Status, Events, schreibgeschütztes YAML, CPU- und Speichermetriken, Manifestvergleich.
- Container- und Workload-Logs, live oder aus der vorherigen Instanz, mit Filtern und Export.
- Suche über Namespaces und Kontexte.
- Betriebsaktionen mit Vorschau und Bestätigung: Starten, Stoppen, Skalieren, Neustart, Rollout pausieren, CronJobs ausführen, Nodes sperren.
- Container-Terminals und verwaltete Port-Weiterleitungen.

![Kubernetes-Podliste mit Ressourcenwarnungen neben Live-Logs eines Containers](https://raw.githubusercontent.com/Pulse-Control/aio-bridge/main/docs/screenshots/kubernetes.png)

**AWS CloudWatch**

- Profile, SSO-Anmeldung, Rollenübernahme und Region je Tab.
- Logquellen mit Fehlerübersicht, Logsuche und Live Tail.
- Logs Insights mit Suchvorlagen, Metrikdiagramme, Alarme und Dashboards.
- API-Arbeitsbereich für 13 AWS-Dienste. Schreibaktionen bleiben gesperrt, bis sie für eine Verbindung freigegeben werden.

![CloudWatch-Fehlerübersicht neben der Logansicht mit aufgeklapptem Eintrag](https://raw.githubusercontent.com/Pulse-Control/aio-bridge/main/docs/screenshots/cloudwatch-logs.png)

**Sentry**

- Projekte, Issues, Ereignisse mit Stacktrace, Breadcrumbs und Tags, Releases und Deployments.
- Stackframes in GitHub oder im lokalen Checkout öffnen. Projekte mit einem Kubernetes-Deployment verknüpfen.
- Änderungen an Issues wie Beheben, Stummschalten oder Zuweisen sind optional und standardmäßig ausgeschaltet.

![Sentry-Issueliste neben einem Issue mit Stacktrace](https://raw.githubusercontent.com/Pulse-Control/aio-bridge/main/docs/screenshots/sentry-issues.png)

**KeePass**

- KDBX-3- und KDBX-4-Datenbanken mit Passwort und/oder Schlüsseldatei öffnen.
- Gruppen, Suche, Eintragseditor, geschützte Felder, Anhänge, Historie und TOTP.
- Einträge als Zugangsdaten für SFTP- und Vault-Verbindungen verwenden. Automatisches Sperren bei Inaktivität.

![KeePass-Gruppe neben einem Eintrag mit geschützten Feldern, Anhängen und TOTP](https://raw.githubusercontent.com/Pulse-Control/aio-bridge/main/docs/screenshots/keepass.png)

**Microsoft Entra ID**

- Anmeldung mit dem Microsoft-Konto. Sichtbar ist, was die eigenen Leserechte erlauben.
- Benutzer, Gruppen, Mitgliedschaften, App-Registrierungen, Unternehmensanwendungen und Rollenzuweisungen.
- Ablaufdaten von Zertifikaten und Client-Secrets, Anmelde- und Überwachungsprotokolle.

**Sicherung**

- Verbindungen, Einstellungen und auf Wunsch gespeicherte Passwörter und Tokens in eine Datei exportieren und wieder importieren, optional mit Passphrase verschlüsselt.

### Erste Schritte

1. Erweiterung installieren und das **AIO-Bridge-Symbol** in der Editor-Kopfzeile anklicken oder **AIO Bridge: Öffnen oder aktivieren** über die Befehlspalette ausführen. Beide Fenster starten mit lokalen Ordnern. Beim ersten Start zeigen fünf kurze Hinweis-Bubbles die wichtigsten Bedienelemente.
2. **AIO Bridge: Verbindung hinzufügen** ausführen oder die Verbindungsauswahl eines Fensters verwenden, um SFTP, Vault, Kubernetes, CloudWatch, Sentry, KeePass oder Entra ID hinzuzufügen.
3. **＋** in der Tab-Zeile öffnet weitere Tabs, die Pfeile an den Einträgen kopieren auf die andere Seite.
4. **AIO Bridge: Handbuch öffnen** zeigt das vollständige Handbuch in VS Code; **AIO Bridge: Einführung anzeigen** wiederholt die Hinweis-Bubbles.

### Voraussetzungen

- Visual Studio Code ab 1.90 auf dem Desktop (macOS, Windows oder Linux).
- Kubernetes: `kubectl` und die in der kubeconfig hinterlegten Anmeldeprogramme müssen installiert sein.
- AWS CloudWatch: ein AWS-Profil in der lokalen AWS-Konfiguration. SSO-Profile werden mit der AWS CLI v2 eingerichtet.
- Sentry: ein API-Token der Organisation. Das Öffnen von Quellcode in GitHub verwendet die GitHub-Anmeldung von VS Code.
- Vault mit OIDC: Die Vault-Rolle muss die Redirect-URI `http://localhost:8250/oidc/callback` erlauben.

### Sicherheit und Datenschutz

- Passwörter, Tokens und Passphrasen liegen ausschließlich im Geheimnisspeicher von VS Code und nur, wenn das Speichern gewählt wurde. Die Verbindungseinstellungen enthalten keine Geheimnisse.
- AIO Bridge spricht direkt mit den eingerichteten Systemen. Es werden keine Daten an den Herausgeber oder andere Dritte gesendet.
- Fehlerberichte sind standardmäßig ausgeschaltet. Sie werden erst aktiv, wenn die DSN eines eigenen Sentry-Projekts eingetragen und die Funktion eingeschaltet wird; Berichte lassen sich vor dem Senden ansehen.
- Ändernde Aktionen in Kubernetes, AWS und Sentry zeigen vorab, was geschieht, und verlangen eine Bestätigung.

### Lizenz

AIO Bridge darf kostenlos genutzt werden, privat und geschäftlich. Das Kopieren, Ändern und Weitergeben der Software oder ihres Quellcodes ist nicht gestattet. Die vollständigen Bedingungen stehen in der mitgelieferten Lizenzdatei.

HashiCorp Vault, Kubernetes, Amazon Web Services, Sentry, KeePass, GitHub und Microsoft Entra ID sind Marken ihrer jeweiligen Inhaber. AIO Bridge ist ein unabhängiges Projekt und steht in keiner Verbindung zu ihnen.

### Hilfe und Fehlermeldungen

Fragen, Fehlermeldungen und Wünsche: [github.com/Pulse-Control/aio-bridge/issues](https://github.com/Pulse-Control/aio-bridge/issues)

### Impressum

Angaben gemäß § 5 DDG:

Ralf Sommer<br>
c/o POSTFLEX PFX-854-949<br>
Emsdettener Straße 10<br>
48268 Greven

E-Mail: pulsecontrol.support@gmail.com
