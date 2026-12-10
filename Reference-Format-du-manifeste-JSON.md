Cette page décrit les champs du fichier de manifeste JSON accepté par c2patool 0.29.0. Elle sert de référence pour écrire ou relire un manifeste.

## Exemple minimal

```json
{
  "alg": "es256",
  "sign_cert": "sample/es256_certs.pem",
  "private_key": "sample/es256_private.key",
  "claim_generator_info": [{ "name": "Mon outil", "version": "1.0.0" }],
  "assertions": []
}
```

## Champs de signature

| Champ | Type | Rôle |
|---|---|---|
| `alg` | chaîne | Algorithme de signature, `es256` ou `ps256` |
| `sign_cert` | chaîne | Chemin du certificat PEM |
| `private_key` | chaîne | Chemin de la clé privée PEM |
| `ta_url` | chaîne | URL de l'autorité d'horodatage |

## Champs du manifeste

| Champ | Type | Rôle |
|---|---|---|
| `claim_generator_info` | tableau | Nom et version de l'outil qui génère |
| `title` | chaîne | Titre lisible du manifeste |
| `assertions` | tableau | Liste des assertions |
| `ingredients` | tableau | Ressources d'entrée |
| `claim_version` | entier | Version du format de revendication |

## Une assertion

```json
{
  "label": "c2pa.actions",
  "data": {
    "actions": [{ "action": "c2pa.edited" }]
  }
}
```

| Champ | Rôle |
|---|---|
| `label` | Identifiant de l'assertion |
| `data` | Contenu libre de l'assertion |

## Assertions courantes

| Label | Rôle |
|---|---|
| `c2pa.actions` | Actions appliquées au fichier |
| `c2pa.hash.data` | Empreinte du fichier |
| `c2pa.ingredient` | Ressource d'entrée |
| `stds.schema-org.CreativeWork` | Métadonnées de création |

## Vocabulaire des actions

| Action | Sens |
|---|---|
| `c2pa.created` | Création |
| `c2pa.opened` | Ouverture |
| `c2pa.edited` | Modification |
| `c2pa.placed` | Placement dans une composition |

## Types de source

Pour `--create`, le type vient du vocabulaire IPTC : `digitalCapture`, `empty`, entre autres. Voir <https://cv.iptc.org/newscodes/digitalsourcetype/>.

## Remarque sur l'encodage

Le fichier doit être en UTF-8 **sans BOM**. Un BOM provoque `expected value at line 1 column 1`.
