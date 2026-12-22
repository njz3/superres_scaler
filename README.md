# SuperResScaler

Affiche n'importe quelle fenêtre (jeu fenêtré, jeu en « plein écran fenêtré », émulateur…)
étirée en plein écran via un shader, à la manière de [Magpie](https://github.com/Blinue/Magpie),
mais pensé pour les **modes super-résolution des écrans CRT** : 1280x240, 1920x240, 2560x240…

Sur un CRT en 1920x240, l'image physique est en 4:3 mais les pixels sont 6 fois plus hauts
que larges. Un jeu 320x240 (ou 640x480) affiché tel quel n'occupe qu'une bande étroite au
centre de l'écran. SuperResScaler capture la fenêtre et l'étire horizontalement pour remplir
tout l'écran : le jeu retrouve son ratio 4:3 sur le tube.

## Fonctionnement

```
fenêtre du jeu ──► Windows.Graphics.Capture ──► texture D3D11 ──► recadrage
   (reste dessous, garde le focus)                                    │
                                                                      ▼
écran 1920x240 ◄── swap chain flip-model ◄── pixel shader HLSL (Area, Nearest…)
                    fenêtre overlay plein écran, top-most, transparente aux clics
```

- **Capture** : `Windows.Graphics.Capture` (comme Magpie) — fonctionne même si la fenêtre est
  recouverte par l'overlay, sans la bordure jaune sous Windows 11. Un écran entier peut aussi être
  capturé par la **duplication de bureau** DXGI, seule possible sous Windows 10 1809 (voir
  *Méthode de capture*).
- **Rendu** : Direct3D 11 (via [Vortice.Windows](https://github.com/amerkoleci/Vortice.Windows)),
  un triangle plein écran et un pixel shader compilé à l'exécution depuis `Shaders/*.hlsl`.
- **Affichage** : fenêtre popup *layered + transparent + noactivate* couvrant l'écran, swap chain
  flip-model à 3 tampons. Le jeu garde le focus clavier/manette.
- **Cadence** : la boucle de rendu suit l'image capturée, pas l'écran de sortie. Chaque nouvelle
  image est dessinée et présentée dès son arrivée (intervalle de synchro 0), et l'écran de sortie
  montre la dernière à son rafraîchissement, sans déchirement si la VSync est active. Attendre
  d'abord le rafraîchissement de la sortie faisait perdre des images, car ses deux horloges à 60 Hz
  et celle du jeu dérivent l'une de l'autre. Le rendu a aussi la priorité GPU haute (comme OBS),
  pour ne pas attendre derrière un jeu qui occupe la carte.

## Prérequis

- Windows 10 1809 ou plus récent (Windows 11 recommandé : pas de bordure jaune de capture).
  - **1809** (LTSC 2019, celle des bornes) : un écran entier seulement, par duplication de bureau ;
    pas de capture de fenêtre.
  - **1903** : capture d'une fenêtre (`Windows.Graphics.Capture`) ; le curseur est toujours capturé.
  - **2004** : choix du curseur, et la sortie posée sur l'écran capturé est retirée de la capture.
- Une carte graphique Direct3D 11.
- **.NET 8 Desktop Runtime** (x64), déjà présent sur les bornes, pour une build non autonome. Si .NET 8
  manque, l'exe démarre sur une version plus récente installée (9, 10…) : `RollForward` vaut `Major`.
  .NET 8 n'a plus de mises à jour de sécurité depuis le 10 novembre 2026 ; il est gardé parce que les
  bornes l'ont. Le journal indique au démarrage la version de .NET utilisée.
- Pour compiler : SDK .NET 8 ou plus récent.

## Compilation

```bash
dotnet build SuperResScaler.sln -c Release
```

L'exécutable est dans `src/bin/Release/net8.0-windows10.0.22621.0/`.

Exe seul, dépendant du .NET 8 Desktop Runtime (format des archives pour les bornes) :

```bash
dotnet publish src -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true -p:EnableCompressionInSingleFile=false -o publish
```

Version autonome (un seul `.exe` + le dossier `Shaders`, rien à installer sur la borne) :

```bash
dotnet publish src -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o publish
```

## Utilisation

### Interface

Lancé sans paramètre, `SuperResScaler.exe` ouvre une fenêtre organisée comme celle de
[Magpie](https://github.com/Blinue/Magpie) : un menu à gauche, et des pages de réglages en cartes.

| Page | Contenu |
| --- | --- |
| **Accueil** | état de la mise à l'échelle (bouton *Arrêter*), surveillance des profils (interrupteur), raccourci, mise à l'échelle différée (*Démarrer*, puis cliquer sur le jeu), mise à l'échelle d'une fenêtre précise ou d'un écran complet, journal récent |
| **Profils → Par défaut** | réglages utilisés pour toute fenêtre sans profil |
| **Profils → *un jeu*** | les fenêtres auxquelles le profil s'applique, puis tous les réglages de rendu et de capture du jeu |
| **Profils → Nouveau profil** | choisir la fenêtre du jeu en cours (ou saisir son processus), un nom, et les réglages à copier |
| **Paramètres** | zone de notification, surveillance des profils, raccourcis (modifiables), numéros des écrans, dossiers |
| **À propos** | version, code source |

Les changements sont enregistrés immédiatement dans `settings.json` et appliqués en direct si le
profil modifié est celui de la mise à l'échelle en cours. La ligne **Placement** d'un profil
montre où l'image d'une fenêtre ouverte sera affichée avec ses réglages.

### Profils de jeux

Un profil stocke les réglages d'un jeu : shader, affichage, ratio d'aspect, rognage, résolution,
recadrage, etc. Il s'applique aux fenêtres choisies avec les mêmes filtres que BackForceFeeder :

- **Processus** : `game.exe` (le `.exe` est facultatif), jokers `*` et `?` (`game*.exe`),
  alternatives séparées par `|` (`game.exe|game_dx11.exe`) ; insensible à la casse ;
- **Titre de fenêtre** (facultatif) : un texte simple doit être contenu dans le titre ; avec des
  jokers, le motif porte sur tout le titre ; alternatives `|`. Les titres des fenêtres enfants
  comptent aussi (certains émulateurs titrent une fenêtre enfant).

Si plusieurs profils correspondent, celui qui a un filtre de titre l'emporte, puis celui dont le
processus est écrit sans joker.

### Zone de notification et surveillance des profils

Réduire la fenêtre, ou la fermer (réglage *Le bouton Fermer réduit dans la zone de notification*,
activé par défaut), l'envoie dans la zone de notification. SuperResScaler y **surveille les
processus et les titres de fenêtres**, comme BackForceFeeder : dès qu'une fenêtre correspond à un
profil dont la *mise à l'échelle automatique* est activée et qu'elle existe depuis le délai du
profil (1 s par défaut, le temps que le jeu prenne sa taille finale), la mise à l'échelle démarre
avec ce profil. Quand le jeu se ferme, elle s'arrête (et la résolution d'origine revient), puis la
surveillance reprend.

- La recherche a lieu toutes les secondes (*Intervalle entre deux recherches*) ; les petites
  fenêtres (moins de 160x120) et les fenêtres réduites sont ignorées ; si plusieurs fenêtres
  correspondent, la plus grande est choisie.
- Une mise à l'échelle arrêtée à la main (raccourci, bouton) n'est pas relancée tant que la
  fenêtre du jeu reste ouverte.
- Par défaut la surveillance ne tourne que lorsque la fenêtre est réduite ou dans la zone de
  notification (pour pouvoir régler un profil sans déclencher la mise à l'échelle) ; le réglage
  *Surveiller aussi quand cette fenêtre est affichée* la laisse toujours active.
- Clic sur l'icône : ouvrir ; clic droit : surveiller les profils oui/non, arrêter la mise à
  l'échelle, quitter.
- Pour une borne : `SuperResScaler.exe --tray` (ou le réglage *Démarrer dans la zone de
  notification*) au démarrage de Windows, avec un profil par jeu.

### Capturer un écran complet

Au lieu d'une fenêtre, SuperResScaler peut capturer tout un écran (par exemple un jeu qui s'affiche
sur un second écran) et le montrer sur un autre, avec le même ratio d'aspect, les mêmes shaders, le
miroir, le recadrage et le changement de résolution.

- **Une fois** : page *Accueil*, carte *Écran complet*. Les réglages par défaut s'appliquent, et la
  capture dure jusqu'à l'arrêt (bouton ou raccourci).
- **Pour un jeu** : dans son profil, section *Capture*, choisir l'écran dans **Source**. La fenêtre
  du profil, si elle existe, décide alors seulement de la fin : quand le jeu se ferme, la capture
  s'arrête. Le profil garde l'identifiant du moniteur, pas son numéro : il reste valable si Windows
  renumérote les écrans.
- **En ligne de commande** : `--display <écran>`. Seul, il démarre aussitôt ; avec `--process`, il
  attend le jeu et s'arrête avec lui.

Si **Écran de sortie** reste sur *Auto*, l'image part sur un autre écran que celui capturé (le
principal d'abord). S'il n'y a qu'un écran, ou si la sortie est le même écran, la sortie est retirée
de la capture pour ne pas se filmer elle-même.

**Numéros.** Windows ne donne pas accès aux numéros de *Paramètres > Affichage*. Le numéro proposé
est celui du pilote (le `n` de `\\.\DISPLAYn`, comme Hikaruloader), qui peut être différent. Le
bouton **Identifier** affiche le numéro sur chaque écran : s'il ne correspond pas à celui de Windows,
corrigez-le dans *Paramètres > Écrans*. `--display` et `--monitor` acceptent ce numéro ou une partie
du nom du moniteur (`--display DELL`).

### Méthode de capture

Un écran entier se capture de deux façons, au choix dans le profil (*Capture > Méthode de capture
d'un écran*) ou avec `--capture auto|wgc|duplication` :

| | Windows.Graphics.Capture | Duplication de bureau |
| --- | --- | --- |
| Windows | 10 1903 ou plus récent | 8 ou plus récent, donc 10 1809 |
| Fenêtre seule | oui | non : un écran entier |
| Curseur | au choix (2004 et plus) | jamais |
| Changement de mode de l'écran capturé | suivi | suivi (la duplication est rouverte) |
| Écran renuméroté (relecture des modes de l'écran virtuel) | la capture s'arrête | rouverte sur le nouveau `\\.\DISPLAYn` si le pilote graphique tient |
| Source à 60 images/s sur l'écran virtuel, sortie sur l'autre carte (mesuré ici) | 53 images/s livrées par Windows | 59 à 60 images/s |
| Âge d'une image prise par la boucle de rendu (mesuré ici) | < 0,5 ms en moyenne | < 0,5 ms en moyenne |

**Auto** (par défaut) prend `Windows.Graphics.Capture` dès Windows 10 1903, la duplication avant.
Si `Windows.Graphics.Capture` est demandé sur une 1809, la duplication est utilisée, avec un
message. Une fenêtre est toujours capturée par `Windows.Graphics.Capture` : sous 1809, choisir comme
source l'écran entier où est le jeu.

La duplication capture ce que l'écran montre vraiment : une fenêtre posée sur le jeu est capturée
avec lui. Son rendu se fait sur la carte graphique de l'écran capturé. Sur le PC de développement
(Intel + NVIDIA), l'écran virtuel dépend de la carte NVIDIA et la sortie de l'Intel : Windows copie
chaque image de l'une à l'autre. La duplication y tient quand même 59 à 60 images/s depuis que la
boucle de rendu suit la source (en aperçu fenêtré, 40 à 42 avant). Une borne à une seule carte n'a pas
cette copie.

Pour essayer sur un Windows récent le comportement de la 1809, lancer SuperResScaler avec la
variable d'environnement `SUPERRESSCALER_NO_WGC=1` : il fait comme si `Windows.Graphics.Capture`
n'existait pas (auto-test compris).

### Écran virtuel de test

Pour essayer les super-résolutions sans borne ni émulation d'EDID, SuperResScaler peut créer un
**écran virtuel** : un moniteur sans matériel, avec les modes de votre choix, y compris ceux que la
carte graphique refuse (1280x240, 1024x384 à 57,5 Hz…). Un jeu, SetResolution ou SuperResScaler y
basculent comme sur un vrai écran, et la capture suit les changements de mode. L'écran est
invisible : on le voit en le mettant à l'échelle sur un vrai écran, avec shader, ratio d'aspect,
miroir, etc.

- **Page *Écran virtuel*** : *Créer* / *Détruire* (confirmation UAC : il faut les droits
  d'administrateur), *Mettre à l'échelle*, choix de sa résolution, liste de ses modes (ajouter,
  retirer, « modes des bornes »). Modifier les modes ne demande pas de droits : le pilote les relit
  aussitôt.
- **Vignette** : tant que l'écran virtuel existe, une petite image de son contenu s'affiche en haut
  à droite de chaque page, rafraîchie toutes les 0,5 s ; un clic ouvre sa page. Les super-résolutions
  (plus de 2,5 fois plus larges que hautes, comme 1280x240 ou 1024x384) y sont montrées en 4:3, comme
  sur le tube. Elle est copiée par GDI, hors du fil de l'interface : 11 ms pour un écran en
  640x480, 25 ms en 1920x1080 sur le PC de développement, soit 2 à 5 % d'un cœur. Rien n'est
  capturé quand la fenêtre est réduite ou dans la zone de notification.
- **Pour un jeu** : dans son profil, choisir l'écran virtuel comme **Source** (il est marqué
  « (virtuel) » dans les listes).
- **En ligne de commande** : `--virtual-create`, `--virtual-destroy`, `--virtual-modes`,
  `--virtual-add 1024x384@57.5`, `--virtual-remove 1280x240@60`, et `--display virtuel` pour le
  capturer.
- **Depuis un service ou WinRM** (session 0), SuperResScaler ne voit pas les écrans de la session
  de l'utilisateur : `--virtual-modes` y donne l'état du périphérique (créé, en erreur, absent),
  mais pas s'il est affiché.

Le texte de `--help`, `--version`, `--list-modes` et `--virtual-modes` redirigé est écrit comme son lecteur le
décode : un nouveau fichier (`> modes.txt`) en UTF-8 avec BOM (lu correctement par le Bloc-notes et
`Get-Content`), la fin d'un fichier (`>>`) en UTF-8 sans BOM, un tube (`|`, PowerShell) dans la
page de codes de la console, ou la page ANSI sans console (PowerShell par WinRM).

Les modes sont dans `C:\VirtualDisplayDriver\vdd_settings.xml`, l'emplacement où le pilote les lit.
Le premier est celui d'un écran qui vient d'être créé. Le fichier écrit par SuperResScaler n'a pas
de fréquence globale : le pilote ajouterait chacune d'elles à toutes les tailles, ce qui créerait par
exemple un 1920x1080 à 57,5 Hz que les bornes n'ont pas. Les « modes des bornes » ont 512x384 et
1024x384 à 57,5 Hz, comme les scripts `SetCRT*.bat`, et aussi à 60 Hz. Windows arrondit les fréquences : 57,5 Hz
apparaît en 58 (`SetResolution -f 58`). Chaque relecture des modes donne un nouveau `\\.\DISPLAYn`
à l'écran virtuel ; les profils, qui gardent l'identifiant du moniteur, n'en sont pas gênés.

**Créer et détruire gardent le mode des vrais écrans.** Windows garde une configuration d'affichage
par ensemble d'écrans branchés (« PHL + écran virtuel », « PHL seul ») et l'applique dès qu'un écran
apparaît ou disparaît : sans rien faire, détruire l'écran virtuel remettrait le PHL dans le mode
enregistré la dernière fois qu'il était seul, ou dans son mode natif (1920x1080 sur les bornes).
SuperResScaler note donc le mode de chaque vrai écran avant, attend que Windows ait fini (l'écran
virtuel apparu ou disparu, puis plus aucun changement pendant une seconde, 15 s au plus), remet ceux
qu'il a changés et les enregistre pour le nouvel ensemble d'écrans ; le message le dit (« Windows
avait mis PHL en 1920x1080@60 : remis en 640x480@60 »). Un écran qu'une mise à l'échelle a basculé
temporairement est laissé à celle-ci. La relecture des modes, qui fait disparaître l'écran virtuel
un instant, n'est pas concernée.

**Relire les modes relance le pilote.** Pour relire ses modes, le pilote arrête son propre processus :
Windows y voit un plantage et le relance. Une mise à l'échelle de l'écran virtuel s'arrête alors,
avec les deux méthodes de capture (sur le PC de développement, la carte NVIDIA qui rend l'écran
virtuel est même réinitialisée). Surtout, après **cinq relectures en deux minutes environ**, Windows
arrête le périphérique (code 43, « Arrêté par Windows » sur la page). Il faut alors le détruire puis
le recréer, ou redémarrer le PC. Ajouter les modes en une fois (« Modes des bornes ») ne fait qu'une
relecture.

Le pilote est [Virtual Display Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver)
25.7.23 (licence MIT, signé par SignPath Foundation), **intégré à l'exe** sans modification : rien
d'autre à livrer. À la création, ses fichiers sont écrits dans un dossier temporaire après
vérification de leur SHA-256, installés, puis effacés : Windows en garde sa copie. Les originaux et
leur provenance sont dans `src/VirtualDisplayDriver/` (`SOURCE.txt`) ; leurs octets
ne doivent pas changer, le catalogue signé couvre l'INF à l'octet près (d'où le `.gitattributes`).
Détruire l'écran laisse le pilote dans le magasin de pilotes de Windows ; pour l'en retirer aussi
(en administrateur) : `pnputil /enum-drivers` pour trouver le `oemNN.inf` de `mttvdd.inf`, puis
`pnputil /delete-driver oemNN.inf /uninstall`.

### Raccourcis (modifiables dans Paramètres)

| Raccourci | Action |
| --- | --- |
| `Alt+Shift+A` | démarrer la mise à l'échelle de la fenêtre active / l'arrêter |
| `Alt+Shift+S` | shader suivant (enregistré dans le profil) |
| `Alt+Shift+C` | oublier et refaire la détection des bandes noires |

### Ligne de commande (front-end de borne : Attract-Mode, LaunchBox, RocketLauncher…)

Le mode ligne de commande attend la fenêtre, la met à l'échelle, et quitte quand elle se ferme :

```bash
SuperResScaler.exe --process game.exe --wait 60
SuperResScaler.exe --process Supermodel.exe --shader Nearest --autocrop
SuperResScaler.exe --title "Daytona" --crop 0,0,0,16 --delay 3
SuperResScaler.exe --process game.exe --zoom 125 --zoom-center 50,45
SuperResScaler.exe --process game.exe --interlace
SuperResScaler.exe --process game.exe --mode fullscreen --aspect 4:3_letterbox
SuperResScaler.exe --process game.exe --aspect 4:3_crop --barrel --barrel-center 60
SuperResScaler.exe --process game.exe --resolution 1920x240@60
SuperResScaler.exe --process game.exe --mirror-x
SuperResScaler.exe --display 2 --monitor 1 --aspect 4:3
SuperResScaler.exe --display 2 --process game.exe --resolution 1920x240@60
SuperResScaler.exe --display virtuel --capture duplication --aspect 4:3
SuperResScaler.exe --process launcher.exe --persist
SuperResScaler.exe --foreground --delay 3
```

Exemple de lanceur `.bat` :

```bat
start "" "C:\Jeux\MonJeu\game.exe"
"C:\Outils\SuperResScaler\SuperResScaler.exe" --process game.exe --wait 60
```

`SuperResScaler.exe --help` affiche toutes les options, `--list-modes [n]` les modes
d'affichage disponibles (comme `SetResolution LIST`), `--version` une seule ligne
(`SuperResScaler 0.4.7 (64-bit)`), sans rien démarrer ni écrire. Codes de sortie : `0` OK,
`1` option inconnue ou invalide, `2` fenêtre introuvable, `3` échec du démarrage.

> Ne lancez pas en même temps l'interface et le mode ligne de commande : les deux
> utiliseraient les mêmes raccourcis.

## Réglages

| Réglage | Rôle |
| --- | --- |
| **Shader** | filtre de mise à l'échelle (voir ci-dessous) |
| **Affichage** | *Plein écran étiré* ou *Plein écran au ratio (bandes noires)* — voir ci-dessous |
| **Ratio d'aspect** | `original`, `4:3`, `16:9`, `4:3_stretch`, `4:3_crop`… — voir ci-dessous |
| **Rognage** | formats `_crop` : position de la partie gardée, barillet (milieu non déformé, rayon) — voir ci-dessous |
| **Forme de l'écran** | forme physique de l'écran. `auto` : 4:3 pour un mode super-résolution (au plus 600 lignes et plus de 2 fois plus large que haut : 1280x240, 1920x240, 2560x240, 1920x480i…), pixels carrés sinon (écran LCD) |
| **Écran de sortie** | *Auto* = l'écran où se trouve la fenêtre du jeu ; si tout un écran est capturé, un autre que celui-là |
| **Résolution** | mode d'affichage pendant la mise à l'échelle (ex. `1920x240@60`) — voir ci-dessous |
| **Miroir** | retourne toute la sortie pour un projecteur : X (`--mirror-x`) = gauche/droite, projecteur derrière un écran ; Y (`--mirror-y`) = haut/bas, projecteur par le dessus ; X et Y = image tournée de 180° |
| **Entrelacement simulé** | à chaque rafraîchissement, les lignes paires puis impaires de la source (`--interlace`) — voir *Entrelacement simulé* |
| **Source** | la fenêtre du jeu, ou tout un écran (`--display`) — voir *Capturer un écran complet* |
| **Zone client uniquement** | ignore la barre de titre et les bordures |
| **Recadrage** | la partie de l'image mise à l'échelle, de quatre façons au choix (marges en pixels, quatre coins, zoom et centre, rectangle sur l'image) ; elle peut déborder de l'image pour dézoomer — voir *Recadrage* |
| **Recadrage automatique** | retire les bandes noires (jeu 4:3 centré dans une fenêtre plus large). La zone détectée ne fait que grandir pour éviter les sauts lors des scènes sombres |
| **Capturer le curseur** | inclut le pointeur de la souris dans l'image (pas avec la duplication de bureau) |
| **Méthode de capture d'un écran** | *Auto*, `Windows.Graphics.Capture` ou duplication de bureau (`--capture`) — voir *Méthode de capture* |
| **VSync** | synchro verticale (désactivée = tearing autorisé, latence minimale) |
| **Prévisualisation fenêtrée** | affiche le résultat dans une fenêtre (par ex. 1920x240) pour tester sur un écran de PC |

### Recadrage

Le recadrage choisit le **cadre** : la partie de l'image capturée qui est mise à l'échelle. À
l'intérieur de l'image, il zoome ; au-delà (au plus deux fois l'image dans chaque sens), la partie
hors de l'image est noire, ce qui dézoome. Le cadre devient ensuite l'image pour le ratio d'aspect et
l'affichage (bandes noires, `_crop`, barillet, forme 4:3 d'un mode super-résolution) : rien ne change
pour l'écran de sortie. Il se choisit de quatre façons, dans une liste de la page du profil :

| Mode | Réglages | Ligne de commande |
| --- | --- | --- |
| **Marges en pixels** | pixels retirés à gauche, en haut, à droite, en bas ; une valeur négative ajoute du noir de ce côté (au plus la moitié de l'image) | `--crop g,h,d,b` |
| **Quatre coins** | coin haut-gauche et coin bas-droit en % de l'image, de -50 à 150 % | `--frame g,h,d,b` |
| **Zoom et centre** | zoom horizontal et vertical (liés par défaut), de 50 à 800 %, et centre en % de l'image | `--zoom 150` ou `--zoom 150,120`, `--zoom-center x,y` |
| **Rectangle sur l'image** | les coins des *Quatre coins*, tirés à la souris sur une image de la source (la fenêtre choisie dans *Placement*, ou l'écran source), actualisée chaque seconde ; on déplace le cadre en le faisant glisser | — |

- Les curseurs et le rectangle s'appliquent **en direct** pendant la mise à l'échelle ; le réglage
  est enregistré quand on relâche la souris. Changer de mode garde les valeurs des autres modes.
- Les % suivent les changements de résolution du jeu ; les marges en pixels, non.
- L'image du *Rectangle* est une copie GDI de l'écran à l'endroit de la source, hors du fil de
  l'interface : une fenêtre recouverte (par SuperResScaler lui-même, par exemple) ou réduite n'y
  apparaît pas. Rien n'est copié pendant un glissement, ni quand la page est cachée ou la fenêtre
  réduite.
- Le recadrage s'applique après la zone client et le recadrage automatique des bandes noires. Les
  marges positives découpent la source avant la détection des bandes noires.
- Le noir ajouté passe par une texture de la taille du cadre : les shaders ne changent pas et
  voient une image bordée de noir.

### Entrelacement simulé

Quand la source a bien plus de lignes que l'écran (un jeu en 640x480 sur un mode 1920x240), la
réduction fond deux lignes en une : un trait d'un pixel de haut, comme dans du texte, devient gris.
L'entrelacement simulé montre à chaque rafraîchissement une ligne sur deux de la source, les paires
puis les impaires, chaque trame mise à l'échelle sur toute l'image : le trait reste à plein contraste
une image sur deux.

- Seulement quand la source (après recadrage) a plus de lignes que l'image à l'écran : sinon toutes
  ses lignes s'affichent déjà, et l'option est sans effet. Comme le jeu peut changer de résolution,
  c'est décidé à chaque image ; la carte *Placement* l'indique et le journal note le passage
  (« Simulated interlace on: 480 source lines on 240 »).
- Sur un mode progressif, les deux trames tombent sur les mêmes lignes du tube : contrairement à un
  vrai 480i, il n'y a pas de lignes en plus, et les détails fins scintillent à 30 Hz. C'est à essayer
  selon le jeu.
- La sortie est alors redessinée à chaque rafraîchissement de l'écran, avec la dernière image
  capturée, même quand le jeu n'en envoie pas de nouvelle. Si DXGI ne peut pas attendre le
  rafraîchissement de cet écran, une minuterie à 60 Hz le remplace (le journal le dit).
- La trame est extraite avant le shader : les shaders ne changent pas et reçoivent une image deux
  fois moins haute. Le recadrage, le ratio, le miroir et le barillet s'appliquent comme sans.
- Mesuré sur le PC de développement, fenêtre de prévisualisation et image fixe de 480 lignes : 57,5
  à 58,3 présentations par seconde en 1920x240 ; 0 en 1920x480, où l'option est sans effet.

### Ratio d'aspect et bandes noires

Le placement se fait en deux étapes :

1. **le cadre** (la forme du *Ratio d'aspect*, ou celle de la fenêtre pour `original`) remplit
   l'écran (*Plein écran étiré*, `--mode stretch`) ou garde sa forme sur l'écran physique
   avec des bandes noires (*Plein écran au ratio*, `--mode aspect`) ;
2. **l'image dans le cadre**, selon le format :

| Ratio d'aspect | Image dans le cadre |
| --- | --- |
| `original` | le cadre a la forme de la fenêtre (taille en pixels, pixels carrés) |
| `4:3`, `16:9`, `5:4`… (= `4:3_letterbox`) | entière, à sa propre forme, bandes noires là où les formes diffèrent (en parts du cadre) |
| `4:3_stretch`, `16:9_stretch`… | remplit le cadre, déformée (ex. un jeu 256x224 affiché en 4:3) |
| `4:3_crop`, `16:9_crop`… | remplit le cadre à sa forme, ce qui dépasse est coupé (côtés si l'image est plus large, haut et bas sinon) |

Les noms en majuscules (`4:3_LETTERBOX`, `16:9_STRETCH`, `4:3_CROP`…) sont acceptés tels quels,
et tout ratio fonctionne (`5:4_crop`, `8:7_stretch`…).

**Rognage** (formats `_crop`) :

- **position** : -100 garde la gauche (ou le haut), 0 le milieu, 100 la droite (ou le bas) ;
- **barillet** : au lieu de couper, garde le milieu tel quel (même échelle et même partie de
  l'image que le rognage simple) et comprime les parties coupées sur les bords, comme une image
  enroulée sur un cylindre vu de face : toute l'image reste visible. *Milieu non déformé* = largeur
  du milieu en % du cadre (défaut 60, 100 = rognage simple) ; *rayon* = rayon du cylindre en % du
  cadre (défaut 50 : petit, la courbure se concentre au bord ; grand, compression presque
  uniforme). Rendu en bande de quadrilatères texturés (64 pas par bord).

Le calcul tient compte de la **forme physique de l'écran** : en
1920x240 sur un CRT 4:3, chaque pixel est 6 fois plus haut que large, sinon un jeu 4:3 « au
ratio » n'occuperait que 320 pixels de large au centre.

Exemples sur un CRT en 1920x240 (*Forme de l'écran* `auto`) :

| Fenêtre source | Affichage | Ratio d'aspect | Résultat |
| --- | --- | --- | --- |
| 640x480 | étiré ou au ratio | `original` ou `4:3` | plein écran (4:3) |
| 1280x720 | au ratio | `original` | 1920x180, bandes en haut et en bas |
| 1280x720 | étiré | `4:3` | 1920x180, bandes en haut et en bas |
| 1280x720 | étiré | `4:3_stretch` | plein écran, image 16:9 écrasée en 4:3 |
| 1280x720 | étiré | `4:3_crop` | plein écran, colonnes 160 à 1119 gardées |
| 1280x720 | étiré | `4:3_crop` + barillet | plein écran, toute l'image, bords comprimés |
| 256x224 | au ratio | `original` ou `4:3` | 2194x240 sur 2560x240, bandes sur les côtés (forme 8:7) |
| 256x224 | au ratio | `4:3_stretch` | plein écran (4:3) |
| 640x480 | au ratio | `16:9` | 1440x180 au centre, bandes tout autour |

### Changement de résolution

Comme `SetResolution.exe -w 1920 -h 240 -f 60`, le réglage **Résolution** (`--resolution`)
passe l'écran de sortie dans un mode d'affichage quand la mise à l'échelle démarre, puis
**remet la résolution d'origine du bureau** quand elle s'arrête : fermeture du jeu, raccourci,
bouton *Arrêter* ou sortie de SuperResScaler.

- Formats : `1920x240`, `1920x240@60`, `1280x480i` (entrelacé), `1280x480p@30`. Le mode choisi
  est le plus proche parmi ceux du pilote : même taille, progressif d'abord si rien n'est précisé,
  fréquence demandée à ±1 Hz (modes 59,94 Hz), sinon la fréquence actuelle, puis 60 Hz, 32 bits.
- La liste de l'interface et `--list-modes` montrent les modes du pilote (CRT Emudriver /
  Switchres doivent les avoir installés).
- Le changement est temporaire (`CDS_FULLSCREEN`, rien n'est écrit dans le registre). Si le
  retour au mode d'origine échoue, Windows reprend le mode enregistré dans le registre.
- Ignoré en *Prévisualisation fenêtrée*. Un changement pendant la mise à l'échelle s'applique au
  démarrage suivant.

Quand une fenêtre est sélectionnée, la ligne **Placement** de l'interface indique où l'image
sera affichée avec les réglages en cours.

Les réglages sont dans `settings.json` à côté de l'exécutable (ou dans
`%AppData%\SuperResScaler` si le dossier n'est pas accessible en écriture), avec le journal
`SuperResScaler.log`. Exemple de profil, tel que l'interface l'écrit :

```json
{
  "Profiles": [
    {
      "Name": "Daytona USA 2",
      "ProcessName": "Supermodel.exe",
      "WindowTitle": "Daytona",
      "AutoScale": true,
      "AutoScaleDelay": 1,
      "Shader": "Nearest",
      "Mode": "KeepAspect",
      "AspectRatio": "4:3",
      "Resolution": "1920x240@60"
    }
  ],
  "AutoScaleEnabled": true,
  "WatchWhileVisible": false,
  "WatchIntervalMs": 1000,
  "StartInTray": true,
  "CloseToTray": true
}
```

Les réglages absents d'un profil prennent leur valeur par défaut.

## Shaders

| Shader | Usage |
| --- | --- |
| **Area** (défaut) | moyenne exacte de la zone couverte : net en agrandissement, lignes moyennées en réduction (480 → 240) |
| **Nearest** | plus proche voisin, le plus net ; idéal en super-résolution pour une source 240 lignes |
| **LinearX_NearestY** | lissé horizontalement, lignes nettes : rendu « analogique » du CRT |
| **SharpBilinear** | pixels nets avec transitions douces aux ratios non entiers |
| **Bilinear** | lissage simple |
| **CatmullRom** | bicubique, pour la 3D / la vidéo |
| **Lanczos3** | le plus net des filtres lissés, pour la 3D |

Pour écrire son propre shader, voir [Shaders/README.md](src/Shaders/README.md).

## Tests

Tests unitaires (calcul du placement et des ratios) :

```bash
dotnet test SuperResScaler.sln
```

Auto-test de bout en bout :

```bash
SuperResScaler.exe --selftest C:\temp\srs-test
SuperResScaler.exe --selftest C:\temp\srs-test --selftest-overlay
```

Affiche une mire 320x240 encadrée de bandes noires, la capture, vérifie la détection des
bandes, rend chaque shader en 1920x240 et 1280x240, rend les formats d'aspect (bandes noires,
`_stretch`, `_crop`, barillet) en vérifiant des pixels précis, demande au pilote s'il accepte les
modes d'affichage sans les appliquer (`CDS_TEST`), lance une vraie session en prévisualisation
(et en plein écran avec `--selftest-overlay`, ~2 s) et vérifie les pixels affichés.
Il capture aussi l'écran entier où se trouve la mire, avec chaque méthode que ce Windows possède
(`Windows.Graphics.Capture` et la duplication de bureau), y retrouve celle-ci et lance une session
dont la sortie est sur cet écran ; de cette capture, seul le rectangle de la mire est enregistré.
Sous Windows 10 1809, la mire est découpée dans la capture de son écran par duplication, et les
sessions sur une fenêtre sont sautées (`SKIP`). Résultats dans `selftest.txt` + images PNG.

## Limites

- Les jeux en **plein écran exclusif** ne peuvent pas être capturés : utiliser le mode fenêtré
  ou « plein écran fenêtré / borderless » du jeu.
- La capture d'un **écran complet** ne garantit pas non plus le plein écran exclusif (selon la
  version de Windows et le jeu) : préférer le mode borderless. L'écran capturé doit faire partie du
  bureau étendu (pas désactivé, pas en duplication).
- Sous **Windows 10**, l'écran capturé par `Windows.Graphics.Capture` porte un liseré jaune
  imposé par le système (pas avec la duplication de bureau).
- Sous **Windows 10 1809**, seul un écran entier se capture (duplication de bureau, sans curseur).
- Une fenêtre **réduite** n'est pas capturée (l'overlay se masque jusqu'à sa restauration).
- Les **clics souris** traversent l'overlay et atteignent ce qui se trouve dessous aux mêmes
  coordonnées écran : ils ne sont pas remappés vers la position dans le jeu. Clavier et manettes
  ne sont pas concernés (le jeu garde le focus).
- La capture ajoute au plus une image de latence : la dernière image présentée attend le prochain
  rafraîchissement de l'écran de sortie.
- Toutes les 10 s pendant la mise à l'échelle, le journal donne une ligne `Capture: …` :
  - les images produites par la source (le jeu) ;
  - celles prises, et celles jamais affichées, remplacées par une plus récente avant d'être prises ;
  - les présentations ;
  - l'âge des images quand elles sont prises.
  Les images sources viennent du compteur de la duplication, ou des images reçues de WGC.
- Mesuré sur le PC de développement, avec une source qui présente 60 images/s sur l'écran virtuel :
  - duplication en 640x480 : 59,8 images/s produites, toutes affichées (57,9 avec l'ancienne boucle,
    qui attendait l'écran de sortie) ;
  - duplication en 1920x1080 : 59,3 sur 59,6 ;
  - aperçu fenêtré : 59,6 au lieu de 40,6 ;
  - âge moyen des images quand elles sont prises : moins de 0,5 ms ;
  - avec `Windows.Graphics.Capture`, Windows ne livre que 53 images/s sur ce portable à deux cartes,
    toutes affichées.
- Le contenu protégé (DRM) apparaît noir.

## Organisation du code

```
src/                          projet SuperResScaler (SuperResScaler.csproj)
  Program.cs                  point d'entrée (interface, ligne de commande, auto-test)
  App/ScalerController.cs     démarrage/arrêt, raccourcis, démarrage auto des profils
  App/HeadlessContext.cs      mode ligne de commande
  App/ProfileWatcher.cs       surveillance des processus et fenêtres (zone de notification)
  App/CommandLineOptions.cs   analyse des arguments
  App/SelfTest.cs             auto-test de bout en bout
  Engine/ScalingSession.cs    thread de rendu : capture -> shader -> présentation
  Engine/OverlayWindow.cs     fenêtre overlay (plein écran click-through ou prévisualisation)
  Engine/Geometry.cs          zone source, cadre du recadrage, placement (formats d'aspect, barillet)
  Native/DisplayModes.cs      modes d'affichage, changement et retour à la résolution d'origine
  Native/SetupApi.cs          création et suppression d'un périphérique racine (comme devcon)
  VirtualDisplay/             écran virtuel : pilote embarqué, création/destruction élevée, modes,
                              modes des vrais écrans gardés à la création et à la destruction
  VirtualDisplayDriver/       pilote Virtual Display Driver signé, embarqué dans l'exe (SOURCE.txt)
  Engine/BlackBarDetector.cs  détection des bandes noires
  Engine/CaptureStatistics.cs images capturées par seconde et leur âge, dans le journal
  Capture/CaptureMethod.cs    choix de la méthode de capture selon la version de Windows
  Capture/CapturedFrame.cs    image capturée, source d'images commune aux deux méthodes
  Capture/FrameCapture.cs     Windows.Graphics.Capture (fenêtre ou écran, Windows 10 1903+)
  Capture/DuplicationCapture.cs  duplication de bureau DXGI (écran entier, Windows 10 1809)
  Capture/WinRTInterop.cs     ponts WinRT <-> D3D11
  Capture/ScreenSnapshot.cs   petite copie GDI d'un écran (vignette de l'écran virtuel, image du recadrage)
  Rendering/Renderer.cs       device D3D11, compilation et exécution des shaders, cadre bordé de noir
  Rendering/SwapChainPresenter.cs  swap chain flip-model, présentation sans attente du rafraîchissement
  Rendering/GpuPriority.cs    priorité GPU du rendu (classe haute, comme OBS)
  Config/                     options, profils, settings.json
  UI/MainForm.cs              fenêtre façon Magpie : navigation, pages, zone de notification
  UI/Pages/                   Accueil, Écran virtuel, profil (par défaut ou jeu), Paramètres, À propos
  UI/Controls.cs, Dialogs.cs  cartes de réglages, interrupteurs, curseurs, raccourcis, Nouveau profil
  UI/FrameEditor.cs           rectangle du recadrage tiré à la souris sur une image de la source
  UI/DisplayIdentifier.cs     bouton Identifier : grand numéro sur chaque écran
  UI/VirtualDisplayThumbnail.cs  vignette de l'écran virtuel, en haut à droite des pages
  Shaders/                    shaders HLSL (copiés à côté de l'exécutable)
tests/SuperResScaler.Tests/   tests unitaires xUnit (placement, ratios, barillet, modes d'affichage, profils,
                              écran virtuel : modes, vdd_settings.xml, pilote embarqué intact, vignette ;
                              statistiques de capture ; recadrage : modes, limites, ligne de commande)
```
