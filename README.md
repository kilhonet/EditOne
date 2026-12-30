# EditOne

**A light and fast free text editor for Windows, macOS and Linux, with remote server file editing and AI support.**

English · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md)

> This document is a translation. If anything differs, the [Korean version](README.ko.md) is authoritative.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64%20%7C%20macOS%2012%2B%20%7C%20Linux%20x64-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/editone?lang=en)

![EditOne screen](images/editone-en.png)

## Overview

EditOne is a text editor that starts quickly and stays light. Keep source code, config files, logs and notes open in tabs, and use editing features such as syntax highlighting, code folding, multiple cursors, column selection, split view and comparison, together with tools such as find in folder, macros, snippets and encoding conversion — all in one window.

Browse folders on your PC in the left pane and open files from there, or open them straight from the Explorer context menu or file associations.

On top of that, EditOne opens files on SSH, SFTP, FTP and FTPS servers just like files on your PC and saves them straight back with Ctrl+S, and you can chat with an AI agent and let it edit your files.

## Features

- **Syntax highlighting** — C/C++, C#, Java, JavaScript, TypeScript, Go, Rust, Python, PHP, HTML, XML, CSS, JSON, SQL, Shell, Batch, PowerShell, Markdown, INI, TOML, YAML, Makefile, Diff, Lua, Perl, Ruby, Pascal, Visual Basic. Chosen automatically from the file extension.
- **Editing aids** — code folding, indent guides, same-word highlighting, auto indent, comment toggling.
- **Multiple cursors and column selection** — Ctrl+click to type in several places at once, Alt+drag to select a rectangle.
- **Split view** — split left/right or top/bottom to see two files together.
- **Compare** — compare what you are editing side by side with the saved file.
- **Find/replace in folder** — regular expressions, file types, subfolders, follow `.gitignore`.
- **Line tools · Convert** — sorting, removing duplicate lines, case, camelCase · snake_case, Base64, URL, HTML and JSON escaping, Unix time, MD5 · SHA hashes.
- **Macros · Clipboard history · Snippets** — record keystrokes and replay them, paste something you copied earlier, insert text you use often with a short abbreviation.
- **Markdown preview · Format document · Check syntax** — formats JSON · XML, checks syntax of JSON · XML · PHP · JavaScript · CSS · HTML · Python.
- **Encodings** — 21 encodings including UTF-8, UTF-16, CP949, Shift_JIS, GB18030 and Big5, plus batch conversion of the files in a folder.
- **Unsaved work restored** — tabs you closed EditOne with, unsaved, come back as they were the next time you start it.
- **Remote server editing** — open and save files directly on SSH, SFTP, FTP and FTPS servers. EditOne checks whether the file changed on the server before saving, and backs up the previous content each time you save.
- **AI agents** — ask an agent to edit files through chat, follow its work, see what it changed, and revert it all at once.
- **9 themes, 22 languages** — Light · Dark plus Lavender · Mint · Sepia · Pink · Midnight · Forest.

## Download / Installation

