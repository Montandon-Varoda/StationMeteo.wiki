# Table des matières
* 1 - But:
* 2 - Objectifs:
* 3 - Conception:
* 3.1 - Stucture de base:
* 3.2 - Formulaire:
* 3.3 - Détail:
* 3.4 - L'impression:
* 4 - Programme:
* 4.1 - Principe:
* 4.2 - Code:
* 5 - Routeur D-Link:
* 6 - Insertion sur le site Zappvion:
* 7 - Améliorations:
* 8 - Conclusion:
* 9 - Liens:
# 1 - But:
L’objectif est de faire une page web qui va chercher les mesures dans la base données de la station météo par rapport aux conditions et à la période date et heure souhaiter, puis ensuite faire une moyenne qu'on affiche sur la page ou on propose à l’utilisateur de voir les mesures en détail. On va ensuite mettre ce programme sur le site zappvion qu'on va mettre sur un pc qui sera cabler à un routeur D-Link qui nous fait le wifi pour se connecter.

# 2 - Objectifs:
Faire une page html avec un formulaire pour filtrer les mesures de la base de donnée.
On doit pouvoir choisir la date et l'heure pour la période.
On doit pouvoir séléctionner les conditions (température, humidité, pluie, vitesse du vent et direction du vent)
Faire une page php pour traiter les mesures et  afficher la moyenne.
Proposer à l'utilisateur de voir toute les mesures en détail.
Mettre en page le site avec le CSS.
Mettre en page pour l'impression la page des détails des mesures. Faire en sorte que se soit lissible.
Rajouter le programme sur le site zappvion.
Mettre le site zappvion sur un autre pc. 
Faire un Wifi pour la sation météo.
# 3 - Conception:
## 3.1 - Stucture de base:
J'ai commencé par faire un shéma de ma page web avec les différentes parties importante de la page.

img

Voici les différentes partie de la page:

Le formulaire: c'est là on choisit la période et les conditions qu'on souhaite appliquer à la base de données pour qu'il nous affiche les moyennes.
Le détail: c'est ici qu'on va retrouver tout les mesures prise selon les condition qui on été appliqué au formulaire juste avant.
L'impression: au moment ou on va imprimer les détails des mesures elle va etre mis en forme pour que se soit lisible.
## 3.2 - Formulaire:
Pour le formulaire je savais déjà comment je voulais le faire un peu prêt. Tout d'abord j'ai séparé le formulaire en 2 parties, la première partie pour les conditions qu'on souhaite et la deuxième pour le choix de la période de temps.

img

La première partie était vite faite car je savais comment je voulais le faire. Pour les conditions, j'ai fais un système de sélection on coche les condition qu'on veut et c'est tout.

Le deuxième partie j'ai plusieur idées donc je les aient comparées. Il me fallait un système simple a mettre en place et compréhensible pour l'utilisteur.

On choisit si on veut une période de 1 jour, 1 semaine, 1mois ou 1 année et puis on sélectionne le jour qui nous intéresse. Exemple : Si on prend le mardi 19 Janvier 2021 et sur un période d’une semaine, il va prendre les mesures depuis le Lundi 18 Janvier jusqu’au dimanche 24 Janvier 2021.
On choisit la date et l'heure de début de la période puis celle de la fin de la période. Exemple : Si on prend le mardi 19 Janvier 2021 à 00:00 et 20 Janvier 2021 à 23.59, il va prendre les mesures entre le 19 Janvier 2021 à 00:00 et le 20 Janvier 2021 à 23:59.
Après réflexion j’ai choisi l’option numéro 2 car elle me semble plus compréhensible pour l’utilisateur, plus simple à mettre en place et plus libre de choix au niveau des périodes.

Ensuite j’ai ajouté un bouton qui va nous permettre d’appliquer la période de temps sur la base de données.

img

## 3.3 - Détail:
On ma demmandé d'ajouter un bouton pour qu'on puisse voir toutes les mesures faite selon les mêmes critères que pour faire les moyennes affichées. C'est pour cela que j'affiche le boutton des détails seulement au moment ou les moyennes sont affichées. Lors ou on appuye sur le bouton du détail il nous redirige a une page qui nous affiche les détail des mesures. Pour la mise en page des mesures j'ai pensé à 2 méthodes. Il me faut la mise en page la plis lisible possible pour l'utilisateur.

La première méthode est d'afficher sous forme de tableau avec chaque ligne une mesure différente.
La deuxième méthode est d'afficher par paquet les mesures.
img

J’ai choisi la première option car c’est pour moi la plus lisible et la plus simple pour comparer les mesures.

La partie la plus complexe de ce sera de faire tout se qui est affichage des mesures des 3 base de données car elles sont asynchrones entre elles aux niveaux du temps.

## 3.4 - L'impression:
La partie de l'impression est de faire une mise page pour l'impression du tableau de détail des mesures pour que se soit lisible. Pour cela j'ai fait un tableau avec le numéro de la mesure, la date et  l'heure, les précipitation, l'humidité, la température, la direction du vent et la vitesse du vent. J'ai ensuite coloré un ligne sur pour ne pas se mélanger les pinceaux.

img

# 4 - Programme:
## 4.1 - Principe:
Mon programme est constitué de 4 fichiers php.

Le premier s’est celui de connexion. Il va nous permettre d’initialiser toutes les sessions et redirige directement sur la page du formulaire.
Le deuxième s’est celui du formulaire. On va afficher le formulaire pour que l'utilisateur puisse choisir la période date / heure et les conditions qu'il souhaite. Un fois que sait valider on va pouvoir aller chercher les mesures dans la base de données avec les critères choisit par l'utilisateur et afficher la moyenne des mesures et proposer à l'utilisateur de voir le détail.
Le troisième s'est le traitement. Après avoir reçu les critères, il va aller chercher dans la base de données toutes les mesures qui correspond aux caractéritiques demandé. Ensuite, on controle s'il n'y a pas d'erreur, si il y en a une on l'affiche à l'utilisateur.
Le quatrième s'est le détail des mesures. Après avoir valider détail, Il va nous rediriger sur un tableau avec chaque ligne une mesures avec les informations qu'on a demandé à la page du formulaire qui seront triées par l'ordre des dates croissant.
## 4.2 - Code:
# 5 - Routeur D-Link:
# 6 - Insertion sur le site Zappvion:
# 7 - Améliorations:
# 8 - Conclusion:
# 9 - Liens:
Le GitLab:
