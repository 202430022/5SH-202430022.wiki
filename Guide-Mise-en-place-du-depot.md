Cette page décrit comment reproduire l'organisation du dépôt de ce projet. Elle sert à recréer un site Jekyll avec un blogue, un wiki et des workflows de qualité.

## Vue d'ensemble

Le dépôt contient un dossier `ETC/` qui héberge un site Jekyll basé sur le thème Chirpy. Deux workflows GitHub Actions construisent le site et vérifient la documentation.

## Prérequis

- Un dépôt GitHub privé.
- GitHub Pro, obtenu par GitHub Education.
- Ruby 3.4 et Bundler pour un essai local.
- Git.

## Obtenir GitHub Pro

Dans un dépôt privé, le wiki et la publication du blogue avec GitHub Pages exigent GitHub Pro. La démarche :

1. Créer un compte GitHub avec l'adresse du collège.
2. Aller sur <https://education.github.com/> et demander le **Student Developer Pack**.
3. Fournir une preuve de statut étudiant, par exemple une carte ou un relevé.
4. Attendre l'approbation, qui peut prendre quelques jours.
5. Vérifier que le compte affiche le badge Pro.

Difficulté rencontrée : l'approbation n'est pas immédiate. Il faut faire la demande dès le lancement du travail, sinon la publication du blogue attend.

## Activer le wiki et Pages

1. Dans le dépôt, ouvrir **Settings**, puis **General**.
2. Cocher **Wikis** pour activer le wiki.
3. Ouvrir **Settings**, puis **Pages**.
4. Choisir la source **GitHub Actions**, pas une branche.
5. Cloner le wiki à part : `git clone https://github.com/COMPTE/DEPOT.wiki.git`.

Difficulté rencontrée : le workflow de qualité récupère le wiki. Si le wiki n'a aucune page, la récupération échoue. Il faut créer la page `Home` avant le premier envoi.

## Étapes

### 1. Créer le dossier du site

Placez le site dans `ETC/`, avec `_config.yml`, `Gemfile`, `_posts/`, `_tabs/` et `assets/`.

### 2. Configurer l'adresse

Dans `_config.yml` :

```yaml
url: "https://VOTRE_COMPTE.github.io"
baseurl: "/NOM_DU_DEPOT"
```

### 3. Ajouter le workflow de publication

Le fichier `.github/workflows/pages-deploy.yml` construit le site avec Jekyll et le publie. Il déclenche sur les modifications de `ETC/**`.

### 4. Ajouter le workflow de qualité

Le fichier `.github/workflows/qualite.yml` vérifie la syntaxe Markdown et les liens. Il récupère aussi le wiki dans un dossier `wiki/`.

### 5. Activer Pages

Dans les paramètres du dépôt, section Pages, choisissez la source **GitHub Actions**.

### 6. Vérifier

Poussez une modification dans `ETC/`. Les deux workflows doivent passer au vert.

## Structure attendue

```text
.github/workflows/
  pages-deploy.yml
  qualite.yml
ETC/
  _config.yml
  Gemfile
  _posts/
  _tabs/
  veille/
  experimentation/
  README.md
```

## Points d'attention

- Le workflow de qualité récupère le wiki. Si le wiki n'a pas de page `Home`, l'étape échoue.
- Le `baseurl` doit correspondre au nom du dépôt, sans barre oblique finale.
- La source de publication doit être GitHub Actions, pas une branche.

## Et ensuite

Pour comprendre le contenu, lisez [Manifeste C2PA et chaîne de confiance](Explication-Manifeste-C2PA-et-chaine-de-confiance).
