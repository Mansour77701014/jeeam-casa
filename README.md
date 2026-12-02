# Portail JEEAM CASA

Site statique mobile-first prêt à être publié sur Vercel.

## Contenu
- `index.html` : page d'accueil et portail d'invitations WhatsApp.
- QR Code généré automatiquement à partir de l'adresse publique du site après déploiement.
- Liens de la communauté et des quatre groupes déjà intégrés.

## Avant publication
Dans `index.html`, repérer `const CONFIG` à la fin du fichier. Remplacer `Groupe à identifier 1` à `Groupe à identifier 4` par les vrais noms des groupes, une fois les correspondances vérifiées. Les liens d'invitation sont déjà renseignés.

## Publication gratuite sur Vercel
1. Décompresser `jeeam-casa-portal.zip`.
2. Créer un compte sur https://vercel.com/ (ou se connecter).
3. Installer Vercel CLI sur un ordinateur avec Node.js, puis depuis le dossier du projet exécuter :
   `npx vercel --prod`
4. Suivre les étapes proposées. Le projet est un site statique, aucun build ni variable d'environnement n'est nécessaire.
5. Ouvrir l'URL `*.vercel.app` fournie par Vercel. Le QR Code du portail apparaîtra automatiquement.

Alternative : importer le dossier dans un dépôt GitHub, puis choisir ce dépôt dans « Add New → Project » sur Vercel. Laisser Framework Preset sur « Other » et Build/Output Settings vides (fichier `index.html` à la racine).

## Fonctionnement
Le portail facilite l'accès, mais WhatsApp exige que chaque personne confirme son adhésion à la communauté ou à chaque groupe. Aucun ajout automatique et silencieux aux groupes n'est possible via ces simples liens.
