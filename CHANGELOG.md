# Changelog

Release notes are maintained in German. / Die Versionshinweise werden auf Deutsch gepflegt.

## 0.1.132

- **Version und Update** oben rechts im AIO-Bridge-Tab: Ein Klick auf die Version sucht im Marketplace nach einer neueren Version. Gibt es eine, erscheinen **Update auf …** (installiert sie über die Erweiterungsverwaltung von VS Code, danach **Neu laden**) und **Neuigkeiten**. Automatische Prüfung beim Start und höchstens einmal am Tag, nur mit der Erweiterungs-ID; abschaltbar über `aioBridge.updateCheck`, folgt auch `extensions.autoCheckUpdates`.
- **F1** (Handbuch) und **F10** (Einstellungen) funktionierten in KeePass-, Vault-, Kubernetes-, Sentry-, CloudWatch-, Entra- und SQLite-Tabs nicht; dort erreichten F1 bis F10 außerdem weiter VS Code (F5 startete das Debugging). Jetzt wirken F1 und F10 in allen Tabarten, auch während eine Verbindung aufgebaut wird, und keine Funktionstaste geht mehr an VS Code. Die Funktionstastenleiste steht in allen Tabarten.

## 0.1.131

- **Markieren** wie in klassischen Zwei-Fenster-Dateimanagern: **Einfg** markiert und springt weiter, die **Leertaste** markiert und berechnet bei Ordnern gleich die Größe, **Num +**/**Num −** markieren bzw. demarkieren nach Muster (Abfrage im Fenster, `src/` für Ordner), **Num \*** kehrt die Markierung der Dateien um. Auch im Werkzeugmenü.
- **Packen und Entpacken**: **Alt+F5** packt die Auswahl als ZIP-Archiv auf die andere Seite (lokal und SFTP, Name wird im Fenster abgefragt), **Alt+F9** entpackt markierte Archive in je einen neuen Ordner auf der anderen Seite.
- **Dateisuche** (**Alt+F7**): rekursiv nach Namensmuster und optional enthaltenem Text, lokal und auf SFTP-Servern, mit Fortschritt und Abbruch; die Treffer erscheinen als filterbare Liste, die Auswahl springt hin.
- **Schnellansicht** (**Strg+Q**): Das andere Fenster zeigt laufend Text, Bild, Hex-Ansicht oder Ordnerinhalt des markierten Eintrags – auch in Archiven und auf SFTP.
- **Navigation**: **Strg+U** tauscht die Seiten, **Alt+=** öffnet denselben Ordner im anderen Fenster, **Alt+F1**/**Alt+F2** öffnen die Verbindungsauswahl links/rechts, **Strg/Cmd+D** das Favoritenmenü. Die Funktionstastenleiste zeigt bei gedrückter **Alt**-Taste die Alt-Belegung.
- **Freier Speicher** des Laufwerks in der Fußzeile (lokal und auf SFTP-Servern mit OpenSSH), unter 5 % hervorgehoben.
- **Archive auf SFTP-Servern** öffnen sich wie Ordner (einmaliger Download, danach aus der lokalen Kopie); **Archive in Archiven** lassen sich ebenfalls öffnen.
- Größenangaben stehen im Zahlenformat der Oberflächensprache (Deutsch „46,1 KB“ statt „46.1 KB“).

## 0.1.130

- **Funktionstastenleiste** unter beiden Fenstern mit **F1** Hilfe (Handbuch), **F2** Umbenennen, **F3** Ansehen, **F4** Bearbeiten, **F5** Kopieren, **F6** Verschieben, **F7** Neuer Ordner, **F8** Löschen, **F9** Werkzeugmenü und **F10** Einstellungen. Ein Klick wirkt auf das aktive Fenster, gerade nicht anwendbare Tasten sind ausgegraut; mit gedrückter **Umschalt**-Taste zeigt sie **Neue Datei** (Umschalt+F4) und **Endgültig** löschen (Umschalt+F8). In schmalen Fenstern bleiben nur die Tastennamen. Ausblendbar über **Funktionstastenleiste anzeigen** im Werkzeugmenü.
- Neue Tasten **F1**, **F9**, **F10**, **Umschalt+F4** und **Umschalt+F8**. In lokalen und SFTP-Fenstern erreichen F1 bis F10 VS Code nicht mehr: **F5** startete bisher zusätzlich das Debugging, **F1** öffnete die Befehlspalette. Die Tasten wirken jetzt auch, wenn der Fokus auf der Symbolleiste des Fensters steht.
- **Fußzeile** je lokalem und SFTP-Fenster: Anzahl der Dateien und Ordner und ihre Gesamtgröße, bei markierten Einträgen der markierte Anteil hervorgehoben davor. Berechnete Ordnergrößen zählen mit; ausgeblendete Einträge und schreibgeschützte Archive werden genannt, in **Dieser PC** die Zahl der Laufwerke.
- **Archive** öffnen sich wie Ordner nicht mehr nur bei ZIP, sondern auch bei RAR, 7z, TAR, TAR.GZ/TGZ, TAR.BZ2, TAR.XZ, TAR.ZST und CAB sowie bei ZIP-basierten Formaten (JAR, WAR, EAR, VSIX, NuGet, Wheel). Die neuen Formate entpackt das in Windows 10/11 und macOS enthaltene **bsdtar** einmalig in einen privaten temporären Ordner (Fortschritt in der Statuszeile), der beim Beenden gelöscht wird; Einträge lassen sich ansehen und auf die andere Seite kopieren. Unter Linux wird dafür das Paket `libarchive-tools` benötigt.
- Schlagwörter im Marketplace ergänzt: **twin**, **zip**, **rar** (neben **commander**).

## 0.1.129

- **Tab** wechselt von der Liste eines Fensters zur Liste des anderen, wie in klassischen Zwei-Fenster-Dateimanagern – in allen Tabarten mit Liste. Auswahl und markierte Zeile bleiben erhalten; ein im Zielfenster offenes Formular erhält den Fokus. **Umschalt+Tab** geht weiterhin rückwärts zu Symbolleiste, Pfadfeld und Tabs. In Eingabefeldern, Formularen, Menüs, beim Umbenennen und während der Einführung bleibt Tab unverändert.
- **Escape** schließt über **Ansehen** oder **Bearbeiten** geöffnete Tabs (Text- und Hex-Ansicht, Bearbeiten lokaler und SFTP-Dateien, Vault-Secrets, Dateivergleich, Bildbetrachter), sobald keine Suche, kein Vorschlag, keine Auswahl und kein anderes Editor-Widget mehr offen ist. Ungespeicherte Änderungen fragt VS Code vorher ab. Abschaltbar über `aioBridge.escapeClosesEditors`.

## 0.1.128

