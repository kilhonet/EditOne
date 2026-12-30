# EditOne

**Ein kostenloser Texteditor für Windows, macOS und Linux, der so schnell da ist wie der Windows-Editor und Dateien direkt auf deinem Server bearbeitet.**

> Dieses Dokument ist eine Übersetzung. Bei Abweichungen gilt die [koreanische Fassung](README.ko.md).

<!-- languages -->
<p>
<a href="README.md"><img src="assets/languages/en.svg" width="66" height="20" alt="English"></a>
<a href="README.ko.md"><img src="assets/languages/ko.svg" width="66" height="20" alt="한국어"></a>
<a href="README.zh-CN.md"><img src="assets/languages/zh-CN.svg" width="66" height="20" alt="简体中文"></a>
<a href="README.zh-TW.md"><img src="assets/languages/zh-TW.svg" width="66" height="20" alt="繁體中文"></a>
<a href="README.ja.md"><img src="assets/languages/ja.svg" width="66" height="20" alt="日本語"></a>
<picture><img src="assets/languages/de-active.svg" width="66" height="20" alt="Deutsch"></picture>
<a href="README.fr.md"><img src="assets/languages/fr.svg" width="66" height="20" alt="Français"></a>
<a href="README.es.md"><img src="assets/languages/es.svg" width="66" height="20" alt="Español"></a>
<a href="README.pt-BR.md"><img src="assets/languages/pt-BR.svg" width="66" height="20" alt="Português (Brasil)"></a>
<a href="README.it.md"><img src="assets/languages/it.svg" width="66" height="20" alt="Italiano"></a>
<a href="README.nl.md"><img src="assets/languages/nl.svg" width="66" height="20" alt="Nederlands"></a>
<a href="README.sv.md"><img src="assets/languages/sv.svg" width="66" height="20" alt="Svenska"></a>
<a href="README.nb.md"><img src="assets/languages/nb.svg" width="66" height="20" alt="Norsk"></a>
<a href="README.da.md"><img src="assets/languages/da.svg" width="66" height="20" alt="Dansk"></a>
</p>
<!-- /languages -->

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64%20%7C%20macOS%2012%2B%20%7C%20Linux%20x64-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/editone?lang=de)

![EditOne mit Ordnern und Dateien links, dem Editor in der Mitte und einem KI-Chat-Tab rechts](images/editone-en.png)

## Überblick

Der Windows-Editor ist leicht, stößt aber an Grenzen, sobald die Aufgabe etwas größer wird. Eine Entwicklungsumgebung ist zu schwer, um sie nur für eine einzige Zeile zu starten. EditOne ist ein **kostenloser Texteditor**, der diese Lücke füllt: Er ist schnell offen und hält Notizen, Konfigurationsdateien, Quellcode und Logs als Tabs in einem Fenster zusammen.

Bearbeite viele Zeilen auf einmal, nutze Suchen und Ersetzen über mehrere Dateien und rette Texte mit kaputten Umlauten. Verwende ihn als **Alternative zum Windows-Editor**, als **Code-Editor** mit Syntaxhervorhebung oder als Betrachter für Log-Dateien, die Dutzende Megabyte groß sind.

Mit Dateien auf einem Server geht es genauso. Verbinde dich per SSH, SFTP, FTP oder FTPS, öffne eine Datei, drücke `Ctrl+S`, und sie ist direkt auf dem Server gespeichert. Kein Herunterladen, Bearbeiten und wieder Hochladen mehr. Und wenn du keine Lust hast, selbst Hand anzulegen, sagst du einem KI-Agenten, was du möchtest, und machst es rückgängig, falls dir das Ergebnis nicht gefällt.

## Funktionen

