# TP 5 – PDO : Gestion des étudiants

Mini-application PHP / MySQL (avec PDO) pour **ajouter**, **afficher** et **supprimer** des étudiants.

## Structure du projet

```
gestion_etudiants/
├── sql/
│   └── creation_base.sql    # création de la base et de la table
├── config/
│   ├── config.php           # paramètres de connexion
│   └── connexion.php        # fonction getConnexion() (PDO)
├── includes/
│   ├── header.php           # en-tête et menu
│   └── footer.php           # pied de page
├── assets/
│   └── style.css            # mise en forme
├── index.php                # accueil
├── ajouter.php              # formulaire d'ajout (INSERT)
├── liste.php                # liste des étudiants (SELECT + filtre)
├── supprimer.php            # suppression (DELETE)
└── README.md
```


## Installation

1. Démarrer **Apache** et **MySQL** dans XAMPP.
2. Copier le dossier dans `C:\xampp\htdocs\gestion_etudiants`.
3. Dans phpMyAdmin (`http://localhost/phpmyadmin`), importer le fichier `sql/creation_base.sql`.
4. Ouvrir `http://localhost/gestion_etudiants/`.

## Auteur

Adam El Fahli — @AdamXSec