- **SQLite-Datenbanken** als neue Verbindungsart und eigener Tab: Eine lokale Datenbankdatei öffnet sich per Doppelklick direkt aus der Dateiliste (erkannt am Inhalt, nicht an der Endung), häufig genutzte Datenbanken lassen sich als Verbindung speichern. Tabellen und Ansichten mit Zeilenzahl, Inhalt in Seiten zu 100 Zeilen mit Filter über alle Spalten, Struktur mit Spalten, Indizes und `CREATE`-Anweisung, eigene SQL-Abfragen (höchstens 1.000 Zeilen) und CSV-Export. Die Datei wird nur lesend geöffnet.
- **Bildbetrachter**: Bilder einschließlich SVG öffnen beim Ansehen in einem eigenen Betrachter; Pfeiltasten, Bild auf/ab und Leertaste blättern durch die Bilder desselben Ordners in der Reihenfolge der Liste, **0**/**1** wechseln zwischen eingepasst und Originalgröße. Die Dateiliste markiert das gezeigte Bild.
- Neues **Werkzeugmenü** (Button mit drei Strichen) in jedem lokalen und SFTP-Fenster: bündelt die neuen Funktionen, damit die Symbolleiste übersichtlich bleibt.
- Funktionstasten in Dateilisten: **F2** Umbenennen, **F3** Ansehen, **F4** Bearbeiten, **F5** Kopieren und **F6** Verschieben auf die andere Seite, **F7** Neuer Ordner, **F8**/**Entf** Löschen, **Alt+Pfeil links/rechts** Zurück/Vor.
- Lokales Löschen verschiebt in den Papierkorb; **Umschalt+Entf** löscht endgültig.
- Drag-and-drop: Einträge auf das andere Fenster oder auf eine Ordnerzeile ziehen kopiert sie, mit **Umschalt** werden sie verschoben. **In diesen Ordner einfügen** im Kontextmenü eines Ordners.
- Kopieren, Verschieben, Einfügen und Ablegen zeigen den Fortschritt in der Statuszeile; **Escape** bricht ab.
- **Stern im Pfadfeld**: ein Klick macht den geöffneten Ordner zum Favoriten oder entfernt ihn.
- Sortierung in Dateilisten: Ordner bleiben bei jeder Spalte oben; weitere Klicks sortieren gemischt (hohler Pfeil) und stellen schließlich die ursprüngliche Reihenfolge her. Andere Tabellen kennen ebenfalls „ursprünglich“.
- Spaltenköpfe zeigen beim Überfahren einen Greifstreifen und ein Sortiersymbol statt eines Hand-Cursors; am Greifstreifen erscheint die greifende Hand, und Ziehen dort verschiebt die Spalte zuverlässig.
- Tooltips erscheinen überall nach einer halben Sekunde (auch im Werkzeugmenü); beim direkten Weiterfahren zum Nachbarelement ohne Pause.
- Die Knöpfe für Stammverzeichnis und übergeordneten Ordner neben der Laufwerksauswahl sind als Knöpfe erkennbar; „..“ ist ein Pfeil nach oben.
- Doppelklick öffnet überall in der Dateizeile, nur nicht auf den Aktionsknöpfen.
- **Umbenennen** direkt in der Zeile (F2 oder Kontextmenü) statt in einem Formular; Fehler erscheinen am Feld.
- **Im VS Code Explorer anzeigen** ist ausgegraut, wenn der Eintrag außerhalb der geöffneten Workspace-Ordner liegt.
- Windows: **Eigenschaften** öffnet für lokale Dateien, Ordner und Laufwerke den Eigenschaften-Dialog von Windows.
- **Ansehen** von Binärdateien: Bilder, Audio und Video in der VS-Code-Vorschau, andere Binärdateien (z. B. DLL, EXE) in einer schreibgeschützten Hex-Ansicht (erste 2 MiB, lokal und SFTP) statt einer Fehlermeldung. UTF-16-Textdateien wie viele Windows-INI-Dateien werden als Text erkannt.
- Zwischenablage mit Windows-Explorer und macOS-Finder verbunden: in AIO Bridge kopierte oder ausgeschnittene lokale Dateien lassen sich dort einfügen, dort kopierte Dateien fügt Strg/Cmd+V in AIO Bridge ein (auch auf SFTP). Es zählt die jeweils neueste Kopie; im Explorer Ausgeschnittenes wird verschoben.
- Symbolische Links, Windows-Junctions und Windows-Verknüpfungen (`.lnk`) sind in lokalen und SFTP-Listen an Link-Farbe und Kettensymbol erkennbar; der Tooltip nennt das Ziel.
- Von einem anderen Programm gesperrte Dateien (EBUSY, etwa `ntuser.dat.LOG1`) bekommen beim Öffnungsversuch ein Schloss und eine Meldung im Fenster statt eines Editorfehlers.
- Menüs, die per Maus geöffnet werden, markieren keinen Eintrag vorab und zeigen keinen Tooltip, bis die Tastatur benutzt wird.
- **Dateimaske** (z. B. `*.log;*.txt`) je Tab, **Versteckte Dateien anzeigen** ein/aus, **Zurück**/**Vor** je Tab und **Favoriten** für häufig genutzte Ordner.
- **Mehrfach umbenennen** (Werkzeugmenü oder **Strg/Cmd+M**) als Arbeitsbereich im Fenster: getrennte Masken für Name und Endung mit Platzhaltern für Zeichenbereiche, Zähler, Datum, Uhrzeit und Ordnername, Suchen und Ersetzen (mehrere Begriffe oder regulärer Ausdruck), Schreibweise, Zähler mit Start, Schritt und Stellen, Vorlagen. Die Live-Vorschau markiert die Änderung, prüft ungültige, doppelte und bereits vergebene Namen, erlaubt das Ausnehmen einzelner Einträge und zählt in der sortierten Reihenfolge. **Letzte Umbenennung rückgängig machen** im Werkzeugmenü.
- **Ordner vergleichen und abgleichen**: rekursiver Vergleich beider Seiten nach Größe und Zeit, Kopieren fehlender oder älterer Dateien in eine oder beide Richtungen, Liste der Unterschiede mit VS-Code-Vergleich. Es wird nichts gelöscht.
- **ZIP-Archive** öffnen sich wie schreibgeschützte Ordner; Einträge lassen sich ansehen und herauskopieren.
- Ausschneiden, Kopieren und Einfügen wie in einem Dateiexplorer: im Werkzeugmenü, mit **Strg/Cmd+X/C/V** und im Kontextmenü. Eingefügt wird in den geöffneten Ordner – auch in einem anderen Tab, auf der anderen Seite oder über Verbindungen hinweg (lokal ↔ SFTP, SFTP ↔ SFTP). Ausgeschnittene Einträge erscheinen blasser; Einfügen verschiebt sie ohne weitere Rückfrage und benennt innerhalb desselben Laufwerks bzw. Servers nur um. Einfügen in den Quellordner legt „Name – Kopie“ an.
- Ordnergrößen: **Umschalt+Alt+Enter** oder das Werkzeugmenü berechnet die Größe aller Ordner im aktuellen lokalen oder SFTP-Verzeichnis, das Kontextmenü einzelne Ordner. Die Werte erscheinen nacheinander in der Spalte **Größe** und sind sortierbar; die Statuszeile zeigt den Fortschritt, **Escape** bricht ab. Symbolischen Links wird nicht gefolgt, nicht lesbare Unterordner kennzeichnet ein **≥** vor dem Mindestwert.
- Windows: Neue Ansicht **Dieser PC** mit allen Laufwerken, Bezeichnung, Gesamtgröße und freiem Anteil – erreichbar über **..** im Laufwerksstamm, als erster Eintrag der Laufwerksauswahl oder per Eingabe „Dieser PC“ in der Pfadzeile.
- Windows: Die Spalte **Mode** zeigt in lokalen Ordnern die Dateiattribute (**r**, **a**, **h**, **s** sowie bei Bedarf **c**, **e**, **l**, **o**, **t**) statt „—“; der Tooltip schreibt sie aus.
- Dateigrößen ab 1 GB werden in GB bzw. TB angezeigt statt in MB.
- Tests: Unter Windows werden Tests, die symbolische Links anlegen, ohne Entwicklermodus übersprungen statt als Fehler gemeldet; die Prüfung der POSIX-Dateirechte läuft nur unter macOS/Linux.
- Windows: **Ansehen** (Augensymbol) und **Vergleichen** einer lokalen Datei brachen mit „UriError: If a URI contains an authority component …“ ab. Lokale Laufwerks- und Netzwerkpfade (`C:\…`, `\\server\freigabe\…`) öffnen jetzt wieder schreibgeschützt im Editor.

## 0.1.127

- Sentry-Verbindungsdialog: Unter dem Hinweis zum API-Token führt der Link **API-Token auf … erstellen** direkt zur Seite der eingetragenen Sentry-Installation, auf der ein persönlicher Token angelegt wird. Der Link folgt der Sentry-URL während der Eingabe, berücksichtigt ein URL-Präfix eigener Installationen und verweist bei regionalen Cloud-Adressen auf sentry.io. Die benötigten Token-Rechte stehen jetzt als Stichpunktliste untereinander.
- Kubernetes-Logs: Ohne Logzeilen blieb bei **Live** dauerhaft „Logs werden geladen …“ stehen. Der Logbereich sagt jetzt, dass im gewählten Zeitraum bisher keine Zeilen vorliegen und neue automatisch erscheinen; nach beendetem Abruf schlägt er einen längeren Zeitraum unter **Seit** vor. Passt keine geladene Zeile zum Textfilter oder zur Quellenauswahl, steht auch das dort.
- Kurze Einführung beim ersten Öffnen: Fünf Hinweis-Bubbles zeigen nacheinander auf Verbindungsauswahl, Tabs, Pfadzeile, Liste und Kopieren auf die andere Seite. Blättern mit **Weiter**/**Zurück** oder den Pfeiltasten, Beenden mit **Überspringen** oder Escape. Der neue Befehl **AIO Bridge: Einführung anzeigen** wiederholt sie. Auch bestehende Installationen sehen die Einführung nach dem Update einmal.
- Der Startbutton **AIO Bridge** in der Statusleiste ist jetzt immer sichtbar, nicht mehr nur bei leerem Editorbereich. Ausblenden lässt er sich per Rechtsklick auf die Statusleiste.
- Das Symbol **Weitere Aktionen** (drei Punkte) war in Sentry, Entra und den Eintragsmenüs kaum zu erkennen und ist jetzt deutlich sichtbar.

## 0.1.126

Eingaben und Auswahllisten erscheinen jetzt als Formular direkt im AIO-Bridge-Tab über der Liste des betroffenen Fensters statt in der Eingabezeile oben in VS Code.

- Dateifenster: Umbenennen, Duplizieren, **Neuer Ordner** (lokal und SFTP), **Neue Datei**, **Tab umbenennen**, Auswahl des Workspace-Ordners und Synchronisationsvorschau.
- Kubernetes: Skalieren, Container und Shell für das Terminal, Port-Weiterleitung (Zielport und lokaler Port in einem Formular) und Vergleichsziel (Namespace und Name in einem Formular).
- Sentry: Issue zuweisen, Kubernetes-Zuordnung und Quellcode-Zuordnung jeweils als ein Formular, Auswahl von GitHub-Repository, -Branch und -Datei.
- KeePass: Gruppe anlegen, Umbenennen, Verschieben und Wiederherstellen.
- CloudWatch: MFA-Code (Passwortfeld, wird nicht gespeichert) und Auswahl der Verbindung für den Dashboard-Vergleich.
- Entra: Manifest-Ziel, lokale Manifeste, Suchansicht speichern, öffnen und entfernen.
- Befehlspalette: Verbindung bearbeiten, löschen oder als Vorlage verwenden und **Client-/Objekt-ID in Entra nachschlagen** fragen im geöffneten AIO-Bridge-Tab nach.
- Verbindungsdialog: Der KeePass-Verweis wird über eine Liste direkt im Dialog gewählt (Datenbank, Eintrag, Feld).

Die Formulare reagieren auf Enter und Escape, geben den Fokus zurück, zeigen Fehler am betroffenen Feld, sperren sich während der Prüfung gegen doppeltes Absenden und melden die Prüfung in der festen Statuszeile. Ein Tab- oder Verzeichniswechsel verwirft ein offenes Formular. Bestätigungsdialoge und die Dateiauswahl des Systems bleiben unverändert.

## 0.1.125

Layout in beiden Sprachen überarbeitet. Alle Ansichten wurden auf Deutsch und Englisch bei drei Fensterbreiten vermessen und verglichen; wo englische Beschriftungen schlechter passten als deutsche, ist das behoben.

- Tabs: Lange Tab-Titel werden mit Auslassungspunkten gekürzt und behalten ihren Schließen-Knopf, statt unter die Schaltfläche für neue Tabs zu rutschen.
- Sentry: Datum und Zähler in der Issueliste bleiben in einer Zeile, die Statusmarken stehen kompakter; die englische Marke für offene Issues heißt **Open**. In schmalen Fenstern stehen Titel und Aktionen zusammen, die Filter darunter.
- Kubernetes: Die Schaltflächen der Logansicht brechen gemeinsam um; die Marken **Ressourcen knapp/kritisch** in der Nodes-Liste brechen nicht mehr im Wort um.
- CloudWatch: Lange Fehlertypen, Metriknamen und Alarmzustände brechen an Wortgrenzen um, Zahlen bleiben ganz. Die Meldung **CloudWatch nicht verfügbar** zeigt wieder ein Symbol. Englische Zählform für Loggruppen korrigiert.
- KeePass: Die Knöpfe bei Dateianhängen und Sicherungen sind neutral statt in der Hauptfarbe, Größenangaben brechen nicht mehr zwischen Zahl und Einheit um, das Notizfeld hat in beiden Sprachen dieselbe Höhe.
- Entra: Kurze Tabellenspalten zerfallen nicht mehr mitten im Wort, das Datum in Anmelde- und Überwachungsprotokollen steht zweizeilig wie in den übrigen Datumsspalten, einige englische Texte sind kürzer.
- Vault: Während einer laufenden Suche behält das Suchfeld eine Mindestbreite.
- Verbindungsdialog: Aufklappbare Abschnitte haben Abstand zur nächsten Beschriftung; die Durchsuchen-Schaltfläche ist so hoch wie das Eingabefeld.
- Dateifenster: Bei halber Breite behält das Pfadfeld eine Mindestbreite, die Aktionsschaltflächen rücken dann in eine zweite Zeile. Die Dateiliste braucht weniger Mindestbreite. Nach einem Ladefehler oder einer Anmeldeaufforderung verschwindet der Ladehinweis (lokal, SFTP und Vault).

Weitere Korrekturen:

- CloudWatch: Loggruppen, Dashboards und die Statuszeile von Logs Insights zeigen lesbare Größen (genauer Wert im Tooltip), Zahlenformate folgen der gewählten Sprache. Während einer laufenden SSO-Anmeldung erscheint der Hinweis nicht mehr zusätzlich als Kasten; die feste Statuszeile zeigt die Anmeldung auch an, wenn sie aus der Fehleransicht gestartet wurde. Die Alarmliste bleibt in schmalen Fenstern lesbar und scrollt bei Bedarf quer.
- KeePass: Der Editor beschriftet das Feld für die TOTP-Konfiguration wie die Eintragsansicht; die Fehlermeldung im Editor schließt bündig mit den Feldern ab; die TOTP-Zeile bricht in schmalen Fenstern als Gruppe um.
- Entra: Tabellen halten ganze Wörter zusammen, solange das keine zusätzliche Breite und kaum Höhe kostet; der Suchfortschritt nennt den Bereich mit seinem Namen statt mit dem internen Schlüssel.
- Kubernetes: Die Spaltenüberschrift **Node / Cluster** steht höchstens zweizeilig.
- Handbuch: veraltete Versionsangabe und rechnerbezogene Hinweise entfernt.

## 0.1.124

Die Oberfläche gibt es jetzt auf Deutsch und Englisch: alle Ansichten, Dialoge, Menüs, Meldungen, Befehlstitel und Einstellungsbeschreibungen. AIO Bridge richtet sich nach der Anzeigesprache von VS Code (Deutsch bei deutscher Anzeigesprache, sonst Englisch). Die neue Einstellung `aioBridge.language` legt die Sprache fest (`auto`, `de`, `en`); sie gilt für neu geöffnete Tabs und Dialoge. Zahlen und Datumsangaben folgen der gewählten Sprache.

