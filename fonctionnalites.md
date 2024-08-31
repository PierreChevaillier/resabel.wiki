# Fonction principale

Resabel est un logiciel qui permet aux membres d'un club de s'inscrire à une activité pour un créneau horaire ouvert et en utilisant un support d'activité disponible.

## Inscription individuelle

En tant que membre du club, **je veux m'inscrire à une séance d'activité**, sortie en mer ou séance sur ergo. Pour cela...
1. Je me **connecte** avec mon identifiant personnel et j'arrive ainsi sur ma page d'accueil.
2. L'item `Insertion > Inscription individuelle` du menu principal me permet de **saisir les critères de recherche** d'un créneau disponible sur lequel je pourrai m'inscrire. 
3. Pour m'inscrire à la séance de mon choix, **je clique sur le symbole** qui s'affiche sur les places disponibles correspondant à cette séance. Mon nom apparait dans la liste des inscrites à la séance. 

## Inscription d'un équipage

En tant que membre du club, **je veux inscrire simultanément plusieurs personnes** (typiquement tout un équipage, mais pas forcément) à une séance d'activité, sortie en mer ou séance sur ergo. Pour cela...
1. Je me **connecte** avec mon identifiant personnel et j'arrive ainsi sur ma page d'accueil. Je peux aussi le faire avec une connexion `Club` depuis l'ordinateur en libre service.
2. L'item `Insertion > Inscription équipage` du menu principal me permet de **saisir les critères de recherche** d'un créneau disponible sur lequel je pourrai inscrire une ou plusieurs personnes à une séance.
3. Pour saisir l'équipage **je clique sur le bouton** qui s'affiche en haut de la séance de mon choix.
Ce bouton a pour nom le code du support et le début de la séance, par exemple `830 à 10:00`. J'accède ainsi à la fonction `Inscrire équipage`.
4. J'arrive alors sur un **formulaire de saisie**. Je sélectionne une cheffe de bord (si besoin) et des équipières (si besoin). La composition de l'équipage s'affiche en haut du formulaire. Je n'oublie pas de valider ma saisie, ce qui me ramène au tableau des sorties. 

# Principes généraux

## Ergonomie
L'objectif recherché est de rendre simple la réalisation des opérations qui constituent le coeur de l'application. Pour cela bon nombre de fonctionnalités sont contextuelles : selon que l’on est chef.fe de bord ou pas, administrateurice Resabel ou pas, on n’a pas accès aux mêmes fonctionnalités ; ceci permet de se concentrer sur l'essentiel pour la grande majorité des utilisateurices. 

Le deuxième principe est de présenter les informations d'une manière cohérente quelque soit la plateforme que l'on utilise. Cependant, 
l'ergonomie est pensée en premier pour les plateformes mobiles (smartphone, tablette) : en règle générale, on agit sur le texte qui présente une information (p. ex. les menus ou les participations aux activités). 

## Compte et mot de passe

Chaque membre du club dispose d'un compte. La première raison est de ne pas permettre à une personne étrangère au club d'accéder aux informations de la base de données de Resabel. La seconde est de se protéger individuellement des _boulettes_ en restreignant les données que l'on peut modifier. 

Comme en v1, il est aussi possible de se connecter sur une session '_club_'. Elle est destinée à être utilisée sur l'ordinateur en libre service dans les locaux du club. En effet il serait lent et fastidieux, et ce serait source d'erreur, si chacun devait s'y connecter sous son compte.

## Données collectées

Seules les données strictement nécessaires à l'inscription à une activité et à la vue d'ensemble des inscriptions enregistrées sont stockées dans la base de données. Sont également stockées les données permettant de contacter une personne (téléphone et mail) et de savoir si elle habite loin ou pas (commune de résidence) ainsi que des informations liées à la licence (date de naissance et numéro de licence). 

Les données enregistrées ne doivent être exclusivement utilisées que pour gérer les inscriptions aux activités. Elles ne doivent pas être diffusées à des personnes étrangères au club ou utilisées à d'autres fins.

# Ce qui change par rapport à la v1

Une première version de Resabel fut développée en 2014 ; elle est techniquement obsolète et non sécurisée. La version actuelle reprend les mêmes fonctionnalités que cette version "historique", avec [quelques changements](changements_v1). Elle est beaucoup plus facile à maintenir, à faire évoluer et est sans doute un peu plus sécurisée. 