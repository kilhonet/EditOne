# EditOne

**A free text editor for Windows, macOS and Linux that opens as lightly as Notepad and edits files right on your server.**

> This document is a translation. If anything differs, the [Korean version](README.ko.md) is authoritative.

<!-- languages -->
<p>
<picture><img src="assets/languages/en-active.svg" width="66" height="20" alt="English"></picture>
<a href="README.ko.md"><img src="assets/languages/ko.svg" width="66" height="20" alt="한국어"></a>
<a href="README.zh-CN.md"><img src="assets/languages/zh-CN.svg" width="66" height="20" alt="简体中文"></a>
<a href="README.zh-TW.md"><img src="assets/languages/zh-TW.svg" width="66" height="20" alt="繁體中文"></a>
<a href="README.ja.md"><img src="assets/languages/ja.svg" width="66" height="20" alt="日本語"></a>
<a href="README.de.md"><img src="assets/languages/de.svg" width="66" height="20" alt="Deutsch"></a>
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
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/editone?lang=en)

![EditOne with folders and files on the left, the editor in the middle and an AI chat tab on the right](images/editone-en.png)

## Overview

Notepad is light, but it falls short as soon as the job grows a little. A development environment is too heavy to start just to change one line. EditOne is a **free text editor** that fills the gap: it opens quickly and keeps your notes, config files, source code and logs in tabs, all in one window.

Edit many lines at once, find and replace in multiple files, and rescue garbled text. Use it as a **Notepad alternative**, as a **code editor** with syntax highlighting, or as a viewer for log files that run to tens of megabytes.

Files on a server work the same way. Connect over SSH, SFTP, FTP or FTPS, open a file, press `Ctrl+S`, and it is saved straight to the server. No more download, edit, upload. When you don't feel like editing by hand, tell an AI agent what you want, and revert it if you don't like the result.

## Features

- **Syntax highlighting** — C/C++, C#, Java, JavaScript, TypeScript, Go, Rust, Python, PHP, HTML, XML, CSS, JSON, SQL, Shell, Batch, PowerShell, Markdown, INI, TOML, YAML, Makefile, Diff, Lua, Perl, Ruby, Pascal, Visual Basic. Chosen automatically from the file extension.
- **Edit many lines at once** — Type in several places with multiple cursors, or select a rectangle to pick out a single column.
- **Find and replace in a folder** — Search and replace text across many files in one go. Choose regular expressions, file types, subfolders and whether to follow `.gitignore`.
- **Split view** — Split left/right or top/bottom to see two files together.
- **Compare** — Put what you are editing next to the saved file, with the differences marked.
- **Editing aids** — Code folding, indent guides, same-word highlighting, auto indent, comment toggling.
- **Line tools and conversions** — Sort lines, remove duplicate lines, change case, camelCase · snake_case, Base64, URL, HTML and JSON escaping, Unix time, MD5 · SHA hashes.
- **Macros, clipboard history, snippets** — Record keystrokes and replay them, paste something you copied earlier, and type an abbreviation to insert text you use often.
- **Markdown preview** — Shows the result beside the text as you type.
- **Format documents, check syntax** — Tidy up JSON · XML, and find syntax errors in JSON · XML · PHP · JavaScript · CSS · HTML · Python.
- **Encodings** — 21 of them, including UTF-8, UTF-16, CP949, Shift_JIS, GB18030 and Big5. You can also convert every file in a folder at once.
- **Recovers what you were writing** — If the PC goes down suddenly, as in a power cut, your unsaved text is back the next time you start EditOne. The tabs you had open are reopened too.
- **Edit files on a server** — SSH, SFTP, FTP, FTPS. Before saving, EditOne checks whether someone else changed the file, and each save backs up the previous content.
- **AI agents** — Ask for changes in plain words, see what was changed in color, and revert it in one go.
- **9 themes, 22 languages** — Light · Dark plus Lavender · Mint · Sepia · Pink · Midnight · Forest.

## Download / Installation