**AIO Bridge: Handbuch öffnen** zeigt das Handbuch in der aktiven Sprache; das englische Handbuch ist neu. Gespeicherte Spaltenbreiten, Spaltenreihenfolgen, Sortierungen, Tabs und Verbindungen bleiben beim Sprachwechsel erhalten. Die deutschen Texte sind unverändert.

## 0.1.123

Bessere Auffindbarkeit im Marketplace: Der Anzeigename lautet **AIO Bridge – Dual-Pane File Manager for SFTP, Kubernetes, Vault**, dazu kommen weitere englische und deutsche Schlagwörter. Befehle, Tab-Titel und Bedienung heißen unverändert **AIO Bridge**.

## 0.1.122

Die Marketplace-Seite zeigt Bildschirmfotos zu Dateien und SFTP, Kubernetes, CloudWatch, Vault, Sentry und KeePass; alle Aufnahmen enthalten Beispieldaten. In CloudWatch hat die Schaltfläche **Alarme** wieder ihr Symbol.

## 0.1.121

Die Marketplace-Seite enthält ein Impressum (englisch **Legal notice**) und einen Verweis auf die Seite für Fragen und Fehlermeldungen. Das Manifest verlinkt das öffentliche Projekt `github.com/Pulse-Control/aio-bridge` als Repository, Startseite und Adresse für Fehlermeldungen. Funktionen und Bedienung sind unverändert.

## 0.1.120

Vorbereitung für den Visual Studio Marketplace: Herausgeber **PulseControl**, technische Erweiterungs-ID `PulseControl.aio-bridge`, Lizenzbedingungen in `LICENSE.md`, Icon und Schlagwörter. Die README enthält eine englische und eine deutsche Übersicht; das vollständige Handbuch öffnet der neue Befehl **AIO Bridge: Handbuch öffnen**.

Beispielwerte in Dokumentation, Verbindungsdialog und Testdaten sind neutral. Die Kubernetes-Aktionen **Starten/Stoppen** verwenden die Annotation `aio-bridge.pulsecontrol/previous-replicas`; Merkwerte früherer Versionen werden nicht mehr ausgewertet. Davon betroffene gestoppte Workloads einmalig über **Skalieren** auf die gewünschte Anzahl setzen.

Umstieg von einer Installation mit anderer Erweiterungs-ID: dort **AIO Bridge: Sicherung exportieren …** ausführen, die alte Erweiterung deinstallieren, diese Version installieren und **AIO Bridge: Sicherung importieren …** ausführen.

## 0.1.119

Neue technische Erweiterungs-ID. Alle Befehle, Einstellungen (`aioBridge.*`), Dateisystem-Schemas und internen Speicherschlüssel verwenden jetzt durchgehend den Produktnamen. VS Code behandelt die Erweiterung dadurch als neu installiert. Umstieg von einer älteren Version:

1. Ältere Version auf 0.1.118 aktualisieren und **AIO Bridge: Sicherung exportieren …** mit eingeschlossenen Passwörtern und Tokens ausführen.
2. Die ältere Erweiterung deinstallieren und 0.1.119 installieren.
3. **AIO Bridge: Sicherung importieren …** ausführen und anschließend **Developer: Reload Window**.

AWS-SSO und die Microsoft-Kontofreigabe einmal neu bestätigen. Einträge der älteren Version in der `settings.json` bleiben bestehen, werden von VS Code als unbekannt markiert und können gelöscht werden.

## 0.1.118

**AIO Bridge: Sicherung exportieren …** speichert Verbindungen, Einstellungen, angepinnte Tabs, die Fensteraufteilung, Entra-Kontozuordnungen, gespeicherte Entra-Ansichten und Rollen, vertraute SFTP-Host-Schlüssel sowie den CloudWatch-Verlauf und die CloudWatch-Zuordnungen des aktuellen Workspaces in einer JSON-Datei. Auf Wunsch kommen SFTP-Passwörter und Schlüssel-Passphrasen sowie Vault- und Sentry-Tokens dazu. Dann ist die gesamte Datei mit einer Passphrase verschlüsselt (scrypt, AES-256-GCM). Ohne Passphrase enthält die Sicherung keine Zugangsdaten. AWS-SSO-Tokens, Spaltenlayouts und KeePass-Datenbanken gehören nicht zur Sicherung.

**AIO Bridge: Sicherung importieren …** stellt eine solche Datei wieder her. Verbindungen mit gleicher Kennung werden ersetzt, weitere vorhandene Verbindungen bleiben erhalten. Die übrigen gesicherten Werte überschreiben die aktuellen. Nach dem Import **Developer: Reload Window** ausführen, damit angepinnte Tabs und Fensteraufteilung erscheinen. Die Schlüssel stehen in der Datei ohne das technische Präfix der Erweiterung, deshalb lässt sich eine Sicherung auch in späteren Versionen mit geänderten Kennungen importieren. Passphrase und Dateiauswahl werden direkt im Dialog-Tab bedient.

## 0.1.117

Bestätigte Zugriffsverweigerungen erscheinen in lokalen und SFTP-Dateilisten mit einer leichten roten Tönung und einem Schloss. Die Entra-Ansicht **Verbindung und Leserechte** markiert verweigerte Leserechte ebenfalls dezent. Bei Links mit fehlendem Ziel zeigt die Dateiliste einen schmalen gelben Akzent. Die Symbole erklären die Markierung beim Darüberfahren. Die normale Auswahl bleibt auch in markierten Zeilen erkennbar.

## 0.1.116

Die Spalte **Geändert** zeigt das Datum mit zweistelligem Tag und Monat. Die Uhrzeit steht einheitlich daneben und zeigt Stunden und Minuten. Im Tooltip steht die vollständige Uhrzeit mit Sekunden. Die Sortierung verwendet weiterhin den genauen Zeitstempel.

## 0.1.115

Beim Tippen in einer Liste erscheint der Suchtext als kleines Badge unten rechts. Die Liste behält beim Ein- und Ausblenden dieselbe Höhe.

## 0.1.114

Ein Doppelklick auf die freie Fläche der Tab-Leiste öffnet auf derselben Seite einen neuen lokalen Tab, genau wie der Plus-Button.

## 0.1.113

Tippen springt zum passenden geladenen Listeneintrag, auch wenn der Fokus auf einem Spaltenkopf oder einer Zeilenaktion liegt. Das funktioniert in der Standardsortierung und nach dem Sortieren oder Verschieben von Spalten. Exakte Namen wie `.kube` haben Vorrang vor Einträgen mit demselben Anfang. **F3** und **Umschalt+F3** wechseln in der sichtbaren Reihenfolge zwischen Treffern.

**Pfeil hoch/runter** setzt die Zeilenauswahl auch vom Spaltenkopf aus fort. In Dateilisten erweitert oder verkleinert **Umschalt+Pfeil** den markierten Bereich entlang der sichtbaren Reihenfolge. **Enter** und **Leertaste** bedienen am Spaltenkopf weiterhin den Sortierbutton.

## 0.1.112

Bei mehreren verfügbaren Volumes zeigt die lokale Pfadleiste eine Auswahlbox. Die Auswahl öffnet das Stammverzeichnis des gewählten Volumes. Die Liste der Volumes aktualisiert sich beim Ein- und Aushängen.

In den lokalen und SFTP-Dateilisten startet Tippen eine Suche in den geladenen Namen. Die Auswahl springt zum passenden Datei- oder Ordnernamen, auch wenn der Suchtext mitten im Namen steht. Mit **F3** und **Umschalt+F3** geht es zum nächsten bzw. vorherigen Treffer. **Rücktaste** bearbeitet den Suchtext, **Escape** beendet die Suche und **Enter** öffnet den ausgewählten Treffer.

## 0.1.111

Die lokalen und SFTP-Dateilisten zeigen unter **Geändert** das Änderungsdatum mit Uhrzeit für Dateien und Ordner. Ein Klick auf den Spaltenkopf sortiert chronologisch. Die Spalte lässt sich verschieben und in der Breite anpassen. Gespeicherte Einstellungen der bisherigen Spalten werden übernommen.

## 0.1.110

Ein Doppelklick oder Enter auf einer lokalen KDBX-Datei öffnet ihre gespeicherte KeePass-Verbindung. Ist die Datei neu, öffnet sich der Verbindungsdialog mit vorausgefülltem Namen und Datenbankpfad. Dort lässt sich bei Bedarf eine Schlüsseldatei angeben. Nach dem Speichern öffnet sich die Datenbank in einem eigenen Tab auf derselben Seite.

## 0.1.109

Der Dateidialog für private SSH-Schlüssel öffnet im Ordner des bereits eingetragenen Schlüsselpfads, andernfalls im SSH-Standardordner `~/.ssh`.

## 0.1.108

Im SFTP-Verbindungsdialog lassen sich OpenSSH- und PuTTY-PPK-Schlüsseldateien über die native Dateiauswahl auswählen. `ssh2` liest PPK-Dateien direkt; eine Schlüsselpassphrase wird wie bisher im Passwortfeld eingegeben.

## 0.1.107

Bestehende Vault-Secrets lassen sich über **Secret bearbeiten** direkt in AIO Bridge als JSON ändern. Der Editor erhält Datentypen und die Genauigkeit von Zahlen. Bei KV v2 schützt eine Versionsprüfung vor dem Überschreiben neuerer Versionen. Bei KV v1 prüft AIO Bridge den aktuellen Inhalt unmittelbar vor dem Schreiben.

## 0.1.106

Die CloudWatch-Fehlerübersicht zeigt die eigentliche Meldung mit erkanntem Level, Anwendung/Trace, Fehlertyp, Häufigkeit und getrennten Datums-/Zeitzeilen. Bekannte Zeit-/Logger-Präfixe entfallen in der Vorschau. Ein gemeinsamer **Details**-Aufklapper erhält vollständige Meldung, Original, ausgepacktes JSON, Feldbrowser und äußere JSON-Hülle. Fehlerdetails und Insights-Nachrichtenfelder verwenden dieselbe Darstellung; auch strukturierte API-Ergebnisse bleiben kompakt und lassen sich vollständig öffnen. Gescanntes Datenvolumen wird in passenden Einheiten angezeigt.

Die Fehlerübersicht hat lesbare Standardbreiten und scrollt bei wenig Platz innerhalb der Tabelle. Tabellenüberschriften umbrechen an Wortgrenzen und besitzen eine vollständige Beschriftung als Tooltip. Die gemeinsame Spaltenbedienung gilt weiterhin für CloudWatch, Sentry, Entra, Kubernetes, Vault, KeePass sowie lokale/SFTP-Listen. Gespeicherte Breiten, Reihenfolge, Sortierung und die Zuordnung der Zeilenaktionen bleiben erhalten. Gruppierung, Häufigkeiten und Logabfragen wurden nicht verändert; ein erkanntes DEBUG-Level macht beispielsweise Meldungen mit **error-state=False** erkennbar.

## 0.1.105

CloudWatch-Logs zeigen kompakte Meldungen statt ganzer JSON-Blöcke. Häufige Nachrichtenfelder (`message`, `msg`, `log`, `body`) werden auch in verschachtelten JSON-Hüllen erkannt; Level, Anwendung und Trace-ID bleiben sichtbar. Lange Meldungen sind gekürzt und lassen sich vollständig aufklappen. Unbekannte JSON-Strukturen erhalten eine kurze Vorschau und einen aufklappbaren Feldbrowser, einschließlich Objekten und Listen. Originalmeldung und formatiertes JSON bleiben vollständig erhalten. Die Darstellung gilt auch für Live-Logs und die `@message`-Spalte in Logs Insights.

