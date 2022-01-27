## Prérequis
- Serveur PHP 7.4 et MySQL 
- Avoir un compte [Open weather map](https://home.openweathermap.org/) et conserver la [clé API](https://openweathermap.org/api)


## A préparer
- Connaitre ses identifiants **MySQL**.
- Créer une **base de données** pour l'instance du site.
- Télécharger **les extensions** suivantes : 
	- [Members – Membership & User Role Editor Plugin](https://wordpress.org/plugins/members/).
	- [PDF Plugins For WordPress](https://wp-pdf.com/).
	- [WP Crontrol – WordPress plugin](https://wordpress.org/plugins/wp-crontrol/).
	- [WPS Hide Login – Extension WordPress](https://fr.wordpress.org/plugins/wps-hide-login/) (optionnel) 
- Télécharger [WordPress.org Français](https://fr.wordpress.org/download/) puis suivre son installation
> **Note:** Si vous utilisez **XAMPP** téléchargez le dans le dossier *htdocs*.

## Installation de Wordpress
	 Après le téléchargement de Wordpress:

- Mettre les ID de la base de données crées sur Wordpress.
> **Note:** Si vous utilisez **XAMPP**, l'id est *root* et le mot de passe est *vide*.
- Se connecter sur Wordpress.
- Installer les extensions demandées à l'aide de votre explorateur de fichiers ou client FTP. 
## Configurer les extensions 
- Retourner dans le dossier d'installation de Wordpress, puis se diriger dans le dossier ***/wp-content/plugins*** et extraire les archives des extensions demandées.
> **Attention:** Faites attention aux sous dossiers, mettre le contenu du dossier dans le dossier parent si ça arrive.
- Une fois les extensions pré-requises installées, installer l'extension [écrans connectés](https://github.com/thomas-cardon/plugin-ecran-connecte "https://github.com/thomas-cardon/plugin-ecran-connecte") : 
> **Note:** Si vous êtes en local, il est recommandé le client git pour mettre à jour facilement.
- Installez le [theme-ecran-connecte](https://github.com/thomas-cardon/theme-ecran-connecte "https://github.com/thomas-cardon/theme-ecran-connecte") dans le dossier ***themes*** de *wp-content*.
- Configurez le fichier ***config.php*** situé dans le dossier de l'extension.
> **Note:** Copiez le fichier *config-sample-php* et renommez le en *config.php*
- Activez toutes les extensions et thèmes dans Wordpress dans les onglets **extensions** et **apparence**.
>**Note:** Si vous utilsez **XAMPP** : voici un [accès direct](http://localhost/wordpress/wp-admin/users.php).

Vous pouvez maintenant configurer les comptes.
## Configurer le compte télévision

	Après la création d'un compte:
- Aller dans l'onglet **compte** de wordpress.
- Ajouter le rôle **télévision** au compte crée.