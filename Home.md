Welcome to the pse wiki!

Mise en place : 

Paquets supplémentaires :
- composer
- php7.0-pgsql

Installation de FOSUserBundle :
$ composer update

Paramétrage :
- dans config.yml -> doctrine:dbal:driver
mettre pdo_pgsql à la place de pdo_mysql

Mise à jour BDD :
$ php bin/console doctrine:schema:update --force

Creation utilisateur admin :
$ php bin/console fos:user:create
$ php bin/console fos:user:promote -> ROLE_ADMIN


