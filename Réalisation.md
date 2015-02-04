# Todo list

- [ ] V0 -> un simple site avec système d'authentification et une base de données
- [ ] V1 -> un simple site internet avec possibilité d'ajouter des flux RSS dans une base de données
- [ ] V2 -> Création du worker (enregistrement des derniers articles dans la base de données)
- [ ] V3 -> Affichage de la liste des articles récupérés par le worker sur le site

# Choix technologiques
Standards à suivre : [http://cs.sensiolabs.org/](http://cs.sensiolabs.org/)
- [ ] framework PHP : [Silex](http://silex.sensiolabs.org/)
- [ ] Gestion des dépendances : [Composer](https://getcomposer.org/) et [Packagist](https://packagist.org/)
- [ ] Pas d'ORM
- [ ] Persistance : BDD SQLite ou mySQL + PDO pour les requêtes