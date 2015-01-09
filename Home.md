# Contexte
Cours de développement WEB de troisième année de Bachelor.

# Description
Application de prise, gestion et partage de notes personnelles de cours.

# Fonctionnalités

-   Enregistrement/Authentification des utilisateurs.
-   En tant qu'utilisateur connecté
    -   Créer une/des classes
    -   Ajouter des cours spécifiques à une classe
    -   Gérer la visibilité/accès de la classe et des notes de celles-ci (lecture/écriture, invitation ou adhérence à la demande, etc.)
    -   Inviter des utilisateurs à rejoindre la classe / gérer les droits de ceux-ci
    -   Créer/éditer/supprimer/lire des notes de cours appartenant à la classe (CRUD)
           - Les notes appartiennent à un dossier propre au cours, sont datées avec un titre et un auteur.
    -   Rejoindre une autre classe (sur invitation ou de soi-même dépendant des droits)
    -   Rechercher une classe
    -   Uploader un fichier de note externe (pas rédigé sur le site internet)
    -   Se désinscrire (les fichiers et notes ajoutés persistent)
    -   Les ayants droits peuvent partager un dossier ou un fichier de notes à la manière de dropbox (lien publique avec clé)

# Fonctionnalités additionnelles
-   Calendrier ajout devoirs/Travaux/horaires/salles.
-   Télécharger les notes (pdf)
-   Rating des notes


# Contraintes 
-   Utilisation du framework Laravel.
-   Interfaçage d'une base de données

## [Conception Générale](Conception-Générale)

##[Documentation](Documentation)

## Note
Le site a été designé sous Firefox et est destiné à être utilisé en 1080p.
