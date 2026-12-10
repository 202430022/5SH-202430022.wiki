Cette page explique comment installer c2patool 0.29.0 sur Windows sans droits administrateur. L'outil est un exécutable portable : il suffit de le décompresser.

## Télécharger l'archive

Rendez-vous sur la page des versions du dépôt officiel :

<https://github.com/contentauth/c2patool/releases/tag/v0.29.0>

Téléchargez le fichier `v0.29.0-x86_64-pc-windows-msvc.zip`.

## Décompresser

Créez un dossier, par exemple `C:\Tools\c2patool`, puis décompressez l'archive dedans. Avec PowerShell :

```powershell
New-Item -ItemType Directory -Force -Path C:\Tools\c2patool
Expand-Archive -Path "$env:USERPROFILE\Downloads\v0.29.0-x86_64-pc-windows-msvc.zip" -DestinationPath C:\Tools\c2patool
```

L'archive crée un sous-dossier `c2patool` qui contient `c2patool.exe` et un dossier `sample/`.

## Vérifier la version

```powershell
C:\Tools\c2patool\c2patool\c2patool.exe -V
```

La sortie attendue est `c2patool 0.29.0`.

## Rendre la commande accessible

Pour éviter d'écrire le chemin complet, ajoutez le dossier au `PATH` de la session :

```powershell
$env:Path += ";C:\Tools\c2patool\c2patool"
c2patool -V
```

Cette modification ne dure que le temps de la session. Pour la rendre permanente, ajoutez le dossier au `PATH` du compte utilisateur.

## Préparer un dossier de travail

Les fichiers d'exemple servent aux essais. Copiez-les dans un dossier dédié pour ne pas modifier l'installation :

```powershell
New-Item -ItemType Directory -Force -Path $env:USERPROFILE\c2patool-lab\sample
Copy-Item C:\Tools\c2patool\c2patool\sample\* $env:USERPROFILE\c2patool-lab\sample
Set-Location $env:USERPROFILE\c2patool-lab
```

## Vérifier que tout fonctionne

```powershell
C:\Tools\c2patool\c2patool\c2patool.exe sample\C.jpg --info
```

Si la commande affiche un manifeste, l'installation est terminée. Passez au [tutoriel](Tutoriel-Signer-sa-premiere-image).

## Note sur OpenSSL

OpenSSL n'est pas nécessaire pour les essais de base. Il ne sert que pour l'essai avancé du [certificat maison](Guide-Signer-avec-son-propre-certificat).
