## Structure de la Base de Données
La base de données utilisée par 1001mots est construite sur un modèle relationnel, ce qui signifie que les données sont organisées en tables et que les relations entre ces tables sont utilisées pour représenter les différentes informations liées aux enfants et à leur suivi. Cette approche offre une flexibilité et une gestion efficace des données, permettant ainsi une gestion complète des informations.
## Tables de la Base de Données
La base de données est constituée d'un ensemble de tables, chacune étant responsable d'une catégorie spécifique d'informations. Voici une liste des principales tables de la base de données et de leur description :
### AdminUser (Utilisateurs)
Le modèle AdminUser représente les utilisateurs du système et leurs informations. Voici une liste des attributs associés à ce modèle :
* **_current_sign_in_at :_** la date de la session en cours
* **_email :_** l'email de l'utilisateur
* **_name :_** le nom de l'utilisateur
* **_user_role :_** son rôle qui peut être **super_admin** (administrateur), **team_member** (membre de l'équipe), **logistics_team** (membre du pôle logistique) ou **caller** (Appelant.e)
* **_password :_** son mot de passe
* **_password_confirmation :_** la confirmation du mot de passe
* **_sign_in_count :_** le nombre de connexions effectuées par l'utilisateur, offrant des informations sur son activité dans le système.
### Child (Enfants)
* **_parent1_id :_** Identifiant du premier parent de l'enfant. Il s'agit d'une clé étrangère vers le modèle **Parent**, permettant de lier l'enfant à son premier parent. L'enfant doit obligatoirement en avoir.
* **_parent2_id :_** Identifiant du second parent de l'enfant. C'est également une clé étrangère vers le modèle Parent, permettant de représenter la relation avec le second parent.
* **_first_name :_** Le prénom de l'enfant.
* **_last_name :_** Le nom de famille de l'enfant.
* **_birthdate :_** La date de naissance de l'enfant.
* **_gender :_** Le genre de l'enfant.
* **_should_contact_parent1 :_** Un indicateur (booléen) indiquant si le premier parent devrait être contacté.
* **_should_contact_parent2 :_** Un indicateur (booléen) indiquant si le second parent devrait être contacté.
* **_child_support_id :_** Identifiant lié à une fiche de suivi (**ChildSupport**) pour cet enfant. Il est le même pour les enfants d'une même fratrie puisqu'ils partagent la même fiche de suivi.
* **_registration_source_details :_** Détails sur la source d'inscription de l'enfant.
* **_registration_source :_** L'origine de l'inscription de l'enfant. Les valeurs possibles sont :
> * caf : Pour ceux qui ont reçu un message de la caf.
> * doctor : Inscrits par un centre social/maison des familles.
> * friends : Par l'entourage (famille, amis…).
> * nursery : À la crèche.
> * other : Autre.
> * pmi : Par un professionnel.le de santé (puéricultrice, médecin, pédiatre).
> * therapist : Un orthophoniste.
> * resubscribing : Pour les enfants réinscrits
> * unknown : Inconnue.
* **_group_id :_** Identifiant de la cohorte auquel l'enfant appartient. Il s'agit d'une référence à la table **Group**
* **_family_redirection_urls_count :_** Compteur du nombre d'URLs de redirection de la famille.
* **_family_redirection_url_visits_count :_** Compteur du nombre de visites d'URLs de redirection de la famille.
* **_family_redirection_url_unique_visits_count :_** Compteur du nombre d'URLs de redirection de la famille visités.
* **_family_redirection_unique_visit_rate :_** Taux d'URLs de redirection visités de la famille.
* **_family_redirection_visit_rate :_** Taux de visites d'URLs de redirection de la famille.
* **_discarded_at :_** Date et heure d'éventuel suppression de l'enfant de la base.
* **_security_code :_** Code de sécurité associé à l'enfant, il s'agit d'un nombre hexadécimal aléatoire.
* **_src_url :_** URL d'où l'enfant a été inscrit.
* **_pmi_detail :_** Détail du PMI si l'inscription de l'enfant vient d'un professionnel partenaire.
> * trappes : [78] PMI Trappes.
> * plaisir : [78] PMI Plaisir.
> * orleans : [45] PMI Orléans.
> * orleans_est : [45] PMI Orléans Est.
> * montargis : [45] PMI Montargis.
> * gien : [45] PMI Gien.
> * pithiviers : [45] PMI Pithiviers.
> * olivet : [45] PMI Olivet.
> * sarreguemines : [57] PMI Sarreguemines.
> * forbach : [57] PMI Forbach.
> * mantes_la_jolie_clemenceau : [78] PMI Mantes-la-Jolie Clémenceau.
> * mantes_la_jolie_leclerc : [78] PMI Mantes-la-Jolie Leclerc.
> * gennevilliers_zucman_gabison : [92] PMI de Gennevilliers - Zucman-Gabison.
> * gennevilliers_timsit : [92] PMI de Gennevilliers - Timsit.
> * asnieres_gennevilliers_sst2 : [92] PMI d'Asnières / Gennevilliers - SST2.
> * villeneuve_la_garenne : [92] PMI de Villeneuve-la-Garenne.
* **_group_status :_** Etat de l'accompagnement de l'enfant, avec une valeur par défaut "_waiting_" (en attente). Elle devient "_active_" quand l'enfant intègre une cohorte, "_paused_" quand l'accompagnement de l'enfant est en pause et "_stopped_" quand on arrête le suivi de l'enfant.
* **_group_start :_** Date de début de l'accompagnement de l'enfant.
* **_group_end :_** Date de fin de l'accompagnement.
* **_available_for_workshops :_** Indicateur (booléen) indiquant si l'enfant est disponible pour des ateliers.


![Diagram](https://github.com/milleetunmots/app/assets/4288271/35ebd5e7-1ece-4987-b7b4-58aa5502d057)
