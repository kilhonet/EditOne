# EditOne

**Un éditeur de texte gratuit pour Windows, macOS et Linux, aussi léger à ouvrir que le Bloc-notes, qui modifie aussi les fichiers directement sur votre serveur.**

> Ce document est une traduction. En cas de différence, la [version coréenne](README.ko.md) fait foi.

<!-- languages -->
<p>
<a href="README.md"><img src="assets/languages/en.svg" width="66" height="20" alt="English"></a>
<a href="README.ko.md"><img src="assets/languages/ko.svg" width="66" height="20" alt="한국어"></a>
<a href="README.zh-CN.md"><img src="assets/languages/zh-CN.svg" width="66" height="20" alt="简体中文"></a>
<a href="README.zh-TW.md"><img src="assets/languages/zh-TW.svg" width="66" height="20" alt="繁體中文"></a>
<a href="README.ja.md"><img src="assets/languages/ja.svg" width="66" height="20" alt="日本語"></a>
<a href="README.de.md"><img src="assets/languages/de.svg" width="66" height="20" alt="Deutsch"></a>
<picture><img src="assets/languages/fr-active.svg" width="66" height="20" alt="Français"></picture>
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
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/editone?lang=fr)

![EditOne avec les dossiers et les fichiers à gauche, l'éditeur au milieu et un onglet de discussion avec l'IA à droite](images/editone-en.png)

## Présentation

Le Bloc-notes est léger, mais il montre vite ses limites dès que la tâche grossit un peu. Un environnement de développement, lui, est trop lourd à lancer pour changer une seule ligne. EditOne est un **éditeur de texte gratuit** qui comble ce vide : il s'ouvre vite et garde vos notes, fichiers de configuration, code source et journaux dans des onglets, le tout dans une seule fenêtre.

Modifiez plusieurs lignes à la fois, recherchez et remplacez dans plusieurs fichiers, et récupérez les textes aux caractères bizarres. Utilisez-le comme **alternative au Bloc-notes**, comme **éditeur de code** avec coloration syntaxique, ou pour lire des fichiers log de plusieurs dizaines de mégaoctets.

Les fichiers d'un serveur se modifient de la même façon. Connectez-vous en SSH, SFTP, FTP ou FTPS, ouvrez un fichier, appuyez sur `Ctrl+S`, et il est enregistré directement sur le serveur. Fini le trio télécharger, modifier, renvoyer. Et quand vous n'avez pas envie de le faire à la main, dites à un agent IA ce que vous voulez, quitte à tout rétablir si le résultat ne vous plaît pas.

## Fonctionnalités

