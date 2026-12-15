# Gestion des ventes d’engrais

Application web simple pour un dépôt d’engrais chimiques : clients, ventes (factures), paiements et dettes, stock, rapports et envoi du rapport par WhatsApp au propriétaire.

C’est un site statique : **un seul fichier `index.html`**, sans serveur ni base de données. Il fonctionne sur téléphone et ordinateur, et peut s’installer sur l’écran d’accueil.

## Fonctions principales

- **Vente** : facture avec un ou plusieurs produits, prix modifiable, remise de fidélité automatique (3 % si 1 000 000 FC d’achats dans le mois, 5 % si 10 000 000 FC dans l’année), paiement partiel ou total.
- **Clients** : recherche rapide par nom ou numéro, fiche avec l’historique des achats (date, produits, quantités, prix) et le nombre de ventes.
- **Dettes** : suivi de ce que chaque client doit encore payer.
- **Stock** : départ, entrées, vendu, reste, alerte et rupture ; les stocks épuisés sont cumulés quand un nouveau stock est ajouté.
- **Accueil** : ventes, encaissé, dettes, ventes du jour, meilleur client d’aujourd’hui.
- **Archives** : une vente supprimée est archivée (elle n’est plus comptée) et peut être restaurée.
- **Rapport** : par jour, mois ou année, avec envoi WhatsApp au propriétaire.

## Déployer sur GitHub Pages

### Méthode 1 : la plus simple (sans fichier de workflow)

1. Créez un dépôt sur GitHub (par exemple `gestion-ventes-engrais`) puis envoyez-y tous les fichiers de ce dossier.
2. Dans le dépôt : **Settings → Pages**.
3. Dans « Build and deployment », choisissez **Source : Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**.
4. Après une ou deux minutes, le site est disponible sur :
   `https://VOTRE-NOM-UTILISATEUR.github.io/gestion-ventes-engrais/`

### Méthode 2 : avec GitHub Actions

Le fichier `.github/workflows/pages.yml` est déjà fourni.

1. Envoyez les fichiers sur la branche **main**.
2. **Settings → Pages → Source : GitHub Actions**.
3. Chaque envoi sur `main` redéploie automatiquement le site (onglet **Actions** pour suivre).

### En ligne de commande

```bash
git init
git add .
git commit -m "Première version"
git branch -M main
git remote add origin https://github.com/VOTRE-NOM-UTILISATEUR/gestion-ventes-engrais.git
git push -u origin main
```

## Mettre à jour l’application

Remplacez `index.html` (ou modifiez-le sur GitHub avec le bouton crayon) puis enregistrez (« Commit »). Le site se met à jour tout seul.

## Installer sur le téléphone

Ouvrez l’adresse du site dans Chrome (Android) ou Safari (iPhone), puis **« Ajouter à l’écran d’accueil »**. L’application s’ouvre ensuite comme une application et marche aussi sans connexion après la première ouverture.

## Important : où sont les données ?

- Les données (clients, ventes, stock, paiements) sont enregistrées **dans le navigateur de l’appareil** (`localStorage`), pas sur GitHub. Chaque téléphone ou navigateur a donc ses propres données, et elles ne se synchronisent pas entre appareils.
- Utilisez toujours **le même navigateur et la même adresse** pour retrouver vos données.
- Vider les données du navigateur ou désinstaller l’application **efface** les données. Il n’y a pas encore de sauvegarde/export intégré : ne mettez pas le dépôt GitHub en croyant que les données y sont.
- Le code d’accès de l’application protège l’écran, mais il n’est pas un vrai chiffrement : ne comptez pas dessus pour des données très sensibles.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | L’application complète |
| `manifest.webmanifest`, `icon-192.png`, `icon-512.png` | Installation sur l’écran d’accueil |
| `sw.js` | Fonctionnement sans connexion |
| `.github/workflows/pages.yml` | Déploiement automatique (méthode 2) |
| `.nojekyll` | Demande à GitHub de publier les fichiers tels quels |