- **Syntaxhervorhebung** — C/C++, C#, Java, JavaScript, TypeScript, Go, Rust, Python, PHP, HTML, XML, CSS, JSON, SQL, Shell, Batch, PowerShell, Markdown, INI, TOML, YAML, Makefile, Diff, Lua, Perl, Ruby, Pascal, Visual Basic. Wird anhand der Dateiendung automatisch gewählt.
- **Viele Zeilen auf einmal bearbeiten** — Tippe mit mehreren Cursorn an mehreren Stellen gleichzeitig oder wähle ein Rechteck aus, um eine einzelne Spalte herauszugreifen.
- **Suchen und Ersetzen im Ordner** — Text in vielen Dateien in einem Durchgang suchen und ersetzen. Du bestimmst reguläre Ausdrücke, Dateitypen, Unterordner und ob `.gitignore` beachtet wird.
- **Geteilte Ansicht** — Links/rechts oder oben/unten teilen und zwei Dateien zusammen sehen.
- **Vergleichen** — Stellt das, was du gerade bearbeitest, neben die gespeicherte Datei und markiert die Unterschiede.
- **Hilfen beim Bearbeiten** — Code-Faltung, Einzugslinien, Hervorheben gleicher Wörter, automatisches Einrücken, Kommentare ein- und ausschalten.
- **Zeilenwerkzeuge und Umwandlungen** — Zeilen sortieren, doppelte Zeilen entfernen, Groß- und Kleinschreibung ändern, camelCase · snake_case, Base64, URL-, HTML- und JSON-Maskierung, Unix-Zeit, MD5- · SHA-Hashes.
- **Makros, Zwischenablage-Verlauf, Snippets** — Tastenfolgen aufzeichnen und wiederholen, früher Kopiertes einfügen und häufig gebrauchte Texte über ein Kürzel eingeben.
- **Markdown-Vorschau** — Zeigt das Ergebnis neben dem Text, während du tippst.
- **Dokumente formatieren, Syntax prüfen** — JSON · XML ordentlich aufbereiten und Syntaxfehler in JSON · XML · PHP · JavaScript · CSS · HTML · Python finden.
- **Codierungen** — 21 Stück, darunter UTF-8, UTF-16, CP949, Shift_JIS, GB18030 und Big5. Du kannst auch alle Dateien eines Ordners auf einmal umwandeln.
- **Holt zurück, was du gerade geschrieben hast** — Geht der PC plötzlich aus, etwa bei einem Stromausfall, ist dein nicht gespeicherter Text beim nächsten Start von EditOne wieder da. Auch die geöffneten Tabs kommen zurück.
- **Dateien auf dem Server bearbeiten** — SSH, SFTP, FTP, FTPS. Vor dem Speichern prüft EditOne, ob jemand anderes die Datei geändert hat, und bei jedem Speichern wird der vorherige Inhalt gesichert.
- **KI-Agenten** — Bitte in ganz normalen Worten um Änderungen, sieh farbig, was geändert wurde, und mach alles in einem Zug rückgängig.
- **9 Designs, 22 Sprachen** — Hell · Dunkel sowie Lavendel · Minze · Sepia · Rosa · Mitternacht · Wald.

## Download / Installation