Die **Quelle** zeigt vorrangig Container bzw. Anwendung und Namespace statt langer Pfade und IDs. Ohne Metadaten dienen erkennbare Containerdateinamen oder Streamsegmente als kurze Beschriftung. Unter **Quelle** bleiben vollständige Loggruppe, Logstream, Pod und Host erreichbar; es werden keine Umgebungen aus Namen abgeleitet. Die Meldung erhält mehr Platz, Zeilen sind oben ausgerichtet. Bestehende Spaltenbreiten, Reihenfolge und Sortierung bleiben erhalten. AWS-Zeitstempel in Exponentialschreibweise werden als lesbares Datum dargestellt und chronologisch sortiert.

## 0.1.104

CloudWatch startet mit **Logquellen**. Jeder Eintrag öffnet direkt die neuesten **Logs**, auch ohne Anwendungszuordnung. **Fehler**, **Metriken** und **Alarme** bleiben direkt erreichbar. Die Übersicht zeigt keine offenen Zuordnungen als Arbeitsauftrag mehr. Suche, Sortierung, Spaltenbreiten, Spaltenreihenfolge und Eintragsaktionen bleiben erhalten.

**Anwendung und Umgebung festlegen …** steht optional im Eintragsmenü sowie im **Aktionen**-Menü der geöffneten Logquelle. Damit lassen sich Loggruppen benennen und über denselben Anwendungsnamen zusammenfassen. Die Seite erklärt den Zweck und bietet **Zurück zu den Logs**. Metrik-Namespace, Dimensionen und zusätzliche Alarmnamen liegen zunächst geschlossen unter **Erweitert: Metriken und Alarme**; bestehende Bindungen und eigene Entwürfe bleiben erhalten. Die Angaben werden weiterhin ausschließlich lokal gespeichert.

Der Umgebungsfilter erscheint nur, wenn Umgebungsnamen hinterlegt sind. Ohne solche Angaben steht ein kurzer Hinweis statt einer Liste voller „Unbekannt“. Ein bereits aktiver, hier nicht passender Umgebungsfilter bleibt ausdrücklich sichtbar und lässt sich über **Alle Umgebungen anzeigen** zurücksetzen. Umgebungen werden weiterhin nicht aus Namen geraten; es gibt keine zusätzlichen AWS-Abfragen oder automatischen Taglesevorgänge. Fehlende Metrik-/Alarmanbindungen bieten direkt den Rückweg zu Logs und die optionale Einrichtung an.

## 0.1.103

Laufende Such- und Ladevorgänge erscheinen zusätzlich in einer festen Statuszeile je Seite, direkt oberhalb der Ergebnisse. Animation und Beschreibung bleiben beim Scrollen sichtbar. Die Anzeige übernimmt die laufenden Zustände von CloudWatch, Sentry, Entra, Kubernetes, Vault und KeePass sowie das Laden von Verzeichnissen. Eine bloße Zeilenauswahl erzeugt keinen künstlichen Ladevorgang. Bei Abschluss, Fehler, Abbruch oder einer fertig geladenen anderen Ansicht verschwindet die Anzeige; verspätete Antworten aus alten Tabs verändern sie nicht.

CloudWatch benennt die laufende Aktion, etwa **Fehler werden gesucht …**, **Fehlervorkommen werden geladen …**, **Metriken werden geladen …** oder **AWS-Tags werden geladen …**. Auch die Vorbereitung einer Anwendungsabfrage vor dem eigentlichen AWS-Suchlauf bleibt erkennbar. Fehlende Zuordnungen oder fehlende Loggruppen gelten nicht als laufende Suche. Eigene Formulareingaben bleiben während Statusmeldungen erhalten. Die Systempräferenz für reduzierte Bewegung wird berücksichtigt.

## 0.1.102

Eine leere CloudWatch-Anwendungsliste erklärt jetzt ausdrücklich, wenn AWS in der gewählten Region keine Loggruppen liefert. Ist im lokalen AWS-Profil eine andere Region hinterlegt, bietet **Profilregion … verwenden** den direkten Wechsel mit erneutem Laden an. Die Region wird erst nach diesem Klick geändert. **Profil und Region prüfen** und **Loggruppen öffnen** bleiben direkt erreichbar. Ein durch Suchtext oder Umgebung leeres Ergebnis erhält einen getrennten Filterhinweis.

Die vorgeschlagene Region wird ausschließlich aus den lokalen Profileinstellungen gelesen; die SSO-Anmelderegion wird dafür nicht verwendet. Es werden keine anderen AWS-Regionen automatisch abgefragt. Nach einem übernommenen Regionswechsel zeigt auch das unveränderte Regionsfeld den neuen Wert; eigene, noch nicht übernommene Eingaben bleiben erhalten.

## 0.1.101

CloudWatch startet jetzt mit **Anwendungen**, ähnlich der Sentry-Projektliste: Anwendungen filtern, Umgebung wählen und eine Anwendung öffnen. Darunter stehen **Fehler**, **Logs**, **Metriken**, **Alarme** und **Zuordnung** zur Verfügung. Die bisherigen Loggruppen, Streams, Logs Insights, Dashboards und der API-Arbeitsbereich bleiben unter **Technische Ansichten** sowie im Aktionsmenü erreichbar.

Lambda-Loggruppen werden als Funktionen erkannt und erhalten eine passende Metrikzuordnung (`AWS/Lambda`, `FunctionName`). Bei `/ecs/NAME` dient NAME als sichtbarer Namensvorschlag. Andere Loggruppen bleiben mit ihrem Originalnamen und **Zuordnung offen** sichtbar. Umgebungen werden nicht aus Namensbestandteilen geraten. Unter **Zuordnung** lassen sich Anwendungsname, Umgebung, Metrik-Namespace, Dimensionen und zusätzliche exakte Alarmnamen direkt im Tab festlegen. Mehrere Gruppen mit demselben Anwendungsnamen werden zusammengefasst. Die Zuordnungen gelten lokal je Verbindung, Profil, Region und Rollen-/External-ID-Konfiguration; sie ändern keine AWS-Ressourcen und sind auch im AWS-Lesemodus möglich. **AWS-Tags lesen** liest ausschließlich die gewählte Loggruppe; einen eindeutigen Vorschlag aus application/app/service bzw. environment/env/stage explizit übernehmen und speichern. Widersprüchliche Tags werden nicht automatisch ausgewählt. Manuelle Zuordnungen lassen sich zurücksetzen.

Die **Fehlerübersicht** verwendet eine serverseitige Logs-Insights-Abfrage über die Loggruppen der gewählten Anwendung und Umgebung. Gesucht werden error, exception oder fatal im Logtext. Gruppiert wird nach identischem Meldungstext (`message`, `msg`, `log.message`, sonst Originaltext) und Fehlertyp (`error.type`, `exception.type`, `exceptionType`). Die Tabelle zeigt Vorkommen sowie erstes und letztes Auftreten im abgefragten Zeitraum. Dies ist eine Gruppierung identischer Texte und Typen, keine automatische Erkennung gleicher Ursachen. Ein Klick lädt die Originalvorkommen; vorhandene Stacktraces, Request-IDs und Rohmeldungen sind sichtbar bzw. aufklappbar. Fehlergruppen verwenden eine stabile, aus Text und Typ abgeleitete Kennung; beim erneuten Öffnen wird die Gruppe neu abgefragt.

**Logs** zeigt die neuesten Meldungen über alle zugeordneten Gruppen. Logs und Fehlerdetails sind auf 1.000 angezeigte Vorkommen, die Fehlerübersicht auf 1.000 Gruppen begrenzt; eine erreichte Grenze wird angezeigt. Pro Abfrage werden höchstens 50 Loggruppen unterstützt; größere Anwendungen über die Umgebung oder Zuordnung eingrenzen. Logs-Insights-Abfragen starten beim Öffnen dieser Ansichten und können wie bisher abgebrochen werden. Der abgefragte Zeitraum und gescannte Bytes werden angezeigt. Die Anwendungsübersicht lädt nur Loggruppen-Metadaten, keine Logereignisse und keine Tags aller Gruppen.

**Metriken** zeigt ausschließlich zugeordnete Namespaces und Dimensionen. **Alarme** ordnet Metrikalarme über Namespace und Dimensionen sowie zusätzliche Alarme über exakte Namen zu. Fehlende Zuordnungen führen direkt zum Formular, ohne sämtliche Kontoressourcen als Anwendungsdaten auszugeben. Alle neuen Tabellen verwenden die gemeinsame Spaltenbedienung und Tastaturnavigation. Umgebung und Zeitraum werden in der Tab-Auswahl erhalten; Abfragetexte und Ergebnisse werden weiterhin nicht im Tab-Snapshot gespeichert.

## 0.1.100

CloudWatch-Logs zeigen ein erkennbares **Log-Level** als beschriftete, farbige Markierung. Strukturierte JSON-Meldungen stellen Nachricht, Anwendung und Request-/Trace-ID in den Vordergrund; **Originalmeldung** und **JSON formatiert** bleiben aufklappbar. Unbekannte Formate bleiben als vollständiger Text sichtbar. Auch die `@message`-Spalte in Logs Insights nutzt diese Darstellung. Die gemeinsame Spaltenbedienung bleibt erhalten.

**Suchvorlagen** in Logs Insights bieten „Neueste Meldungen“, „Fehler finden“, „Häufigste Fehlermeldungen“ und „Request-ID suchen“, jeweils mit einer kurzen Erklärung. Übernehmen ersetzt den Abfragetext und wählt Logs Insights QL, startet aber keine AWS-Abfrage. Loggruppen und Zeitraum bleiben erhalten. Die Fehlersuche sucht nach `error`, `exception` und `fatal` im Meldungstext; die Häufigkeitsansicht zählt identische Meldungstexte, keine automatisch zusammengefassten Fehlertypen. Die ID-Suche behandelt die Eingabe als wörtlichen Text. Beim Öffnen von Logs Insights aus einer Loggruppe werden deren Name und Zeitraum übernommen. Der Name zum Speichern einer AWS-Abfrage wird jetzt direkt im Tab eingegeben; die vorhandene Vorschau und Bestätigung vor dem Schreiben bleiben erhalten.

Leere Ergebnisse erklären passend zur Ansicht, was geprüft werden kann: Zeitraum erweitern, Ereignisfilter entfernen, alle Streams lesen, Metrikfilter zurücksetzen oder Profil und Region prüfen. Laufende, fehlgeschlagene oder wegen ihrer Größe ausgeblendete Ergebnisse werden nicht als erfolgreiche leere Suche ausgegeben. Fehlende IAM-Rechte werden von fehlenden Daten unterschieden.

## 0.1.99

Alle tabellarischen Listen bieten eine gemeinsame Spaltenbedienung: Am rechten Rand des Spaltenkopfs lässt sich die Breite ziehen, am Spaltenkopf die Reihenfolge per Drag-and-drop ändern. Ein Klick auf die Überschrift sortiert aufsteigend, ein weiterer Klick absteigend; ein Pfeil zeigt die Richtung. Das gilt für lokale Dateien/SFTP, Vault, Kubernetes, CloudWatch einschließlich Metrics und Abfrageergebnissen, Sentry, Entra ID und KeePass. Vault-Namespaces sowie KeePass-Anhänge, Historie und Sicherungen besitzen dafür ebenfalls Spaltenköpfe.

Breiten, Reihenfolge und Sortierung bleiben pro Listentyp und Seite beim Aktualisieren und Wiederherstellen des AIO-Bridge-Fensters erhalten. Gespeichert werden ausschließlich Spaltennummern, Breiten und Sortierrichtung. Mit **Alt + Pfeil links/rechts** am Spaltenkopf lässt sich eine Spalte auch per Tastatur verschieben; am fokussierten Spaltenrand ändern **Pfeil links/rechts** die Breite, mit **Umschalt** in größeren Schritten. **Escape** bricht das laufende Ziehen der Breite ab.

