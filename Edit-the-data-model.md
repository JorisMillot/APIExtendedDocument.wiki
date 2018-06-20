# Modifier le modèle de donnée :
## Rajouter une table (entité) : 
1. Se placer dans le répertoire du projet avec un invite de commande.

![](./Pictures/api3.png)

2. Exécuter la commande 
````
php bin/console doctrine:generate:entity
````

![](./Pictures/api4.png)

3. Entrer le nom de l’entité de la manière suivante : {Nom Projet}{Nom Bundle} :{Nom Entité}

Par exemple : ExtendedDocumentAPIBundle:maTable (ExtendedDocument est le nom du projet et APIBundle le bundle dans lequel se trouvent les entités).

![](./Pictures/api5.png)

4. Choisissez « annotation » comme format de mapping. (Entrée sans saisie permet de valider le choix par défaut qui ici est « annotation »).

![](./Pictures/api6.png)

5. Ajouter des champs. Entrée sans saisie mettra fin à l’ajout de champs. Il sera possible plus tard d’ajouter, modifier et supprimer des champs

a. Saisissez le nom du champ.

b. Saisir le type du champ.

c. Saisir si le champ peut être vide ou non (true = peut être vide).

d. Saisir si le champ doit être unique ou non (true = doit être unique).

![](./Pictures/api7.png)

Note : il n’est pas nécessaire d’ajouter un champ « id » à la classe car il sera ajouté tout seul par l’ORM.

6. A la fin de l’ajout de champ, si tout ce passe bien vous avez quelque chose ressemblant à ça :

![](./Pictures/api8.png)

## Ajouter / modifier des champs :

1. Se placer dans la classe de l’entité à modifier : APIExtendedDocument/src/ExtendedDocument/APIBundle/Entity/{Entité à modifier}

![](./Pictures/api9bis.png)
 
2. Rajouter la variable correspondant au champ à ajouter : (une variable en php s’écrit avec un $ devant le nom de la variable. On ne type pas nos variables en php. On se doit de rajouter le mot clé private ici pour définit le niveau d’accès à la variable car elle se trouve dans une classe php.)  

![](./Pictures/api10.png)

3. Rajouter les annotations pour définir la variable au niveau de la base de données. Les annotations vont permettre à l’ORM (Object-Relational Mapping) de savoir comment faire le lien entre les entité php et les tables en base de données.

![](./Pictures/api11.png)

Types disponibles : 
https://www.doctrine-project.org/projects/doctrine-dbal/en/2.7/reference/types.html

4. Ajouter les accesseurs/mutateurs : 

a. Se placer dans le répertoire du projet avec un invite de commande.

b. Exécuter la commande afin de générer l’entité modifiée :
````
php bin/console doctrine:generate:entities {Projet}{Bundle}:{Entité}
````

![](./Pictures/api12bis.png)

Note : Cette commande permet d’ajouter dans l’entité les méthodes afin d’accéder aux variables que l’on à définit précédemment. Cependant, elle ne supprime pas les méthodes des champs que l’on a supprimé, il faudra le faire manuellement.

Exemple de méthode d’accès et de modification générée dans Metadata : 

![](./Pictures/api12.png)

Mettre à jour les migrations :

C’est l’étape finale, celle où l’on met à jour la base de données. Il faut donc que le projet se trouve sur le même serveur que la base de données à mettre à jour.
Note : Si c’est la première mise à jour des données il faut créer la base de données :
````
php bin/console doctrine:database:create
````

Note : La configuration de la base de données se trouve dans le fichier « APIExtendedDocument/app/config/parameters.yml ». Pour des raisons de sécurité évidentes, ce fichier ne doit JAMAIS être partagé sur un git public. Il est normalement créé à l’installation de composer. S’il n’existe pas il faut le rajouter :
````
parameters:
    database_host: adresse de la base de données (Le plus souvent c’est le serveur lui-même : 127.0.0.1)
    database_port: port de la base de données 
    database_name: nom de la base de données
    database_user: utilisateur base de données
    database_password: mot de passe base de données
