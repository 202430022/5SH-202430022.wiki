Ce glossaire définit les termes employés dans les pages du wiki et dans les articles du blogue. Chaque terme renvoie à la page qui l'explique.

## A

**Ancre de confiance**
Certificat racine auquel on décide de faire confiance. Elle permet de valider la chaîne de confiance d'une signature. Voir [Manifeste C2PA et chaîne de confiance](Explication-Manifeste-C2PA-et-chaine-de-confiance).

**Assertion**
Élément d'un manifeste qui décrit un fait, par exemple une action ou une empreinte. Chaque assertion porte un label et des données. Voir [Format du manifeste JSON](Reference-Format-du-manifeste-JSON).

## C

**C2PA**
Coalition for Content Provenance and Authenticity. Organisation qui définit le standard de provenance des contenus numériques. Voir [Manifeste C2PA et chaîne de confiance](Explication-Manifeste-C2PA-et-chaine-de-confiance).

**Chaîne de confiance**
Enchaînement entre un certificat signataire, une autorité de certification et une ancre de confiance. Voir [Manifeste C2PA et chaîne de confiance](Explication-Manifeste-C2PA-et-chaine-de-confiance).

**Claim**
Revendication signée qui rassemble les assertions d'un manifeste. Le terme apparaît dans les rapports sous `claim_signature`. Voir [Lire et vérifier un manifeste](Guide-Lire-et-verifier-un-manifeste).

## E

**ES256**
Algorithme de signature elliptique, utilisé par défaut dans les exemples de c2patool. Voir [Format du manifeste JSON](Reference-Format-du-manifeste-JSON).

## M

**Manifeste**
Ensemble signé qui décrit l'origine et les modifications d'un fichier. Il contient des assertions et une signature. Voir [Format du manifeste JSON](Reference-Format-du-manifeste-JSON).

## P

**PS256**
Algorithme de signature basé sur RSA, proposé en alternative à ES256. Voir [Format du manifeste JSON](Reference-Format-du-manifeste-JSON).

## S

**Sidecar**
Fichier `.c2pa` séparé qui contient le manifeste, au lieu de l'incorporer dans l'image. Voir [Commandes c2patool](Reference-Commandes-c2patool).

**Signataire**
Entité qui produit la signature avec un certificat et une clé privée. Voir [Signer avec son propre certificat](Guide-Signer-avec-son-propre-certificat).

## U

**Untrusted**
État d'une signature valide dont le certificat n'est pas relié à une ancre de confiance connue. Voir [Certificat non approuvé](Depannage-Certificat-non-approuve).
