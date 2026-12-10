Ce tutoriel vous fait signer une première image avec c2patool et vérifier le résultat. Il prend une quinzaine de minutes et ne suppose aucune connaissance de la cryptographie. Si l'outil n'est pas encore installé, commencez par [Installer c2patool sur Windows](Guide-Installer-c2patool-sur-Windows).

## Ce dont vous avez besoin

- c2patool 0.29.0 installé.
- Les fichiers d'exemple du dossier `sample/` fourni avec l'outil.
- Un éditeur de texte.

## Étape 0 : installer l'outil

Si c'est déjà fait, passez à l'étape 1. Sinon, téléchargez l'archive `v0.29.0-x86_64-pc-windows-msvc.zip` depuis <https://github.com/contentauth/c2patool/releases/tag/v0.29.0>, puis décompressez-la :

```powershell
New-Item -ItemType Directory -Force -Path C:\Tools\c2patool
Expand-Archive -Path "$env:USERPROFILE\Downloads\v0.29.0-x86_64-pc-windows-msvc.zip" -DestinationPath C:\Tools\c2patool
Set-Location C:\Tools\c2patool\c2patool
```

## Étape 1 : vérifier la version

Ouvrez PowerShell dans le dossier de l'outil et lancez :

```powershell
.\c2patool.exe -V
```

Vous devez voir `c2patool 0.29.0`. Si la version diffère, arrêtez-vous : ce tutoriel cible la 0.29.0.

## Étape 2 : lire un fichier déjà signé

Le fichier `sample/C.jpg` contient déjà un manifeste. Lisez-le :

```powershell
.\c2patool.exe sample\C.jpg --info
```

La sortie indique la taille du manifeste, une erreur `signingCredential.untrusted` et `One manifest`. Cette erreur est normale : le certificat de test n'est pas approuvé.

## Étape 3 : écrire un manifeste de signature

Créez un fichier `manifest.json` à la racine du dossier de travail :

```json
{
  "alg": "es256",
  "sign_cert": "sample/es256_certs.pem",
  "private_key": "sample/es256_private.key",
  "claim_generator_info": [{ "name": "Mon premier essai", "version": "1.0.0" }],
  "assertions": [{ "label": "org.contentauth.test", "data": { "essai": "tutoriel" } }]
}
```

## Étape 4 : signer l'image

```powershell
.\c2patool.exe sample\image.jpg -m manifest.json -o signed.jpg
```

Le fichier `signed.jpg` est créé. Il contient une signature et le manifeste.

## Étape 5 : vérifier le résultat

```powershell
.\c2patool.exe signed.jpg --info
```

Vous devez voir `One manifest` et `signingCredential.untrusted`. La signature est valide, mais le certificat n'est pas approuvé. C'est le résultat attendu avec le certificat de test.

## Étape 6 : regarder la structure

```powershell
.\c2patool.exe signed.jpg --tree
```

L'arbre montre les assertions, dont celle que vous avez ajoutée.

## Ce que vous avez appris

Vous avez signé une image, ajouté une assertion personnalisée et vérifié le manifeste. Vous avez aussi vu la différence entre une signature valide et une signature approuvée. Pour aller plus loin, lisez [Lire et vérifier un manifeste](Guide-Lire-et-verifier-un-manifeste) et [Manifeste C2PA et chaîne de confiance](Explication-Manifeste-C2PA-et-chaine-de-confiance).
