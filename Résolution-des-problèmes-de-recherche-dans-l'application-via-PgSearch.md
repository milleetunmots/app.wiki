# Résoudre les problèmes liés à la recherche globale (PgSearch)
Il peut arriver que la table pg_search_documents devienne désynchro lorsque l'on modifie les options :against ou si l'on modifie des records sans trigger les callbacks (ex: update_all, etc).
Pour résoudre ces problèmes de synchronisation, qui se manifestent par des erreurs lors d'une recherche (ex: "Les résultats ne peuvent pas s'afficher"), il faut rebuild les pg_search_documents : 
`PgSearch::Multisearch.rebuild(ModelName)`

Il faut lancer cette commande pour les models suivant : Parent, Child, Task, Image, Video.