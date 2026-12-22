# SuperResScaler

## Publication

Les releases GitHub de ce dépôt sont lues par un script qui met à jour l'image des bornes. Il
reconnaît une version au nom de son archive et la contrôle par son SHA-256.

Ne publier que sur demande explicite : une release est publique, et son archive ne peut plus être
remplacée ensuite.

### L'archive

- **Nom** : `superres-scaler-<version>-<AAAAMMJJ>-g<commit>-njz3-windows-x64.zip`, avec seulement
  des lettres, des chiffres, `.`, `-`, `+` et `_`. Le script lit la version, la date et le commit
  dans ce nom : un autre modèle ne serait pas reconnu.
- **Contenu** : `SuperResScaler.exe` à la racine, toujours sous ce nom, et `Shaders/` à côté. Le
  script cherche l'exe par son nom, et l'exe lit ses shaders dans ce dossier.
- **Ni réglage ni journal** (`settings.json`, `*.log`) : la mise à jour écraserait ceux de
  l'utilisateur. L'exe écrit ses réglages par défaut quand ils manquent. L'auto-test écrit ces deux
  fichiers à côté de l'exe : le lancer sur une copie, jamais dans le dossier qui sera archivé.
- **Pas de `.pdb` ni de chemin de compilation local** : le dossier personnel de Windows contient le
  nom de l'utilisateur, et l'archive est publique. Chercher ces chemins dans chaque exe et dll,
  avec `\` et `/`, en ASCII et en UTF-16.
- **Date réelle de l'exe** gardée dans le zip : le script s'en sert pour ranger les versions.

### L'ordre à suivre

1. Changer `<Version>` dans `src/SuperResScaler.csproj`, compiler, tester, puis commiter. Le numéro
   est commité avant la compilation : sinon le commit cité par le nom et par le tag porte encore
   la version précédente.
2. Compiler depuis ce commit, sans modification en cours :
   ```
   dotnet publish src -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true -p:EnableCompressionInSingleFile=false -p:DebugType=None -p:DebugSymbols=false -o <dossier>
   ```
3. Lancer l'auto-test sur une copie : `--selftest <dossier>` seul, puis avec
   `SUPERRESSCALER_NO_WGC=1` (Windows 10 1809 simulé), puis avec `--selftest-overlay` (plein écran).
4. Contrôler que `SuperResScaler.exe --version` donne une seule ligne,
   `SuperResScaler <version> (64-bit)`, avec le code 0 et sans rien écrire. Une option inconnue
   rend un code différent de 0 : un script distingue ainsi une réponse d'une erreur.
5. Faire l'archive et la garder, octet pour octet, dans le dossier local des releases, avec les
   précédentes : c'est ainsi que le script reconnaît les versions déjà livrées.
6. Pousser le commit, puis créer le tag `v<version>-<AAAAMMJJ>-g<commit>` sur ce commit exact. Le
   tag doit permettre de recompiler la même version.
7. Publier avec `gh release create <tag> <archive> --verify-tag --latest`, ni en brouillon ni en
   préversion : le script lit la release « Latest ».
8. Comparer le SHA-256 affiché par GitHub à celui du fichier local : un envoi abîmé se voit là.
9. Noter la version, ses contrôles et ses SHA-256 dans le tableau des releases de `NOTES.md`.

### Après la publication

- **Ne jamais remplacer une archive publiée sous le même nom.** Son SHA-256 est inscrit dans les
  images déjà livrées, qui la refuseraient. Un nouveau build prend un nouveau nom et une nouvelle
  release, même pour une petite correction.
- **Ne pas supprimer les anciennes releases** : des images déjà livrées pointent vers leur adresse.

### Les notes de release

Courtes, en anglais : ce qui change, ce qui a été essayé et sur quoi, et ce qui ne l'a pas été.
Aucune donnée privée (nom de personne, adresse IP, chemin local, mot de passe) : la page est
publique.

### Ce qu'une mise à jour ne doit pas toucher

- `settings.json` : les réglages et les profils.
- `SuperResScaler.log` : le journal.
- Dans `Shaders/`, les fichiers absents de l'archive : on peut y ajouter ses propres shaders.
  Remplacer les fichiers livrés sans vider le dossier.
- `C:\VirtualDisplayDriver\vdd_settings.xml` : les modes de l'écran virtuel.

L'exe est verrouillé tant qu'il tourne : l'arrêter avant de le remplacer.
