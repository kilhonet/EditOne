# EditOne

**Un éditeur de texte gratuit pour Windows, macOS et Linux, léger et rapide, qui modifie les fichiers sur des serveurs distants et prend en charge l'IA.**

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · Français

> Ce document est une traduction. En cas de divergence, la [version coréenne](README.ko.md) fait foi.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64%20%7C%20macOS%2012%2B%20%7C%20Linux%20x64-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/editone?lang=fr)

![Capture d'écran d'EditOne](images/editone-en.png)

## Présentation

EditOne est un éditeur de texte léger qui démarre vite. Gardez code source, fichiers de configuration, journaux et notes ouverts dans des onglets, et utilisez dans une seule fenêtre des fonctions d'édition comme la coloration syntaxique, le pliage du code, les curseurs multiples, la sélection en colonne, le fractionnement de l'affichage et la comparaison, ainsi que des outils comme la recherche dans un dossier, les macros, les extraits de code et la conversion d'encodage.

Parcourez les dossiers de votre PC dans le volet de gauche pour ouvrir des fichiers, ou ouvrez-les directement depuis le menu contextuel de l'Explorateur ou par association de fichiers.

En plus, EditOne ouvre les fichiers des serveurs SSH, SFTP, FTP et FTPS comme des fichiers de votre PC et les enregistre directement avec Ctrl+S, et vous pouvez discuter avec un agent IA pour lui confier la modification de vos fichiers.

## Fonctionnalités

- **Coloration syntaxique** — C/C++, C#, Java, JavaScript, TypeScript, Go, Rust, Python, PHP, HTML, XML, CSS, JSON, SQL, Shell, Batch, PowerShell, Markdown, INI, TOML, YAML, Makefile, Diff, Lua, Perl, Ruby, Pascal, Visual Basic. Choisie automatiquement selon l'extension.
- **Aides à l'édition** — pliage du code, repères de retrait, surlignage du même mot, retrait automatique, activation/désactivation des commentaires.
- **Curseurs multiples et sélection en colonne** — Ctrl+clic pour saisir à plusieurs endroits à la fois, Alt+glisser pour sélectionner un rectangle.
- **Affichage fractionné** — divisez à gauche/droite ou en haut/bas pour voir deux fichiers ensemble.
- **Comparaison** — comparez côte à côte ce que vous modifiez avec le fichier enregistré.
- **Rechercher/remplacer dans un dossier** — expressions régulières, types de fichiers, sous-dossiers, respect de `.gitignore`.
- **Outils de lignes · Conversion** — tri, suppression des lignes en double, casse, camelCase · snake_case, échappement Base64, URL, HTML et JSON, temps Unix, hachages MD5 · SHA.
- **Macros · Historique du presse-papiers · Extraits de code** — enregistrez des frappes pour les rejouer, collez un texte copié plus tôt, insérez un texte fréquent avec une abréviation.
- **Aperçu Markdown · Mise en forme du document · Vérification de la syntaxe** — mise en forme JSON · XML, vérification de la syntaxe JSON · XML · PHP · JavaScript · CSS · HTML · Python.
- **Encodages** — 21 encodages dont UTF-8, UTF-16, CP949, Shift_JIS, GB18030 et Big5, avec en plus la conversion par lot des fichiers d'un dossier.
- **Restauration du travail non enregistré** — les onglets non enregistrés au moment de fermer EditOne reviennent tels quels au prochain démarrage.
- **Édition sur serveur distant** — ouvrez et enregistrez directement les fichiers des serveurs SSH, SFTP, FTP et FTPS. Avant d'enregistrer, EditOne vérifie si le fichier a changé sur le serveur, et sauvegarde le contenu précédent à chaque enregistrement.
- **Agents IA** — confiez la modification de fichiers par la discussion, suivez leur travail, vérifiez ce qui a changé et annulez le tout d'un coup.
- **9 thèmes, 22 langues** — Clair · Sombre, plus Lavande · Menthe · Sépia · Rose · Minuit · Forêt.

## Téléchargement / Installation

