# Manuel d'installation du projet

Work in progress

## Prérequis
- Serveur PHP 7.4 et MySQL 
- Avoir un compte [Open weather map](https://home.openweathermap.org/) et conserver la [clé API](https://openweathermap.org/api)


## A préparer
- Connaitre ses identifiants **MySql**
- Créer une base de données pour l'instance du site
- Télécharger les extensions suivantes : 
	- [Members – Membership & User Role Editor Plugin](https://wordpress.org/plugins/members/).
	- [PDF Plugins For WordPress](https://wp-pdf.com/).
	- [WP Crontrol – WordPress plugin](https://wordpress.org/plugins/wp-crontrol/).
	- [WPS Hide Login – Extension WordPress](https://fr.wordpress.org/plugins/wps-hide-login/) (optionnel) 
- Télécharger [WordPress.org Français](https://fr.wordpress.org/download/) sur le dossier htdocs puis suivre l'installation de wordpress.
> **Note:** Si vous utilisez **XAMPP** téléchargez le dans le dossier htdocs.

## Installation de Wordpress

- Mettre les ID de la base de données crées sur Wordpress
> **Note:** Si vous utilisez **XAMPP**, l'id est "root" et le mot de passe est vide.
- Se connecter sur Wordpress.
- Installer les extensions demandées à l'aide de votre explorateur de fichiers ou client ftp. 
## Configurer les extensions 
- Retourner dans le dossier d'installation de Wordpress, puis dirigez-vous dans **/wp-content/plugins** et extrayez les archives des extensions demandées 
> **Attention:** Faites attention aux sous dossiers, mettre le contenu du dossier dans le dossier parent si ça arrive.
- Une fois les extensions pré-requises installées, installez l'extension écrans connectés : https://wordpress.org/plugins/members/
> **Note:** Si vous êtes en local, il est recommandé le client git pour mettre à jour facilement.
- Installez le thème écrans connectés dans le dossier thèmes de wp-content
- Configurez le fichier de configuration situé dans le dossier de l'extension
- Activez toutes les extensions et thèmes dans Wordpress dans l'onglet **extension** et **apparence**.

Vous pouvez maintenant configurer les comptes.
