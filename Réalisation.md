# Todo list

- [ ] V0 -> un simple site avec système d'authentification et une base de données
- [ ] V1 -> un simple site internet avec possibilité d'ajouter des flux RSS dans une base de données
- [ ] V2 -> Création du worker (enregistrement des derniers articles dans la base de données)
- [ ] V3 -> Affichage de la liste des articles récupérés par le worker sur le site

# Choix technologiques
Standards à suivre : [http://cs.sensiolabs.org/](http://cs.sensiolabs.org/)

- [ ] Framework PHP : [Silex](http://silex.sensiolabs.org/)
- [ ] Gestion des dépendances : [Composer](https://getcomposer.org/) et [Packagist](https://packagist.org/)
- [ ] Design du site [Twitter Bootstrap](http://getbootstrap.com/)
- [ ] Pas d'ORM
- [ ] Persistance : BDD SQLite ou mySQL + PDO pour les requêtes
- [ ] Tests : [tests unitaires](https://phpunit.de/index.html) [tests fonctionnels](http://docs.behat.org/en/v2.5/)
- [ ] Encryption des mots de passe (via BlowFish) : [http://php.net/manual/fr/function.crypt.php](http://php.net/manual/fr/function.crypt.php)