Die Sortierung betrifft die bereits angezeigten Zeilen beziehungsweise die aktuelle Ergebnisseite. Zahlen, Größen, Zeitpunkte und Kubernetes-Ressourcenwerte werden passend verglichen; verdeckte Secret-Werte bleiben verdeckt. Auswahl, Pfeiltastennavigation und Eintragsaktionen folgen der sichtbaren Reihenfolge. Auch in schmalen Ansichten bleiben sämtliche Datenspalten verfügbar und sind bei Bedarf horizontal erreichbar.

## 0.1.98

CloudWatch übernimmt beim ersten Laden ohne festgelegtes Profil ein eindeutig erkennbares AWS-Profil aus Kubernetes. Vorrang hat der aktive Kubernetes-Kontext auf der anderen Seite, danach der zuletzt verwendete Kontext. Sonst werden offene Kubernetes-Tabs bzw. gespeicherte Kubernetes-Verbindungen berücksichtigt; ohne solche Verbindungen wird die Standard-kubeconfig geprüft. Mehrere Kontexte müssen dasselbe Profil liefern. Erkannt werden `AWS_PROFILE` bzw. `AWS_DEFAULT_PROFILE` und `--profile` bei `aws eks get-token`.

Ein vorhandenes CloudWatch-Profil bleibt erhalten. Das erkannte Profil wird im Tab angezeigt, für weitere Navigation und Wiederherstellung gespeichert und bei bestehenden AWS-Anmeldedaten direkt verwendet. Der Herkunftshinweis nennt den Kubernetes-Kontext. Bei fehlender oder uneindeutiger Zuordnung öffnet sich die Profilauswahl direkt im Tab, bevor AWS-Anfragen gestartet werden. Ein leeres Profil mit **Übernehmen und neu laden** wählt ausdrücklich die AWS-Standardanmeldung. Abgelaufene Sitzungen verwenden weiterhin die direkte SSO-Anmeldehilfe.

Die Erkennung liest ausschließlich lokale kubeconfig-Metadaten über `kubectl config view`, ohne den dort hinterlegten Anmeldebefehl auszuführen. Kubernetes-Tokens, Zertifikate und andere Zugangsdaten werden nicht übernommen. Eigene Anmeldeskripte und abweichende AWS-Konfigurationsdateien oder Zugangsdaten in der kubeconfig erfordern eine manuelle Profilauswahl. Eine zusätzliche EKS-Anmelderolle wird nicht als CloudWatch-Rolle übernommen; bereits konfigurierte CloudWatch-Rollen und Regionen bleiben erhalten.

## 0.1.97

Das CloudWatch-Menü steht jetzt als beschrifteter **Aktionen**-Button direkt in der Pfadzeile neben **Aktualisieren**. Einstellungssymbol, Text und Aufklapppfeil machen den Einstieg sichtbar; der bisherige Drei-Punkte-Button in der Inhaltsüberschrift entfällt. Navigation, Anmeldung, Export und Verbindung bleiben im selben Menü erreichbar. Das Menü unterstützt weiterhin Tastaturbedienung und Rechtsklick; Escape legt den Fokus zurück auf den neuen Button.

Jede Seite verwendet das Menü ihres aktiven CloudWatch-Tabs. Während eines Wechsels zu einem anderen Tab, einer anderen Verbindung oder einem anderen Pfad sind alte Menüaktionen gesperrt, bis die passende Ansicht geladen ist. In anderen Verbindungstypen wird der zusätzliche Button ausgeblendet. Die direkte Anmeldehilfe bei Fehlern bleibt erhalten.

## 0.1.96

Bei fehlender oder abgelaufener AWS-Anmeldung zeigt CloudWatch jetzt direkt **Mit SSO anmelden**, **Profil und Region prüfen** und **Erneut versuchen**. Eine verständliche Erklärung ersetzt die alleinstehende technische Fehlermeldung; die ursprüngliche Meldung bleibt unter **Technische Details** verfügbar. Profil und Region lassen sich direkt im Tab prüfen und mit **Übernehmen und neu laden** anwenden. Geänderte Eingaben müssen vor einer SSO-Anmeldung übernommen werden; während laufender Anmeldung ist die direkte Anmeldeschaltfläche deaktiviert.

Fehlt die SSO-Konfiguration, erscheint ein sichtbarer Hinweis mit aufklappbarer Anleitung zur Einrichtung eines lokalen Profils über `aws configure sso` (AWS CLI v2) und Link zur [AWS-Dokumentation](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html). Andere Anmeldeverfahren verweisen auf die Erneuerung ihrer Zugangsdaten und anschließendes erneutes Laden. IAM-Zugriffsfehler bleiben als Berechtigungsfehler erkennbar. Der doppelte Home-Button bleibt entfernt.

## 0.1.95

