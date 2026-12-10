Cette page explique ce qu'est un manifeste C2PA et pourquoi la confiance ne va pas de soi. Elle vise la compréhension, pas la procédure.

## Un manifeste, c'est une histoire signée

Un fichier C2PA transporte un manifeste. Le manifeste décrit ce qui est arrivé au fichier : qui l'a créé, qui l'a modifié, avec quels outils. Il est signé, donc on peut vérifier qu'il n'a pas été réécrit après coup.

Le manifeste ne dit pas si l'image est vraie. Il dit d'où elle vient et ce qu'on lui a fait. C'est une nuance essentielle.

## Les assertions

Un manifeste contient des assertions. Chaque assertion porte un label et des données. Par exemple, `c2pa.actions` liste les actions, et `c2pa.hash.data` stocke une empreinte du fichier.

L'empreinte joue un rôle central. Si quelqu'un modifie un octet du fichier, l'empreinte recalculée ne correspond plus, et la vérification signale `assertion.dataHash.mismatch`.

## La signature

La signature garantit l'intégrité du manifeste, pas celle du fichier. Elle est produite avec une clé privée et vérifiée avec le certificat correspondant. Une signature correcte prouve que le manifeste n'a pas été altéré.

## La chaîne de confiance

Une signature valide ne suffit pas. Il faut savoir si le certificat qui a signé est digne de confiance. C'est le rôle de la chaîne de confiance : un certificat signataire est relié à une autorité de certification, elle-même reliée à une ancre de confiance.

```mermaid
flowchart LR
  A[Certificat signataire] --> B[Autorité de certification]
  B --> C[Ancre de confiance]
  C --> D{Approuvée ?}
  D -->|Oui| E[Trusted]
  D -->|Non| F[untrusted]
```

Quand le certificat n'est pas relié à une ancre connue, l'outil affiche `signingCredential.untrusted`. La signature reste valide, mais le certificat n'est pas approuvé.

## Pourquoi le certificat de test est non approuvé

Le certificat fourni avec les exemples sert aux tests. Il n'est pas sur une liste de confiance publique. C'est pourquoi une signature avec ce certificat donne systématiquement `untrusted`. Ce n'est pas un bug.

## Le rôle de l'ancre

Une ancre de confiance est un certificat racine auquel on décide de faire confiance. Avec `trust --trust_anchors ca.pem`, on fournit cette ancre localement. La vérification passe alors à `Trusted`, mais seulement pour cette machine et cette ancre.

## Ce qu'il faut retenir

- Valide ne veut pas dire approuvé.
- La confiance dépend d'une ancre, pas de l'outil.
- La vérification détecte les modifications, pas les mensonges.