| Type | Link |
|---|---|
| Windows installer | [Download](https://down.kilho.net/editone?lang=en) |
| Windows portable (ZIP) | [Download](https://down.kilho.net/editone?lang=en&nosetup) |
| macOS (dmg) | [Download](https://down.kilho.net/editone?lang=en&mac) |
| Linux (AppImage, x86_64) | [Download](https://down.kilho.net/editone?lang=en&linux) |

For the portable version, unzip it anywhere and run `EditOne.exe`. Settings and the server list are stored next to the program, so they travel with it on a USB drive. The Explorer context menu and file associations come with the installed version.

For macOS, open the dmg and drag EditOne to the Applications folder. The screens and menus in this document are based on the Windows version.

On Linux, make the downloaded AppImage executable and open it. There is nothing to install.

## Usage

### Getting started

1. Start EditOne.
2. Drag a file into the window, use **File > Open** (Ctrl+O), or double-click a file in a folder in the left pane. To start something new, press Ctrl+N, or paste copied text straight onto the empty screen.
3. Edit, then **Save** (Ctrl+S).

### The window

| Area | What it does |
|---|---|
| **Menu** | File · Edit · Search · View · Document · Tools, inside the title bar |
| **Left pane** | Pick a drive, folder or server in the top combo box, then open files from the folder tree and file list. The bottom combo box filters by file type |
| **Tabs** | One per open file. Drag to reorder, middle-click to close, right-click for Close Others and more |
| **Editor** | Line numbers · folding margin · text |
| **AI** | Click an agent icon at the top right to open a chat tab |
| **Status bar** | Path · line and column · syntax · encoding · line endings. Click the line/column to go to a line |

Turn the left pane on and off with **View > Explorer** (Ctrl+Shift+E), and drag its edges to change its width and the tree height. Hover over the top combo box and turn the mouse wheel to step through drives, folders and servers.

### Tips

**Edit straight from Explorer**
With the installed version, right-click a file for **Edit with EditOne**, or a folder for **Open in EditOne**. Opening a folder shows it in the left pane. If the items are missing, turn on **Use context menu** in **Settings > General**. On Windows 11 they appear in the main menu.

**Open text files in EditOne with a double-click**
Check the extensions in **Settings > Associations** (txt · log · md · ini · json · xml · yaml · html · css · php · py · c · cpp · java · go · rs · sh and more). If another program already owns an extension, **Not applied** appears; click it to open the Windows default-app picker and switch to EditOne.

**Change many places at once**
- **Ctrl+click** to place several cursors; what you type goes into every one of them.
- Select a word and press **Ctrl+Shift+D** to add the next occurrence each time; **Alt+F3** selects every occurrence in the document.
- **Alt+drag**, or turn on **Edit > Column Selection Mode** (Alt+C) and drag, to select a rectangle — handy for deleting or copying one column of aligned text.

**Move, duplicate and tidy lines**
**Alt+Up/Down arrow** moves lines, **Ctrl+D** duplicates, **Ctrl+Shift+L** deletes the line. **Edit > Line Tools** has Sort Lines · Sort Lines Descending · Remove Duplicate Lines · Trim Trailing Whitespace · Add Prefix/Suffix to Lines — useful for wrapping every line in quotes or adding commas to build a list.

**Convert text · encode · hash**
Select text and choose from **Edit > Convert**: UPPERCASE (Ctrl+Shift+U) · lowercase (Ctrl+U) · camelCase · snake_case · kebab-case, Base64 · URL · HTML · Unicode · JSON escape and unescape, Unix time and date conversion, MD5 · SHA-1 · SHA-256 · SHA-512 hashes.

**Find and replace across a whole project**
In **Search > Find/Replace in Folder** (Ctrl+Shift+F), enter the text, folder and file types (like `*.php;*.js`). You can choose Match case · Whole word · Regular expression · Include subfolders · Follow .gitignore. Click a result line to jump there. **Replace All** shows how many places will change and asks first. Files open in tabs are changed inside the tab and not saved, so you can check before saving. You can also right-click a folder in the left pane > **Find in This Folder**.

**Search all open tabs**
Turn on **All tabs** in the find bar (Ctrl+F) to find and replace across every open tab.

**Two files side by side**
**View > Split Left/Right** (Ctrl+\\) or **Split Top/Bottom**. Each pane has its own tab row; **F6** goes to the other pane, and **Move Tab to Other Pane** sends the current tab across.

**See what you changed**
**Tools > Compare with Saved File** shows the current text and the saved file side by side with the differing lines marked. **F8 / Shift+F8** moves to the next / previous difference.

**Fold long code**
Hover over the folding margin to the right of the line numbers to see the fold markers. Click one to fold that block; **Ctrl+Shift+[** folds all, **Ctrl+Shift+]** unfolds all. **Ctrl+/** toggles comments on the selected lines.

**Repeat the same job many times**
Click **Tools > Macro > Record Macro** (Ctrl+Shift+R), do the job once with the keyboard, then click it again to stop. **Run Macro** (Ctrl+Shift+P) replays it, and **Run Macro Multiple Times** runs it a set number of times.

**Paste something you copied earlier**
**Edit > Paste from Clipboard History** (Ctrl+Alt+V) lists what you copied recently. Pick one with its number or a click.

**Type frequent text quickly (snippets)**
In **Tools > Edit Snippets**, write an abbreviation and the text it stands for. In the editor, type the abbreviation and press **Tab**, or pick from the list with **Ctrl+J**. Snippets can differ by syntax.

**Write a README while watching the result**
In a Markdown file, turn on **View > Markdown Preview** (Ctrl+Shift+V) to see a preview beside it that follows your typing.

**Make one-line JSON readable**
**Tools > Format Document** (Alt+Shift+F) indents and tidies JSON · XML. **Tools > Check Syntax** finds syntax errors in JSON · XML · PHP · JavaScript · CSS · HTML · Python and shows the line and column.

**When text looks garbled**
**Document > Reopen with Encoding** reads the file again as CP949 · Shift_JIS · GB18030 · Big5 · Windows-1252 and more. Change the encoding and line endings (CRLF · LF) used for saving in **Document > Save Encoding** and **Line Endings**. The status bar shows the current values.

**Convert the encoding of a whole folder**
In **Tools > Convert Encoding in Folder**, choose the folder, file types, target encoding and line endings, then click **Preview** to see which files will change and which already match. Leave **Keep originals as .bak** on and click **Apply** to be safe.

**Closed a tab by mistake**
**File > Reopen Closed Tab** (Ctrl+Shift+T). Tabs you left unsaved when you closed EditOne come back with their content the next time you start it. To start without the previous tabs, turn off **Continue previous session at startup** in **Settings > General**.

**Open a very large log file**
For files over 50 MB you can choose **Read the beginning** or **Read all**. Reading the beginning opens quickly, in a read-only tab.

**Open another window**
Run EditOne again without a file to get a new window. Files opened from Explorer go into a tab of the window that is already open.

**Edit files on a server directly**
1. In **File > Servers**, click **Add** and enter the name, **Protocol** (SSH · SFTP · FTP · FTPS), **Host**, **Port**, **User**, **Authentication** (Password · Private key · Keyboard-interactive) and **Start folder**, then click **OK**. If you leave the name empty, the host becomes the name; leave the password empty to be asked when connecting. Many servers can be sorted into groups.
2. Pick that server in the combo box at the top of the left pane; EditOne connects and shows its folder tree.
3. Double-click a file to open it, edit, and press **Ctrl+S** to save it straight to the server. No separate download or upload.

If you know the path, use **File > Quick Open Remote** (Ctrl+Shift+O) and enter `server:path` (e.g. `web:/var/www/index.php`).

**When someone else changed the same file on the server**
Before saving, EditOne checks whether the file changed on the server since you opened it. If it did, you choose **Overwrite** or **Compare with Server**, so you never overwrite someone's changes without knowing. If the server file changed while you were in another window, a notice bar offers **Reload** when you come back.

**Save server files with peace of mind**
Each time you save, the previous content on the server is backed up on your PC (the last 5 per file). If the connection drops, your changes stay in the tab, and unsaved content comes back even after you restart EditOne.

**Edit files owned by a web server account**
Enter an account name (e.g. `www`) in **Edit as another user (sudo)** in the server list to open and save with that account's rights. The file's owner and permissions are kept as they were.

**Move files between the server and your PC**
Drag server folders or files from the left pane to Windows Explorer to download them, and drop files or folders from Explorer onto a server folder to upload them. If a name already exists you are asked **Overwrite** or **Skip**. Right-click a server file for New File · New Folder · Rename · Delete.

**Let AI edit your files**
1. In **Settings > Extensions**, click **Use** next to the AI agent you want; it is installed.
2. With a file open, click the agent icon at the top right to open a chat tab. The first time, sign in with that service's account.
3. Say something like "add comments to this function", and the agent reads and edits the file. It knows the file you have open and the text you selected, so "this file" or "the selected part" is enough. Files opened from a server work the same way.
4. Below the answer, a list of changed files appears. Click a file line to see added lines in green and removed lines in red in the editor (click the same line again to turn the marks off), and **Revert** undoes everything that chat changed in one step.

Use **+** to attach files or images, and open earlier chats from the recent chats at the top to continue them. A message you send while the agent is working is sent after the current answer finishes.

**See what the AI is doing**
The commands the agent runs and their output, its edits (added lines in green, removed lines in red) and images appear in the chat along with its answers, in the order they happen. Long content shows only a few lines; click **… n more lines** to open all of it. Reopening an earlier chat brings the work back too. Context usage (%) shows how long the chat has grown; hover over it for the exact amount.

**Print**
**File > Print** (Ctrl+P). You can also print just the selection.

**Dark mode and language**
By default EditOne follows Windows. In **Settings > General** you can choose the theme (System · Light · Dark · Lavender · Mint · Sepia · Pink · Midnight · Forest) and the language yourself. The **System** language follows the Windows regional format.

**Using it on macOS**
In the shortcuts, press `⌘` for Ctrl and `⌥` for Alt: save is `⌘S`, and Find/Replace in Folder is `⇧⌘F`. Editing server files and AI agents work the same way.

**Using it on Linux**
The shortcuts are the same as on Windows. Open a single AppImage file and edit files on SSH · SFTP · FTP · FTPS servers just like local files.

### Keyboard shortcuts

| Key | Action | Key | Action |
|---|---|---|---|
| Ctrl+N / Ctrl+O | New / Open | Ctrl+Shift+O | Quick Open Remote |
| Ctrl+S / Ctrl+Shift+S | Save / Save As | Ctrl+W | Close |
| Ctrl+Shift+T | Reopen Closed Tab | Ctrl+Tab | Next tab |
| Ctrl+F / Ctrl+H | Find / Replace | Ctrl+Shift+F | Find/Replace in Folder |
| F3 / Shift+F3 | Find Next / Previous | Ctrl+G | Go to Line |
| Ctrl+D | Duplicate Selection | Ctrl+Shift+L | Delete Line |
| Alt+Up/Down arrow | Move line | Alt+C | Column Selection Mode |
| Ctrl+Shift+D | Add Next Occurrence | Alt+F3 | Select All Occurrences |
| Ctrl+/ | Toggle Comment | Alt+Shift+F | Format Document |
| Ctrl+Shift+[ / ] | Fold All / Unfold All | Ctrl+\\ | Split Left/Right |
| Ctrl+Alt+V | Clipboard history | Ctrl+J | Insert Snippet |
| Ctrl+Shift+R / P | Record / Run Macro | Ctrl+Shift+V | Markdown Preview |
| Ctrl+Shift+E | Explorer pane | Ctrl++ / Ctrl+- / Ctrl+0 | Zoom In / Out / Reset |

## Configuration

Change settings in **Settings** (**Tools > Settings**); changes apply right away. **Reset** restores the defaults.

| Category | Item | Default |
|---|---|---|
| General | Theme (System · Light · Dark · Lavender · Mint · Sepia · Pink · Midnight · Forest) | System |
| General | Language (System + 22 languages) | System |
| General | Font · Font size | Consolas · 10 |
| General | Tab width · Insert tab characters | 4 · On |
| General | Auto indent | On |
| General | Continue previous session at startup | On |
| General | Use context menu | On after installation |
| Extensions | Use · remove AI agents | None |
| Associations | Extensions that open in EditOne on double-click | None |

Line Numbers · Show Whitespace · Word Wrap · Indent Guides · Highlight Same Word · Code Folding are toggled in the **View** menu. Window size, left pane width and split view are restored the next time you start EditOne. **About** shows the version and open-source licenses.

## Requirements

- Windows 10 or Windows 11, **64-bit**
- macOS 12 or later (Apple silicon · Intel)
- Linux **64-bit** (x86_64) — Ubuntu 22.04, Debian 12 or later
- No extra runtime or components to install.
- AI agents are downloaded the first time you use them and need an internet connection and an account with that service.

## Updates

EditOne does **not** update itself. It checks for a new version at startup and only lets you know; new versions are published manually after internal verification and announced on the [EditOne page](https://kilho.net/editone). See the [update policy notice](https://en.kilho.net/archives/notice/2940).

## License

EditOne is **Freeware**. Use it anywhere — at home, at work, in schools and government offices — and redistribute it freely in unmodified form. Licenses of the open-source components it uses are shown in **Settings > About**.

## Links

- Website: <https://kilho.net/editone>
- Forum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
