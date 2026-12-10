## Symptôme

Après avoir modifié une image signée, la vérification affiche :

```text
Validation issues:
   signingCredential.untrusted
   assertion.dataHash.mismatch
```

Ou, si le fichier a été ré-encodé entièrement :

```text
Information for 
No C2PA Manifests.
```

## Cause

Le manifeste contient une empreinte du fichier au moment de la signature. Toute modification change les octets, donc l'empreinte recalculée ne correspond plus. Un ré-encodage complet retire aussi le manifeste, car le nouveau fichier n'est pas produit par c2patool.

## Distinguer les deux cas

| Cas | Message |
|---|---|
| Un octet modifié | `assertion.dataHash.mismatch` |
| Fichier ré-encodé | `No C2PA Manifests` |

Le premier cas prouve que le fichier a été altéré après signature. Le second signifie que la signature a disparu.

## Que faire

### Si la modification est volontaire

Re-signez le fichier modifié avec c2patool. Le nouveau manifeste repart d'une empreinte à jour.

### Si la modification est involontaire

Restez sur le fichier d'origine. Une vérification réussie sur l'original confirme qu'il n'a pas changé.

### Pour un fichier ré-encodé

Il faut le re-signer. Le manifeste d'origine ne peut pas être récupéré à partir du fichier ré-encodé.

## À ne pas faire

Ne réécrivez pas l'empreinte à la main. Le manifeste est signé, donc toute retouche casse la signature.

## Vérification

Après re-signature :

```powershell
c2patool fichier-resigne.jpg --info
```

La sortie doit afficher `One manifest` sans `assertion.dataHash.mismatch`.

## Voir aussi

- [Manifeste C2PA et chaîne de confiance](Explication-Manifeste-C2PA-et-chaine-de-confiance)
- [Lire et vérifier un manifeste](Guide-Lire-et-verifier-un-manifeste)
