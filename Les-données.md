## Structure de la Base de Données
La base de données utilisée par 1001mots est construite sur un modèle relationnel, ce qui signifie que les données sont organisées en tables et que les relations entre ces tables sont utilisées pour représenter les différentes informations liées aux enfants et à leur suivi. Cette approche offre une flexibilité et une gestion efficace des données, permettant ainsi une gestion complète des informations.
## Tables de la Base de Données
La base de données est constituée d'un ensemble de tables, chacune étant responsable d'une catégorie spécifique d'informations. Voici une liste des principales tables de la base de données et de leur description :
### AdminUser (Utilisateurs)
Le modèle AdminUser représente les utilisateurs du système et leurs informations. Voici une liste des attributs associés à ce modèle :
* **_current_sign_in_at :_** la date de la session en cours
* **_email :_** l'email de l'utilisateur
* **_name :_** le nom de l'utilisateur
* **_user_role :_** son rôle qui peut être super_admin (administrateur), team_member (membre de l'équipe), logistics_team (membre du pôle logistique) ou caller (Appelant.e)
* **_password :_** son mot de passe
* **_password_confirmation :_** la confirmation du mot de passe
* **_sign_in_count :_** le nombre de connexions effectuées par l'utilisateur, offrant des informations sur son activité dans le système.

![Diagram](https://github.com/milleetunmots/app/assets/4288271/35ebd5e7-1ece-4987-b7b4-58aa5502d057)
