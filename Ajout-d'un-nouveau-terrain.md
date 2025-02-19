Ce guide explique comment ajouter un nouveau terrain en l'associant à une liste de codes postaux et en modifiant les méthodes concernées dans différents modèles.

## 1. Déclarer les codes postaux du terrain dans le modèle `Parent`
Dans le modèle `Parent`, définis une constante contenant la liste des codes postaux correspondant au nouveau terrain.

Exemple pour le terrain de Mantes-la-Jolie :
`MANTES_LA_JOLIE_POSTAL_CODE = %w[78520 78200 78711].freeze`

Cette constante permet d'associer les codes postaux au terrain de manière centralisée.

## 2. Modifier la constante `LANDS` de `Child`
Ajoute une paire clé-valeur avec avec le nom du terrain en clé et la constance des codes postaux en valeur dans la constante LANDS de Child.