Der zusätzliche Home-Button in der CloudWatch-Überschrift entfällt. Zur Übersicht führt bereits der vorhandene **/**-Button in der Pfadleiste.

## 0.1.94

CloudWatch verwendet jetzt die kompakte Darstellung der anderen AIO-Bridge-Ansichten: bereichsbezogene Überschriften mit Symbol, eine tabellarische Übersicht statt großer Kacheln und schmale Listen mit direkten Navigationslinks. Einträge lassen sich mit Pfeiltasten und Enter öffnen; das Eintragsmenü bietet zusätzliche Tabs und die andere Seite als Ziel.

Das Drei-Punkte-Menü beziehungsweise ein Rechtsklick enthält Navigation, Export, SSO und Verbindungsaktionen. Profil und Region werden bei Bedarf direkt im Tab eingeblendet; Eingaben bleiben während laufender Anfragen erhalten. Bereichsbezogene Verwaltungsaktionen stehen ebenfalls im Menü, während Abfrage starten, Diagramm laden und Live Tail direkt erreichbar bleiben. Gesperrte Schreibaktionen bleiben im Lesemodus deaktiviert und werden bei der Menünavigation übersprungen. Die Spezialbereiche sind in der Übersicht einklappbar. Kontoprüfung, AWS-Konsole, JSON-/CSV-Export und vorhandene Bestätigungen bleiben erhalten.

## 0.1.93

Der Hinweis unter dem KeePass-Masterpasswortfeld erklärt jetzt vollständig, wann das Feld leer bleiben kann: wenn die KeePass-Datenbank ausschließlich mit einer Schlüsseldatei und ohne Masterpasswort geschützt ist.

## 0.1.92

Die gesperrte KeePass-Ansicht enthält direkt ein verdecktes **Masterpasswort**-Feld und **Entsperren**. Enter übernimmt die Eingabe. Der obere VS-Code-Eingabedialog entfällt für das Masterpasswort, auch nach erneutem Sperren und beim Neuladen der Datenbank. Das Eingabefeld wird beim Absenden, Tabwechsel oder Ausblenden geleert; es wird nicht in der wiederhergestellten Sitzung gespeichert. Ein falsches Passwort wird direkt beim Formular gemeldet, das danach wieder zur Eingabe bereitsteht. Leere Masterpasswörter bleiben für reine Schlüsseldatei-Datenbanken möglich.

Während des Entsperrens sind die Formulare derselben Datenbank gesperrt; doppelte Versuche werden zusammengeführt. Nach Erfolg werden die aktuell geöffneten Ansichten dieser Datenbank aktualisiert. Veraltete Tab-/Pfad-/Token-Nachrichten werden verworfen; Antworten und Zustandsdaten enthalten das Masterpasswort nicht. Gesperrte KeePass-Referenzen für SFTP oder Vault werden zuerst im AIO-Bridge-Tab entsperrt; danach die gewünschte Verbindungsaktion erneut ausführen. Für sie erscheint ebenfalls keine obere Masterpasswortabfrage.

Dauerhafte Gestaltungsvorgabe: Eigene Eingaben und Formulare innerhalb des AIO-Bridge-Tabs beziehungsweise seiner Webview-Dialoge anbieten, statt die obere VS-Code-Eingabezeile zu verwenden. Diese Vorgabe ist in den Projektregeln hinterlegt; andere bestehende Eingaben werden bei künftigen Änderungen entsprechend berücksichtigt.

## 0.1.91

Nach **Developer: Reload Window** und einem Neustart von VS Code wird ein zuvor geöffnetes AIO-Bridge-Fenster automatisch wiederhergestellt. Beide Panes behalten ihre Unter-Tabs einschließlich Reihenfolge, ausgewähltem Tab, eigenen Namen und angepinntem Zustand. Auch nicht angepinnte Tabs kommen beim Wiederherstellen dieses Fensters zurück. Bewusst geschlossene Fenster werden nicht automatisch geöffnet; bei einem neu geöffneten AIO-Bridge-Fenster gilt weiterhin die bisherige Wiederherstellung angepinnter Tabs.

Gespeichert werden nur Ansichtsreferenzen und die bereits unterstützten Filter. Passwörter, Tokens, geladene Inhalte und ungespeicherte Editoränderungen gehören nicht zum Wiederherstellungsstand. KeePass-Datenbanken bleiben nach einem Neustart gesperrt. Grundlage ist die [native Webview-Wiederherstellung von VS Code](https://code.visualstudio.com/api/extension-guides/webview#serialization). Die neue Speicherung greift, sobald diese Version geladen und das AIO-Bridge-Fenster geöffnet ist; zuvor nicht gespeicherte Unter-Tabs aus älteren Versionen lassen sich nicht nachträglich rekonstruieren.

## 0.1.90

Beim Öffnen einer gesperrten KeePass-Datenbank erscheint direkt der vorhandene geschützte VS-Code-Passwortdialog. Das gilt auch nach einer erneuten manuellen oder automatischen Sperre, solange die Ansicht sichtbar ist. Nach erfolgreicher Eingabe wird die Datenbankansicht geöffnet. Dieselbe Datenbank auf beiden Seiten teilt sich einen laufenden Entsperrdialog.

Nach Abbruch bleibt die Datenbank gesperrt; normales Aktualisieren öffnet den Dialog nicht wiederholt. **Datenbank entsperren** ermöglicht einen erneuten Versuch. Auch erneutes Auswählen der Verbindung beziehungsweise Aktivieren ihres Tabs bietet die Eingabe wieder an. Ein falsches Passwort bleibt als Hinweis in der gesperrten Ansicht sichtbar; der erneute Versuch bleibt möglich. Verborgene Ansichten warten bis zum Sichtbarwerden. Ein bereits entsperrter Editor wird beim Zurückwechseln nicht neu geladen oder verworfen. Passwort, Schlüsseldateiverarbeitung und Sperrregeln verwenden weiterhin den bestehenden KeePass-Dienst; Passwörter werden weder dauerhaft gespeichert noch an die Webview übertragen.

## 0.1.89

Die Überschrift der Sentry-Projektübersicht zeigt nur noch Symbol und **Projekte**. Die zusätzliche Verbindungsangabe samt Tooltip entfällt, da die Verbindung bereits oben erkennbar ist.

## 0.1.88

Der Tooltip für die direkte Auswahl einer einzelnen Verbindung lautet kurz **„Klick für VERBINDUNGSNAME“**, zum Beispiel „Klick für Sentry Prod“.

## 0.1.87

In der Verbindungsauswahl wählt ein Linksklick auf einen Verbindungstyp mit genau einer gespeicherten Verbindung diese sofort aus. Das gilt für Remote, Vault, Kubernetes, Sentry, CloudWatch, Entra ID und KeePass auf beiden Seiten. Bei keinem oder mehreren Einträgen öffnet sich wie bisher das Untermenü. Anzahl und Direktwahl berücksichtigen Änderungen an den gespeicherten Verbindungen sofort. Auch nach dem Öffnen des Untermenüs durch Überfahren wählt der Linksklick auf den Hauptpunkt den Einzeleintrag aus.

Zum Bearbeiten, Hinzufügen, Kopieren als Vorlage oder Löschen bleibt das Untermenü per Überfahren mit der Maus und per Tastatur erreichbar: **Pfeil rechts** beziehungsweise Tastaturaktivierung des Hauptpunkts. Der Tooltip beschreibt die Direktwahl und den Zugang zur Verwaltung. Die Auswahl verwendet denselben Ablauf wie der Eintrag im Untermenü; das Menü schließt und der Fokus geht in die gewählte Seite.

## 0.1.86

Sentry-Projekte, für die die API ausdrücklich **keinen Zugriff** meldet (`hasAccess: false`), werden in der Projektübersicht standardmäßig ausgeblendet. Die kompakte Checkbox **Alle anzeigen** zeigt sie zusätzlich; ihr Tooltip erklärt die Wirkung. Name-/Plattform- und Umgebungsfilter wirken weiterhin gemeinsam. Die Einstellung bleibt während der Sitzung pro Tab und Verbindung erhalten; neue Ansichten starten mit ausgeblendeten Projekten ohne Zugriff. Fehlende Zugriffsangaben älterer APIs werden nicht pauschal als verweigerter Zugriff gewertet; fehlende Teammitgliedschaft allein ist ebenfalls kein Ausschluss.

Die Umgebungsauswahl richtet sich nach derselben Projektmenge: standardmäßig die Umgebungen der nicht ausgeschlossenen Projekte, mit **Alle anzeigen** auch die Umgebungen der übrigen Projekte. Stammt eine gesetzte Umgebung ausschließlich von ausgeschlossenen Projekten der geladenen Seite, wird sie auf **Alle Umgebungen** zurückgesetzt und die Änderung für das Öffnen der Issues übernommen. Ein gespeicherter Filter außerhalb der geladenen Seite bleibt erhalten. Die Auswahl gilt für die bereits geladene Projektseite.

## 0.1.85

Sentry zeigt rechts neben **Projekte filtern** eine Umgebungsauswahl mit den von Sentry an den geladenen Projekten gemeldeten Umgebungen. **Alle Umgebungen** hebt die Einschränkung auf; eine vorhandene Verbindungsvorgabe beziehungsweise gespeicherte Auswahl bleibt gesetzt. Name/Plattform und Umgebung wirken gemeinsam auf die bereits geladene Projektseite. Die gewählte Umgebung wird beim Öffnen der Issues auch in weiteren Tabs übernommen. Ein Wechsel behält die aktuelle Projektseite; Änderungen an angepinnten Ansichten öffnen einen unabhängigen Tab. Projekte ohne Umgebungsangabe erscheinen bei „Alle Umgebungen“; bei einer konkreten Auswahl werden sie mit erklärendem Hinweis ausgeblendet.

Im geöffneten Projekt stehen **Umgebung** und **Release** direkt neben der Issue-Suche als Auswahllisten. Die Auswahl startet die Suche mit den übrigen eingestellten Filtern. Umgebungen und zunächst bis zu 50 Release-Versionen werden nebenläufig nachgeladen, ohne die Issue-Liste zu blockieren. **Weitere Releases laden** ergänzt ältere Versionen seitenweise (höchstens 1.000 geladene Versionen). Ein bereits gesetzter Wert bleibt auch dann wählbar, wenn er auf der aktuellen API-Seite fehlt. Der Filterdialog bietet weiterhin freie Eingabe für ältere Releases oder bei fehlenden API-Rechten. Verspätete Antworten aus anderen Tabs oder älteren Abfragen werden verworfen; API-Limits halten die automatische Aktualisierung an. In schmalen Bereichen brechen die Filter kompakt in weitere Zeilen um.

## 0.1.84

Vault-Keys nutzen bei vollständig verdeckten Werten den verfügbaren Platz neben schmalen Wert-/Aktionsspalten. Key-Namen bleiben einzeilig; zu lange Namen werden mit „…“ gekürzt und stehen vollständig im Tooltip. Sobald mindestens ein Wert über das Auge eingeblendet wird, erhält die Wertespalte mehr Platz. Nach dem Verbergen aller Werte steht der Platz wieder den Keys zur Verfügung. Eingeblendete mehrzeilige Werte bleiben lesbar und umbrechbar.

## 0.1.83

Kubernetes sucht alle durch Leerraum getrennten Wörter ausschließlich im Ressourcennamen. Reihenfolge und Groß-/Kleinschreibung sind egal. `KMD Prod` findet etwa `kmd-prod-api`, aber nicht `kmd-api` in einem Prod-Kontext: Kontext, Namespace, Labels und Images zählen nicht mit. Der Suchumfang bestimmt weiterhin, welche Listen, Namespaces oder Kontexte durchsucht werden.

Beim Weitertippen werden bereits geladene Suchtreffer sofort nach dem Namen eingegrenzt, auch während weitere Ergebnisse eintreffen. Ein Hinweis kennzeichnet die geänderte Eingabe: Enter oder die Lupe startet die vollständige Suche im gewählten Bereich erneut. Suchanimation, Fortschritt, Abbruch und Problemfilter bleiben erhalten.

## 0.1.82

Die bewegte Farbverlaufsanzeige der Vault-Suche wird gemeinsam für asynchrone Such- und Ladeanzeigen genutzt: Vault, Kubernetes, Entra ID, Sentry, CloudWatch und KeePass. Teilergebnisse lassen die Animation gleichmäßig weiterlaufen. Abschluss, Abbruch, Zeitlimit und Fehler stoppen sie; Statusmeldungen und bestehende Teilergebnisse bleiben erhalten. Verzögerte Antworten aus anderen Tabs oder älteren KeePass-Suchen verändern keine neue Suchanzeige. Betriebssystemeinstellungen für reduzierte Bewegung werden respektiert. Lokale Listenfilter erhalten keine künstliche Wartezeit.

## 0.1.81

- **Kubernetes: UND-Suche.** Alle durch Leerzeichen oder andere Leerraumzeichen getrennten Wörter müssen vorkommen. Seit 0.1.83 müssen sie vollständig im Ressourcennamen stehen; andere Metadaten zählen nicht mit. Reihenfolge und Groß-/Kleinschreibung sind egal. Die aktuelle Liste und die Ressourcensuche verwenden dieselbe Suchlogik.
- **Suche vor der Cluster-Auswahl.** Auf der obersten Kubernetes-Ebene ist „Alle Kontexte“ voreingestellt. Enter beziehungsweise die Lupe durchsucht alle Kontexte der kubeconfig dieser Verbindung mit den unterstützten Ressourcenarten einschließlich Namespaces, Events, ServiceAccounts und Cluster-Ressourcen. Der Kontext steht an jedem Treffer; Öffnen und neue Tabs bleiben dem passenden Kontext zugeordnet. „Aktuelle Liste“, „Namespace“ und „Gesamter Kontext“ bleiben wählbar, soweit ein Kontext feststeht. Inhalte von Secrets oder ConfigMaps sind kein Suchindex; seit 0.1.83 werden ausschließlich Ressourcennamen durchsucht. Fehlende Zugriffe werden als unvollständige Ergebnisse gekennzeichnet. Abbruch, drei Minuten Gesamtzeitlimit, 10.000 geprüfte Objekte und 500 Treffer gelten für die gesamte Suche.
- **Vault/KeePass: Werte zunächst verborgen.** In den Detailansichten und im KeePass-Historienvergleich stehen alle Feldwerte zunächst als Punkte, auch bislang ungeschützt dargestellte KeePass-Felder. Erst das Auge blendet den jeweiligen Wert ein; Kopieren funktioniert weiterhin ohne Einblenden. KeePass verbirgt Werte nach der eingestellten Anzeigezeit wieder. Beim Ausblenden des Fensters beziehungsweise Wechseln der Ansicht werden Anzeigen zurückgesetzt; verspätete KeePass-Antworten blenden verborgene Werte nicht erneut ein. Namen/Listenmetadaten, Datenbankinhalte und der KeePass-Schutzstatus bleiben erhalten.

## 0.1.80

Amazon CloudWatch als eigenen Verbindungstyp ergänzen. AWS-Profile, SSO-Geräteanmeldung, MFA-Profile und Rollenübernahme; getrennte Regionen/Profile und angepinnte Tabs; Logs/Streams, historische Ereignisse und Live Tail; Logs Insights mit CWLI/SQL/PPL, Abbruch und Export; Metrikdiagramme und Ausdrücke; Alarme samt Historie und Bearbeitung; Dashboards samt Widgetbildern und Vergleich. API-Arbeitsbereich für 13 AWS-Dienste und 413 Operationen mit generierten Eingabevorlagen, Zeitstempelkonvertierung und Bestätigung von Schreib-/Steueraktionen unter Anzeige der tatsächlichen AWS-Identität ergänzen. Abfragen und Streams beim Verlassen bereinigen; bestehende Verbindungstypen und technische Kennungen erhalten.

## 0.1.79

Kompakte Manifestleiste für die aktuell sichtbaren Anwendungen ergänzen. Je Anwendung einen Portal-Download- und einen gezielten Importbutton mit Tastaturbedienung anbieten, gleiche Anwendungen und Rollen zusammenfassen sowie Importstatus und benannte Rollen anzeigen. Den Portal-Link aus der tatsächlichen Anwendung bestimmen; bei gesperrter Client-ID die zugehörige Unternehmensanwendung öffnen. Unpassende Manifestdateien und veraltete Aktionen ablehnen, nach Import beide Seiten aktualisieren.

## 0.1.78

App-Rollen aus dem Manifest automatisch über Microsoft Graph laden und direkt übernehmen. Hinterlegte Client-IDs bei fehlenden Rollennamen kontogebunden und mit begrenzten Wiederholungen prüfen. Bei gesperrtem oder fehlgeschlagenem Abruf direkt zur passenden Manifestseite im Azure-Portal springen; lokalen Dateiimport und bisherige Namen erhalten. Graph-Herkunft anzeigen, zusätzliche Rechte nicht automatisch anfordern.

## 0.1.77

Lokalen App-Manifest-Import für fehlende App-Rollennamen ergänzen. Nur bereinigte Rollenmetadaten kontogebunden speichern, ihre Herkunft anzeigen und Reimport/Entfernen unterstützen. Direkte Entra-Namen priorisieren. Die in 0.1.76 eingeführte GitHub-Ersatzauflösung für Entra samt Buttons und Einstellungen wieder entfernen.

## 0.1.76

Frühere alternative App-Rollennamensauflösung; in 0.1.77 durch den lokalen Manifest-Import ersetzt.

## 0.1.75

Entra-Suche und Filter über erreichbare Ergebnisseiten, zentrale Objekt-/Client-ID-Suche, semantische Benutzervergleiche, belegte Zuweisungswege und aufgelöste App-Benutzer ergänzen. Anwendungen nach Besitzern, Credential-Ablaufdaten und angeforderten/erteilten Berechtigungen auswerten; passende Anmeldeprotokolle mit Fehlerdetails öffnen. Suchansichten und Filter kontogebunden speichern. Client-IDs aus Editor und Kubernetes-YAML in Entra nachschlagen sowie Workspace-Fundstellen anzeigen. Fortschritt, Abbruch, Limits und unvollständige Ergebnisse transparent behandeln. Redundanten Benutzer-/Kontoblock entfernen, Anmeldenamen in der Pfadzeile anzeigen und den aktiven Toolbar-Button deutlich markieren.

## 0.1.74

Einheitliche Zeilen- und Tastaturnavigation für Entra, KeePass, Sentry, Kubernetes und Vault ergänzen: sichtbare Auswahl, Pfeiltasten, Pos1/Ende, Bild hoch/runter, Enter und Doppelklick, sichere Aktionsbuttons sowie Fokus- und Auswahlwiederherstellung bei Aktualisierungen. Datei-Mehrfachauswahl erhalten und Seitennavigation ergänzen. Entra-Unteransichten über eine SVG-Symbolleiste mit Tooltips bedienen. Ausgewählten Benutzer samt Objekt-ID eindeutig vom angemeldeten Microsoft-Konto trennen und in Anwendungszuordnungen, Mitgliedschaften, Entra-Rollen und PIM-Ansichten einschließlich Fehlern und Exporten erhalten.

## 0.1.73

Microsoft Entra ID mit dem bestehenden Verbindungs-, Tab-, Tabellen- und Kontextmenüdesign integrieren. Microsoft-Firmenanmeldung mit Konto-/Mandantenzuordnung und Browser-Einrichtung; Benutzer-Suche, Anwendungszuordnungen, direkte/indirekte Mitgliedschaften, Entra-/PIM-Rollen, Gruppen, App-Registrierungen und Unternehmensanwendungen ergänzen. App-Rollen samt ID-Fallback, angeforderte/erteilte API-Berechtigungen und Credential-Ablaufdaten sowie Anmelde-/Auditprotokolle nach verfügbaren Leserechten anzeigen. Sichere serverseitige Suche und Folgeseiten, Abbruch und Kontowechsel, begrenzte Rollennamensauflösung, Leserechteprüfung, schreibgeschützte Momentaufnahmen/Diffs und expliziten JSON-Export ergänzen. Entra bleibt schreibgeschützt; fehlende Rechte, Namen und Lizenzen transparent darstellen.

## 0.1.72

Zusätzliche Verbindungsbaumansicht und Zwei-Fenster-Seitenleistenansicht samt Aktivitätsleisteneintrag entfernen. Gespeicherte Verbindungen direkt in allen Untermenüs der Verbindungsauswahl über eine dritte Papierkorbaktion löschen. Vorhandenen Bestätigungsdialog und sicheren Passwortspeicher verwenden; Abbruch und Fehler erhalten die Verbindung. Zugehörige Tabs und angepinnte Ziele beim Entfernen schließen, andere Verbindungen erhalten und KeePass-Entwürfe vor dem Verwerfen berücksichtigen.

## 0.1.71

AIO Bridge auch bei vollständig leerem Editorbereich direkt erreichbar machen. Einen Startbutton in der Statusleiste nur dann anzeigen, wenn in keiner Editorgruppe ein Tab geöffnet ist. Tab- und Gruppenänderungen einschließlich Webviews berücksichtigen und den Einstieg nach dem VS-Code-Start bereitstellen. Den vorhandenen Button in der Editor-Kopfzeile sowie die Seitenleistenansicht erhalten.

## 0.1.70

Direkten Startbutton mit dem Erweiterungssymbol in der Editor-Kopfzeile ergänzen. AIO Bridge öffnen oder den vorhandenen Tab aktivieren, ohne die aktuell sichtbare Seitenleiste zu wechseln. Den vorhandenen Öffnen-Befehl wiederverwenden und Symbolvarianten für helle und dunkle Farbschemata verwenden.

## 0.1.69

Doppelte Beschriftungen in der Verbindungsauswahl vermeiden: Stimmen Verbindungsname und Typbadge überein, nur das Badge anzeigen. Groß-/Kleinschreibung und äußere Leerzeichen ignorieren. Abweichende Namen sowie der vollständige Verbindungsname im Tooltip bleiben erhalten.

## 0.1.68

Äußeren Editor-Tab auf **AIO Bridge** verkürzen und das Erweiterungssymbol für helle und dunkle Farbschemata anzeigen. Typkennzeichnung aus der Pane-Tabzeile als kompaktes Badge neben den ausgewählten Namen in die Verbindungsauswahl verschieben. **Lokal** nur einmal anzeigen, lange Verbindungsnamen kürzen und Typ sowie Fehler-/Ladezustand am Badge erhalten.

## 0.1.67

Schwer erkennbares, gemeinsam verwendetes Tresor-Symbol durch eindeutige Typsymbole ersetzen: Schloss für KeePass, Schlüssel für Vault. Tabs, Verbindungsauswahl, KeePass-Einträge/-Sperraktion und Eintragsauswahl sowie Vault-Mounts/-Secrets konsistent darstellen. Vault-Suchtabs behalten das Vault-Typsymbol.

## 0.1.66

Verschiebbaren, per Tastatur bedienbaren Splitter zwischen den beiden Panes ergänzen. Breiten bzw. in schmalen Fenstern Höhen live anpassen, Mindestgrößen beachten und beide Aufteilungen getrennt speichern. Doppelklick/Enter stellt 50:50 wieder her; Escape, Zeigerabbruch und Fokusverlust verwerfen eine laufende Ziehbewegung. Vorhandene Tabs und Entwürfe bleiben beim Ändern der Aufteilung erhalten.

## 0.1.65

Speichern- und Abbrechen-Aktionen in allen eigenen Formularen und Ansichten mit sichtbarem Text und Symbol beschriften: gemeinsame Verbindungsdialoge, KeePass-Editor/-Einstellungen, Anhänge sowie Vault-/Kubernetes-Suchabbrüche. Filterdialoge mit beschriftetem Abbrechen/Anwenden ergänzen; verworfene Sentry-Filterentwürfe zurücksetzen. Buttonpaare auch bei schmalen Ansichten zusammenhalten. Die Verbindungsauswahl anhand des ausgewählten Texts statt eines festen Flächenanteils bemessen; lange Namen weiterhin begrenzen, damit die Pfadeingabe Platz behält.

## 0.1.64

KeePass-Oberfläche verdichten: Suche, Filter und häufige Aktionen in einer Zeile; Filterauswahl mit kurzen Umschaltern und Aktivanzeige statt dauerhaft sichtbarer Auswahlboxen. Doppelte Root-/Gruppenüberschriften, Breadcrumbs und Elternnavigation entfernen und die gemeinsame Pfadzeile verwenden. Zurück/Vor und seltenere Eintragsaktionen ins Kontextmenü verlagern. Aktionsspalte begrenzen, lange Namen mit vollständigen Tooltips kürzen und überflüssige Status-/Leerbereiche entfernen. Tags und Zeitangaben zusammenfassen; Filterentwürfe mit Escape verwerfen und Optionen unabhängig vom Suchtext zurücksetzen.

## 0.1.63

KeePass um Gruppen- und Eintragsverwaltung, Papierkorbwiederherstellung, Kontextmenüs und Tastenkürzel, Navigation und Suchfilter ausbauen. Geschützte eigene Felder und lange mehrzeilige Texte, verschlüsselte Dateianhänge, Tags und Ablaufdaten bearbeiten. Passwortgenerator, TOTP, Historienvergleich und Wiederherstellung sowie konfigurierbare Sperr-/Anzeige-/Zwischenablagezeiten und Sicherungsaufbewahrung ergänzen. Entwürfe bei Speicherfehlern erhalten und externe Änderungen melden. Sichere Feldreferenzen auflösen und ausgewählte KeePass-Felder für SFTP-Passwörter, SSH-Schlüsselpassphrasen und Vault-Tokens verwenden.

## 0.1.62

KeePass-Pfadzeile, Tabtitel und Tooltips mit lesbaren Gruppen- und Eintragsnamen statt interner UUID-Routen anzeigen. Direkte Navigation über Namen einschließlich Untergruppen und Sonderzeichen ergänzen; mehrdeutige Namen verständlich melden. Interne UUID-Ziele für vorhandene angepinnte Tabs erhalten und ermittelte Namen beim Sperren ausblenden.

## 0.1.61

KeePass als eigenen Verbindungstyp mit direktem KDBX-3/4-Zugriff, optionaler Schlüsseldatei, Gruppenexplorer, Suche, maskierter Detailansicht und Editor ergänzen. Einträge und Gruppen anlegen, Einträge mit Historie bearbeiten und nach Bestätigung löschen; eigene Felder pflegen und Anhänge erhalten. Automatische Sperre, begrenzte Wertanzeige und Zwischenablagebereinigung ergänzen. Verschlüsselte Sicherungen, atomisches Speichern, Dateihash- und Schreibsperrprüfungen verwenden. SFTP-Passwörter über KeePass-Eintragsverweise beziehen. Tabellen, Tabs, Tastaturnavigation und Symbolaktionen an die bestehenden Ansichten anpassen.

## 0.1.60

Verbindungsauswahl in ein kompaktes Hauptmenü mit Lokal und eigenen Untermenüs für Remote, Vault, Kubernetes und Sentry gliedern. Vorhandene Gruppen sowie Auswählen, Bearbeiten, Vorlage und Neuanlage innerhalb des jeweiligen Typs erhalten. Untermenüs per Maus, Klick und Tastatur öffnen, am Bildschirmrand passend platzieren und mit Zurück/Escape schließen. Fokus bei Aktualisierungen erhalten und Untermenüs bei Außenfokus, Seitenwechsel und Größenänderungen schließen.

## 0.1.59

GitHub-Navigation für Stacktraces an der tatsächlichen Ereignisumgebung ausrichten: Prod → Prod, UAT → UAT, QS → QS und Dev → QS. Branches anhand passender Deployments bzw. Namen ermitteln und Zuordnungen getrennt nach Projekt und Zielumgebung speichern. Alte projektweite Zuordnungen ausschließlich für Prod übernehmen; andere Zuordnungen beim Speichern erhalten. Unklare Umgebungen und fehlende Branches über eine explizite Auswahl auflösen. Ereignisumgebung in den Details und das Branch-Ziel im Stacktrace-Tooltip anzeigen.

## 0.1.58

Prod-Environment-Badges mit kräftigerem Rot sowie stärkerem Rahmen und Hintergrund deutlicher von den rotbraunen UAT-Badges abheben.

## 0.1.57

Umgebungsspalte in der Sentry-Issue-Liste mit dezenten Environment-Badges ergänzen: Dev blau, QS gelb, Prod rot und UAT rotbraun. Mehrere Umgebungen getrennt darstellen und zusätzliche Werte im Tooltip zugänglich machen. Umgebungen in schmalen Ansichten unter dem Titel zeigen. Fehlende Tagwerte begrenzt parallel im Hintergrund über neuere/ältere APIs nachladen und kurzzeitig zwischenspeichern. Fokus, Suchtext, aktuelle Tabellenansicht, Tabwechsel und API-Limits beim Nachladen berücksichtigen.

## 0.1.56

Sentry-Listen verdichten und Titel, Suche sowie Filterzugang zusammenführen. Prioritäten und Status mit beschrifteten Farbbadges kennzeichnen; schmale Issue-Ansichten mit kompakten Metadaten darstellen. Ereignis-ID und Zeitpunkt unter „Weitere Vorkommen“ zusammenführen: Zeitpunkt als Link, ID im Tooltip und über ein Kopiersymbol erreichbar. Stackframes standardmäßig in GitHub mit Zeilennummer öffnen, passende Repositories und Produktionsbranches über die VS-Code-GitHub-Anmeldung ermitteln, mehrdeutige Ziele auswählen lassen und Zuordnungen pro Projekt speichern. Lokales Öffnen als Kontextaktion beibehalten.

## 0.1.55

Sentry-Bedienung an den Explorer anpassen: zusätzliche Button-Leisten entfernen und das vorhandene Tab-Kontextmenü zum Anpinnen verwenden. Aktionen für Ansichten und Einträge über Rechtsklick bzw. ein zugängliches Symbolmenü anbieten. Projekt-, Issue-, Release- und Ereignisaktionen mit einheitlichen SVG-Symbolen und beschreibenden Tooltips darstellen. Issue-Filter einklappbar machen, Projektfilter bei Aktualisierung behalten und Tabtitel kürzen. Fokusführung, Untermenüs, Tastaturbedienung sowie Tooltip-Darstellung über Popover-Menüs verbessern.

## 0.1.54

Sentry-Kompatibilität für ältere und neuere APIs ergänzen. Projekt-Slugs für Organisationsabfragen zu numerischen IDs auflösen und vorhandene Projektdaten wiederverwenden. Verfügbare Organisations-, Projekt- und globale Issue-Endpunkte für Listen, Ereignisse, Details, Releases und Änderungen automatisch auswählen und pro Verbindung merken. Alte Ereignis-/Tag-Formate und Stummschalten-Status unterstützen. Optionale fehlende Ereignis-/Deployment-Funktionen als Hinweis anzeigen, ohne die übrigen Details zu blockieren. Pagination beim Endpunktwechsel sicher neu beginnen und Berechtigungs-/Rate-Limit-/Serverfehler beibehalten.

## 0.1.53

Sentry als eigenen Verbindungstyp mit Projekt-/Issue-Suche, Ereignissen, Stacktraces, Breadcrumbs, Releases und Deployments ergänzen. Angepinnte Filter, unabhängige Tabs, kontrollierte Aktualisierung, API-Limits und Abbruch berücksichtigen. Optionale, bestätigte Issue-Änderungen, Kubernetes-Zuordnungen und sichere Quellcode-Navigation anbieten. Abschaltbare Fehlerberichte mit Vorschau, isoliertem Sentry-Core-Client und strenger Daten-Allowlist hinzufügen. Bestehende Kubernetes-Warnschwellen und ihre Einstellungen beibehalten.

## 0.1.52

Ausführliche Funktions-Tooltips für Dateiaktionen, Verbindungen, Vault und Kubernetes ergänzen. CPU-/Speicherauslastung gelb ab 80 % und rot ab 95 % gegen Container-/Pod-Limits bzw. Node Allocatable markieren; Schwellen konfigurierbar machen. Einzelne überlastete Container, native Sidecars und aktuelle Node-Druckmeldungen berücksichtigen. Warnungen in Listen, Details, Anwendungsübersichten und Pod-Problemfiltern anzeigen; fehlende Messwerte und Limits ausdrücklich als nicht bewertbar darstellen.

## 0.1.51

Die Erweiterung vollständig in **AIO Bridge** umbenennen: Erweiterungsansicht, Aktivitätsleiste, Befehlspalette, Einstellungen, Editor-Titel, Ausgabe, Fehlermeldungen, OIDC-Rückmeldungen, Loghinweise, Dokumentation und VSIX-Paketierung. Die technische Erweiterungs-ID und bestehenden gespeicherten Daten bleiben kompatibel. Neue Kubernetes-Merkwerte verwenden `aio-bridge.pulsecontrol/previous-replicas`.

## 0.1.50

Gemeinsame Workload-Logs mit dynamischer Pod-Verfolgung, Quellenfiltern, begrenzter Parallelität und Wiederverbindung ergänzen. Anwendungsübersichten, CPU-/Speichermetriken und Manifestvergleiche mit anderen Kontexten oder lokalen YAML-/JSON-Dateien anzeigen. Container-Terminals und verwaltete lokale Port-Weiterleitungen anbieten. Starten, Stoppen, Skalieren, Neustart, Rollout-Pause, CronJob-Läufe, Job-Suspendierung, Pod-Ersetzen/-Löschen sowie Cordon/Uncordon mit RBAC-Prüfung, serverseitiger Vorschau und Bestätigung ergänzen. Ressourcenänderungen durch UID- und Versionsprüfungen absichern; native Terminals, Streams und Weiterleitungen beim Schließen bereinigen.

## 0.1.49

Kubernetes-Verbindungen mit kubeconfig und getrenntem Kontext je Tab ergänzen. Namespaces, Workloads, Pods und Cluster-Ressourcen navigieren; Pod-/Containerzustände, Controller-Zuordnungen, Events und YAML anzeigen. Container-Logs live oder aus der vorherigen Instanz mit begrenztem Puffer, Filtern und Export öffnen. Suche in Listen, Namespaces und Kontexten mit Problemfilter, Fortschritt, Abbruch und Teilresultaten ergänzen. Angepinnte Kubernetes-Tabs wiederherstellen und alle Dateiaktionen für Kubernetes sperren.

## 0.1.48

Tastaturnavigation in Vault-Namespaces und Suchtreffern ergänzen. Fokus beim Öffnen von Ordnern, bei leeren Listen und beim Wechsel von Tabs erhalten; nachlaufende Suchtreffer anhand von Namespace und Pfad zuordnen. Pfeiltasten auch von Zeilenaktionen aus unterstützen, Enter auf Aktionsbuttons erhalten, bereits behandelte Tasten und Texteingaben respektieren und wiederholte Enter-Navigation unterdrücken. Fokus, Auswahl und horizontale Scrollposition bei Aktualisierungen erhalten.

## 0.1.47

Tab-Reiter in beiden Dateifenstern per Drag-and-drop nach links oder rechts verschieben. Eine Einfügemarkierung zeigt die Zielposition; bei vielen Tabs scrollt die Leiste beim Ziehen am Rand. Aktiver Tab, Pfade, Auswahl und laufende Vault-Suchen bleiben erhalten. Die neue Reihenfolge angepinnter Tabs wird gespeichert und beim erneuten Öffnen wiederhergestellt.

## 0.1.46

Vault-Version für Weblinks automatisch über den unauthentifizierten Seal-Status ermitteln und direkt die passenden Routen verwenden: Vault 2.x, Vault 1.15.1–1.21, Vault 1.15.0 und ältere Oberflächen. Optionale Versionsvorgabe pro Verbindung speichern und beim Bearbeiten bzw. Verwenden als Vorlage übernehmen. Fehlende Versionserkennung mit einem Hinweis melden; verspätete Antworten nach Navigation verwerfen.

## 0.1.45

Vault-Weblinks direkt mit `/ui/vault/secrets-engines` erzeugen. Die bisherige Legacy-Weiterleitung von `/ui/vault/secrets` kann den Namespace-Parameter verlieren und dadurch trotz vorhandener Zugriffsrechte einen 403 beim Öffnen eines Secrets verursachen. Namespace-, Ordner- und Secret-Links verwenden jetzt den direkten Pfad.

## 0.1.44

Suchfortschritt ab dem Start durch einen animierten Farbverlauf hervorheben und **Suche abgeschlossen** grün anzeigen; bei Abbruch, Zeitlimit oder Fehler die Animation stoppen und reduzierte Bewegung berücksichtigen. Zusätzliche Namespace-Direkteingabe unten entfernen. Alle Vault-Einträge und Suchtreffer um einen Button zur passenden Vault-Webseite ergänzen, einschließlich Namespace, verschachtelten Mounts sowie KV v1/v2; Secret-Werte und Tokens werden dafür nicht an den Browser übergeben.

## 0.1.43

Kopierauswahl der Vault-Suchtreffer als kompaktes Kontextmenü direkt am Kopierbutton anzeigen. Pfad, gefundene Key-Werte und weitere Keys im selben Menü auswählen, einschließlich Tastaturbedienung, Zurück und Abbrechen. Menü und Fokus bei neuen Suchtreffern erhalten; verspätete Key-Listen nach dem Schließen oder Navigieren verwerfen. Secret-Werte gelangen ausschließlich bei der gewählten Kopieraktion in die Zwischenablage.

## 0.1.42

Spalten der Vault-Suchergebnisse nach ihrem Inhalt verteilen; den verfügbaren Platz für Pfade verwenden und automatische Umbrüche in Pfaden und Key-Namen vermeiden. Pro Suchtreffer einen beim horizontalen Scrollen sichtbaren Kopierbutton ergänzen: Auswahl zwischen vollständigem Pfad mit Namespace und Key-Werten. Werte erst auf Anforderung lesen und direkt kopieren; verspätete Kopieraktionen nach Navigation verwerfen. Fokus und horizontale Scrollposition bei Suchfortschritten erhalten.

## 0.1.41

Kompakte Vault-Suchzeile mit Pfade-/Keys-/Values-Checkboxen. Doppelte Namespace- und Suchumfangshinweise entfernen; Namespace-Auswahl direkt in die Pfadzeile verlegen. Namespace, KV-Mount und vollständigen Pfad gemeinsam als `namespace:/mount/pfad` anzeigen und darüber navigieren, einschließlich Root-Namespace und bestehender Verbindungen mit festem Mount. Die Secret-Ansicht wiederholt den Pfad nicht mehr in ihrer Überschrift.

## 0.1.40

Vault-Suche bereits in der Namespace-Auswahl über alle sichtbaren Namespaces und KV-Mounts anbieten. Pfade, Keys und Values einzeln auswählen; Treffer nennen Namespace und Fundstelle und öffnen das richtige Secret. Gemeinsame Suchlimits, Fortschritt, Abbruch und Hinweise auf unvollständige Ergebnisse. Angepinnte Such-Tabs stellen den Suchumfang wieder her; Suchtexte von Value-Suchen werden nicht dauerhaft gespeichert.

## 0.1.39

Vault-Verbindungen ohne festen Secret-Namespace, KV-Mount oder KV-Version anlegen. Nach der Anmeldung im Pane einen sichtbaren Namespace und anschließend einen KV-Mount auswählen; KV v1/v2 wird automatisch erkannt. Namespace-Wechsel, Mount-Navigation, Suchumfang und angepinnte Tabs berücksichtigen die jeweilige Namespace-Auswahl. Bestehende Verbindungen und Tabs bleiben verwendbar.

## 0.1.38

Remote- und Vault-Verbindungen lassen sich über **Als Vorlage verwenden** als vorausgefüllte Neuanlage öffnen. Passwörter, Schlüsselpassphrasen und Vault-Tokens werden nicht in die Vorlage kopiert.

## 0.1.37

Rekursive Vault-Suche nach Secret-Pfaden und optionalen Feldnamen, mit Fortschritt, Abbruch und Hinweisen auf unvollständige Ergebnisse. Secrets öffnen direkt im Explorer als Key-Value-Tabelle mit Kopier- und Ausblendbuttons; Secret- und Such-Tabs lassen sich anpinnen.

## 0.1.36

OIDC-Anmeldung im Browser für Vault-Verbindungen, mit eigenem Anmelde-Namespace, Auth-Pfad und optionaler Rolle. Native lokale Rückrufe ohne Vault-CLI, abbrechbare Anmeldung und geschützte Speicherung des erhaltenen Sitzungstokens.

## 0.1.35

HashiCorp Vault als dritte Quelle neben Lokal und SFTP. KV v1/v2 mit Token-Anmeldung, optionalem Namespace, Verzeichnisnavigation, angepinnten Vault-Tabs und schreibgeschützten JSON-Editor-Tabs für Secrets.

## 0.1.34

Die Navigationsbuttons für Stammverzeichnis und übergeordneten Ordner verwenden dieselben 28 × 28 Pixel großen Klickflächen wie die übrigen Symbolbuttons und eine dezente 12-Pixel-Schrift ohne Fettdruck.

## 0.1.33

Die **Rücktaste (Backspace, ⌫)** öffnet im fokussierten Dateifenster den übergeordneten Ordner, auch bei einer leeren Dateiliste. In Pfad-, Passwort- und anderen Texteingabefeldern bleibt das normale Löschen von Text erhalten. Bei angepinnten Tabs gelten dieselben Regeln wie beim **..**-Button: Ein anderer Ordner öffnet sich in einem neuen Tab.
