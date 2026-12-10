Cette page liste les commandes et options principales de c2patool 0.29.0. Elle ne raconte pas d'usage : elle donne la syntaxe.

## Syntaxe générale

```text
c2patool.exe [OPTIONS] [PATH]
c2patool.exe [OPTIONS] [PATH] <COMMAND>
```

`PATH` est le fichier à traiter. Il est omis pour la commande `init`.

## Commandes

| Commande | Rôle |
|---|---|
| `init` | Initialise les fichiers de configuration (listes de confiance) |
| `trust` | Configure les options de confiance |
| `fragment` | Ajoute un manifeste à un contenu BMFF fragmenté |
| `help` | Affiche l'aide |

## Options de lecture

| Option | Rôle |
|---|---|
| `-d`, `--detailed` | Rapport détaillé de bas niveau |
| `--info` | Résumé court |
| `--tree` | Arbre des assertions |
| `--certs` | Certificats de signature |

## Options de signature

| Option | Rôle |
|---|---|
| `-m`, `--manifest` | Chemin du manifeste JSON |
| `-o`, `--output` | Chemin du fichier de sortie |
| `-p`, `--parent` | Chemin du fichier parent |
| `--create` | Type de source pour une création (`digitalCapture`, `empty`) |
| `--update` | Traite comme une mise à jour d'un parent |
| `-s`, `--sidecar` | Écrit le manifeste dans un fichier `.c2pa` séparé |
| `--external-manifest` | Lit un manifeste externe |
| `-f`, `--force` | Écrase la sortie existante |
| `--ingredient` | Extrait un ingrédient vers un dossier |
| `-V`, `--version` | Affiche la version |

## Sous-commande trust

| Option | Rôle |
|---|---|
| `--trust_anchors` | Chemin d'une ancre de confiance PEM |

## Exemples

```powershell
# Lire un fichier
c2patool sample\C.jpg --info

# Signer avec un manifeste
c2patool sample\image.jpg -m manifest.json -o signed.jpg

# Créer un manifeste
c2patool sample\image.jpg -m create.json --create digitalCapture -o created.jpg

# Écrire un sidecar
c2patool sample\image.jpg -s -m manifest.json -o sidecar_signed.jpg

# Approuver un certificat
c2patool signed_own.jpg trust --trust_anchors ca.pem
```

## Codes de sortie

Un code `0` indique un succès. Un code non nul accompagne un message d'erreur, par exemple `Output type must match source type` ou `resource not found`. Voir [Extension de sortie invalide](Depannage-Extension-de-sortie-invalide).
