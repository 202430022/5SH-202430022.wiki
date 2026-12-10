Ce guide explique comment lire et vérifier un manifeste C2PA avec c2patool. Il s'adresse à une personne qui a déjà installé l'outil et signé au moins une image.

## Les quatre formes de rapport

c2patool propose plusieurs sorties pour un même fichier :

| Option | Usage |
|---|---|
| (aucune) | Rapport JSON complet du manifeste |
| `--info` | Résumé court pour un contrôle rapide |
| `-d` ou `--detailed` | Rapport détaillé de bas niveau |
| `--tree` | Arbre des assertions et des manifestes |
| `--certs` | Certificats de signature |

## Vérifier un fichier

```powershell
c2patool signed.jpg --info
```

La sortie indique la taille du manifeste et la liste des problèmes de validation. Un fichier sain affiche `One manifest` sans erreur bloquante, hors `signingCredential.untrusted` si le certificat n'est pas approuvé.

## Lire la structure

```powershell
c2patool signed.jpg --tree
```

L'arbre montre le fichier, le manifeste actif et ses assertions. Pour un fichier dérivé, un second manifeste apparaît sous le premier.

## Vérifier un manifeste séparé

Si le manifeste est dans un fichier `.c2pa` à côté de l'image :

```powershell
c2patool sidecar_signed.jpg --external-manifest sidecar_signed.c2pa --info
```

L'outil lit le manifeste externe au lieu de chercher une signature dans l'image.

## Interpréter les codes de validation

| Code | Signification |
|---|---|
| `signingCredential.untrusted` | Signature valide, certificat non approuvé |
| `signingCredential.trusted` | Signature valide et certificat approuvé |
| `assertion.dataHash.mismatch` | Le fichier a été modifié après signature |
| `claimSignature.validated` | La signature du manifeste est correcte |

Un fichier peut cumuler plusieurs codes. `signingCredential.untrusted` et `assertion.dataHash.mismatch` ensemble signifient que le certificat n'est pas approuvé et que le fichier a changé.

## Vérifier la confiance

Pour approuver un certificat local, fournissez une ancre de confiance :

```powershell
c2patool signed_own.jpg trust --trust_anchors ca.pem
```

La sortie contient `validation_state: Trusted` si l'ancre correspond.

## Et ensuite

Si une vérification échoue, consultez [Validation échouée après modification](Depannage-Validation-echouee-apres-modification) ou [Certificat non approuvé](Depannage-Certificat-non-approuve).
