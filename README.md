# Sulvania APP

Application Windows 64 bits destinée à l’équipe de Sulvania Group.

## Télécharger et ouvrir

Retrouvez la version actuelle dans les [Releases officielles](https://github.com/Sulvania-Group/sulvania-app/releases/latest).

- [Installer Sulvania APP](https://github.com/Sulvania-Group/sulvania-app/releases/latest/download/Sulvania-App-Setup.exe) pour créer les raccourcis du Bureau et du menu Démarrer.
- [Télécharger l’édition portable](https://github.com/Sulvania-Group/sulvania-app/releases/latest/download/Sulvania-App.exe) pour lancer l’application depuis un fichier autonome.

## Connexion et espaces de travail

Connectez-vous avec votre compte Azuriom Sulvania et votre code de double authentification si demandé. Les rôles autorisés sont Staff, Developper, Builder et Administrateur. La création de compte se fait en dehors de l’application.

Chaque employé gère son calendrier, son cahier des charges individuel et son bloc-notes privés. Toute l’équipe peut consulter le calendrier commun, le cahier général et l’infrastructure. Les administrateurs modifient ces trois espaces partagés.

Dans l’IDE IA, décrivez le plugin Minecraft Paper souhaité. Vous pouvez éditer les fichiers Java et exporter le projet Maven. Les espaces de travail utilisent le service d’équipe de Sulvania. L’IDE utilise la configuration IA de ce service.

## Mises à jour

Depuis la **0.0.2**, le logiciel consulte la dernière release GitHub à chaque démarrage. Si la version est à jour, la fenêtre de connexion s’ouvre. Si une version plus récente est disponible, le logiciel se ferme et l’assistant télécharge la même édition, vérifie sa taille et son empreinte SHA-256 à partir du manifeste signé, applique la mise à jour puis relance Sulvania APP. L’édition portable conserve son emplacement. Une version locale plus récente est conservée.

Si GitHub est inaccessible, la fenêtre de vérification propose de réessayer ou de quitter. En cas d’échec de l’installation, vous pouvez récupérer la version actuelle via les liens ci-dessus.

**Vous utilisez la 0.0.1 alpha ?** Lancez une fois le nouvel installateur ou remplacez votre exécutable portable par la 0.0.2. Les mises à jour suivantes seront automatiques.