- **Coloration syntaxique** — C/C++, C#, Java, JavaScript, TypeScript, Go, Rust, Python, PHP, HTML, XML, CSS, JSON, SQL, Shell, Batch, PowerShell, Markdown, INI, TOML, YAML, Makefile, Diff, Lua, Perl, Ruby, Pascal, Visual Basic. Choisie automatiquement selon l'extension du fichier.
- **Modifier plusieurs lignes à la fois** — Écrivez à plusieurs endroits avec les curseurs multiples, ou sélectionnez un rectangle pour ne prendre qu'une colonne.
- **Rechercher et remplacer dans un dossier** — Recherchez et remplacez du texte dans de nombreux fichiers en une seule fois. Choisissez les expressions régulières, les types de fichiers, les sous-dossiers et le respect ou non de `.gitignore`.
- **Affichage fractionné** — Divisez la fenêtre à gauche et à droite ou en haut et en bas pour voir deux fichiers ensemble.
- **Comparaison** — Placez ce que vous modifiez à côté du fichier enregistré, avec les différences marquées.
- **Aides à l'édition** — Pliage du code, repères de retrait, surlignage du même mot, retrait automatique, activation et désactivation des commentaires.
- **Outils de lignes et conversions** — Tri des lignes, suppression des lignes en double, majuscules et minuscules, camelCase · snake_case, échappement Base64, URL, HTML et JSON, temps Unix, hachages MD5 · SHA.
- **Macros, historique du presse-papiers, extraits de code** — Enregistrez des frappes et rejouez-les, collez un texte copié plus tôt, et tapez une abréviation pour insérer un texte fréquent.
- **Aperçu Markdown** — Affiche le résultat à côté du texte pendant que vous écrivez.
- **Mise en forme des documents, vérification de la syntaxe** — Remettez en ordre du JSON · XML, et trouvez les erreurs de syntaxe en JSON · XML · PHP · JavaScript · CSS · HTML · Python.
- **Encodages** — 21 au total, dont UTF-8, UTF-16, CP949, Shift_JIS, GB18030 et Big5. Vous pouvez aussi convertir d'un coup tous les fichiers d'un dossier.
- **Récupération de ce que vous écriviez** — Si le PC s'éteint brusquement, par exemple lors d'une coupure de courant, votre texte non enregistré est de retour au prochain démarrage d'EditOne. Les onglets qui étaient ouverts se rouvrent aussi.
- **Modifier les fichiers d'un serveur** — SSH, SFTP, FTP, FTPS. Avant d'enregistrer, EditOne vérifie si quelqu'un d'autre a modifié le fichier, et chaque enregistrement sauvegarde le contenu précédent.
- **Agents IA** — Demandez des modifications avec vos propres mots, voyez en couleur ce qui a changé et rétablissez tout d'un coup.
- **9 thèmes, 22 langues** — Clair · Sombre, plus Lavande · Menthe · Sépia · Rose · Minuit · Forêt.

## Téléchargement / Installation