````

c. Se placer dans le répertoire du projet avec un invite de commande.

d. Mettre à jour la base de données avec la commande :
````
php bin/console doctrine:schema:update--force
````
Note importante : Si cela est nécessaire, la base de données va supprimer des entrées de la base de données.

## Lier des tables : 

Il existe différents types de liaisons de tables en fonction des cardinalités que l’on souhaite avoir, par exemple :
 
OneToMany / ManyToOne : Une entité est associée à plusieurs entités

OneToOne : Une entité est associée à une seule autre entité.

ManyToMany : Plusieurs entités sont associées à plusieurs autres entités.

Pour plus d’informations sur les associations : 

https://www.doctrine-project.org/projects/doctrine-orm/en/2.6/reference/association-mapping.html

Exemple d’ajout d’association : Un document possède une visualisation 

Dans la classe Visualization : 

On rajoute dans les annotations une association OneToOne.

targetEntity : nom de l’entité cible de l’association.

mappedBy : nom de la colonne primaire de l’entité cible.

![](./Pictures/api13.png)

Dans la classe Document : 

On rajoute dans les annotations une association OneToOne.

targetEntity : nom de l’entité cible de l’association.

invesedBy : la variable qui va contiendra le document dans l’entité Visualization. 

Note : « fetch =  « EAGER » » permet de récupérer les entités en cascade.

![](./Pictures/api14.png)
## Implémentation de l’interface JsonSerializable :

Afin de renvoyer les données sous le format Json, il est nécessaire pour chaque entité d’implémenter l’interface JsonSerializable.

![](./Pictures/api15.png)

Il faudra ensuite implémenter la méthode jsonSerialize(). 

Cette méthode retourne un tableau clé valeur qui sera converti au format JSON.

Par exemple celle de Document :
````
public function jsonSerialize()
{
return [
   'idDocument'=>$this->getId(),
   'metadata'=>$this=>getMetadata()->jsonSerialize(),
   'visualization'=>$this->getVisualization()->jsonSerialize()
   ];
}
````
## Implémentation de l’interface DoctrineEntity :

Cette interface permet d’instancier et modifier des entités sans avoir à modifier la méthode à chaque fois que l’on modifie le modèle. Cependant, les méthodes de l’interface doivent êtres implémentés dans chaque entité lors de leurs créations.

Méthode initEntity : (Cas général à adapter en fonction de l’entité)
````
public function initEntity($request, $controller){
   if($request==null)
     return 'Error:request wasn\'t provided';
   $metadata=$controller->getManager()->getClassdMetadata('ExtendedDocument\APIBundleEntity\{Nom_de_lentite});
   foreach($metadata->getFieldNames() as $key=>$filedName){
   //if the field is required but not provided, return error 400: Bad Request
   if($filedName!='id'&& !$metadata->isNullable($filedName) && $request->get($fieldName,null)==null){
      return 'Error: some parameters are missing: '.$filedName;
   }
   if($fieldName != 'id'){
       $methodSet='set'.ucfirst($fieldName);
       $this->$methodSet($request->get($fieldName,null));
    }
  }
  return 1;
}
````

Attention : il est difficile de rendre le code totalement générique (par exemple avec le cas spécial de Metadata qui nécessite l’upload d’un fichier sur le serveur). Dans ce cas là il faut adapter le code des méthodes (voir les implémentations dans Document et initEntity de Metadata).

Méthode editEntity (Cas général à adapter en fonction de l’entité) :
````
public function editEntity($request, $controller)
{
   $metadata = $controller->getManager()->getClassMetadata('ExtendedDocument\APIBundle\Entity\{Nom de l’entité}');
   foreach ($metadata->getFieldNames() as $key => $fieldName){
      if($fieldName != 'id'){
         $methodSet = 'set'.ucfirst($fieldName); //contains the name of the method to call for each field
         $this->$methodSet($request->get($fieldName,null));
      }
   }
}
````