| Paquet | Lien |
|---|---|
| Installateur Windows | [Télécharger](https://down.kilho.net/editone?lang=fr) |
| Portable Windows (ZIP) | [Télécharger](https://down.kilho.net/editone?lang=fr&nosetup) |
| macOS (dmg) | [Télécharger](https://down.kilho.net/editone?lang=fr&mac) |
| Linux (AppImage, x86_64) | [Télécharger](https://down.kilho.net/editone?lang=fr&linux) |

Pour la version portable, décompressez le ZIP où vous voulez et lancez `EditOne.exe`. Les réglages et la liste des serveurs sont enregistrés à côté de l'exécutable, ils vous suivent donc sur une clé USB. Le menu contextuel de l'Explorateur et les associations de fichiers s'utilisent avec la version installée.

Sous macOS, ouvrez le dmg et faites glisser EditOne dans le dossier Applications. Les écrans et les menus de ce document sont ceux de la version Windows.

Sous Linux, rendez exécutable le fichier AppImage téléchargé, puis ouvrez-le. Il n'y a rien à installer.

## Utilisation

### Premiers pas

1. Lancez EditOne.
2. Déposez un fichier sur la fenêtre, utilisez **Fichier > Ouvrir** (Ctrl+O), ou double-cliquez sur un fichier dans un dossier du volet de gauche. Pour commencer un nouveau texte, appuyez sur Ctrl+N ou collez directement le texte copié sur l'écran vide.
3. Modifiez-le, puis **Enregistrer** (Ctrl+S).

### La fenêtre

| Zone | Rôle |
|---|---|
| **Menu** | Fichier · Edition · Rechercher · Affichage · Document · Outils, dans la barre de titre |
| **Volet de gauche** | Choisissez un lecteur, un dossier ou un serveur dans la liste déroulante du haut, puis ouvrez des fichiers depuis l'arborescence et la liste des fichiers. La liste déroulante du bas filtre par type de fichier |
| **Onglets** | Un par fichier ouvert. Faites glisser pour réordonner, clic du milieu pour fermer, clic droit pour **Fermer les autres** et plus |
| **Éditeur** | Numéros de ligne · marge de pliage · texte |
| **IA** | Cliquez sur une icône d'agent en haut à droite pour ouvrir un onglet de discussion |
| **Barre d'état** | Chemin · ligne et colonne · syntaxe · encodage · fins de ligne. Cliquez sur la ligne/colonne pour atteindre une ligne |

Affichez ou masquez le volet de gauche avec **Affichage > Explorateur** (Ctrl+Maj+E), et faites glisser ses bordures pour changer sa largeur et la hauteur de l'arborescence. Placez la souris sur la liste déroulante du haut et tournez la molette pour passer d'un lecteur, d'un dossier ou d'un serveur à l'autre.

### Comment…

**Modifier directement depuis l'Explorateur**
Avec la version installée, faites un clic droit sur un fichier pour **Modifier avec EditOne**, ou sur un dossier pour **Ouvrir dans EditOne**. Un dossier ouvert ainsi s'affiche dans le volet de gauche. Si les entrées n'apparaissent pas, activez **Utiliser le menu contextuel** dans **Paramètres > Général**. Sous Windows 11, elles apparaissent dans le menu principal.

**Ouvrir les fichiers texte dans EditOne par double-clic**
Cochez les extensions dans **Paramètres > Associations** (txt · log · md · ini · json · xml · yaml · html · css · php · py · c · cpp · java · go · rs · sh et d'autres). Si un autre programme utilise déjà une extension, **[Non appliqué]** s'affiche ; cliquez dessus pour ouvrir le sélecteur d'applications par défaut de Windows et choisir EditOne.

**Modifier plusieurs endroits à la fois**
- **Ctrl+clic** place plusieurs curseurs ; ce que vous tapez va dans chacun d'eux.
- Sélectionnez un mot et appuyez sur **Ctrl+Maj+D** pour ajouter l'occurrence suivante à chaque fois ; **Alt+F3** sélectionne toutes les occurrences du document.
- **Alt+glisser**, ou activez **Edition > Mode de sélection en colonne** (Alt+C) et faites glisser, pour sélectionner un rectangle. Pratique pour supprimer ou copier une seule colonne d'un texte aligné comme un tableau.

**Déplacer, dupliquer et ranger des lignes**
**Alt+flèche haut/bas** déplace les lignes, **Ctrl+D** duplique, **Ctrl+Maj+L** supprime la ligne. **Edition > Outils de lignes** propose **Trier les lignes** · **Trier les lignes par ordre décroissant** · **Supprimer les lignes en double** · **Supprimer les espaces de fin de ligne** · **Ajouter un préfixe/suffixe aux lignes**. Pratique pour entourer chaque ligne de guillemets ou ajouter des virgules afin de créer une liste.

**Convertir le texte · encoder · hacher**
Sélectionnez du texte et choisissez dans **Edition > Convertir** : **MAJUSCULES** (Ctrl+Maj+U) · **minuscules** (Ctrl+U) · camelCase · snake_case · kebab-case, échappement et déséchappement Base64 · URL · HTML · Unicode · JSON, conversion entre temps Unix et date, hachages MD5 · SHA-1 · SHA-256 · SHA-512.

**Rechercher et remplacer dans tout un projet**
Dans **Rechercher > Rechercher/remplacer dans un dossier** (Ctrl+Maj+F), saisissez le texte, le dossier et les types de fichiers (par exemple `*.php;*.js`). Vous pouvez choisir **Respecter la casse** · **Mot entier** · **Expression régulière** · **Inclure les sous-dossiers** · **Respecter .gitignore**. Cliquez sur une ligne de résultat pour y aller. **[Tout remplacer]** indique d'abord le nombre de remplacements et demande confirmation. Les fichiers ouverts dans des onglets sont modifiés dans l'onglet sans être enregistrés : vous pouvez vérifier avant d'enregistrer. Vous pouvez aussi faire un clic droit sur un dossier du volet de gauche > **Rechercher dans ce dossier**.

**Rechercher dans tous les onglets ouverts**
Activez **[Tous les onglets]** dans la barre de recherche (Ctrl+F) pour rechercher et remplacer dans tous les onglets ouverts.

**Deux fichiers côte à côte**
**Affichage > Fractionner gauche/droite** (Ctrl+\\) ou **Fractionner haut/bas**. Chaque volet a sa propre rangée d'onglets ; **F6** passe à l'autre volet, et **Déplacer l'onglet vers l'autre volet** envoie l'onglet actuel de l'autre côté.

**Voir ce que vous avez modifié**
**Outils > Comparer avec le fichier enregistré** affiche côte à côte le contenu actuel et le fichier enregistré, avec les lignes différentes marquées. **F8 / Maj+F8** passe à la différence suivante / précédente.

**Replier un long code**
Passez la souris sur la marge de pliage à droite des numéros de ligne pour faire apparaître les marques de pliage. Cliquez pour replier ce bloc ; **Ctrl+Maj+[** replie tout, **Ctrl+Maj+]** déplie tout. **Ctrl+/** active ou désactive le commentaire des lignes sélectionnées.

**Répéter plusieurs fois la même tâche**
Cliquez sur **Outils > Macro > Enregistrer une macro** (Ctrl+Maj+R), faites la tâche une fois au clavier, puis cliquez de nouveau pour arrêter l'enregistrement. **Exécuter la macro** (Ctrl+Maj+P) la rejoue, et **Exécuter la macro plusieurs fois** l'exécute un nombre de fois choisi.

**Recoller un texte copié plus tôt**
**Edition > Coller depuis l'historique du presse-papiers** (Ctrl+Alt+V) affiche la liste de ce que vous avez copié récemment. Choisissez avec un chiffre ou un clic pour coller.

**Saisir rapidement un texte fréquent (extraits de code)**
Dans **Outils > Modifier les extraits de code**, notez une abréviation et le texte à insérer. Dans l'éditeur, tapez l'abréviation et appuyez sur **Tab**, ou choisissez dans la liste avec **Ctrl+J**. Chaque syntaxe peut avoir ses propres extraits.

**Écrire un README en voyant le résultat**
Dans un fichier Markdown, activez **Affichage > Aperçu Markdown** (Ctrl+Maj+V) : un aperçu s'affiche à côté et suit votre saisie.

**Rendre lisible un JSON sur une seule ligne**
**Outils > Mettre en forme le document** (Alt+Maj+F) indente et range le JSON · XML. **Outils > Vérifier la syntaxe** trouve les erreurs de syntaxe en JSON · XML · PHP · JavaScript · CSS · HTML · Python et indique la ligne et la colonne.

**Quand le texte s'affiche mal**
**Document > Rouvrir avec l'encodage** relit le fichier en CP949 · Shift_JIS · GB18030 · Big5 · Windows-1252 et d'autres. L'encodage et les fins de ligne (CRLF · LF) utilisés à l'enregistrement se changent dans **Document > Encodage d'enregistrement** et **Fins de ligne**. La barre d'état affiche les valeurs actuelles.

**Convertir l'encodage de tout un dossier**
Dans **Outils > Convertir l'encodage du dossier**, choisissez le dossier, les types de fichiers, l'encodage cible et les fins de ligne, puis cliquez sur **[Aperçu]** pour voir les fichiers à convertir et ceux qui sont déjà conformes. Laissez **Conserver les originaux en .bak** activé et cliquez sur **[Appliquer]** pour plus de sécurité.

**Un onglet fermé par erreur**
**Fichier > Rouvrir l'onglet fermé** (Ctrl+Maj+T). Les onglets non enregistrés au moment de fermer EditOne reviennent avec leur contenu au prochain démarrage. Pour ne pas rouvrir les onglets précédents au démarrage, désactivez **Reprendre la dernière session au démarrage** dans **Paramètres > Général**.

**Ouvrir un très gros fichier journal**
Pour les fichiers de plus de 50 Mo, vous pouvez choisir **Lire le début** ou **Tout lire**. Lire le début ouvre le fichier rapidement, dans un onglet en lecture seule.

**Ouvrir une autre fenêtre**
Lancez EditOne une nouvelle fois sans fichier pour obtenir une nouvelle fenêtre. Les fichiers ouverts depuis l'Explorateur vont dans un onglet de la fenêtre déjà ouverte.

**Modifier directement les fichiers d'un serveur**
1. Dans **Fichier > Serveurs**, cliquez sur **[Ajouter]**, saisissez le nom, le **Protocole** (SSH · SFTP · FTP · FTPS), l'**Hôte**, le **Port**, l'**Utilisateur**, l'**Authentification** (**Mot de passe** · **Clé privée** · **Clavier interactif**) et le **Dossier de départ**, puis cliquez sur **[OK]**. Si vous laissez le nom vide, l'hôte sert de nom ; si vous laissez le mot de passe vide, il est demandé à la connexion. Si vous avez beaucoup de serveurs, vous pouvez les répartir en groupes.
2. Choisissez ce serveur dans la liste déroulante en haut du volet de gauche : EditOne s'y connecte et affiche son arborescence.
3. Double-cliquez sur un fichier pour l'ouvrir, modifiez-le et appuyez sur **Ctrl+S** pour l'enregistrer directement sur le serveur. Aucun téléchargement ni envoi séparé n'est nécessaire.

Si vous connaissez le chemin, saisissez `nom_du_serveur:chemin` (par exemple `web:/var/www/index.php`) dans **Fichier > Ouverture distante rapide** (Ctrl+Maj+O) pour l'ouvrir directement.

**Quand quelqu'un d'autre a modifié le même fichier sur le serveur**
Avant d'enregistrer, EditOne vérifie si le fichier du serveur a changé depuis que vous l'avez ouvert. Si c'est le cas, vous choisissez entre **[Écraser]** et **[Comparer au serveur]** : vous n'écrasez jamais sans le savoir les modifications d'un autre. Si le fichier du serveur a changé pendant que vous étiez dans une autre fenêtre, la barre de notification propose **[Recharger]** à votre retour.

**Enregistrer les fichiers du serveur en toute tranquillité**
À chaque enregistrement, le contenu précédent du serveur est sauvegardé sur votre PC (les 5 derniers par fichier). Si la connexion est coupée, vos modifications restent dans l'onglet, et le contenu non enregistré revient même après avoir fermé puis relancé EditOne.

**Modifier les fichiers d'un compte de serveur web**
Saisissez un nom de compte (par exemple `www`) dans **Modifier en tant qu'autre utilisateur (sudo)** de la liste des serveurs pour ouvrir et enregistrer avec les droits de ce compte. Le propriétaire et les permissions du fichier sont conservés.

**Échanger des fichiers entre le serveur et votre PC**
Faites glisser des dossiers ou fichiers du serveur depuis le volet de gauche vers l'Explorateur Windows pour les télécharger, et déposez des fichiers ou dossiers de l'Explorateur sur un dossier du serveur pour les envoyer. Si un élément du même nom existe, EditOne demande **[Écraser]** ou **[Ignorer]**. Un clic droit sur un fichier du serveur permet aussi **Nouveau fichier** · **Nouveau dossier** · **Renommer** · **Supprimer**.

**Confier la modification de fichiers à l'IA**
1. Dans **Paramètres > Extensions**, cliquez sur **[Utiliser]** à côté de l'agent IA à utiliser : il est installé.
2. Avec un fichier ouvert, cliquez sur l'icône de l'agent en haut à droite pour ouvrir un onglet de discussion. La première fois, connectez-vous avec le compte de ce service.
3. Dites par exemple « ajoute des commentaires à cette fonction » : l'IA lit le fichier et le modifie. Elle connaît le fichier ouvert et le texte sélectionné, il suffit donc de dire « ce fichier » ou « la partie sélectionnée ». Les fichiers ouverts depuis un serveur se confient de la même façon.
4. Sous la réponse, la liste des fichiers modifiés apparaît. Cliquez sur une ligne de fichier pour voir dans l'éditeur les lignes ajoutées en vert et les lignes supprimées en rouge (cliquez de nouveau sur la même ligne pour retirer les marques) ; **[Rétablir]** annule d'un coup tout ce que cette discussion a modifié.

Avec **[+]**, vous pouvez joindre des fichiers ou des images, et ouvrir une discussion passée depuis les discussions récentes en haut pour la poursuivre. Un message envoyé pendant que l'agent travaille part une fois la réponse en cours terminée.

**Voir ce que fait l'IA**
Les commandes exécutées par l'agent et leurs résultats, ses modifications (lignes ajoutées en vert, supprimées en rouge) et les images s'affichent dans la discussion avec les réponses, dans l'ordre où elles arrivent. D'un contenu long, seules quelques lignes apparaissent ; cliquez sur **… n lignes de plus** pour tout ouvrir. Quand vous rouvrez une ancienne discussion, le travail effectué s'affiche aussi. L'utilisation du contexte (%) indique combien la discussion s'est allongée ; survolez-la pour voir la quantité exacte.

**Imprimer**
**Fichier > Imprimer** (Ctrl+P). Vous pouvez aussi n'imprimer que la sélection.

**Mode sombre et langue**
Par défaut, EditOne suit les réglages de Windows. Dans **Paramètres > Général**, vous pouvez choisir vous-même le thème (**Système** · **Clair** · **Sombre** · **Lavande** · **Menthe** · **Sépia** · **Rose** · **Minuit** · **Forêt**) et la langue. La langue **Système** suit le format régional de Windows.

**L'utiliser sous macOS**
Dans les raccourcis, utilisez `⌘` à la place de Ctrl et `⌥` à la place d'Alt : enregistrer se fait avec `⌘S`, et rechercher/remplacer dans un dossier avec `⇧⌘F`. La modification de fichiers sur un serveur et les agents IA fonctionnent de la même façon.

**L'utiliser sous Linux**
Les raccourcis sont les mêmes que sous Windows. Ouvrez un seul fichier AppImage et modifiez les fichiers des serveurs SSH · SFTP · FTP · FTPS comme des fichiers locaux.

### Raccourcis clavier

| Touche | Action | Touche | Action |
|---|---|---|---|
| Ctrl+N / Ctrl+O | Nouveau / Ouvrir | Ctrl+Maj+O | Ouverture distante rapide |
| Ctrl+S / Ctrl+Maj+S | Enregistrer / Enregistrer sous | Ctrl+W | Fermer |
| Ctrl+Maj+T | Rouvrir l'onglet fermé | Ctrl+Tab | Onglet suivant |
| Ctrl+F / Ctrl+H | Rechercher / Remplacer | Ctrl+Maj+F | Rechercher/remplacer dans un dossier |
| F3 / Maj+F3 | Rechercher le suivant / le précédent | Ctrl+G | Atteindre la ligne |
| Ctrl+D | Dupliquer la sélection | Ctrl+Maj+L | Supprimer la ligne |
| Alt+flèche haut/bas | Déplacer la ligne | Alt+C | Mode de sélection en colonne |
| Ctrl+Maj+D | Ajouter l'occurrence suivante | Alt+F3 | Sélectionner toutes les occurrences |
| Ctrl+/ | Basculer le commentaire | Alt+Maj+F | Mettre en forme le document |
| Ctrl+Maj+[ / ] | Tout replier / Tout déplier | Ctrl+\\ | Fractionner gauche/droite |
| Ctrl+Alt+V | Historique du presse-papiers | Ctrl+J | Insérer un extrait de code |
| Ctrl+Maj+R / P | Enregistrer / Exécuter la macro | Ctrl+Maj+V | Aperçu Markdown |
| Ctrl+Maj+E | Volet Explorateur | Ctrl++ / Ctrl+- / Ctrl+0 | Zoom avant / arrière / taille d'origine |

## Configuration

Les réglages se changent dans **Paramètres** (**Outils > Paramètres**) et s'appliquent immédiatement. **[Réinitialiser]** rétablit les valeurs par défaut.

| Catégorie | Élément | Par défaut |
|---|---|---|
| Général | Thème (Système · Clair · Sombre · Lavande · Menthe · Sépia · Rose · Minuit · Forêt) | Système |
| Général | Langue (Système + 22 langues) | Système |
| Général | Police · Taille de police | Consolas · 10 |
| Général | Largeur de tabulation · Insérer des tabulations | 4 · Activé |
| Général | Retrait automatique | Activé |
| Général | Reprendre la dernière session au démarrage | Activé |
| Général | Utiliser le menu contextuel | Activé par l'installateur |
| Extensions | Utiliser · supprimer les agents IA | Aucun |
| Associations | Extensions ouvertes dans EditOne par double-clic | Aucune |

**Numéros de ligne** · **Afficher les espaces** · **Retour automatique à la ligne** · **Repères de retrait** · **Surligner le même mot** · **Pliage du code** s'activent et se désactivent dans le menu **Affichage**. La taille de la fenêtre, la largeur du volet de gauche et le fractionnement de l'affichage sont restaurés au prochain lancement. **À propos** affiche la version et les licences open source.

## Configuration requise

- Windows 10 ou Windows 11, **64 bits**
- macOS 12 ou ultérieur (Apple silicon · Intel)
- Linux **64 bits** (x86_64) : Ubuntu 22.04, Debian 12 ou ultérieur
- Aucun runtime ni composant supplémentaire n'est nécessaire.
- Les agents IA sont téléchargés à la première utilisation et nécessitent une connexion Internet et un compte auprès du service concerné.

## Mises à jour

EditOne **ne** se met **pas** à jour tout seul. Au démarrage, il vérifie s'il existe une nouvelle version et se contente de vous prévenir ; les nouvelles versions sont publiées manuellement après vérification interne et annoncées sur la [page EditOne](https://kilho.net/editone). Consultez l'[avis sur la politique de mise à jour](https://en.kilho.net/archives/notice/2940).

## Licence

EditOne est un **freeware**. Utilisez-le où vous voulez — à la maison, au travail, à l'école et dans les administrations — sans restriction et gratuitement, et redistribuez-le librement sous sa forme non modifiée. Les licences des composants open source utilisés sont affichées dans **Paramètres > À propos**.

## Liens

- Site web : <https://kilho.net/editone>
- Forum : <https://kilho.top/forum/qna>
- X (Twitter) : <https://www.twitter.com/kilhonet>

© KILHO.NET
