# Suivi des demandes et du développement

Dépôt `superres_scaler` (https://github.com/njz3/superres_scaler.git), branche `main`, à jour sur `4bbda5a`
(version 0.4.1, release du 13/11). Identité git locale : `Benjamin <benjamin.maurin@gmail.com>`.

Légende : ✅ fait et vérifié · 🔄 en cours · ⏳ à faire · ⚠️ fait, non vérifié

## Demandes

| # | Date | Demande | État |
|--:|:--|:--|:--|
| 1 | 23/10 | Pull, compiler une release, archive dans `dev/release` | ✅ 0.1.0 (`d62ac1d`), version autonome de 53 Mo |
| 2 | 26/10 | Pull, compiler une release, archive dans `dev/release` | ✅ 0.2.1 (`2f76561`) ; archive autonome remplacée ensuite (demandes 4 et 5) |
| 3 | 26/10 | Pourquoi l'exécutable fait presque 50 Mo ? | ✅ runtime .NET embarqué, voir journal |
| 4 | 26/10 | N'archiver que l'exécutable ; le PC devra avoir .NET 10 Desktop installé | ✅ exe dépendant de .NET + dossier `Shaders/` (indispensable), 7,6 Mo |
| 5 | 26/10 | Pas de PDB dans l'archive | ✅ |
| 6 | 26/10 | Mettre ces notes dans le fichier de suivi | ✅ ce fichier |
| 7 | 10/11 | Pull ; options de miroir X/Y de la sortie (projection) | ⚠️ fait : rendu vérifié hors écran (12 combinaisons), pas essayé sur un projecteur |
| 8 | 10/11 | Capturer un écran complet et l'afficher sur un autre, avec la numérotation de Windows | ⚠️ fait : capture, session et exclusion vérifiées par l'auto-test sur un seul écran ; pas essayé avec deux écrans ni sur une borne, numéro égal à celui de Windows non vérifiable automatiquement |
| 9 | 10/11 | Faire une release | ⚠️ 0.3.0 (`2230d17` + numéro de version), 145 tests OK ; auto-test 40/44 : les 4 contrôles qui lisent l'écran voient une image assombrie (×0,55), cause non identifiée, le même code passait 44/44 peu avant |
| 10 | 12/11 | Refaire l'archive 0.3.0 au format du 26/10 (exe dépendant de .NET + `Shaders/`, sans PDB) | ✅ `58b34cb`, 7,2 Mo, 145 tests, auto-test 44/44 ; l'archive autonome du 10/11 est laissée en place |
| 11 | 12/11 | Y a-t-il des choses à commiter localement ? | ✅ rien : arbre propre, `main` = `origin/main` |
| 12 | 13/11 | Écran virtuel dans SuperResScaler : créer, détruire, ajouter des modes, le capturer et l'afficher sur un autre écran avec shader, ratio… ; pilote embarqué dans l'exe | ⚠️ fait : 168 tests ; sur ce PC, créer/détruire (UAC), ajout/retrait de modes à chaud, capture suivant 640x480 → 1280x240 → 1024x384 ; pas essayé sur une borne |
| 13 | 13/11 | Vignette de l'écran virtuel en haut à droite, rafraîchie toutes les 0,5 s ; coût et retard de la capture ; un jeu TeknoParrot en 1920x1080 sur l'écran virtuel, affiché en 1280x240 sur le CRT ? | ⚠️ vignette faite et mesurée sur ce PC (177 tests), statistiques de capture dans le journal ; jeu TeknoParrot pas essayé |
| 14 | 13/11 | Capture par duplication de bureau pour Windows 10 1809 (écran virtuel des bornes), et choix de la méthode de capture sur un Windows plus récent | ⚠️ fait : 192 tests, auto-test complet ici et en mode 1809 simulé (`SUPERRESSCALER_NO_WGC=1`) ; pas essayé sur une vraie 1809 |
| 15 | 13/11 | Relancer l'écran virtuel arrêté (code 43) ; commit et push ; répondre à Image borne et lui demander d'essayer l'écran virtuel avec les jeux Raw Thrills | ⚠️ écran détruit puis recréé (UAC), actif ; demandes 12 à 14 commitées et poussées (`a2c6933`) ; version de test autonome ; message envoyé (réception non confirmée), essai à faire côté borne |
| 16 | 13/11 | Pas la peine d'inclure .NET 10 dans l'archive, il sera installé sur le PC | ✅ archive de test refaite au format du 26/10 (exe dépendant de .NET + `Shaders/`), 7,1 Mo, auto-test complet ; l'archive autonome est supprimée |
| 17 | 13/11 | Publier le correctif de l'auto-test pour la borne (aperçu trop large pour un écran de 640) | ✅ `26d22d7` poussé ; vérifié sur Racecab1 avec la version .NET 8 (`a4f623b`) : aperçu de 560x240, contrôle passé |
| 18 | 13/11 | Passer en .NET 8 : les bornes l'ont déjà | ⚠️ fait : `net8.0-windows10.0.22621.0` et `RollForward` `Major` ; 195 tests, auto-test complet de l'exe (normal et 1809 simulé), interface rendue sous .NET 8.0.34 ; sortie console corrigée ; auto-test complet sur Racecab1 sous .NET 8.0.30 (demande 19) |
| 19 | 13/11 | Publier la version .NET 8 pour la borne | ✅ `a4f623b` poussé, archive `ga4f623b` (7,4 Mo). Sur Racecab1 (1809, .NET 8.0.30 déjà installé), d'après Image borne : auto-test 42 PASS, 1 SKIP, « ALL TESTS PASSED ». Écran virtuel et jeux Raw Thrills à essayer |
| 20 | 13/11 | Supprimer le dossier `g26d22d7` (exe .NET 10) resté dans `releases` | ✅ mis à la corbeille ; restent les archives 0.2.1, 0.3.0 et la version de test `ga4f623b` |
| 21 | 13/11 | Faire une release et demander à Image borne de la déployer | ✅ 0.4.0 (`f50e6f6` + numéro de version), exe dépendant de .NET 8 + `Shaders/`, 7,4 Mo ; 195 tests, auto-test complet sur une copie. Déployée par Image borne sur Racecab1 et Racecab2 dans `C:\Racecab\Utils\superres` (SHA-256 vérifié, `--help` démarre sur .NET 8.0.30) ; `settings.json` du 24/10 gardé ; 0.2.1 sauvegardée dans `C:\Racecab\_sauvegardes\superres-0.2.1-avant-0.4.0-20261113`. Aucun lanceur n'appelle encore SuperResScaler |
| 22 | 13/11 | Retirer des bornes le `README.md` et le `RELEASE.txt` de la 0.2.1, restés dans `C:\Racecab\Utils\superres` | 🔄 demandé à Image borne (ils restent dans la sauvegarde de la 0.2.1) ; pour la ligne « started on » du journal, `--virtual-modes` (lecture seule) : `--help` et `--list-modes` s'arrêtent avant d'ouvrir le journal |
| 23 | 13/11 | Optimiser capture et affichage pour rester à 60 i/s quand le jeu tourne à 60 (une image de retard acceptable, pas de perte d'images) | ⚠️ boucle de rendu au rythme de la source, présentation sans attente du rafraîchissement, priorité GPU haute ; mesuré ici avec une source à 60 i/s : 59,8 sur 59,8 en duplication (57,9 avant), 59,6 en aperçu (40,6 avant) ; 195 tests, auto-tests complets ; `4bbda5a`, pas encore essayé sur une borne |
| 24 | 13/11 | Faire une release 0.4.1 et demander à Image borne de la déployer | ✅ déployée sur les deux bornes, 60 i/s sans perte en démo ; en course, pertes sous charge GPU (journal) ; 0.4.1 (`4bbda5a` + numéro de version), exe dépendant de .NET 8 + `Shaders/`, 7,4 Mo ; 195 tests, auto-test sur une copie (normal, 1809 simulé, plein écran) ; déploiement demandé à Image borne |
| 25 | 13/11 | Sur les bornes, détruire l'écran virtuel a mis le PHL en 1920x1080 : pourquoi ? Puis : que « Détruire » remette les autres écrans dans leur mode d'avant | ⚠️ cause : Windows applique la configuration qu'il garde pour « PHL seul » ; « Créer » et « Détruire » notent le mode des vrais écrans, puis le remettent et l'enregistrent ; 197 tests ; essayé ici dans les deux sens (UAC), pas sur une borne ; `6af3747`, poussé |
| 26 | 13/11 | Faire une release 0.4.2 et demander à Image borne de la déployer | ✅ déployée sur les deux bornes, « started on .NET 8.0.30 » vérifié ; 0.4.2 (`6af3747` + numéro de version), exe dépendant de .NET 8 + `Shaders/`, 7,4 Mo ; 197 tests, auto-test sur une copie (normal, 1809 simulé, plein écran) ; installée par Image borne sur les deux bornes (SHA-256 vérifié, 0.4.1 sauvegardée) ; l'écran virtuel n'est plus sur les bornes |
| 27 | 17/11 | Faire du ménage | ✅ mémoire de la session mise à jour, fichiers temporaires supprimés (~830 Mo) ; `releases` : ne restent que l'archive 0.4.2 et un dossier déplié qui n'est pas de cette session (laissé) |
| 28 | 20/11 | Ajouter des modes entrelacés à l'écran virtuel (1280x480i, 1024x768i, 1280x960i, 1920x1080i) ? | ✅ réponse : impossible avec Virtual Display Driver, qui crée tous ses modes en progressif et dont `vdd_settings.xml` n'a pas d'option d'entrelacement ; IddCx ne dit pas si Windows l'accepterait ; les mêmes tailles existent en progressif |
| 29 | 20/11 | Résolutions disponibles sur l'écran virtuel | ✅ 10 modes dans `vdd_settings.xml` ; l'écran virtuel n'existe plus sur ce PC (pas retiré par cette session) |
| 30 | 20/11 | Patcher les pilotes NVIDIA récents pour sortir de l'entrelacé ? | ✅ réponse : sur Pascal, entrelacé jusqu'au pilote 537.58 (rapport d'utilisateur, forum NVIDIA) ; patcher `nvlddmkm.sys` casse sa signature ; Turing et suivants : pas d'entrelacé sous Windows. Image borne : pilote 582.66 sur les deux bornes, PHL débranché, écran virtuel seul écran actif (1920x240) |
| 31 | 23/11 | Ajouter 1024x384 et 512x384 à 60 Hz à l'écran virtuel | ✅ ajoutés au `vdd_settings.xml` de ce PC (12 modes), pris en compte à la prochaine création ; bornes non modifiées |
| 32 | 23/11 | Commit, push et release (sans changement de code, au choix de l'utilisateur) | ✅ `4ee9df0` poussé ; 0.4.3 (`4ee9df0` + numéro de version), même code que la 0.4.2, 7,4 Mo ; 197 tests, auto-tests sur une copie ; pas de déploiement demandé |
| 33 | 23/11 | Recadrage par curseurs : coin haut-gauche et coin bas-droit, dans l'image ou en dehors (zoom, dézoom) ; proposer plusieurs façons | ✅ quatre façons proposées : quatre coins, zoom et centre, marges négatives, rectangle sur une image |
| 34 | 23/11 | L'affichage vers un moniteur en super-résolution restera-t-il possible ? | ✅ oui : le recadrage ne choisit que la partie de la source ; forme 4:3 auto, ratio, shaders, miroir et résolution inchangés |
| 35 | 23/11 | Faire les quatre modes de recadrage, au choix dans une liste | ⚠️ liste « Recadrage » (marges en pixels, quatre coins, zoom et centre, rectangle sur l'image), cadre bordé de noir au-delà de l'image, appliqué en direct ; `--crop` négatif, `--frame`, `--zoom`, `--zoom-center` ; 212 tests, auto-test 60/60 avec 4 cas de cadre rendus ; carte vérifiée hors écran ; pas essayé à la main ni sur une borne ; commité et poussé le 23/11 |
| 36 | 23/11 | Actualiser automatiquement l'image du rectangle, toutes les secondes ; un entrelacement simulé (lignes décalées une image sur deux) pour mieux lire le texte ? | ⚠️ image actualisée chaque seconde hors du fil de l'interface (bouton retiré) ; 212 tests ; pas vu en vrai (l'exe Debug lancé par l'utilisateur à 13:17 bloquait la compilation, faite dans un autre dossier) ; entrelacement : réponse donnée, rien de fait |
| 37 | 23/11 | Faire l'entrelacement simulé | ⚠️ option « Entrelacement simulé » (`--interlace`) : lignes paires puis impaires de la source, une trame par rafraîchissement ; 213 tests, auto-test 62/62 (les deux trames vérifiées au pixel) ; session réelle sur une fenêtre de test fixe : 57,5 à 58,3 présentations/s avec, 0 sans ; pas essayé sur un jeu ni sur une borne ; commité et poussé le 23/11 |
| 38 | 23/11 | Déplacer tout le contenu de `src/SuperResScaler` un niveau au-dessus | ⚠️ projet maintenant dans `src/` (`src/SuperResScaler.csproj`), déplacé avec `git mv` (historique gardé), `bin/` et `obj/` aussi ; solution, référence des tests, `.gitattributes` du pilote, README et procédure de release mis à jour ; octets du pilote vérifiés identiques ; `b178438`, poussé |
| 39 | 23/11 | L'entrelacement ne devrait pas être activable si la destination a plus de lignes que la source | ⚠️ oui : il ne s'applique que si la source (après recadrage) a plus de lignes que l'image à l'écran, décidé à chaque image ; la boucle suit cet état (plus de redessin à vide) ; carte Placement et journal le disent ; 221 tests, auto-test 63/63 (trames vérifiées en 1920x120, sans effet en 1920x240) ; session réelle 480 lignes : 58,1 présentations/s en 1920x240, 0,1 en 1920x480 ; commité et poussé le 23/11 |
| 40 | 23/11 | Ne plus citer linuxloader dans l'option Ratio d'aspect, ni dans les remerciements (l'utilisateur est l'auteur de cette fonction dans linuxloader) | ✅ carte « Ratio d'aspect » et carte des remerciements de la page À propos modifiées ; 221 tests ; commité et poussé le 23/11 |
| 41 | 23/11 | Retirer aussi linuxloader du README et de l'aide de `--aspect` | ✅ sections Réglages et Ratio d'aspect du README, arborescence, aide `--aspect` ; restent des commentaires du code et l'historique de NOTES.md ; 221 tests ; commité et poussé le 23/11 |
| 42 | 23/11 | Faire une release 0.4.4 et demander à Image borne de la déployer | ✅ déployée sur les deux bornes, « started on .NET 8.0.30 » vérifié ; 0.4.4 (`a63d18d` + numéro de version) : recadrage en quatre modes, entrelacement simulé ; exe dépendant de .NET 8 + `Shaders/`, 7,4 Mo ; 221 tests, auto-test sur une copie (normal, 1809 simulé, plein écran) ; `0a0398d` |
| 43 | 23/11 | Corriger les deux défauts de `--virtual-modes` vus par WinRM : état de l'écran virtuel faux en session 0, accents en double encodage | ⚠️ en session 0, l'état dit que l'affichage n'est pas vérifiable d'ici ; sortie redirigée écrite comme son lecteur la décode (fichier neuf : UTF-8 avec BOM ; ajout : sans BOM ; tube : page de la console, ANSI sans console) ; 223 tests ; essais réels : fichier, ajout, tube Windows PowerShell 5.1 en console 850 et pwsh ; pas essayé en session 0 ni par WinRM ; commité et poussé le 23/11 |
| 44 | 24/11 | 1024x384 et 512x384 à 60 Hz sont-ils dans les modes par défaut de l'écran virtuel ? Puis : les ajouter | ✅ ils n'y étaient qu'à 57,5 Hz ; ajoutés juste après (1024x384@60, 512x384@60) dans `CabinetModes`, utilisés à la création d'un `vdd_settings.xml` et par « Modes des bornes » ; carte et README mis à jour ; 223 tests ; commité et poussé le 24/11 |
| 45 | 24/11 | Faire une release 0.4.5 et demander à Image borne de la déployer | ⚠️ 0.4.5 (`76f9e22` + numéro de version) : `--virtual-modes` juste en session 0 et accents de la sortie redirigée, 512x384 et 1024x384 à 60 Hz dans les modes par défaut ; exe dépendant de .NET 8 + `Shaders/`, 7,4 Mo ; 223 tests, auto-test sur une copie (normal, 1809 simulé, plein écran) ; déploiement demandé à Image borne |
| 46 | 24/11 | Pourquoi une ligne vide en tête du fichier ? Puis : la retirer | ⚠️ elle sert dans une console (cmd n'attend pas un exe fenêtré et réaffiche son invite avant le texte), pas dans un fichier ou un tube : retirée des sorties redirigées, gardée pour la console ; `> fichier` commence par le BOM puis « Modes de … » ; 223 tests ; pas dans la 0.4.5 ; commité et poussé le 24/11 |
| 47 | 24/11 | Faire une release 0.4.6 et demander à Image borne de la déployer | ⚠️ posée sur Racecab2 (« started on .NET 8.0.30 », accents et état en session 0 vérifiés par WinRM), Racecab1 à suivre ; 0.4.6 (`6485c67` + numéro de version) : comme la 0.4.5, sans la ligne vide en tête des sorties redirigées ; exe dépendant de .NET 8 + `Shaders/`, 7,4 Mo ; 223 tests, auto-test sur une copie (normal, 1809 simulé, plein écran) ; à poser à la place de la 0.4.5 si elle ne l'est pas encore ; `57a5d93` |
| 48 | 22/12 | Publier une release sur GitHub, pour que le script de mise à jour de l'image des bornes la trouve | ✅ 0.4.7 publiée (tag `v0.4.7-20261222-g38d9928`, « Latest »), SHA-256 affiché par GitHub égal à celui du fichier local ; pas encore posée sur une borne ; contenu : option `--version` (une ligne, code 0, rien n'est démarré ni écrit) ; numéro de version commité avant la compilation, pour que le nom de l'archive, le tag et l'exe désignent le même commit ; 224 tests |
| 49 | 22/12 | Écrire les règles de publication dans un `CLAUDE.md` | ✅ section « Publication » : archive, ordre à suivre, notes de release, fichiers à ne pas toucher, avec la raison de chaque règle ; aucune donnée privée |

## Releases

Archives dans `E:\Arcade\emulateurs\dev\release`, nommées
`superres-scaler-v<version>-<AAAAMMJJ>-git-<commit>-win-x64.zip`.

| Date | Version | Commit | Type | Contenu | Taille | Vérification |
|:--|:--|:--|:--|:--|--:|:--|
| 23/10 | 0.1.0 | `d62ac1d` | autonome (runtime embarqué) | exe, `Shaders/`, `README.md`, PDB | 53 Mo | 78/78 tests, auto-test OK |
| 26/10 | 0.2.1 | `2f76561` | dépend du .NET 10 Desktop Runtime | exe, `Shaders/` | 7,6 Mo | 100/100 tests, auto-test 25/25 |
| 10/11 | 0.3.0 | `2230d17` | autonome (runtime embarqué), sur l'autre PC dans `emulateurs\releases` | exe, `Shaders/`, `settings.json`, `README.md`, `RELEASE.txt` | 50,7 Mo | 145/145 tests, auto-test 40/44 (demande 9) |
| 12/11 | 0.3.0 | `58b34cb` | dépend du .NET 10 Desktop Runtime | exe, `Shaders/` | 7,2 Mo | 145/145 tests, auto-test 44/44 |
| 13/11 | 0.3.0+a4f623b (test) | `a4f623b` | dépend du .NET 8 Desktop Runtime (ou plus récent), sur ce PC dans `emulateurs\releases` (`superres-scaler-0.3.0-20261113-ga4f623b-njz3-windows-x64.zip`) | exe, `Shaders/` | 7,4 Mo | 195/195 tests ; auto-test complet sur une copie sous .NET 8.0.34, en mode normal et en mode 1809 simulé |
| 13/11 | 0.4.0 | `f50e6f6` + numéro de version | dépend du .NET 8 Desktop Runtime (ou plus récent), sur ce PC dans `emulateurs\releases` (`superres-scaler-0.4.0-20261113-gf50e6f6-njz3-windows-x64.zip`) | exe, `Shaders/` | 7,4 Mo | 195/195 tests ; auto-test sur une copie sous .NET 8.0.34 : 60/60, et 50 + 1 SKIP en mode 1809 simulé |
| 13/11 | 0.4.1 | `4bbda5a` + numéro de version | dépend du .NET 8 Desktop Runtime (ou plus récent), sur ce PC dans `emulateurs\releases` (`superres-scaler-0.4.1-20261113-g4bbda5a-njz3-windows-x64.zip`) | exe, `Shaders/` | 7,4 Mo | 195/195 tests ; auto-test sur une copie : 60/60, 50 + 1 SKIP en mode 1809 simulé, 62/62 avec le plein écran |
| 13/11 | 0.4.2 | `6af3747` + numéro de version | dépend du .NET 8 Desktop Runtime (ou plus récent), sur ce PC dans `emulateurs\releases` (`superres-scaler-0.4.2-20261113-g6af3747-njz3-windows-x64.zip`) | exe, `Shaders/` | 7,4 Mo | 197/197 tests ; auto-test sur une copie sous .NET 8.0.34 : 60/60, 50 + 1 SKIP en mode 1809 simulé, 62/62 avec le plein écran ; SHA-256 de l'exe `CFF1529F4CF31EF81D9F685C228FBEC9EA8932DD6F66C28B83EB3C81910080A7` |
| 23/11 | 0.4.3 | `4ee9df0` + numéro de version (même code que la 0.4.2) | dépend du .NET 8 Desktop Runtime (ou plus récent), sur ce PC dans `emulateurs\releases` (`superres-scaler-0.4.3-20261123-g4ee9df0-njz3-windows-x64.zip`) | exe, `Shaders/` | 7,4 Mo | 197/197 tests ; auto-test sur une copie sous .NET 8.0.34, sans écran virtuel sur ce PC : 56/56, 46 + 1 SKIP en mode 1809 simulé, 58/58 avec le plein écran (voir le journal) ; SHA-256 de l'exe `BEBB7917C2ACED106DC65EBBE677C28D58F0101B5198FC83E0F0F33751F550C3` |
| 23/11 | 0.4.4 | `a63d18d` + numéro de version | dépend du .NET 8 Desktop Runtime (ou plus récent), sur ce PC dans `emulateurseleases` (`superres-scaler-0.4.4-20261123-ga63d18d-njz3-windows-x64.zip`) | exe, `Shaders/` | 7,4 Mo | 221/221 tests ; auto-test sur une copie sous .NET 8.0.34, écran virtuel présent : 63/63, 53 + 1 SKIP en mode 1809 simulé (trois fois de suite, après un premier passage en échec, voir le journal), 65/65 avec le plein écran ; SHA-256 de l'exe `447FFB71526C5FC1A88B09A9C908F2D7BEDC57276A0F4F69A64C9FFCFE70C8E6` |
| 24/11 | 0.4.5 | `76f9e22` + numéro de version | dépend du .NET 8 Desktop Runtime (ou plus récent), sur ce PC dans `emulateurseleases` (`superres-scaler-0.4.5-20261124-g76f9e22-njz3-windows-x64.zip`) | exe, `Shaders/` | 7,4 Mo | 223/223 tests ; auto-test sur une copie sous .NET 8.0.34 : 63/63, 53 + 1 SKIP en mode 1809 simulé (trois fois de suite, après un premier passage en échec), 65/65 avec le plein écran ; SHA-256 de l'exe `064A46BEE7A8566F242849862C32997D082DD803468CCFACF0A5C43611A06885` |
| 24/11 | 0.4.6 | `6485c67` + numéro de version | dépend du .NET 8 Desktop Runtime (ou plus récent), sur ce PC dans `emulateurs\releases` (`superres-scaler-0.4.6-20261124-g6485c67-njz3-windows-x64.zip`) | exe, `Shaders/` | 7,4 Mo | 223/223 tests ; auto-test sur une copie sous .NET 8.0.34 : 63/63, 53 + 1 SKIP en mode 1809 simulé (dès le premier passage), 65/65 avec le plein écran ; SHA-256 de l'exe `8021117959E777E5FFE0AF5127CD7CB9C8E8653126F75530DF0D335DE71461B4` |
| 22/12 | 0.4.7 | `38d9928` (numéro de version compris) | dépend du .NET 8 Desktop Runtime (ou plus récent), sur GitHub et dans le dossier local des releases (`superres-scaler-0.4.7-20261222-g38d9928-njz3-windows-x64.zip`) | exe, `Shaders/` | 7,4 Mo | 224/224 tests ; auto-test sur une copie, un seul écran branché : 59/59, 49 + 1 SKIP en mode 1809 simulé, 61/61 avec le plein écran ; aucun chemin de compilation local dans l'exe ; SHA-256 du zip `002c8c5d6b04ec8967b043e74f6dd2155ad9c559494d487b918557bf8bafc473`, de l'exe `c265a3bd271673ca6fe4dc237789296adf8e8975afd5cce01558f6d883820173` |

Le 13/11, cette version de test a connu quatre archives :
- une archive autonome de 50,6 Mo (`a2c6933`), celle qu'Image borne a essayée sur Racecab1 ;
- une archive dépendante de .NET 10 (`be4d81b`), faite quand .NET 10 était prévu sur les bornes (demande 16) ;
- une archive dépendante de .NET 10 (`26d22d7`), avec la largeur d'aperçu de l'auto-test (demande 17) ;
- celle-ci, en .NET 8, que les bornes ont déjà (demandes 18 et 19).
Les trois premières sont supprimées. Un dossier extrait de l'archive `26d22d7` était apparu dans `emulateurs\releases`
à 09:39, créé ni par cette session ni par Image borne. Son exe vise .NET 10, qui manque aux bornes : il a été mis à
la corbeille de Windows, à la demande de l'utilisateur (demande 20).

Le 17/11, `emulateurs\releases` ne contient plus que l'archive 0.4.2 et un dossier qui en est déplié (créé le 14/11
à 22:52, hors de cette session, et lancé une fois : `SuperResScaler.log` et `settings.json` à côté de l'exe) ; les
archives 0.2.1, 0.3.0, 0.4.0, 0.4.1 et la version de test `ga4f623b` en ont été retirées.

L'archive du 10/11 suit un autre nom (`superres-scaler-0.3.0-20261110-g2230d17-njz3-windows-x64.zip`, avec un
dossier déplié du même nom) et son `RELEASE.txt` annonce « rien à installer » : faux pour l'archive du 12/11.

## Points ouverts

- ⚠️ Nouvelle interface de la 0.2.0 (pages, profils, surveillance depuis la zone de notification) : pas essayée à
  la main, l'auto-test ne couvre pas ses pages.
- ⏳ Exe vraiment seul : intégrer les shaders dans l'exe (ressources). Pas demandé.
- ⏳ Exe plus petit : remplacer `Microsoft.Windows.SDK.NET.dll` par quelques interfaces COM écrites à la main dans
  `Capture/` (exe ~3 Mo au lieu de 28, archive ~1 Mo). Pas demandé.
- ⏳ Archive au format du 26/10 sans `settings.json` : au premier lancement l'exe en écrit un à côté de lui. Sur une
  borne sous UWF, l'exclure du filtre ou le fournir dans l'image (l'archive du 10/11 en livrait un par défaut).
- ⚠️ Assombrissement ×0,55 de l'auto-test du 10/11 (demande 9) : pas reproduit le 12/11, 44/44 sur ce PC avec le
  même code. Cause toujours inconnue.

## Journal de développement

### Procédure de release (demandes 1, 2, 4 et 5)
- Compilation et tests :
  ```
  dotnet build SuperResScaler.sln -c Release
  dotnet test SuperResScaler.sln -c Release --no-build
  ```
- Publication en un seul exe dépendant de .NET (format retenu le 26/10) :
  ```
  dotnet publish src -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true -p:EnableCompressionInSingleFile=false -o publish
  ```
  `EnableCompressionInSingleFile=false` est obligatoire : le csproj l'active pour la version autonome et, sans
  runtime embarqué, le SDK refuse la compression (NETSDK1176).
- L'archive contient `SuperResScaler.exe` et `Shaders/`, sans PDB, README ni runtime. Le dossier `Shaders/` est
  indispensable : les `.hlsl` sont lus et compilés au lancement depuis le dossier de l'exe
  (`ShaderLibrary.Directory`) et l'exe n'en contient aucune copie ; sans eux, `Renderer` lève « Shader introuvable ».
- Vérification : `SuperResScaler.exe --selftest <dossier>` lancé depuis une copie exacte du contenu de l'archive.
  Pas `--selftest-overlay`, qui passe en plein écran.
- Piège : l'auto-test écrit `settings.json` et `SuperResScaler.log` à côté de l'exe. Refaire l'archive à partir de
  `publish/`, jamais du dossier qui a servi au test.
- Version autonome (demande 1 et première archive de la demande 2) : commande du README,
  `--self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true`.
- Depuis la demande 12, le pilote de l'écran virtuel est dans l'exe : pas de dossier à ajouter à l'archive.

### Taille de l'exécutable (demande 3)
- Version autonome : 289 fichiers et 144 Mo une fois dépliée, compressés en un exe de 56 Mo :
  - runtime .NET et bibliothèques de base : ~95 Mo. Tout le framework est copié, même ce qui ne sert pas
    (`System.Private.Xml` 7,4 Mo, `System.Data.Common`…) ;
  - `Microsoft.Windows.SDK.NET.dll` : 25 Mo (6,4 Mo compressée). Projection WinRT tirée par la cible
    `net10.0-windows10.0.22621.0`, utilisée seulement dans `Capture/` pour `Windows.Graphics.Capture` ;
  - Windows Forms : 22 Mo ;
  - SuperResScaler et Vortice (Direct3D) : ~1,5 Mo, dont 0,2 Mo pour `SuperResScaler.dll`.
- Supprimer le code inutilisé à la publication (trimming) : le SDK le bloque pour Windows Forms (NETSDK1175).
  Non pris en charge par Microsoft, risque de casse à l'exécution : écarté.
- Version dépendante de .NET (retenue) : exe de 28 Mo, dont 25 Mo de `Microsoft.Windows.SDK.NET.dll` ;
  archive de 7,6 Mo.

### Écran virtuel (demande 12)
- Pilote Virtual Display Driver 25.7.23 (MIT, signé SignPath), embarqué tel quel en ressources ; originaux et
  SHA-256 dans `src/VirtualDisplayDriver/SOURCE.txt` (`src/SuperResScaler/…` avant la demande 38). Son INF est en LF : `.gitattributes` empêche
  git de le convertir, sinon le catalogue signé ne correspond plus. Un test vérifie les SHA-256 des ressources.
- Créer / détruire : SuperResScaler se relance élevé (`--virtual-display-admin`), crée le périphérique
  `Root\MttVDD` comme devcon (SetupAPI) avec le pilote extrait dans un dossier temporaire, ou le supprime.
- Modes : `C:\VirtualDisplayDriver\vdd_settings.xml`, relu sans droits par la commande `RELOAD_DRIVER` sur le
  tube `\\.\pipe\MTTVirtualDisplayPipe`. Pas de `g_refresh_rate` : le pilote les ajoute à toutes les tailles.
  Windows arrondit 57,5 Hz en 58. Chaque relecture donne un nouveau `\\.\DISPLAYn` à l'écran virtuel.
- Constat : SetResolution 0.1.6 (celle des bornes) échoue sur un mode qui n'existe qu'à 57,5 Hz quand `-f`
  n'est pas donné, et rend quand même 0.

### Vignette et coût de la capture (demande 13)
- Vignette : copie GDI (`StretchBlt` en HALFTONE) de l'écran virtuel, réduite pendant la copie, hors du fil de
  l'interface, toutes les 0,5 s et seulement quand la fenêtre est visible. Placée dans la ligne du titre de
  chaque page (colonne de droite), qui ne prend de place que si l'écran virtuel existe. Super-résolutions en 4:3.
- Mesures sur ce PC (fenêtres de test à nous sur l'écran virtuel) : copie de la vignette 11 ms en 640x480,
  20 à 25 ms en 1280x240, 1920x240 et 1920x1080. Capture WGC de l'écran virtuel vers un aperçu 640x480 :
  image prise moins de 1 ms après sa composition en moyenne, 17 ms au plus ; 11 à 15 % d'un cœur.
- Le journal donne ces chiffres toutes les 10 s pendant une mise à l'échelle (`CaptureStatistics`).
- SuperResScaler ne capture pas sous Windows 10 1809 (bornes) : `CreateForWindow` / `CreateForMonitor`
  demandent la 1903. Il faudrait une capture par duplication de bureau (écran entier) pour 1809.

### Duplication de bureau (demande 14)
- `DuplicationCapture` (IDXGIOutput1::DuplicateOutput) : écran entier, Windows 8+, donc 1809. Choix dans le profil
  (Capture > Méthode de capture d'un écran) ou `--capture auto|wgc|duplication`. Auto = WGC dès 1903 (build 18362),
  sinon duplication. Une fenêtre reste capturée par WGC : sous 1809, choisir l'écran entier comme source.
- Le rendu se fait sur la carte de l'écran dupliqué (`Renderer(adapter)`). Sur ce PC, l'écran virtuel dépend de la
  NVIDIA, les deux écrans de l'Intel. `SupportedOSPlatformVersion` est passé à 10.0.17763.
- Constats :
  - la première image d'une duplication est noire : elle est ignorée, et un écran immobile est invité à se
    redessiner (`RedrawWindow`), l'image arrive en ~40 ms ;
  - un processus ne peut pas dupliquer deux fois le même écran à la fois (E_INVALIDARG) ;
  - débit brut 56 à 58 images/s en 640x480 et 1920x1080 ; en session vers un écran de l'Intel, 42 images/s en
    1920x1080 (copie entre cartes), âge moyen 8 à 15 ms contre moins de 1 ms avec WGC ;
  - un changement de mode perd la duplication (ACCESS_LOST), rouverte en ~250 ms ; une renumérotation aussi.
- **Écran virtuel : `RELOAD_DRIVER` fait planter le pilote** (événements 10111/10120 de
  DriverFrameworks-UserMode), Windows le relance : d'où le nouveau `\\.\DISPLAYn`. Après 5 relectures en ~2 min,
  Windows l'a arrêté (code 43). La page affiche maintenant cet état (CM_Get_DevNode_Status). Pendant une session
  vers l'autre carte, la NVIDIA est réinitialisée (DEVICE_REMOVED) : la session s'arrête avec un message.
- L'auto-test vérifie chaque méthode disponible ; en mode 1809 simulé, la mire est sans cadre (Windows 11 dessine
  sa bordure sur la zone client) et placée hors de l'ombre de la sortie.
- Racecab1, vraie 1809 (Windows 10 Entreprise LTSC 2019, build 17763.9487, PHL en 640x480), version autonome
  `a2c6933`, d'après Image borne : auto-test 41 PASS, 1 SKIP, 1 FAIL.
  - La duplication marche : image de l'écran entier, mire retrouvée, session par duplication.
  - L'échec venait du test : son aperçu de 1280x240 ne tient pas sur un écran de 640, et Windows le rétrécit.
  - La largeur de l'aperçu est maintenant `SelfTest.PreviewWidth`, 560 en 640x480 (`26d22d7`, pas encore revérifié sur la borne).

### Passage à .NET 8 (demande 18)
- Les bornes ont déjà le .NET 8 Desktop Runtime : cible `net8.0-windows10.0.22621.0` pour l'exe et les tests. Aucune
  ligne de code ne dépendait de .NET 9 ou 10, et Vortice 3.8.3 existe en .NET 8.
- .NET 8 n'a plus de mises à jour de sécurité depuis le 10/11/2026. `RollForward` = `Major` : sans .NET 8, l'exe
  démarre sur la version majeure suivante installée. Le journal note au démarrage la version de .NET et de Windows.
- Seule différence trouvée : sous .NET 8, `Console.OutputEncoding` lève une IOException quand la sortie d'un WinExe
  est redirigée (pas de console), ce qui faisait planter `--virtual-modes > fichier`. La sortie redirigée est
  maintenant écrite en UTF-8 par un `StreamWriter` sur la sortie standard.
- Vérifié sur ce PC : 195 tests sous .NET 8, auto-test complet de l'exe publié (normal et 1809 simulé),
  `--virtual-modes`, `--list-modes` et `--help` redirigés et dans un tube, interface rendue hors écran.
  Pas vérifiés : créer et détruire l'écran virtuel sous .NET 8 (UAC), et le démarrage sur .NET 10 sans .NET 8.
- Racecab1, d'après Image borne : « started on .NET 8.0.30, Windows 10.0.17763.0 », auto-test 42 PASS, 1 SKIP
  (sessions sur une fenêtre), « ALL TESTS PASSED ». La session par duplication s'affiche en 560x240 sur le PHL en
  640x480. Les bornes ont le .NET 8.0.30 Desktop Runtime : rien à installer.

### Essai des Raw Thrills avec l'écran virtuel (13/11, 0.4.0)
- Fait par Image borne, avec l'accord du propriétaire. Le propriétaire a fait la mise en place, à la borne :
  - écran virtuel créé, en écran principal (`\\.\DISPLAY7`, 0,0) ;
  - PHL en secondaire (`\\.\DISPLAY1`, -640,0) ;
  - mode 1360x768 ajouté (1366x768 non ajouté, aucun jeu essayé ne l'a demandé).
- Commande : `--display virtuel --monitor PHL --mode aspect --process sdaemon.exe`, puis le jeu par
  `RunTeknoParrotGame.cmd`. Les lanceurs TP appellent maintenant `SetResolution RESTORE`.
- Résultat :
  - le propriétaire voit les jeux sur les PHL, qui restent en 640x480 pendant et après ;
  - l'écran virtuel suit les modes des jeux (1360x768, 1920x1080) et revient en 640x480 à la sortie ;
  - les commandes vJoy et le clavier atteignent le jeu.
  - Un premier constat « juste le bureau » avait été fait entre deux jeux : SuperResScaler attend la fenêtre du jeu.
- Images/s en jeu (journal, toutes les 10 s) :
  - Dirty Drivin 60 en 1920x1080, H2 Overdrive 48 à 60 en 1360x768 ;
  - FNF SuperCars 39 à 48, Nicktoons Nitro 42 à 46, FNF 42 à 45, FNF SuperBikes 36 à 40 ;
  - FNF Drift 38 à 40, Batman 30 stable.
  - Âge moyen 4 à 15 ms, 50 ms au plus.
  - Dirty Drivin à 60 montre que la chaîne n'est pas le frein : les autres cadences sont celles des jeux.
  - Les baisses en fin de partie coïncident avec les relevés d'Image borne (consoles, captures GDI).
- Au lancement d'un jeu, et quand l'écran virtuel revient en 640x480 à la sortie, le journal note « accès perdu » ;
  la duplication est rouverte en 20 à 250 ms.
- Sans rapport avec SuperResScaler :
  - Cruis'n Blast n'a pas de fenêtre `game.exe` (nom de processus à relever) ;
  - Snow Cross plante comme avant ;
  - FNF SuperBikes 2 a planté (sdaemon) ;
  - une boîte d'erreur de sdaemon, restée sur l'écran virtuel, se voit sur le PHL jusqu'à ce qu'on la ferme.

### Cadence de 60 images/s (demande 23)
- Mesure de référence sur ce PC : une fenêtre D3D présente 60 images/s (Present(1)) sur l'écran virtuel, qui est
  mis à l'échelle sur l'écran du portable. Avec la boucle de la 0.4.0, qui attend le rafraîchissement de la sortie
  puis prend la dernière image, on reprend 57,9 images/s en duplication plein écran, 54,5 en WGC et 40,6 en aperçu
  fenêtré : des images arrivent à deux entre deux rafraîchissements de la sortie, l'une est perdue.
- Changements :
  - la boucle attend la prochaine image capturée (`IFrameSource.WaitForFrame`, AcquireNextFrame avec délai, ou
    l'événement FrameArrived de WGC), la dessine et la présente aussitôt ;
  - Present(0) : l'écran montre la dernière image à son rafraîchissement, sans déchirement avec la VSync ;
  - 3 tampons, latence GPU de 1 image ;
  - priorité GPU haute du processus (D3DKMTSetProcessSchedulingPriorityClass, comme OBS) et du device ;
  - fil de rendu en priorité Highest.
- Le journal compte les images de la source (AccumulatedFrames de la duplication, images vidées du pool de WGC),
  celles prises, celles jamais affichées et les présentations.
- Après : 59,8 sur 59,8 en duplication 640x480, 59,3 sur 59,6 en 1920x1080, 59,6 en aperçu ; âge moyen < 0,5 ms.
  WGC : Windows ne livre que 53 images/s sur ce portable à deux cartes, toutes prises.
- `Time` et `FrameCount` des shaders n'avancent plus qu'à chaque nouvelle image (aucun shader livré ne s'en sert).

### 0.4.1 sur les bornes (13/11)
- Déployée par Image borne sur Racecab1 et Racecab2 dans `C:\Racecab\Utils\superres` (SHA-256 vérifié, « started on
  .NET 8.0.30, Windows 10.0.17763.0 »), 0.4.0 sauvegardée dans `C:\Racecab\_sauvegardes\superres-0.4.0-avant-0.4.1-20261113`.
  Le journal confirme « GPU scheduling priority: high ».
- Relevés (source / prises / jamais affichées, par seconde) :
  - en démo, 60 sans perte : Nicktoons Nitro, FNF SuperBikes, FNF et Dirty Drivin (59,6 à 60) ; FNF Drift 0,3 à
    0,8 perdues ; FNF SuperCars jusqu'à 5. Les « 40 images/s » de la 0.4.0 venaient donc de la capture.
  - En course, sous charge GPU :
    - FNF SuperBikes : source 47 à 55, prises 24 à 41, perdues 9 à 29 ;
    - Nicktoons Nitro : perdues 6 à 10 ;
    - FNF : perdues 1 à 7 ;
    - FNF SuperCars : perdues 0 à 3, mais le jeu lui-même descend à 19-40.
    - Âge à la prise jusqu'à 33 ms : la boucle de rendu est retardée d'environ deux images.
- Cause probable : la copie et le dessin de SuperResScaler, petits, attendent derrière le jeu sur la GTX 1050 Ti ;
  la présentation (latence GPU de 1 image) bloque la boucle, et les images suivantes de l'écran virtuel passent.
  La priorité GPU « high » ne suffit pas.
- Sans rapport : FNF plante (sdaemon 0xc0000005) quand il reçoit Alt+F4 ; FNF SuperBikes 2 a planté seul.

### Mode des vrais écrans à la création et à la destruction (demande 25)
- Constat du propriétaire sur les deux bornes : après la destruction de l'écran virtuel, le PHL est en 1920x1080.
- « Détruire » ne faisait que retirer le périphérique. Windows garde une configuration par ensemble d'écrans
  branchés (« PHL + écran virtuel », « PHL seul ») et l'applique dès qu'un écran apparaît ou disparaît : un mode
  réglé pendant que l'écran virtuel existe va dans la première, la destruction applique la seconde (dernier mode
  enregistré du PHL seul, ou son mode natif). Laquelle a donné 1920x1080 sur les bornes n'a pas été relevé
  (`SetResolution CURRENT`, valeur `registry=`).
- Correction (`VirtualDisplay/RealDisplayModes.cs`) : avant « Créer » et « Détruire », le mode de chaque vrai
  écran est noté ; après, attente que l'écran virtuel soit apparu ou parti et que plus rien ne change pendant 1 s
  (15 s au plus) ; les écrans changés sont remis (`CDS_UPDATEREGISTRY`, sinon `SetDisplayConfig` avec
  `SDC_SAVE_TO_DATABASE`) et le message le dit. Un écran basculé temporairement par une mise à l'échelle est laissé
  à celle-ci. La relecture des modes n'est pas concernée.
- Essai sur ce PC, avec l'écran du portable à 48 Hz enregistré avec l'écran virtuel et 60 Hz sans :
  - destruction : « Windows avait mis Dell INSPIRON AUO9F91 Display en 3072x1920@60 : remis en 3072x1920@48 »,
    mode enregistré ensuite 48 ;
  - création : « Windows avait mis … en 3072x1920@48 : remis en 3072x1920@60 », mode enregistré ensuite 60 ;
  - environ 4,5 s d'attente après l'action élevée ; le PHL 325E1 n'a pas bougé. Le portable est revenu à 60 Hz,
    l'écran virtuel est recréé (`\\.\DISPLAY18`, 640x480).
- Pour les bornes, d'ici une nouvelle version : régler le PHL après la destruction, par exemple
  `SetResolution RESTORE -noprompt` (mode du fichier témoin, enregistré) ; les lanceurs TP le font après chaque jeu.

### 0.4.2 sur les bornes, et retrait de l'écran virtuel (13/11)
- Installée par Image borne, avec l'accord du propriétaire, sur Racecab1 et Racecab2 dans `C:\Racecab\Utils\superres` :
  exe (SHA-256 `CFF1529F…`, 0.4.2+6af3747) et `Shaders` (9 fichiers) remplacés, `settings.json` gardé ; 0.4.1
  sauvegardée dans `C:\Racecab\_sauvegardes\superres-0.4.1-avant-0.4.2-20261113`.
- Contrôle à 17:06 sur les deux bornes : « SuperResScaler 0.4.2.0 started on .NET 8.0.30, Windows 10.0.17763.0 » ;
  `--virtual-modes` lit `vdd_settings.xml` (640x480@60, 320x240@60), aucun processus restant ; le périphérique de
  l'écran virtuel n'existe plus (pas de `ROOT\DISPLAY\0000`).
- Avec l'écran virtuel en principal et le PHL en secondaire, deux Raw Thrills échouent sur les deux bornes, quels que
  soient la résolution, le plugin FFB ou la version de TeknoParrot :
  - Cars (sdaemon.exe, d3d9) n'ouvre jamais de fenêtre (SuperResScaler : « No matching window found ») ;
  - Snow Cross plante avant sa fenêtre (appel à l'adresse 0 dans sdaemon.exe, d'après son `errorlog.txt`).
- Le propriétaire a retiré l'écran virtuel vers 16:15 (avec la 0.4.1 : le PHL s'est retrouvé en 1920x1080, ce que la
  0.4.2 évite). PHL seul : les deux jeux démarrent, en 640x480 comme en 1920x1080 ; le plantage de Snow Cross vers
  15 s de course reste, sans rapport avec l'affichage (il a lieu aussi sans le plugin).
- Les autres Raw Thrills tournaient avec l'écran virtuel, avec des pertes en course (FNF SuperBikes jusqu'à 29/s,
  Cruis'n Blast vers 31/s au plus). Sans lui, ils prennent leur propre mode sur le PHL (Snow Cross en 1366x768) et
  `SetResolution RESTORE` remet 640x480 à la sortie. Image borne essaie les 11 Raw Thrills ainsi.
- Si l'écran virtuel revient sur les bornes pour SuperResScaler, revérifier d'abord Cars et Snow Cross.

### Release 0.4.3 (23/11)
- Même code que la 0.4.2 : seuls le numéro de version et NOTES.md changent (choix de l'utilisateur).
- Auto-test de la copie : premiers passages en échec sur les seules vérifications qui lisent l'écran (barres de la
  mire lues blanches, #FAFAFA à #FFFFFF) : 51/56, et 27 + 19 échecs en 1809 simulé. Contrôle avec l'exe de la 0.4.2,
  lancé en alternance : il a échoué de la même façon une fois, puis réussi ; la 0.4.3 a ensuite réussi deux fois de
  suite. Cause : ce qui était à l'écran à ce moment-là (PC en cours d'utilisation), pas la version.
- Résultats retenus : 56/56, 46 + 1 SKIP en 1809 simulé, 58/58 avec le plein écran. Moins de tests qu'avec la 0.4.2
  (60, 50, 62) : ce PC n'a plus d'écran virtuel.

### Recadrage en quatre modes (demandes 33 à 35)
- Un seul réglage, `FrameMode`, choisit comment se calcule le **cadre** (`Geometry.ComputeFrame`), en pixels de la
  zone capturée (après zone client, marges positives et recadrage automatique) :
  - `Margins` : `CropLeft`… ; les valeurs positives découpent la zone comme avant, les négatives ajoutent du noir
    (au plus la moitié de la zone de chaque côté) ;
  - `Corners` et `Rectangle` : `FrameLeft`… en % de -50 à 150 ; `Rectangle` n'est qu'un autre éditeur des mêmes
    valeurs (`UI/FrameEditor.cs`, image GDI de la fenêtre de *Placement* ou de l'écran source) ;
  - `Zoom` : `ZoomX`/`ZoomY` de 50 à 800 % (liés par défaut, `ZoomLinked`), centre `ZoomCenterX`/`Y` en %.
  - Le cadre fait au plus deux fois la zone par axe et au moins un pixel ; les coins peuvent être donnés dans
    n'importe quel ordre.
- `ComputePlacement` traite le cadre comme l'image : ratio, `_crop`, barillet et forme 4:3 des modes
  super-résolution s'appliquent à lui. `Placement.Frame` le transmet au rendu (null = toute la zone).
- Rendu : un cadre dans la zone est lu par une copie de sa partie (comme les formats `_crop`) ; un cadre qui
  déborde passe par une texture de sa taille, effacée en noir quand la disposition change, où la partie visible
  est recopiée à chaque image. Les shaders ne changent pas. Le cadre est recalculé à chaque dessin : un réglage
  changé s'applique aussi sur une image fixe.
- Interface : carte « Recadrage » (liste du mode, Réinitialiser), un panneau par mode avec des curseurs
  (`SliderField` : curseur + valeur). Pendant un glissement, les réglages sont appliqués sans être enregistrés ;
  ils le sont au relâchement (`OnOptionsEdited(…, save)`).
- Ligne de commande : `--crop` accepte les négatifs ; `--frame g,h,d,b`, `--zoom z[,zy]`, `--zoom-center x,y`.
- Vérifié : 212 tests (15 nouveaux) ; auto-test 60/60 sur ce PC, dont 4 cas rendus par le GPU en 1920x240
  (zoom 200 %, zoom 50 % avec noir autour, moitié gauche, marge de -160 px), vérifiés au pixel ; les quatre
  panneaux rendus hors écran. Pas vérifié : les gestes à la souris (les clics injectés n'atteignent pas
  l'interface) et une session en direct.
- L'image du rectangle est reprise chaque seconde (minuterie de la page, copie GDI dans une tâche), sauf pendant
  un glissement, page cachée ou fenêtre réduite ; une copie ratée (session verrouillée, UAC) garde la précédente.

### Entrelacement simulé (demandes 36 et 37)
- But : sur un mode progressif à 240 lignes, une source de 480 lignes est réduite de moitié et les traits d'une
  ligne (texte) deviennent gris. On montre une ligne sur deux, paires puis impaires, une trame par
  rafraîchissement : chaque trait est à plein contraste une image sur deux. Les deux trames tombent sur les mêmes
  lignes du tube (pas de demi-ligne de décalage en progressif) : pas de lignes en plus, scintillement à 30 Hz.
- Rendu : `Placement.Interlaced` ; une passe interne (`FieldPixelShaderSource`, compilée pour la trame paire et
  l'impaire) copie une ligne sur deux de ce que lirait le shader dans une texture deux fois moins haute, que le
  shader de l'utilisateur lit à la place. Recadrage, `_crop`, barillet et miroir inchangés.
- Cadence : avec l'option, la boucle ne bloque plus sur la capture (attente 0), attend le rafraîchissement de la
  sortie (`IDXGIOutput.WaitForVBlank` de la swap chain ; à défaut une minuterie à 60 Hz) et présente l'autre trame
  de la dernière image, nouvelle ou non.
- Vérifié : 213 tests ; auto-test 62/62, la trame paire ne montre que les lignes blanches de la mire, l'impaire
  que les rouges, les barres en place ; session `--hwnd` + `--preview 1920x240` sur une fenêtre de test fixe à
  lignes alternées : 57,5 à 58,3 présentations/s avec `--interlace`, 0 sans (quelques rafraîchissements
  montrent deux fois la même trame). Pas vérifié : sur un jeu, en plein écran, sur une borne (pilote NVIDIA,
  duplication de bureau).
- Demande 39 : l'option n'agit que si la partie lue de la source a plus de lignes que l'image à l'écran
  (`Placement.Interlaced`) ; sinon toutes les lignes s'affichent et une trame sur deux ne ferait que perdre du
  détail. La boucle se cale sur ce dernier état et non sur l'option, sans quoi elle redessinerait sans arrêt.

### Release 0.4.4 (23/11)
- Contenu : recadrage en quatre modes (marges, quatre coins, zoom et centre, rectangle sur l'image) qui peut déborder
  de l'image, entrelacement simulé, linuxloader retiré de l'interface ; projet déplacé dans `src/` (sans effet sur
  l'exe).
- Auto-test en mode 1809 simulé : premier passage à 29 + 24 échecs, toujours sur les vérifications qui lisent l'écran
  (mire lue blanche), puis trois passages de suite à 53 + 1 SKIP. Le contrôle avec l'exe de la 0.4.3, lancé juste
  après, a échoué de la même façon (27 + 19) : comme le matin, c'est ce qui était à l'écran, pas la version.

### 0.4.4 sur les bornes (23/11)
- Déployée par Image borne avec l'accord du propriétaire, sur Racecab1 et Racecab2 dans `C:\Racecab\Utils\superres` :
  exe (SHA-256 vérifié avant copie) et 9 shaders remplacés (MD5 vérifiés), `settings.json` inchangé (MD5) ; 0.4.2
  sauvegardée dans `C:\Racecab\_sauvegardes\superres-0.4.2-avant-0.4.4-20261123`.
- SuperResScaler tournait, lancé dans la session du joueur : arrêté pendant la pose (accord du propriétaire), relancé
  sans argument par la tâche du banc (réactivée sur Racecab2 par le propriétaire).
- « SuperResScaler 0.4.4.0 started on .NET 8.0.30, Windows 10.0.17763.0 » sur les deux bornes (14:20 et 14:22).
- Deux défauts relevés par Image borne avec `--virtual-modes` lancé par WinRM (session 0) :
  - « Écran virtuel : Créé, mais Windows ne l'affiche pas » alors que l'écran virtuel affiche bien la session du
    joueur : depuis la session 0, l'énumération des écrans ne voit pas ceux de la session interactive ;
  - accents en double encodage (« Ã‰cran ») dans la sortie redirigée : écrite en UTF-8 sans BOM, relue comme ANSI.
- Racecab1 est ensuite passée en 1280x960 (`SetCRT31_1280x960i`) à la demande du propriétaire.

### Sortie de --virtual-modes en session 0 et redirigée (demande 43)
- Session 0 (service, WinRM) : `VirtualDisplayStatus.ServiceSession` (`Process.SessionId == 0`) ; l'état du
  périphérique (créé, code d'erreur, absent) reste lu par SetupAPI, mais l'affichage n'est plus déclaré absent.
- Encodage de la sortie redirigée (`Program.RedirectedEncoding`) : fichier neuf en UTF-8 avec BOM, fin de fichier
  (`>>`, position non nulle) en UTF-8 sans BOM, tube dans la page de la console du parent (`AttachConsole` puis
  `GetConsoleOutputCP`, après avoir ouvert la sortie), ou la page ANSI quand il n'a pas de console, caractères
  absents remplacés par « ? ».
- Essais sur ce PC : `> fichier` commence par EF BB BF et `Get-Content` de Windows PowerShell 5.1 lit « Écran » ;
  `>>` n'ajoute pas de second BOM ; tube lu par Windows PowerShell 5.1 dans une console 850 : « Écran » (la 0.4.4
  donnait « ├ëcran ») ; tube pwsh (console 65001) correct. Pas reproduit ici : PowerShell sans console (WinRM),
  couvert par un test unitaire du choix de la page ANSI.

### Release 0.4.5 (24/11)
- Contenu depuis la 0.4.4 : `--virtual-modes` en session 0 et encodage de la sortie redirigée (`aad1818`), 512x384
  et 1024x384 à 60 Hz dans les modes par défaut (`76f9e22`).
- Auto-test en mode 1809 simulé : le premier passage échoue encore (29 + 24, mire lue blanche), puis trois passages
  de suite réussissent. C'est la quatrième fois (23/11 matin, 0.4.4, 0.4.5, et un contrôle 0.4.3) : toujours les
  vérifications qui lisent l'écran en duplication, jamais en mode normal. Cause pas établie ; le contrôle avec la
  0.4.4 n'a pas pu servir (son dossier de test avait perdu `Shaders`).

### Retours d'Image borne sur la 0.4.4 (24/11)
- À la demande du propriétaire, `SuperResScaler.exe --virtual-add 1024x384@60` lancé dans la session du joueur sur
  Racecab2 : code 0, « Mode 1024x384@60 ajouté ; l'écran virtuel a relu ses modes ». `vdd_settings.xml` a 12 modes,
  Windows liste 1024x384 à 58 et à 60 Hz ; `SetResolution SET -w 1024 -h 384` prend 60 Hz par défaut. Sauvegarde :
  `C:\Racecab\_sauvegardes\vdd_settings-avant-1024x384-60.xml`. Racecab1 et 512x384@60 pas encore. Essais FnF et
  Batman en 1024x384 à 60 Hz en cours.
- Accents avec la 0.4.4 : sortie redirigée par cmd (`> fichier`) puis lue par `Get-Content` de Windows PowerShell 5.1
  (WinRM) : « ajoutÃ© », « Ã‰cran », attendu sans BOM (la 0.4.5 en écrit un). La première ligne vide du fichier est
  celle que `ShowText` écrit toujours avant le texte, pas un BOM.
- Dans la session du joueur, la ligne d'état est juste : « Actif : VDD by MTT (virtuel) — 1920x1080 (principal) —
  Écran 7 ».
- La pose de la 0.4.5 attend une pause entre deux séries d'essais (campagne windowsloader en cours sur les deux bornes).

### 0.4.6 sur Racecab2 (24/11)
- Posée par Image borne avec l'accord du propriétaire, entre deux séries d'essais, dans `C:\Racecab\Utils\superres` :
  exe 0.4.6+6485c67 (SHA-256 vérifié), 9 shaders (MD5), `settings.json` inchangé. 0.4.4 sauvegardée dans
  `C:\Racecab\_sauvegardes\superres-0.4.4-avant-0.4.6-20261124` ; la 0.4.5 n'a jamais été posée.
- L'ancienne arrêtée par son PID, la nouvelle relancée sans argument dans la session du joueur par le banc.
  « SuperResScaler 0.4.6.0 started on .NET 8.0.30, Windows 10.0.17763.0 » à 16:29:55.
- Contrôle par WinRM (session 0), `--virtual-modes` redirigé par `Start-Process -RedirectStandardOutput`, relu par
  `Get-Content` de Windows PowerShell 5.1 : première ligne « Modes de … » (plus de ligne vide), 12 modes dont
  1024x384@57.5 et 1024x384@60, « Écran virtuel : Créé et sans erreur ; lancé depuis la session 0 … » ; accents justes.
- Pas encore vérifié : l'image sur le tube après la relance (le propriétaire regardera).
- Sous la 0.4.4, avant la pose : en 1024x384 à 60 Hz (mode ajouté par `--virtual-add`), FnF et Batman tournent à
  59,8-59,9 images/s, contre 57,5 à 57,5 Hz.
- Racecab1 : 0.4.6 et 1024x384@60 après sa série d'essais en cours.

### Première release sur GitHub (0.4.7, demande 48)
- Ordre suivi : numéro de version commité, compilation depuis ce commit, auto-tests, push, tag, release, puis comparaison
  du SHA-256. Jusqu'à la 0.4.6, le numéro était commité après la compilation : l'archive nommée `g6485c67` cite un commit
  qui porte encore 0.4.5.
- Une archive publiée n'est jamais remplacée ni supprimée : son SHA-256 et son adresse sont inscrits dans les images des
  bornes. Un nouveau build prend un nouveau nom.
- À ne pas toucher lors d'une mise à jour : `settings.json`, `SuperResScaler.log` et les shaders ajoutés dans `Shaders/`.
- L'auto-test fait quatre vérifications par écran branché : 59 avec un écran, 63 avec deux.