| Art | Link |
|---|---|
| Installer für Windows | [Herunterladen](https://down.kilho.net/editone?lang=de) |
| Portable Version für Windows (ZIP) | [Herunterladen](https://down.kilho.net/editone?lang=de&nosetup) |
| macOS (dmg) | [Herunterladen](https://down.kilho.net/editone?lang=de&mac) |
| Linux (AppImage, x86_64) | [Herunterladen](https://down.kilho.net/editone?lang=de&linux) |

- **Windows** — Die portable Version entpackst du an einen beliebigen Ort und startest `EditOne.exe`. Einstellungen und Serverliste liegen neben dem Programm und reisen so auf dem USB-Stick mit. Das Rechtsklickmenü und die Dateizuordnungen gehören zur installierten Version.
- **macOS** — Öffne die dmg-Datei und zieh EditOne in den Ordner „Programme“.
- **Linux** — Mach die heruntergeladene AppImage-Datei ausführbar und öffne sie. Zu installieren gibt es nichts.

Die Fenster und Menüs in diesem Dokument stammen aus der Windows-Version.

## Verwendung

In diesem Dokument ist der **Explorer** die Liste der Ordner und Dateien links in EditOne; der von Windows heißt hier „Datei-Explorer von Windows“. Ein **Bereich** ist ein Teil eines geteilten Fensters mit einer eigenen Tab-Leiste.

### Erste Schritte

**1. Datei öffnen, bearbeiten, speichern**

![EditOne, nachdem im Explorer Laufwerk und Ordner gewählt und index.php zum Bearbeiten doppelt angeklickt wurde](images/open-de.webp)

Wähle in der Liste oben im Explorer ein Laufwerk (1 im Bild), klicke auf einen Ordner (2) und dann doppelt auf eine Datei in der Liste darunter (3). Nimm deine Änderungen vor (4) und drücke `Ctrl+S`, um zu speichern. Ein Tab mit nicht gespeicherten Änderungen trägt einen blauen Punkt.

Du kannst eine Datei auch auf das Fenster ziehen oder `Ctrl+O` drücken. Für etwas Neues drückst du `Ctrl+N`. Auf der leeren Oberfläche kannst du kopierten Text einfach einfügen, und er wird zu einem neuen Dokument.

**2. Server hinzufügen**

![Fenster „Server“: auf Hinzufügen klicken, Host und Startordner eintragen, dann auf OK klicken](images/server-de.webp)

Das brauchst du nur, wenn du Dateien auf einem Server bearbeitest. Klicke unter **Datei > Server** auf **Hinzufügen** (1) und trage Protokoll, Host, Benutzer und Authentifizierung ein (2). Gibst du einen Startordner an, wird dieser beim Verbinden zuerst angezeigt (3). Mit **OK** speicherst du (4). Lass das Passwort leer, wenn du beim Verbinden danach gefragt werden möchtest.

**3. Datei auf dem Server öffnen und bearbeiten**

![EditOne mit dem im Explorer gewählten Server web und geöffneter config.php, Servername und Pfad stehen in der Statusleiste](images/remote-de.webp)

Wähle den Server in der Liste oben im Explorer, und EditOne verbindet sich sofort (1). Öffne eine Datei mit einem Doppelklick (2), bearbeite sie (3) und drücke `Ctrl+S`, um sie auf dem Server zu speichern. Die Statusleiste unten zeigt, auf welchem Server die Datei liegt (4).

### Aufbau des Fensters

![EditOne-Fenster mit Nummern: Menü, Explorer, Tabs, Editor, Agent-Symbol, Chat-Tab und Statusleiste](images/screen-de.webp)

| Nr. | Name | Wozu es da ist |
|---|---|---|
| 1 | Menü | Datei · Bearbeiten · Suchen · Ansicht · Dokument · Extras |
| 2 | Ort | Laufwerk, Bibliothek oder Server wählen. Mit dem Mauszeiger darauf und dem Mausrad gehst du sie der Reihe nach durch. Der runde Pfeil daneben aktualisiert die Liste |
| 3 | Ordner | Ein Klick zeigt die Dateien darunter an. Per Rechtsklick gibt es Neue Datei, Neuer Ordner, Umbenennen und In diesem Ordner suchen |
| 4 | Dateiliste | Doppelklick zum Öffnen. Die Liste ganz unten filtert nach Dateityp |
| 5 | Tabs | Ziehen ändert die Reihenfolge, ein Klick mit der mittleren Maustaste schließt. Per Rechtsklick gibt es Andere schließen und mehr |
| 6 | Editor | Zeilennummern und Text. Zeig rechts neben die Zeilennummern, um die Faltmarken zu sehen |
| 7 | Agent-Symbol | Ein Klick öffnet einen Chat-Tab, in dem du mit der KI sprichst |
| 8 | Chat-Tab | Sammelt eure Unterhaltung und die von der KI geänderten Dateien. Geschrieben wird im Feld unten |
| 9 | Statusleiste | Pfad · Zeile und Spalte · Syntax · Codierung · Zeilenenden. Klicke auf Zeile und Spalte, um zu einer Zeile zu springen |

`Ctrl+Shift+E` blendet den Explorer ein und aus. Zieh an seinen Rändern, um Breite und Höhe zu ändern.

**Praktische Tastenkürzel**

| Taste | Aktion | Taste | Aktion |
|---|---|---|---|
| `Ctrl+N` · `Ctrl+O` | Neu · Öffnen | `Ctrl+Shift+O` | Remote schnell öffnen |
| `Ctrl+S` · `Ctrl+Shift+S` | Speichern · Speichern unter | `Ctrl+W` | Schließen |
| `Ctrl+Shift+T` | Geschlossenen Tab wieder öffnen | `Ctrl+Tab` | Nächster Tab |
| `Ctrl+F` · `Ctrl+H` | Suchen · Ersetzen | `Ctrl+Shift+F` | Im Ordner suchen/ersetzen |
| `F3` · `Shift+F3` | Weitersuchen · Rückwärts suchen | `Ctrl+G` | Gehe zu Zeile |
| `Ctrl+D` | Auswahl duplizieren | `Ctrl+Shift+L` | Zeile löschen |
| `Alt+↑` · `Alt+↓` | Zeile verschieben | `Alt+C` | Spaltenauswahlmodus |
| `Ctrl+Shift+D` | Nächstes Vorkommen hinzufügen | `Alt+F3` | Alle Vorkommen auswählen |
| `Ctrl+/` | Kommentar umschalten | `Alt+Shift+F` | Dokument formatieren |
| `Ctrl+Shift+[` · `Ctrl+Shift+]` | Alle zuklappen · Alle aufklappen | `Ctrl+\` | Links/Rechts teilen |
| `Ctrl+Alt+V` | Zwischenablage-Verlauf | `Ctrl+J` | Snippet einfügen |
| `Ctrl+Shift+R` · `Ctrl+Shift+P` | Makro aufzeichnen · Makro ausführen | `Ctrl+Shift+V` | Markdown-Vorschau |
| `F6` | Zum anderen Bereich wechseln | `Ctrl++` · `Ctrl+-` · `Ctrl+0` | Vergrößern · Verkleinern · Zoom zurücksetzen |

### So hilft EditOne, wenn …

**Dasselbe Wort muss an zehn Stellen geändert werden**

![Linker Bereich: price an vier Stellen gleichzeitig ausgewählt. Rechter Bereich: in einem Log ist nur die Spalte mit den Statuscodes als Rechteck ausgewählt](images/cursors-de.webp)

Wähle das Wort aus und drücke `Ctrl+Shift+D`: Jedes Mal kommt ein weiteres Vorkommen dazu. `Alt+F3` wählt alle Vorkommen im Dokument aus. Tippe einfach los, und alle ändern sich zusammen (1). Um Cursor an beliebige Stellen zu setzen, halte `Ctrl` gedrückt und klicke.

**Du brauchst die Spaltenauswahl, die der Windows-Editor nicht hat**
Halte `Alt` gedrückt und zieh, um ein Rechteck auszuwählen (2 im Bild oben). Genau richtig, um aus ausgerichtetem Text eine Spalte zu löschen oder zu kopieren. Mit der Tastatur schaltest du den Spaltenauswahlmodus mit `Alt+C` ein und nimmst dann `Shift` und die Pfeiltasten.

**Die Firma heißt jetzt anders, und Dutzende Dateien müssen mitziehen**

![Fenster „Im Ordner suchen/ersetzen“ mit ausgefülltem Text, Ordner und Dateitypen, und EditOne nach dem Klick auf eine Ergebniszeile](images/find-de.webp)

Drücke `Ctrl+Shift+F` und gib den gesuchten Text und den Ersatz (1) sowie den Ordner (2) ein. Dateitypen schreibst du wie `*.php;*.js`, und die nötigen Optionen schaltest du ein (3). Klicke auf **Suchen** (4), und die Ergebnisse erscheinen unten; ein Klick auf eine Zeile bringt dich an die Stelle (5).

**Alle ersetzen** zeigt zuerst, wie viele Stellen sich ändern, und fragt nach. Dateien, die du in Tabs geöffnet hast, werden nur im Tab geändert, sodass du sie vor dem Speichern in Ruhe durchsehen kannst.

**Du willst nur in den geöffneten Dateien suchen**
Drücke `Ctrl+F` und schalte in der Suchleiste **Alle Tabs** ein. EditOne sucht und ersetzt dann in allen offenen Tabs.

**Der Windows-Editor zeigt Umlaute falsch an**

![Im Menü Dokument unter „Mit Codierung erneut öffnen“ wird UTF-8 gewählt, um Notizen mit kaputten Umlauten wieder lesbar zu machen](images/encoding-de.webp)

Steht in einer txt-Datei „Ã¤“ statt ä oder „Ã¼“ statt ü, ist die Datei selbst meist in Ordnung; sie wird nur mit der falschen Codierung gelesen. Klicke auf **Dokument** (1), dann auf **Mit Codierung erneut öffnen** (2) und wähle UTF-8 (3). Bei älteren deutschen Dateien probierst du `windows-1252`, bei japanischen `Shift_JIS` und bei chinesischen `gb18030` oder `Big5`.

**Du willst als UTF-8 speichern, damit die Umlaute heil bleiben**
Wähle `UTF-8` unter **Dokument > Codierung beim Speichern** und speichere. Im selben Menü stellst du die Zeilenenden zwischen CRLF und LF um.

**Alle Dateien eines Ordners sollen in UTF-8 umgewandelt werden**
Wähle unter **Extras > Codierung im Ordner umwandeln** den Ordner und die Codierung und klicke auf **Vorschau**, um zu sehen, welche Dateien sich ändern. Lass **Originale als .bak behalten** eingeschaltet, klicke auf **Anwenden** und entspann dich.

**Du willst eine große Log-Datei öffnen, mit der sich der Windows-Editor schwertut**
Bei Dateien über 50 MB wählst du zwischen **Anfang lesen** und **Alles lesen**. Der Anfang ist sofort offen, und der Tab ist schreibgeschützt, damit du nichts aus Versehen änderst.

**Du weißt nicht mehr, was du geändert hast**

![Vergleichsansicht: links die config.php in Bearbeitung, rechts die gespeicherte config.php, abweichende Zeilen farbig](images/compare-de.webp)

**Extras > Mit gespeicherter Datei vergleichen** stellt das, was du gerade bearbeitest (1), neben die gespeicherte Datei (2) und färbt die abweichenden Zeilen ein (3). `F8` springt zum nächsten Unterschied, `Shift+F8` zum vorherigen.

**Der Computer ist ausgegangen, bevor du gespeichert hast**
Während du schreibst, wird dein Text im Hintergrund gesichert. Selbst nach einem Stromausfall oder einem erzwungenen Ausschalten steht er beim nächsten Start von EditOne wieder in seinem Tab. Auch die Notiz, der du noch keinen Namen gegeben hattest.

**Du hast den falschen Tab geschlossen**
Drücke `Ctrl+Shift+T`, und die eben geschlossene Datei öffnet sich wieder. Drück weiter, und auch die davor geschlossenen kommen zurück.

**Du brauchst das, was du vor dem letzten Kopieren kopiert hattest**

![Liste des Zwischenablage-Verlaufs am Cursor hinter „Zur Veranstaltung:“, die Adresse in Zeile 1 wird gewählt](images/clip-de.webp)

`Ctrl+Alt+V` listet die zuletzt kopierten Texte auf. Drücke die Nummer oder klicke doppelt (1), um einzufügen. Kopiere erst alles Mögliche von hier und da und füge dann nacheinander nur das ein, was du brauchst.

**Du tippst jedes Mal dieselbe Grußformel unter deine E-Mails**
Trag unter **Extras > Snippets bearbeiten** ein Kürzel und den zugehörigen Text ein. Tippe im Editor das Kürzel und drücke `Tab`, und schon steht der ganze Text da. Fällt dir das Kürzel nicht ein, wählst du mit `Ctrl+J` aus der Liste. Jede Syntax kann eigene Snippets haben.

**Du willst doppelte Zeilen aus einer Liste entfernen**
Wähle **Bearbeiten > Zeilenwerkzeuge > Doppelte Zeilen entfernen**. Ist nichts ausgewählt, gilt es für das ganze Dokument. **Zeilen sortieren** und **Leerzeichen am Zeilenende entfernen** findest du an derselben Stelle.

**Jede Zeile braucht Anführungszeichen und ein Komma**
Wähle die Zeilen aus, öffne **Bearbeiten > Zeilenwerkzeuge > Präfix/Suffix zu Zeilen hinzufügen** und gib ein, was vorn und hinten angefügt werden soll. Aus einer Excel-Spalte wird so in wenigen Sekunden eine Liste.

**Zeilen stehen in der falschen Reihenfolge**
Ausschneiden und Einfügen ist nicht nötig: Halte `Alt` gedrückt und verschiebe die Zeile mit den Pfeiltasten nach oben oder unten. `Ctrl+D` dupliziert sie, `Ctrl+Shift+L` löscht sie.

**Du müsstest dieselben Handgriffe hundertmal wiederholen**
Drücke `Ctrl+Shift+R`, mach es einmal von Hand und drücke noch einmal `Ctrl+Shift+R`: Fertig ist das Makro. `Ctrl+Shift+P` spielt es einmal ab. Oder du gibst unter **Extras > Makro > Makro mehrfach ausführen** 100 ein und holst dir einen Kaffee. Bis du zurück bist, ist alles erledigt.

**JSON klebt in einer einzigen Zeile zusammen**
Drücke `Alt+Shift+F`, und JSON oder XML wird sauber eingerückt dargestellt.

**Ein fehlendes Komma legt alles lahm**
**Extras > Syntax prüfen** nennt dir Zeile und Spalte, in der etwas nicht stimmt. Geprüft werden JSON · XML · PHP · JavaScript · CSS · HTML · Python.

**Du suchst gerade eine Website, um Großschreibung, Base64 oder Unix-Zeit umzuwandeln**
Wähle den Text aus und öffne **Bearbeiten > Konvertieren**. GROSSBUCHSTABEN · kleinbuchstaben · camelCase · snake_case, Base64 · URL · HTML · JSON, Unix-Zeit und Datum, MD5- · SHA-Hashes: alles da. Firmendaten musst du dafür nicht in eine fremde Website einfügen.

**Du möchtest zwei Dateien nebeneinander sehen**
`Ctrl+\` teilt das Fenster in links und rechts. Für oben und unten wählst du **Ansicht > Oben/Unten teilen**. Jeder Bereich hat seine eigene Tab-Leiste, und mit `F6` wechselst du zwischen ihnen. **Tab in anderen Bereich verschieben** schickt die aktuelle Datei hinüber.

**Du liest langen Code, den jemand anderes geschrieben hat**
Klappe mit `Ctrl+Shift+[` alles zu, und nur das Gerüst bleibt stehen. Klicke auf die Marke neben einer Zeilennummer, um nur den Teil aufzuklappen, der dich interessiert. Setz den Cursor auf ein Wort, und dasselbe Wort wird überall hervorgehoben.

**Du willst deine README schon beim Schreiben sehen**
Drücke in einer Markdown-Datei `Ctrl+Shift+V`, und daneben erscheint eine Vorschau, die deinem Tippen folgt.

**Du willst Dateien über das Rechtsklickmenü öffnen (installierte Windows-Version)**
Klicke mit der rechten Maustaste auf eine Datei und wähle **Mit EditOne bearbeiten**, oder auf einen Ordner und wähle **In EditOne öffnen**. Unter Windows 11 steht beides direkt im Hauptmenü. Ein- und ausgeschaltet wird es mit **Kontextmenü verwenden** unter **Einstellungen > Allgemein**.

**txt-Dateien sollen sich per Doppelklick in EditOne öffnen (installierte Windows-Version)**
Hake die Dateiendungen unter **Einstellungen > Zuordnung** an. Gehört eine Endung schon einem anderen Programm, siehst du **Nicht aktiv**. Ein Klick darauf öffnet die Auswahl von Windows, und dort wählst du EditOne.

**Du bist längst zu Hause, und jemand bittet um eine Korrektur auf der Website**
Steht der Server in deiner Liste, startest du EditOne, wählst den Server, öffnest die Datei, korrigierst sie und drückst `Ctrl+S`. Das war's. Kennst du den Pfad, drückst du `Ctrl+Shift+O` und gibst **Server:Pfad** ein, etwa `web:/var/www/index.php`, um sie direkt zu öffnen.

**Jemand aus dem Team bearbeitet dieselbe Datei auf dem Server**

![Meldung, dass die Datei auf dem Server geändert wurde, mit der Wahl zwischen „Mit Server vergleichen“ und „Überschreiben“](images/conflict-de.webp)

Vor dem Speichern prüft EditOne, ob sich die Datei auf dem Server inzwischen geändert hat. Falls ja, siehst du dir mit **Mit Server vergleichen** (1) die Unterschiede an und entscheidest dann, oder du wählst **Überschreiben** (2). So machst du nie unbemerkt die Arbeit anderer zunichte.

**Beim Speichern auf einem Live-Server zittern dir die Hände**
Bei jedem Speichern wird der vorherige Inhalt der Serverdatei auf deinem eigenen Computer gesichert, je Datei die letzten 5 Stände. Bricht die Verbindung ab, stehen deine Änderungen weiterhin im Tab.

**Die Datei gehört dem Konto des Webservers**
Trag in der Serverliste unter **Als anderer Benutzer bearbeiten (sudo)** einen Kontonamen wie `www` ein, und Dateien werden mit den Rechten dieses Kontos geöffnet und gespeichert. Besitzer und Berechtigungen der Datei bleiben, wie sie waren.

**Ein eigenes FTP-Programm zu starten ist dir zu umständlich**
Zieh Dateien oder Ordner aus dem Datei-Explorer von Windows auf einen Serverordner im Explorer von EditOne, um sie hochzuladen; in die andere Richtung lädst du sie herunter. Gibt es einen Namen schon, wirst du gefragt, ob du überschreiben oder überspringen möchtest. Per Rechtsklick auf eine Datei auf dem Server kannst du Dateien und Ordner anlegen, umbenennen oder löschen.

**Du lässt den Code lieber von der KI bearbeiten**

![EditOne mit einem über das Agent-Symbol geöffneten Chat-Tab, der Bitte um einen Kommentar und den grün angezeigten neuen Zeilen](images/ai-de.webp)

1. Klicke unter **Einstellungen > Erweiterungen** neben dem gewünschten KI-Agenten auf **Verwenden**, und er wird installiert.
2. Klicke bei geöffneter Datei oben rechts auf das Agent-Symbol (1 im Bild). Beim ersten Mal meldest du dich mit deinem Konto für diesen Dienst an.
3. Schreib etwas wie „Füge dieser Funktion Kommentare hinzu“ und schick es ab (2). Der Agent kennt die geöffnete Datei und den ausgewählten Text, also reicht „diese Datei“ oder „der ausgewählte Teil“. Mit Dateien vom Server klappt es genauso.
4. Unter der Antwort stehen die geänderten Dateien. Klicke eine an (3), um neue Zeilen in Grün und entfernte in Rot zu sehen (4). Gefällt es dir nicht, klickst du auf **Zurücksetzen** (5).

**Du fragst dich, was die KI gerade treibt**
Die ausgeführten Befehle, ihre Ergebnisse und die Änderungen erscheinen der Reihe nach im Chat. Klicke auf **… n weitere Zeilen**, um lange Inhalte aufzuklappen. Eine Nachricht, die du währenddessen schickst, geht raus, sobald die aktuelle Antwort fertig ist. Dateien oder Bilder hängst du mit **+** an, und über die letzten Chats öffnest du eine frühere Unterhaltung und machst dort weiter.

**Ein weißer Bildschirm blendet dich nachts**
Wähle unter **Einstellungen > Allgemein** das Design Dunkel, Mitternacht oder Wald. Wer die Farbe von Papier mag, nimmt Sepia. Ohne dein Zutun folgt EditOne der hellen oder dunklen Einstellung von Windows.

**Du brauchst es auf Papier (Windows)**
Drucke mit `Ctrl+P`. Auf Wunsch auch nur den ausgewählten Teil.

**Du arbeitest am Mac**
Lies `Ctrl` in den Tastenkürzeln als `⌘` und `Alt` als `⌥`. Speichern ist `⌘S`, und Im Ordner suchen/ersetzen ist `⇧⌘F`.

### Häufige Fragen

#### Ich suche einen kostenlosen Texteditor als Alternative zum Windows-Editor. Reicht EditOne dafür?

Alles, was du im Windows-Editor gemacht hast, geht auch hier. Dazu kommen Tabs, die Wiederherstellung nach plötzlichem Ausschalten, das Bearbeiten vieler Zeilen auf einmal, Suchen und Ersetzen im Ordner und ein dunkler Modus. Auch bei der Arbeit und in der Schule ist EditOne kostenlos.

#### Umlaute in einer txt-Datei werden falsch angezeigt. Was tun?

Öffne die Datei in EditOne und wähle `UTF-8` oder `windows-1252` unter **Dokument > Mit Codierung erneut öffnen**. Sobald alles richtig zu lesen ist, stellst du **Dokument > Codierung beim Speichern** auf `UTF-8` und speicherst. Wichtig ist, nicht zu speichern, solange der Text noch kaputt aussieht.

#### Wie kann ich unter Windows eine sehr große Textdatei oder Log-Datei öffnen?

Zieh sie auf das Fenster. Ist sie größer als 50 MB, entscheidest du, ob du nur schnell den Anfang ansehen oder alles lesen möchtest.

#### Wie geht Suchen und Ersetzen in mehreren Dateien gleichzeitig?

Drücke `Ctrl+Shift+F`, gib den gesuchten Text, den Ersatz und den Ordner ein und klicke auf **Alle ersetzen**. Du siehst, wie viele Stellen sich ändern, und wirst vorher gefragt.

#### Kann ich Dateien per SSH, SFTP oder FTP bearbeiten, ohne sie herunterzuladen?

Ja. Füge den Server unter **Datei > Server** hinzu und wähle ihn im Explorer, um seine Ordner zu sehen. Datei öffnen, bearbeiten, `Ctrl+S` drücken, und sie ist direkt auf dem Server gespeichert.

#### Läuft der Texteditor auch auf Mac und Linux?

Ja. Für macOS gibt es eine dmg-Datei und für Linux ein AppImage. Das Bearbeiten von Dateien auf dem Server und die KI-Agenten sind dort ebenfalls dabei.

#### Kann ich EditOne ohne Installation nutzen?

Die portable Windows-Version startet direkt aus dem entpackten Ordner, und die Linux-Version ist eine einzige Datei, die du startest.

## Einstellungen

![Einstellungsfenster mit den Kategorien Allgemein, Erweiterungen, Zuordnung und Info sowie den Optionen für Design, Sprache und Schriftart](images/prefs-de.webp)

Die Einstellungen änderst du unter **Extras > Einstellungen**; Änderungen gelten sofort. **Zurücksetzen** stellt die Standardwerte wieder her.

| Nr. | Kategorie | Eintrag | Standard |
|---|---|---|---|
| 1 | Allgemein | Design (System · Hell · Dunkel · Lavendel · Minze · Sepia · Rosa · Mitternacht · Wald) | System |
| 1 | Allgemein | Sprache (System + 22 Sprachen) | System |
| 1 | Allgemein | Schriftart · Schriftgröße | Consolas · 10 |
| 1 | Allgemein | Tabulatorbreite · Tabulatorzeichen einfügen | 4 · Ein |
| 1 | Allgemein | Automatisch einrücken | Ein |
| 1 | Allgemein | Letzte Sitzung beim Start fortsetzen | Ein |
| 1 | Allgemein | Kontextmenü verwenden (installierte Windows-Version) | Nach der Installation ein |
| 2 | Erweiterungen | KI-Agenten verwenden · entfernen | Keine |
| 3 | Zuordnung | Dateiendungen, die sich per Doppelklick in EditOne öffnen (installierte Windows-Version) | Keine |
| 4 | Info | Version, Open-Source-Lizenzen | |

Zeilennummern · Leerzeichen anzeigen · Zeilenumbruch · Einzugslinien · Gleiches Wort hervorheben · Code-Faltung schaltest du im Menü **Ansicht** ein und aus. Fenstergröße, Breite des Explorers und geteilte Ansicht sind beim nächsten Start von EditOne wieder da.

## Voraussetzungen

- Windows 10 oder Windows 11, **64 Bit**
- macOS 12 oder neuer (Apple Chip · Intel)
- Linux **64 Bit** (x86_64) — ab Ubuntu 22.04 · Debian 12
- Es müssen keine Laufzeitumgebung und keine weiteren Komponenten installiert werden.
- KI-Agenten werden bei der ersten Verwendung heruntergeladen und brauchen eine Internetverbindung und ein Konto beim jeweiligen Dienst.

## Updates

EditOne aktualisiert sich **nicht** selbst. Beim Start wird nach einer neuen Version gesucht und nur darauf hingewiesen; neue Versionen werden nach internen Tests manuell veröffentlicht und auf der [EditOne-Seite](https://kilho.net/editone) angekündigt. Siehe den [Hinweis zur Update-Richtlinie](https://en.kilho.net/archives/notice/2940).

## Lizenz

EditOne ist **Freeware**. Du kannst es im Büro, zu Hause, in Behörden und in Schulen kostenlos und ohne Einschränkung nutzen und in unveränderter Form frei weitergeben. Die Lizenzen der verwendeten Open-Source-Komponenten stehen unter **Einstellungen > Info**.

## Links

- Website: <https://kilho.net/editone>
- Infoseite: <https://editone.kilho.net>
- Forum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
