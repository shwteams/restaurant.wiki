Dans le cadre de ce projet nous utilisons une architecture de développement en couche.
Elle constitué des répertoires : 
- composant
Dans ce répertoire vous trouverez des fichiers préfixé de *com_*. Ceux-ci, contiendrons tous trois fichiers, de préférence, ces fichiers doivent porter le nom des tables de la base de données que vous compter manipuler.
Par exemple, dans ce projet nous manipulerons une table menu. Du coup, nous auront com_menu à l’intérieur duquel il y aura un fichier menu.php. Ce fichier comporte notre vu html, il est dans une class Menu à l'intérieur de laquelle il y aura une méthode static.
Aussi, un fichier nommé controlermenu.php; Comme son nom l'indique, ce fichier est le contrôleur de cette table. c'est dans ce fichier que nous appellerons les fonctions de mis à jour par exemple qui retournerons toutes des json.
Enfin, le fichier menu.js nous permettra d'afficher, envoyer nos requêtes à d'insertion, modification et suppression par ajax à nos contrôleur.
- Services
Nous trouverons dans ce répertoire les répertoires css, js, audio, image et autre répertoire. Comme leurs noms l'indique, il contiendrons les fichiers css, js, son, image.
Vous y trouverez aussi les fichiers 👍 
*center.php : Dans celui la nous appelerons les methodes static d'affichage de notre projet.*, 
*lib.php : ce fichier contiendra toute les fonctions de notre application et retournerons essentiellement des json* et *parameters.php : ce fichier nous permet de définir des variables global*

