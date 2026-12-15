# AURORE — Agenda personnel

Aurore est un agenda personnel autonome, en français, construit en HTML, CSS et JavaScript. Il ne nécessite ni compte, ni serveur applicatif, ni clé API.

## Utilisation locale

1. Téléchargez le dossier du projet.
2. Ouvrez `index.html` dans un navigateur récent (Chrome, Edge, Firefox ou Safari).
3. Les événements, tâches, notes et préférences sont conservés dans le stockage local du navigateur.

**Important :** les données restent liées au navigateur et au profil utilisé. Elles ne sont pas automatiquement synchronisées entre appareils. Utilisez régulièrement **Paramètres → Exporter JSON** pour conserver une sauvegarde.

Le fonctionnement principal est disponible en ouvrant directement `index.html`. Les fonctions PWA (installation et cache hors ligne géré par le service worker) nécessitent une adresse HTTPS, par exemple GitHub Pages.

## Fonctionnalités

- Tableau de bord et aperçu de la journée.
- Calendrier jour, semaine, mois, année et agenda.
- Création, modification, duplication et suppression d'événements.
- Événements récurrents (quotidien, hebdomadaire, bimensuel, mensuel, annuel et intervalle personnalisé en jours).
- Glisser-déposer des événements dans la vue mensuelle.
- Tâches en liste ou Kanban, priorités, échéances et statuts.
- Notes avec sauvegarde automatique.
- Catégories personnalisables avec couleurs.
- Recherche globale.
- Statistiques calculées à partir des données locales.
- Thèmes clair et sombre, couleur d'accent, format horaire et premier jour de semaine.
- Export/import JSON, export ICS, export CSV des tâches et impression.
- Notifications lorsque l'application reste ouverte (les rappels ne sont pas garantis navigateur fermé).

## Publication sur GitHub Pages

1. Créez un dépôt GitHub.
2. Téléversez **tout le contenu** de ce dossier en conservant la structure, notamment `icons/`.
3. Dans le dépôt, ouvrez **Settings → Pages**.
4. Choisissez la branche `main` et le dossier `/ (root)`, puis enregistrez.
5. Ouvrez l'adresse GitHub Pages fournie.

## Installation

- Chrome / Edge : depuis l'adresse HTTPS GitHub Pages, utilisez l'option « Installer Aurore » si elle est proposée.
- macOS Safari : utilisez « Ajouter au Dock ».
- iPhone/iPad : utilisez « Sur l'écran d'accueil ».

Le service worker et le manifeste ne peuvent pas rendre une page `file://` installable. Ils sont activés lorsque l'application est servie en HTTPS ou depuis localhost.

## Confidentialité et limites

Les données restent dans le stockage local du navigateur. Effacer les données du site peut les supprimer. Il n'y a pas de synchronisation cloud, de compte, ni de notifications garanties lorsque le navigateur est fermé.
