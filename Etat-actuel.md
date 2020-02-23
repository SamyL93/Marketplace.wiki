Après avoir récupéré la template, j'ai commencé le laborieux travail de "migration" vers Symfony.
De plus, les fichiers de la template ne suivent pas l'architecture MVC.

Pour rappel, la template récupérée n'est pas complète, certaines pages ( panier, about ...) ne sont pas implémentées.

J'ai donc crée les controlleurs : home pour l'accueil, contact et about avec leur .twig associé.
Un fichier base.html.twig centralise l'ossature générale du site, tous les autres .twig en héritent.

MAJ 23/02 : Le service inscription est implémenté avec assert user unique + encodage du mdp.
 -> entité user crée
 -> formulaire crée
 -> controller security + vue



