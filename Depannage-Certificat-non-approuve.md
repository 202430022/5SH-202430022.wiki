## Symptôme

Après une signature, `c2patool fichier.jpg --info` affiche :

```text
Validation issues:
   signingCredential.untrusted
```

## Cause

La signature est valide, mais le certificat qui a signé n'est pas relié à une ancre de confiance connue. C'est le cas du certificat de test fourni avec l'outil. Ce n'est pas une erreur de manipulation.

## Vérification

Contrôlez d'abord que le fichier est bien signé :

```powershell
c2patool signed.jpg --info
```

Si la sortie contient `One manifest` et `signingCredential.untrusted` seulement, le manifeste est présent et la signature est correcte. Le problème est la confiance, pas la signature.

## Solutions

### Accepter le résultat pour un test

Si vous utilisez le certificat de test, `untrusted` est attendu. Documentez-le et continuez. C'est un résultat valide.

### Utiliser un certificat maison

Créez un certificat et une autorité de certification, puis fournissez l'ancre :

```powershell
c2patool signed_own.jpg trust --trust_anchors ca.pem
```

La sortie doit contenir `signingCredential.trusted` et `validation_state: Trusted`. Voir [Signer avec son propre certificat](Guide-Signer-avec-son-propre-certificat).

## À ne pas faire

Ne modifiez pas la liste de confiance de l'outil pour y glisser le certificat de test. Cela masquerait le problème sans le résoudre et fausserait la vérification.

## Voir aussi

- [Manifeste C2PA et chaîne de confiance](Explication-Manifeste-C2PA-et-chaine-de-confiance)
- [Lire et vérifier un manifeste](Guide-Lire-et-verifier-un-manifeste)
