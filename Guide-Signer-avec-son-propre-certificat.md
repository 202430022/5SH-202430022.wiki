Ce guide explique comment signer une image avec un certificat que vous créez vous-même, puis comment l'approuver localement pour obtenir un état `Trusted`. Il s'adresse à une personne à l'aise avec la ligne de commande.

## Pourquoi un certificat maison

Le certificat fourni avec les exemples est un certificat de test. Il n'est pas approuvé, donc la vérification affiche `signingCredential.untrusted`. Avec un certificat maison et une ancre de confiance locale, vous pouvez obtenir un état `Trusted` et comprendre le mécanisme.

## Prérequis

- OpenSSL 3.x. Sous Windows, WSL fournit généralement OpenSSL.
- c2patool 0.29.0 installé.

Vérifiez OpenSSL :

```bash
openssl version
```

## Étape 1 : créer l'autorité de certification

Dans un dossier de travail, avec WSL :

```bash
openssl ecparam -name prime256v1 -genkey -noout -out ca.key
openssl req -x509 -new -key ca.key -sha256 -days 365 -out ca.pem \
  -subj "/CN=ETC Test CA" -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign"
```

## Étape 2 : créer le certificat signataire

```bash
openssl ecparam -name prime256v1 -genkey -noout -out leaf.key
openssl req -new -key leaf.key -out leaf.csr -subj "/CN=ETC Signer"
printf "basicConstraints=critical,CA:FALSE\nkeyUsage=critical,digitalSignature\nextendedKeyUsage=emailProtection\n" > leaf.ext
openssl x509 -req -in leaf.csr -CA ca.pem -CAkey ca.key -CAcreateserial \
  -out leaf.pem -days 365 -sha256 -extfile leaf.ext
```

Le certificat signataire doit avoir l'usage étendu `emailProtection`, sinon la signature est refusée.

## Étape 3 : écrire le manifeste

```json
{
  "alg": "es256",
  "sign_cert": "leaf.pem",
  "private_key": "leaf.key",
  "claim_generator_info": [{ "name": "Certificat maison", "version": "1.0.0" }],
  "assertions": []
}
```

## Étape 4 : signer

```powershell
c2patool sample\image.jpg -m own.json -o signed_own.jpg
```

## Étape 5 : vérifier avant approbation

```powershell
c2patool signed_own.jpg --info
```

La sortie affiche `signingCredential.untrusted`. C'est normal : l'ancre n'est pas encore fournie.

## Étape 6 : approuver avec l'ancre

```powershell
c2patool signed_own.jpg trust --trust_anchors ca.pem
```

La sortie contient `signingCredential.trusted` et `validation_state: Trusted`. La chaîne de confiance est établie localement.

## Points d'attention

- Gardez `ca.key` privée. Ne la versionnez jamais.
- L'approbation vaut pour cette machine et cette ancre, pas pour le monde entier.
- Si la signature échoue, vérifiez l'usage étendu du certificat.

## Et ensuite

Pour comprendre le rôle de la confiance, lisez [Manifeste C2PA et chaîne de confiance](Explication-Manifeste-C2PA-et-chaine-de-confiance).