| Type | Link |
|---|---|
| Windows installer | [Download](https://down.kilho.net/editone?lang=en) |
| Windows portable (ZIP) | [Download](https://down.kilho.net/editone?lang=en&nosetup) |
| macOS (dmg) | [Download](https://down.kilho.net/editone?lang=en&mac) |
| Linux (AppImage, x86_64) | [Download](https://down.kilho.net/editone?lang=en&linux) |

- **Windows** — For the portable version, unzip it anywhere and run `EditOne.exe`. Settings and the server list are stored next to the program, so they come along on a USB drive. The right-click menu and file associations are part of the installed version.
- **macOS** — Open the dmg and drag EditOne to the Applications folder.
- **Linux** — Make the downloaded AppImage executable, then open it. There is nothing to install.

The screens and menus in this document are from the Windows version.

## Usage

In this document, **Explorer** is the list of folders and files on the left side of EditOne; the one that comes with Windows is called "Windows File Explorer". A **pane** is one part of a split window, with its own row of tabs.

### Getting started

**1. Open a file, edit it, save it**

![EditOne after picking a drive and folder in Explorer and double-clicking index.php to edit it](images/open-en.webp)

Pick a drive in the list at the top of Explorer (1 in the picture), click a folder (2), then double-click a file in the list below (3). Make your changes (4) and press `Ctrl+S` to save. A tab with unsaved changes has a blue dot.

You can also drop a file onto the window or press `Ctrl+O`. To start something new, press `Ctrl+N`. On the empty screen you can simply paste copied text, and it becomes a new document.

**2. Add a server**

![Servers window: clicking Add, filling in the host and start folder, then clicking OK](images/server-en.webp)

You only need this if you edit files on a server. In **File > Servers**, click **Add** (1) and fill in the protocol, host, user and authentication (2). If you enter a start folder, that folder is shown first when you connect (3). Click **OK** to save (4). Leave the password empty to be asked when connecting.

**3. Open and edit a file on the server**

![EditOne with the web server picked in Explorer and config.php open, the server name and path shown in the status bar](images/remote-en.webp)

Pick the server in the list at the top of Explorer and EditOne connects right away (1). Double-click a file to open it (2), edit it (3), and press `Ctrl+S` to save it to the server. The status bar at the bottom shows which server the file is on (4).

### The window

![Numbered EditOne window: menu, Explorer, tabs, editor, agent icon, chat tab and status bar](images/screen-en.webp)

| No. | Name | What it does |
|---|---|---|
| 1 | Menu | File · Edit · Search · View · Document · Tools |
| 2 | Location | Pick a drive, library or server. Hover over it and turn the mouse wheel to step through them. The round arrow next to it refreshes the list |
| 3 | Folders | Click one to list its files below. Right-click for New File, New Folder, Rename and Find in This Folder |
| 4 | File list | Double-click to open. The list at the very bottom filters by file type |
| 5 | Tabs | Drag to reorder, middle-click to close. Right-click for Close Others and more |
| 6 | Editor | Line numbers and text. Hover to the right of the line numbers to see the fold markers |
| 7 | Agent icon | Click to open a chat tab where you talk to the AI |
| 8 | Chat tab | Collects your conversation and the files the AI changed. Type in the box at the bottom |
| 9 | Status bar | Path · line and column · syntax · encoding · line endings. Click the line and column to go to a line |

`Ctrl+Shift+E` shows and hides Explorer. Drag its borders to change the width and height.

**Handy keyboard shortcuts**

| Key | Action | Key | Action |
|---|---|---|---|
| `Ctrl+N` · `Ctrl+O` | New · Open | `Ctrl+Shift+O` | Quick Open Remote |
| `Ctrl+S` · `Ctrl+Shift+S` | Save · Save As | `Ctrl+W` | Close |
| `Ctrl+Shift+T` | Reopen Closed Tab | `Ctrl+Tab` | Next tab |
| `Ctrl+F` · `Ctrl+H` | Find · Replace | `Ctrl+Shift+F` | Find/Replace in Folder |
| `F3` · `Shift+F3` | Find Next · Find Previous | `Ctrl+G` | Go to Line |
| `Ctrl+D` | Duplicate Selection | `Ctrl+Shift+L` | Delete Line |
| `Alt+Up` · `Alt+Down` | Move line | `Alt+C` | Column Selection Mode |
| `Ctrl+Shift+D` | Add Next Occurrence | `Alt+F3` | Select All Occurrences |
| `Ctrl+/` | Toggle Comment | `Alt+Shift+F` | Format Document |
| `Ctrl+Shift+[` · `Ctrl+Shift+]` | Fold All · Unfold All | `Ctrl+\` | Split Left/Right |
| `Ctrl+Alt+V` | Clipboard history | `Ctrl+J` | Insert Snippet |
| `Ctrl+Shift+R` · `Ctrl+Shift+P` | Record Macro · Run Macro | `Ctrl+Shift+V` | Markdown Preview |
| `F6` | Go to Other Pane | `Ctrl++` · `Ctrl+-` · `Ctrl+0` | Zoom In · Zoom Out · Reset Zoom |

### Tips

**When the same word needs changing in ten places**

![Left pane: price selected in four places at once. Right pane: only the status code column of a log selected as a rectangle](images/cursors-en.webp)

Select the word and press `Ctrl+Shift+D` to add one more occurrence each time. `Alt+F3` selects every occurrence in the document. Just start typing and they all change together (1). To put cursors in unrelated spots, hold `Ctrl` and click.

**When you need the column selection Notepad doesn't have**
Hold `Alt` and drag to select a rectangle (2 in the picture above). It is made for deleting or copying one column out of aligned text. From the keyboard, turn on Column Selection Mode with `Alt+C`, then use `Shift` and the arrow keys.

**When the company name changes and dozens of files have to follow**

![Find/Replace in Folder window with the text, folder and file types filled in, and EditOne after clicking a result line](images/find-en.webp)

Press `Ctrl+Shift+F` and enter the text to find and its replacement (1) and the folder (2). Write file types like `*.php;*.js`, and turn on the options you need (3). Click **Find** (4) and the results appear below; click a line to jump to that spot (5).

**Replace All** first shows how many places will change and asks. Files you have open in tabs are changed only inside the tab, so you can look them over before saving.

**When you only want to search the files you have open**
Press `Ctrl+F` and turn on **All tabs** in the find bar. EditOne finds and replaces across every open tab.

**When Notepad shows garbled text**

![Choosing UTF-8 under Reopen with Encoding in the Document menu to read garbled notes again](images/encoding-en.webp)

If a txt file is full of characters like “Ã©”, the file itself is usually fine; it is just being read with the wrong encoding. Click **Document** (1), then **Reopen with Encoding** (2), and pick UTF-8 (3). For older Western European files try `windows-1252`, for Japanese `Shift_JIS`, and for Chinese `gb18030` or `Big5`.

**When you want to save as UTF-8 so it never garbles again**
Choose `UTF-8` in **Document > Save Encoding** and save. The same menu switches line endings between CRLF and LF.

**When you need to convert every file in a folder to UTF-8**
In **Tools > Convert Encoding in Folder**, choose the folder and the encoding, then click **Preview** to see which files will change. Leave **Keep originals as .bak** on, click **Apply**, and relax.

**When you open a large log file that Notepad struggles with**
For files over 50 MB you choose between **Read the beginning** and **Read all**. Reading the beginning opens at once, and the tab is read-only so you can't change it by accident.

**When you can't remember what you changed**

![Compare view: config.php being edited on the left, the saved config.php on the right, differing lines colored](images/compare-en.webp)

**Tools > Compare with Saved File** puts what you are editing (1) next to the saved file (2) and colors the lines that differ (3). `F8` goes to the next difference and `Shift+F8` to the previous one.

**When the computer died before you saved**
While you write, your text is kept safe in the background. Even after a power cut or a forced shutdown, it is back in its tab the next time you start EditOne. That includes the note you never got around to naming.

**When you closed the wrong tab**
Press `Ctrl+Shift+T` and the file you just closed opens again. Keep pressing to bring back the ones closed before it.

**When you need what you copied before the last thing you copied**

![Clipboard history list open at the cursor after "Event page:", with the address in line 1 being picked](images/clip-en.webp)

`Ctrl+Alt+V` lists the text you copied recently. Press its number or double-click it (1) to paste. Copy several things from here and there first, then paste just the ones you need, one after another.

**When you type the same email sign-off every single time**
Write an abbreviation and the text it stands for in **Tools > Edit Snippets**. In the editor, type the abbreviation and press `Tab`, and it turns into the full text. If you forget the abbreviation, pick from the list with `Ctrl+J`. Each syntax can have its own snippets.

**When a list has duplicate lines to remove**
Choose **Edit > Line Tools > Remove Duplicate Lines**. With nothing selected, it applies to the whole document. **Sort Lines** and **Trim Trailing Whitespace** are in the same place.

**When every line needs quotes and a comma**
Select the lines, open **Edit > Line Tools > Add Prefix/Suffix to Lines**, and enter the text to add at the start and at the end. Turning a column copied from Excel into a list takes a few seconds.

**When lines are in the wrong order**
No need to cut and paste: hold `Alt` and press the up or down arrow to move the line. `Ctrl+D` duplicates it, `Ctrl+Shift+L` deletes it.

**When you have to repeat the same steps a hundred times**
Press `Ctrl+Shift+R`, do it once by hand, and press `Ctrl+Shift+R` again: it is now a macro. `Ctrl+Shift+P` replays it once. Or enter 100 in **Tools > Macro > Run Macro Multiple Times** and go get a coffee. It will be done before you are back.

**When JSON is squashed into a single line**
Press `Alt+Shift+F` and JSON or XML is laid out with proper indentation.

**When one missing comma breaks everything**
**Tools > Check Syntax** tells you the line and column where something is wrong. It checks JSON · XML · PHP · JavaScript · CSS · HTML · Python.

**When you are about to search for a website to convert case, Base64 or Unix time**
Select the text and open **Edit > Convert**. UPPERCASE · lowercase · camelCase · snake_case, Base64 · URL · HTML · JSON, Unix time and dates, MD5 · SHA hashes: they are all there. No need to paste company data into a website you don't know.

**When you want two files side by side**
`Ctrl+\` splits the window left and right. For top and bottom, choose **View > Split Top/Bottom**. Each pane has its own row of tabs, and `F6` moves between them. **Move Tab to Other Pane** sends the current file across.

**When you are reading long code someone else wrote**
Fold everything with `Ctrl+Shift+[` and only the outline remains. Click the marker next to a line number to unfold just the part you care about. Put the cursor on a word and the same word is highlighted everywhere.

**When you want to see your README while writing it**
Press `Ctrl+Shift+V` in a Markdown file for a preview beside it that follows your typing.

**When you want to open files from the right-click menu (Windows installed version)**
Right-click a file for **Edit with EditOne**, or a folder for **Open in EditOne**. On Windows 11 they are right in the main menu. Turn them on or off with **Use context menu** in **Settings > General**.

**When txt files should open in EditOne on double-click (Windows installed version)**
Check the extensions in **Settings > Associations**. If another program already owns an extension, you will see **Not applied**. Click it to open the Windows picker, and choose EditOne there.

**When you are already home and someone asks for a fix on the website**
If the server is on your list, start EditOne, pick the server, open the file, fix it and press `Ctrl+S`. That's all. If you know the path, press `Ctrl+Shift+O` and enter **server:path**, like `web:/var/www/index.php`, to open it directly.

**When a colleague is editing the same file on the server**

![Message that the file was changed on the server, with the choice of Compare with Server or Overwrite](images/conflict-en.webp)

Before saving, EditOne checks whether the file on the server has changed in the meantime. If it has, look at the differences with **Compare with Server** (1) and decide, or choose **Overwrite** (2). You never wipe out a colleague's work without knowing.

**When saving to a live server makes your hands shake**
Each save backs up the previous content of the server file on your own computer, the last 5 for each file. If the connection drops, your changes are still there in the tab.

**When the file belongs to the web server account**
Enter an account name such as `www` in **Edit as another user (sudo)** in the server list, and files are opened and saved with that account's rights. The owner and permissions of the file stay as they were.

**When starting a separate FTP program is too much trouble**
Drag files or folders from Windows File Explorer onto a server folder in EditOne's Explorer to upload them; drag the other way to download. If a name already exists, you are asked whether to overwrite or skip it. Right-click a file on the server to create a file or folder, rename it or delete it.

**When you would rather have AI edit the code**

![EditOne with a chat tab opened from the agent icon, a request for a comment, and the added lines shown in green](images/ai-en.webp)

1. In **Settings > Extensions**, click **Use** next to the AI agent you want, and it is installed.
2. With a file open, click the agent icon at the top right (1 in the picture). The first time, sign in with your account for that service.
3. Type something like "add comments to this function" and send it (2). The agent knows the file you have open and the text you selected, so "this file" or "the selected part" is enough. Files opened from a server work just the same.
4. The changed files are listed below the answer. Click one (3) to see added lines in green and removed lines in red (4). If you don't like it, click **Revert** (5).

**When you wonder what the AI is up to**
The commands it runs, their results and its edits appear in the chat in order. Click **… n more lines** to unfold long content. A message you send while it is working goes out once the current answer is finished. Attach files or images with **+**, and open an earlier conversation from the recent chats to carry on with it.

**When a white screen hurts your eyes at night**
Pick Dark, Midnight or Forest as the theme in **Settings > General**. If you like the color of paper, there is Sepia. Left alone, EditOne follows the light or dark setting of Windows.

**When you need it on paper (Windows)**
Print with `Ctrl+P`. You can print just the selected part, too.

**When you use a Mac**
Read `Ctrl` in the shortcuts as `⌘` and `Alt` as `⌥`. Save is `⌘S`, and Find/Replace in Folder is `⇧⌘F`.

### Frequently asked questions

#### I'm looking for a free Notepad alternative. Is EditOne enough?

Everything you did in Notepad works. On top of that you get tabs, recovery after a sudden shutdown, editing many lines at once, find and replace in a folder, and dark mode. It is free at work and at school, too.

#### How do I fix garbled text in a txt file?

Open the file in EditOne and choose `UTF-8` or `windows-1252` in **Document > Reopen with Encoding**. Once it reads correctly, set **Document > Save Encoding** to `UTF-8` and save. The important thing is not to save while it still looks garbled.

#### How do I open a very large text or log file on Windows?

Drop it onto the window. If it is over 50 MB, you choose whether to take a quick look at the beginning or read all of it.

#### How do I find and replace text in multiple files at once?

Press `Ctrl+Shift+F`, enter the text to find, the replacement and the folder, then click **Replace All**. You see how many places will change and are asked first.

#### Can I edit files over SSH, SFTP or FTP without downloading them?

Yes. Add the server in **File > Servers** and pick it in Explorer to see its folders. Open a file, edit it, press `Ctrl+S`, and it is saved straight to the server.

#### Does it work on Mac and Linux?

Yes. There is a dmg for macOS and an AppImage for Linux. Editing files on a server and AI agents are included there as well.

#### Can I use it without installing?

The Windows portable version runs straight from the unzipped folder, and the Linux version is a single file you run.

## Configuration

![Settings window with the General, Extensions, Associations and About categories and the theme, language and font options](images/prefs-en.webp)

Change settings in **Tools > Settings**; changes apply right away. **Reset** restores the defaults.

| No. | Category | Item | Default |
|---|---|---|---|
| 1 | General | Theme (System · Light · Dark · Lavender · Mint · Sepia · Pink · Midnight · Forest) | System |
| 1 | General | Language (System + 22 languages) | System |
| 1 | General | Font · Font size | Consolas · 10 |
| 1 | General | Tab width · Insert tab characters | 4 · On |
| 1 | General | Auto indent | On |
| 1 | General | Continue previous session at startup | On |
| 1 | General | Use context menu (Windows installed version) | On after installation |
| 2 | Extensions | Use · remove AI agents | None |
| 3 | Associations | Extensions that open in EditOne on double-click (Windows installed version) | None |
| 4 | About | Version, open-source licenses | |

Line Numbers · Show Whitespace · Word Wrap · Indent Guides · Highlight Same Word · Code Folding are turned on and off in the **View** menu. The window size, the width of Explorer and the split view come back the next time you start EditOne.

## Requirements

- Windows 10 or Windows 11, **64-bit**
- macOS 12 or later (Apple silicon · Intel)
- Linux **64-bit** (x86_64) — Ubuntu 22.04 · Debian 12 or later
- No extra runtime or components to install.
- AI agents are downloaded the first time you use them and need an internet connection and an account with that service.

## Updates

EditOne does **not** update itself. It checks for a new version at startup and only lets you know; new versions are published manually after internal verification and announced on the [EditOne page](https://kilho.net/editone). See the [update policy notice](https://en.kilho.net/archives/notice/2940).

## License

EditOne is **Freeware**. Use it at work, at home, in government offices and in schools, free of charge and without restrictions, and redistribute it freely in unmodified form. The licenses of the open-source components it uses are shown in **Settings > About**.

## Links

- Website: <https://kilho.net/editone>
- Introduction: <https://editone.kilho.net>
- Forum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
