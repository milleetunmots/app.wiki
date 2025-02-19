Ce guide explique comment ajouter un nouveau terrain en l'associant à une liste de codes postaux et en modifiant les méthodes concernées dans différents modèles.

## 1. Déclarer les codes postaux du terrain dans le modèle `Parent`
Dans le modèle `Parent`, définis une constante contenant la liste des codes postaux correspondant au nouveau terrain.

Exemple pour le terrain de Mantes-la-Jolie :
`MANTES_LA_JOLIE_POSTAL_CODE = %w[78520 78200 78711].freeze`

Cette constante permet d'associer les codes postaux au terrain de manière centralisée.

## 2. Modifier la méthode `land` dans `BaseDecorator`
Dans `BaseDecorator`, la méthode `land` doit être mise à jour pour renvoyer le nom du terrain si le `postal_code` est inclus dans la liste définie précédemment.
Cela garantit que lorsqu'un objet possède un code postal correspondant, le nom du terrain est correctement retourné.

## 3. Adapter la méthode `self.by_lands(lands)` dans `Child`
Dans le modèle `Child`, mets à jour la méthode `self.by_lands(lands)` pour inclure le nouveau terrain dans le filtrage des codes postaux.
Cette modification permet d'associer le terrain à ses codes postaux lors des requêtes.

## 4. Ajouter le nom du terrain dans la constante `LANDS` de `Child`
Pour que le nom du terrain apparaisse dans les options de sélection de terrain lors de la création d'ateliers, il doit figurer dans ce tableau.

## 5. Modifier la méthode `land_parents` dans le modèle `Workshop`
Enfin, dans le modèle `Workshop`, ajuste la méthode `land_parents` pour prendre en compte la nouvelle constante.