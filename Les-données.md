## Structure de la Base de Données
La base de données utilisée par 1001mots est construite sur un modèle relationnel, ce qui signifie que les données sont organisées en tables et que les relations entre ces tables sont utilisées pour représenter les différentes informations liées aux enfants et à leur suivi. Cette approche offre une flexibilité et une gestion efficace des données, permettant ainsi une gestion complète des informations.
## Tables de la Base de Données
La base de données est constituée d'un ensemble de tables, chacune étant responsable d'une catégorie spécifique d'informations. Voici une liste des principales tables de la base de données et de leur description :
### AdminUser (Utilisateurs)
Le modèle AdminUser représente les utilisateurs du système et leurs informations. Voici une liste des attributs associés à ce modèle :
* current_sign_in_at : la date de la session en cours
* email : l'email de l'utilisateur
* name : le nom de l'utilisateur
* user_role : son rôle qui peut être super_admin (administrateur), team_member (membre de l'équipe), logistics_team (membre du pôle logistique) ou caller (Appelant.e)
* password : son mot de passe
* password_confirmation : la confirmation du mot de passe
* sign_in_count : le nombre de connexions effectuées par l'utilisateur, offrant des informations sur son activité dans le système.

![Diagram](https://github.com/milleetunmots/app/assets/4288271/35ebd5e7-1ece-4987-b7b4-58aa5502d057)