| Type | Lien |
|---|---|
| Installateur Windows | [Télécharger](https://down.kilho.net/editone?lang=fr) |
| Version portable Windows (ZIP) | [Télécharger](https://down.kilho.net/editone?lang=fr&nosetup) |
| macOS (dmg) | [Télécharger](https://down.kilho.net/editone?lang=fr&mac) |
| Linux (AppImage, x86_64) | [Télécharger](https://down.kilho.net/editone?lang=fr&linux) |

- **Windows** — Pour la version portable, décompressez le ZIP où vous voulez et lancez `EditOne.exe`. Les paramètres et la liste des serveurs sont enregistrés à côté du programme : ils vous suivent sur une clé USB. Le menu contextuel et les associations de fichiers font partie de la version installée.
- **macOS** — Ouvrez le dmg et faites glisser EditOne dans le dossier Applications.
- **Linux** — Rendez exécutable le fichier AppImage téléchargé, puis ouvrez-le. Il n'y a rien à installer.

Les écrans et les menus de ce document sont ceux de la version Windows.

## Utilisation

Dans ce document, l'**Explorateur** est la liste des dossiers et des fichiers à gauche dans EditOne ; celui de Windows est appelé « Explorateur de fichiers Windows ». Un **volet** est une partie d'une fenêtre fractionnée, avec sa propre rangée d'onglets.

### Premiers pas

**1. Ouvrir un fichier, le modifier, l'enregistrer**

![EditOne après le choix d'un lecteur et d'un dossier dans l'Explorateur et un double-clic sur index.php pour le modifier](images/open-fr.webp)

Choisissez un lecteur dans la liste en haut de l'Explorateur (1 sur l'image), cliquez sur un dossier (2), puis double-cliquez sur un fichier dans la liste du dessous (3). Faites vos modifications (4) et appuyez sur `Ctrl+S` pour enregistrer. Un onglet qui contient des modifications non enregistrées porte un point bleu.

Vous pouvez aussi déposer un fichier sur la fenêtre ou appuyer sur `Ctrl+O`. Pour commencer un nouveau texte, appuyez sur `Ctrl+N`. Sur l'écran vide, il suffit de coller un texte copié pour qu'il devienne un nouveau document.

**2. Ajouter un serveur**

![Fenêtre Serveurs : clic sur Ajouter, saisie de l'hôte et du dossier de départ, puis clic sur OK](images/server-fr.webp)

Cette étape ne sert que si vous modifiez des fichiers sur un serveur. Dans **Fichier > Serveurs**, cliquez sur **Ajouter** (1) et renseignez le protocole, l'hôte, l'utilisateur et l'authentification (2). Si vous indiquez un dossier de départ, c'est lui qui s'affiche en premier à la connexion (3). Cliquez sur **OK** pour enregistrer (4). Laissez le mot de passe vide pour qu'il soit demandé à la connexion.

**3. Ouvrir et modifier un fichier du serveur**

![EditOne avec le serveur web choisi dans l'Explorateur et config.php ouvert, le nom du serveur et le chemin affichés dans la barre d'état](images/remote-fr.webp)

Choisissez le serveur dans la liste en haut de l'Explorateur : EditOne s'y connecte aussitôt (1). Double-cliquez sur un fichier pour l'ouvrir (2), modifiez-le (3) et appuyez sur `Ctrl+S` pour l'enregistrer sur le serveur. La barre d'état, en bas, indique sur quel serveur se trouve le fichier (4).

### La fenêtre

![Fenêtre d'EditOne numérotée : menu, Explorateur, onglets, éditeur, icône d'agent, onglet de discussion et barre d'état](images/screen-fr.webp)

| N° | Nom | Rôle |
|---|---|---|
| 1 | Menu | Fichier · Edition · Rechercher · Affichage · Document · Outils |
| 2 | Emplacement | Choisissez un lecteur, une bibliothèque ou un serveur. Placez la souris dessus et tournez la molette pour passer de l'un à l'autre. La flèche ronde à côté actualise la liste |
| 3 | Dossiers | Cliquez sur un dossier pour afficher ses fichiers en dessous. Clic droit pour Nouveau fichier, Nouveau dossier, Renommer et Rechercher dans ce dossier |
| 4 | Liste des fichiers | Double-cliquez pour ouvrir. La liste tout en bas filtre par type de fichier |
| 5 | Onglets | Faites glisser pour réordonner, clic du milieu pour fermer. Clic droit pour Fermer les autres et plus encore |
| 6 | Éditeur | Numéros de ligne et texte. Placez la souris à droite des numéros de ligne pour voir les marques de pliage |
| 7 | Icône d'agent | Cliquez pour ouvrir un onglet de discussion où vous parlez à l'IA |
| 8 | Onglet de discussion | Réunit votre conversation et les fichiers modifiés par l'IA. Écrivez dans la zone du bas |
| 9 | Barre d'état | Chemin · ligne et colonne · syntaxe · encodage · fins de ligne. Cliquez sur la ligne et la colonne pour atteindre une ligne |

`Ctrl+Maj+E` affiche et masque l'Explorateur. Faites glisser ses bordures pour changer la largeur et la hauteur.

**Raccourcis clavier utiles**

| Touche | Action | Touche | Action |
|---|---|---|---|
| `Ctrl+N` · `Ctrl+O` | Nouveau · Ouvrir | `Ctrl+Maj+O` | Ouverture distante rapide |
| `Ctrl+S` · `Ctrl+Maj+S` | Enregistrer · Enregistrer sous | `Ctrl+W` | Fermer |
| `Ctrl+Maj+T` | Rouvrir l'onglet fermé | `Ctrl+Tab` | Onglet suivant |
| `Ctrl+F` · `Ctrl+H` | Rechercher · Remplacer | `Ctrl+Maj+F` | Rechercher/remplacer dans un dossier |
| `F3` · `Maj+F3` | Rechercher le suivant · Rechercher le précédent | `Ctrl+G` | Atteindre la ligne |
| `Ctrl+D` | Dupliquer la sélection | `Ctrl+Maj+L` | Supprimer la ligne |
| `Alt+Haut` · `Alt+Bas` | Déplacer la ligne | `Alt+C` | Mode de sélection en colonne |
| `Ctrl+Maj+D` | Ajouter l'occurrence suivante | `Alt+F3` | Sélectionner toutes les occurrences |
| `Ctrl+/` | Basculer le commentaire | `Alt+Maj+F` | Mettre en forme le document |
| `Ctrl+Maj+[` · `Ctrl+Maj+]` | Tout replier · Tout déplier | `Ctrl+\` | Fractionner gauche/droite |
| `Ctrl+Alt+V` | Historique du presse-papiers | `Ctrl+J` | Insérer un extrait de code |
| `Ctrl+Maj+R` · `Ctrl+Maj+P` | Enregistrer une macro · Exécuter la macro | `Ctrl+Maj+V` | Aperçu Markdown |
| `F6` | Aller à l'autre volet | `Ctrl++` · `Ctrl+-` · `Ctrl+0` | Zoom avant · Zoom arrière · Rétablir le zoom par défaut |

### Astuces

**Quand il faut changer le même mot à dix endroits**

![Volet gauche : price sélectionné à quatre endroits à la fois. Volet droit : seule la colonne des codes d'état d'un journal, sélectionnée en rectangle](images/cursors-fr.webp)

Sélectionnez le mot et appuyez sur `Ctrl+Maj+D` pour ajouter une occurrence de plus à chaque fois. `Alt+F3` sélectionne toutes les occurrences du document. Il ne reste qu'à taper : elles changent toutes ensemble (1). Pour placer des curseurs à des endroits sans rapport entre eux, maintenez `Ctrl` et cliquez.

**Quand il vous faut la sélection en colonne que le Bloc-notes n'a pas**
Maintenez `Alt` et faites glisser pour sélectionner un rectangle (2 sur l'image ci-dessus). C'est fait pour supprimer ou copier une seule colonne d'un texte aligné. Au clavier, activez le Mode de sélection en colonne avec `Alt+C`, puis utilisez `Maj` et les flèches.

**Quand l'entreprise change de nom et que des dizaines de fichiers doivent suivre**

![Fenêtre Rechercher/remplacer dans un dossier avec le texte, le dossier et les types de fichiers remplis, et EditOne après un clic sur une ligne de résultat](images/find-fr.webp)

Appuyez sur `Ctrl+Maj+F`, puis saisissez le texte à rechercher et son remplacement (1), ainsi que le dossier (2). Écrivez les types de fichiers sous la forme `*.php;*.js` et activez les options utiles (3). Cliquez sur **Rechercher** (4) : les résultats s'affichent en dessous, et un clic sur une ligne vous mène à l'endroit voulu (5).

**Tout remplacer** indique d'abord combien d'endroits vont changer et demande confirmation. Les fichiers ouverts dans des onglets ne sont modifiés que dans l'onglet : vous pouvez les relire avant d'enregistrer.

**Quand vous voulez chercher seulement dans les fichiers ouverts**
Appuyez sur `Ctrl+F` et activez **Tous les onglets** dans la barre de recherche. EditOne recherche et remplace dans tous les onglets ouverts.

**Quand le Bloc-notes affiche des caractères bizarres**

![Choix d'UTF-8 sous Rouvrir avec l'encodage dans le menu Document pour relire des notes aux caractères bizarres](images/encoding-fr.webp)

Si un fichier txt est rempli de caractères comme « Ã© » à la place de « é », le fichier lui-même est en général intact ; il est simplement lu avec le mauvais encodage. Cliquez sur **Document** (1), puis sur **Rouvrir avec l'encodage** (2), et choisissez UTF-8 (3). Pour un ancien fichier français, où les accents deviennent plutôt « � », essayez `windows-1252`, pour le japonais `Shift_JIS`, et pour le chinois `gb18030` ou `Big5`.

**Quand vous voulez enregistrer en UTF-8 pour ne plus perdre les accents**
Choisissez `UTF-8` dans **Document > Encodage d'enregistrement** et enregistrez. Le même menu fait passer les fins de ligne de CRLF à LF et inversement.

**Quand il faut convertir en UTF-8 tous les fichiers d'un dossier**
Dans **Outils > Convertir l'encodage du dossier**, choisissez le dossier et l'encodage, puis cliquez sur **Aperçu** pour voir quels fichiers vont changer. Laissez **Conserver les originaux en .bak** activé, cliquez sur **Appliquer**, et respirez.

**Quand vous ouvrez un gros fichier log que le Bloc-notes peine à avaler**
Pour les fichiers de plus de 50 Mo, vous choisissez entre **Lire le début** et **Tout lire**. Le début s'ouvre immédiatement, dans un onglet en lecture seule pour que vous ne le modifiiez pas par accident.

**Quand vous ne savez plus ce que vous avez modifié**

![Comparaison : config.php en cours de modification à gauche, config.php enregistré à droite, lignes différentes colorées](images/compare-fr.webp)

**Outils > Comparer avec le fichier enregistré** place ce que vous modifiez (1) à côté du fichier enregistré (2) et colore les lignes différentes (3). `F8` va à la différence suivante et `Maj+F8` à la précédente.

**Quand l'ordinateur s'est éteint avant l'enregistrement**
Pendant que vous écrivez, votre texte est mis à l'abri en arrière-plan. Même après une coupure de courant ou un arrêt forcé, il est de retour dans son onglet au prochain démarrage d'EditOne. Y compris la note à laquelle vous n'avez jamais trouvé de nom.

**Quand vous avez fermé le mauvais onglet**
Appuyez sur `Ctrl+Maj+T` et le fichier que vous venez de fermer se rouvre. Appuyez encore pour faire revenir ceux fermés avant lui.

**Quand il vous faut ce que vous aviez copié avant la dernière copie**

![Historique du presse-papiers ouvert au curseur après « Page de l'événement : », avec le choix de l'adresse de la ligne 1](images/clip-fr.webp)

`Ctrl+Alt+V` affiche la liste des textes copiés récemment. Appuyez sur le numéro ou double-cliquez sur la ligne (1) pour coller. Copiez d'abord plusieurs choses ici et là, puis collez seulement celles qu'il vous faut, l'une après l'autre.

**Quand vous retapez chaque fois la même formule de politesse en fin de mail**
Notez une abréviation et le texte qu'elle remplace dans **Outils > Modifier les extraits de code**. Dans l'éditeur, tapez l'abréviation et appuyez sur `Tab` : elle devient le texte complet. Si vous oubliez l'abréviation, choisissez dans la liste avec `Ctrl+J`. Chaque syntaxe peut avoir ses propres extraits.

**Quand il faut supprimer les lignes en double d'une liste**
Choisissez **Edition > Outils de lignes > Supprimer les lignes en double**. Sans sélection, la commande s'applique à tout le document. **Trier les lignes** et **Supprimer les espaces de fin de ligne** se trouvent au même endroit.

**Quand chaque ligne a besoin de guillemets et d'une virgule**
Sélectionnez les lignes, ouvrez **Edition > Outils de lignes > Ajouter un préfixe/suffixe aux lignes** et saisissez le texte à ajouter au début et à la fin. Transformer en liste une colonne copiée depuis Excel prend quelques secondes.

**Quand les lignes sont dans le mauvais ordre**
Inutile de couper et coller : maintenez `Alt` et appuyez sur la flèche haut ou bas pour déplacer la ligne. `Ctrl+D` la duplique, `Ctrl+Maj+L` la supprime.

**Quand il faut refaire cent fois les mêmes gestes**
Appuyez sur `Ctrl+Maj+R`, faites-le une fois à la main, puis appuyez de nouveau sur `Ctrl+Maj+R` : c'est devenu une macro. `Ctrl+Maj+P` la rejoue une fois. Ou bien saisissez 100 dans **Outils > Macro > Exécuter la macro plusieurs fois** et allez chercher un café. Ce sera fini avant votre retour.

**Quand un JSON est tassé sur une seule ligne**
Appuyez sur `Alt+Maj+F` : le JSON ou le XML est remis en page avec les bons retraits.

**Quand une seule virgule oubliée bloque tout**
**Outils > Vérifier la syntaxe** vous donne la ligne et la colonne où quelque chose cloche. La vérification porte sur JSON · XML · PHP · JavaScript · CSS · HTML · Python.

**Quand vous alliez chercher un site pour convertir la casse, du Base64 ou un temps Unix**
Sélectionnez le texte et ouvrez **Edition > Convertir**. MAJUSCULES · minuscules · camelCase · snake_case, Base64 · URL · HTML · JSON, temps Unix et dates, hachages MD5 · SHA : tout y est. Plus besoin de coller les données de l'entreprise sur un site inconnu.

**Quand vous voulez deux fichiers côte à côte**
`Ctrl+\` divise la fenêtre à gauche et à droite. Pour le haut et le bas, choisissez **Affichage > Fractionner haut/bas**. Chaque volet a sa propre rangée d'onglets, et `F6` passe de l'un à l'autre. **Déplacer l'onglet vers l'autre volet** envoie le fichier actuel de l'autre côté.

**Quand vous lisez un long code écrit par quelqu'un d'autre**
Repliez tout avec `Ctrl+Maj+[` : il ne reste que l'ossature. Cliquez sur la marque à côté d'un numéro de ligne pour déplier seulement la partie qui vous intéresse. Placez le curseur sur un mot, et le même mot est surligné partout.

**Quand vous voulez voir votre README en l'écrivant**
Appuyez sur `Ctrl+Maj+V` dans un fichier Markdown pour afficher à côté un aperçu qui suit votre saisie.

**Quand vous voulez ouvrir des fichiers par clic droit (version Windows installée)**
Faites un clic droit sur un fichier pour **Modifier avec EditOne**, ou sur un dossier pour **Ouvrir dans EditOne**. Sous Windows 11, ces commandes sont directement dans le menu principal. Activez-les ou désactivez-les avec **Utiliser le menu contextuel** dans **Paramètres > Général**.

**Quand les fichiers txt doivent s'ouvrir dans EditOne par double-clic (version Windows installée)**
Cochez les extensions dans **Paramètres > Associations**. Si un autre programme s'est déjà réservé une extension, vous verrez **Non appliqué**. Cliquez dessus pour ouvrir la fenêtre de choix de Windows, et sélectionnez-y EditOne.

**Quand vous êtes déjà à la maison et qu'on vous demande une correction sur le site web**
Si le serveur est dans votre liste, lancez EditOne, choisissez le serveur, ouvrez le fichier, corrigez-le et appuyez sur `Ctrl+S`. C'est tout. Si vous connaissez le chemin, appuyez sur `Ctrl+Maj+O` et saisissez **serveur:chemin**, comme `web:/var/www/index.php`, pour l'ouvrir directement.

**Quand un collègue modifie le même fichier sur le serveur**

![Message indiquant que le fichier a changé sur le serveur, avec le choix entre Comparer au serveur et Écraser](images/conflict-fr.webp)

Avant d'enregistrer, EditOne vérifie si le fichier du serveur a changé entre-temps. Si c'est le cas, regardez les différences avec **Comparer au serveur** (1) avant de décider, ou choisissez **Écraser** (2). Vous n'effacez jamais le travail d'un collègue sans le savoir.

**Quand enregistrer sur un serveur en production vous fait trembler les mains**
Chaque enregistrement sauvegarde sur votre propre ordinateur le contenu précédent du fichier du serveur, les 5 derniers pour chaque fichier. Si la connexion est coupée, vos modifications sont toujours dans l'onglet.

**Quand le fichier appartient au compte du serveur web**
Saisissez un nom de compte comme `www` dans **Modifier en tant qu'autre utilisateur (sudo)** de la liste des serveurs : les fichiers sont ouverts et enregistrés avec les droits de ce compte. Le propriétaire et les permissions du fichier ne changent pas.

**Quand lancer un logiciel FTP à part est trop fastidieux**
Faites glisser des fichiers ou des dossiers de l'Explorateur de fichiers Windows vers un dossier du serveur dans l'Explorateur d'EditOne pour les envoyer ; faites glisser dans l'autre sens pour les télécharger. Si un nom existe déjà, on vous demande s'il faut l'écraser ou l'ignorer. Faites un clic droit sur un fichier du serveur pour créer un fichier ou un dossier, le renommer ou le supprimer.

**Quand vous préférez laisser l'IA modifier le code**

![EditOne avec un onglet de discussion ouvert par l'icône d'agent, une demande de commentaire et les lignes ajoutées en vert](images/ai-fr.webp)

1. Dans **Paramètres > Extensions**, cliquez sur **Utiliser** à côté de l'agent IA de votre choix : il est installé.
2. Avec un fichier ouvert, cliquez sur l'icône d'agent en haut à droite (1 sur l'image). La première fois, connectez-vous avec votre compte pour ce service.
3. Écrivez par exemple « ajoute des commentaires à cette fonction » et envoyez (2). L'agent connaît le fichier ouvert et le texte sélectionné : « ce fichier » ou « la partie sélectionnée » suffit. Cela marche aussi avec les fichiers ouverts depuis un serveur.
4. Les fichiers modifiés sont listés sous la réponse. Cliquez sur l'un d'eux (3) pour voir les lignes ajoutées en vert et les lignes supprimées en rouge (4). Si le résultat ne vous plaît pas, cliquez sur **Rétablir** (5).

**Quand vous vous demandez ce que fabrique l'IA**
Les commandes qu'elle exécute, leurs résultats et ses modifications s'affichent dans l'ordre dans la discussion. Cliquez sur **… n lignes de plus** pour déplier un contenu long. Un message envoyé pendant qu'elle travaille part une fois la réponse en cours terminée. Joignez des fichiers ou des images avec **+**, et ouvrez une conversation précédente depuis les discussions récentes pour la poursuivre.

**Quand un écran blanc vous fait mal aux yeux la nuit**
Choisissez le thème Sombre, Minuit ou Forêt dans **Paramètres > Général**. Si vous aimez la couleur du papier, il y a Sépia. Sans rien toucher, EditOne suit le réglage clair ou sombre de Windows.

**Quand il vous le faut sur papier (Windows)**
Imprimez avec `Ctrl+P`. Vous pouvez aussi n'imprimer que la partie sélectionnée.

**Quand vous utilisez un Mac**
Dans les raccourcis, lisez `⌘` au lieu de `Ctrl` et `⌥` au lieu de `Alt`. Enregistrer se fait avec `⌘S`, et Rechercher/remplacer dans un dossier avec `⇧⌘F`.

### Questions fréquentes

#### Je cherche une alternative gratuite au Bloc-notes. EditOne suffit-il ?

Tout ce que vous faisiez dans le Bloc-notes fonctionne. S'y ajoutent les onglets, la récupération après un arrêt brutal, la modification de plusieurs lignes à la fois, la recherche et le remplacement dans un dossier, et le mode sombre. Et c'est gratuit au travail et à l'école aussi.

#### Comment corriger les caractères bizarres dans un fichier txt ?

Ouvrez le fichier dans EditOne et choisissez `UTF-8` ou `windows-1252` dans **Document > Rouvrir avec l'encodage**. Une fois le texte lisible, réglez **Document > Encodage d'enregistrement** sur `UTF-8` et enregistrez. L'important est de ne pas enregistrer tant que le texte s'affiche mal.

#### Comment ouvrir un très gros fichier texte ou un fichier log sous Windows ?

Déposez-le sur la fenêtre. S'il dépasse 50 Mo, vous choisissez entre jeter un coup d'œil rapide au début et tout lire.

#### Comment rechercher et remplacer du texte dans plusieurs fichiers à la fois ?

Appuyez sur `Ctrl+Maj+F`, saisissez le texte à rechercher, le remplacement et le dossier, puis cliquez sur **Tout remplacer**. Vous voyez combien d'endroits vont changer, et une confirmation vous est demandée d'abord.

#### Peut-on modifier des fichiers en SSH, SFTP ou FTP sans les télécharger ?

Oui. Ajoutez le serveur dans **Fichier > Serveurs** et choisissez-le dans l'Explorateur pour voir ses dossiers. Ouvrez un fichier, modifiez-le, appuyez sur `Ctrl+S`, et il est enregistré directement sur le serveur.

#### Est-ce que cela fonctionne sur Mac et Linux ?

Oui. Il existe un dmg pour macOS et une AppImage pour Linux. La modification des fichiers d'un serveur et les agents IA y sont aussi.

#### Peut-on l'utiliser sans l'installer ?

La version portable Windows se lance directement depuis le dossier décompressé, et la version Linux est un seul fichier à exécuter.

## Configuration

![Fenêtre Paramètres avec les catégories Général, Extensions, Associations et À propos, et les options de thème, de langue et de police](images/prefs-fr.webp)

Les réglages se changent dans **Outils > Paramètres** et s'appliquent aussitôt. **Réinitialiser** rétablit les valeurs par défaut.

| N° | Catégorie | Élément | Par défaut |
|---|---|---|---|
| 1 | Général | Thème (Système · Clair · Sombre · Lavande · Menthe · Sépia · Rose · Minuit · Forêt) | Système |
| 1 | Général | Langue (Système + 22 langues) | Système |
| 1 | Général | Police · Taille de police | Consolas · 10 |
| 1 | Général | Largeur de tabulation · Insérer des tabulations | 4 · Activé |
| 1 | Général | Retrait automatique | Activé |
| 1 | Général | Reprendre la dernière session au démarrage | Activé |
| 1 | Général | Utiliser le menu contextuel (version Windows installée) | Activé après l'installation |
| 2 | Extensions | Utiliser · supprimer des agents IA | Aucun |
| 3 | Associations | Extensions qui s'ouvrent dans EditOne par double-clic (version Windows installée) | Aucune |
| 4 | À propos | Version, licences open source | |

Numéros de ligne · Afficher les espaces · Retour automatique à la ligne · Repères de retrait · Surligner le même mot · Pliage du code s'activent et se désactivent dans le menu **Affichage**. La taille de la fenêtre, la largeur de l'Explorateur et l'affichage fractionné sont conservés au prochain démarrage d'EditOne.

## Configuration requise

- Windows 10 ou Windows 11, **64 bits**
- macOS 12 ou ultérieur (Apple silicon · Intel)
- Linux **64 bits** (x86_64) — Ubuntu 22.04 · Debian 12 ou ultérieur
- Aucun runtime ni composant supplémentaire à installer.
- Les agents IA sont téléchargés à la première utilisation et nécessitent une connexion Internet et un compte auprès du service concerné.

## Mises à jour

EditOne **ne** se met pas à jour tout seul. Au démarrage, il vérifie s'il existe une nouvelle version et se contente de vous prévenir ; les nouvelles versions sont publiées manuellement après vérification interne et annoncées sur la [page EditOne](https://kilho.net/editone). Consultez l'[avis sur la politique de mise à jour](https://en.kilho.net/archives/notice/2940).

## Licence

EditOne est un **freeware**. Utilisez-le au travail, à la maison, dans les administrations et dans les écoles, gratuitement et sans restriction, et redistribuez-le librement sous sa forme non modifiée. Les licences des composants open source utilisés sont affichées dans **Paramètres > À propos**.

## Liens

- Site web : <https://kilho.net/editone>
- Présentation : <https://editone.kilho.net>
- Forum : <https://kilho.top/forum/qna>
- X (Twitter) : <https://www.twitter.com/kilhonet>

© KILHO.NET
