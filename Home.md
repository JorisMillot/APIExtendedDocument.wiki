# Introduction : 
L’API Extended Document est une API reliée à une base de données permettant le stockage de documents et de leurs données (ex : métadonnées, données de visualisation, …).

L’API permet aussi de récupérer de différentes manières les informations stockées sous le format JSON.
Les données sont stockées dans une base donnée postgreSQL. Cependant, nous n’aurons (normalement) jamais besoin d’aller modifier le schéma de données à la main dans la base de données.

Une table en base de données est un ensemble de champs qui permettrons de stocker nos données.
Les tables peuvent être reliées entre elles en créant des associations. Ces associations peuvent êtres uniques, multiples.
Une table possède des attributs / champs qui représentent les données. Chaque champ possède un type et peut être obligatoire ou non. On peut aussi lui assigner une valeur par défaut.

Dans le modèle d’origine, un document possède une table de métadonnée et une table de visualisation. La relations entre la table document et la table de visualisation ainsi que celle de métadonnée est une relation « OneToOne », c’est-à-dire qu’un document possède une table de visualisation, un document possède une table de métadonnées.

L’API Extended Document est un projet Symfony. Les projets Symfony ont une structure basée sur le design pattern MVC (Modèle, Vue, Contrôleur). Le modèle est la partie qui définit les données, dans Symfony un modèle est composé d’entité, chaque entité est décrite par une classe PHP. Ici, chaque entité représentera une table en base de données. 

Le contrôleur va être la partie qui va manipuler les données, c’est une classe PHP dans Symfony. La vue est la partie affichage, dans Symfony on utilise Twig afin de créer des « templates » de page html. Dans l’API Extended Document la vue ne nous intéresse pas car elle ne renvoie pas de page HTML mais juste des codes d’erreur, de succès ou du JSON. 

Ce document va détailler comment modifier le projet afin de modifier le modèle de données. Juste modifier les entités n’est pas toujours suffisant car le fonctionnement du contrôleur dépend aussi du modèle de donnés dans certains cas (Exemple : getDocuments par date avec les différents types de dates).
