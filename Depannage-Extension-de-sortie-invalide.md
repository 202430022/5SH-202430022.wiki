## Symptôme

La commande de signature échoue et affiche :

```text
Error: Output type must match source type
```

## Reproduction

```powershell
c2patool sample\image.jpg -m manifest.json -o signed.png
```

Le fichier d'entrée est un JPEG, la sortie demandée est un PNG. c2patool refuse le changement de format.

## Cause

c2patool signe un fichier sans changer son format. L'extension de sortie doit correspondre au type de la source. On ne peut pas convertir un JPEG en PNG par la signature.

## Solution

Gardez la même extension que la source :

```powershell
c2patool sample\image.jpg -m manifest.json -o signed.jpg
```

Si vous avez besoin d'un PNG, convertissez d'abord l'image avec un autre outil, puis signez le PNG :

```powershell
c2patool image.png -m manifest.json -o signed.png
```

## Vérification

Après la correction, `--info` doit afficher `One manifest`. La conversion préalable retire toute signature existante, ce qui est normal.

## Remarque

Cette erreur a été reproduite volontairement pour la documenter. Elle fait partie des essais de l'expérimentation.

## Voir aussi

- [Commandes c2patool](Reference-Commandes-c2patool)
- [Tutoriel : signer sa première image](Tutoriel-Signer-sa-premiere-image)
