## Description
Cette plateforme est utilisée pour organiser le suivi d'enfants de bas âge par les équipes de l'association 1001mots après leurs inscriptions par leurs parents ou par les professionnels de PMI partenaires. À part les ateliers qui ont lieu en présentiel, le reste de l'accompagnement se fait à distance, par l'envoie de livres par la Poste, de SMS et d'appels de spécialistes. Le contenu des messages, les informations liées aux ateliers et celles recueillies lors des appels sont gérés grâce à la plateforme.
## Principaux cas d'utilisation
* Inscription d'un enfant et son suivi
* Suivi des enfants par une spécialiste

### Inscription d'un enfant et son suivi
- L'inscription d'un enfant se fait soit par un parent avec les liens `app.1001mots.org/inscription1` ou `app.1001mots.org/inscription2`, soit par un professionnel de PMI partenaire avec le lien `app.1001mots.org/inscription3` ou directement par un membre de l'association via la plateforme.
- Lorsque l'inscription est faite par un parent via le lien `app.1001mots.org/inscription2` ou par un professionnel de PMI partenaire, un SMS avec un lien typeform est envoyé pour receuillir des informations sur la famille.
- **Une fiche de suivi** est attribuée à chaque enfant inscrit. Quand l'enfant a d'autres frères et soeurs inscrits, ils sont sur la même fiche.
- On assigne à chaque enfant via sa fiche de suivi une orthophoniste qui sera chargée d'appeler ses parents dans le cadre de l'accompagnement. Les orthophonistes remplissent les fiches de suivi avec les informations recueillies durant les appels.
- Pour accompagner les enfants pendant une période donnée, on crée des groupes appelés "**cohorte**". Chaque cohorte a une date de début et est composée de plusieurs **modules**, qui sont des séries de SMS sur un même thème.
- Le programme d'accompanement est automatisé et consiste à :
-> assigné à chaque enfant se compose d'une série de SMS appelée module, de contacts avec l'orthophoniste et de l'envoi de livres à la famille.
- Assignation d'un programme à un enfant : ce programme consiste en une série de sms / contact avec l'appelante / livre envoyé à la famille + bilan final avec la famille? (Décrire le programme de facon plus précise, et préciser qu'il est maintenant automatisé)

### Suivi des enfants par une spécialiste
- assignations d'enfants à suivre
- Utilisation du module d'envoi de SMS pour envoyer au parent afin de tracker les échanges
- utilisation de la fiche suivi pour s'aider lors des appels (par exemple peut consulter l'historique des échanges sms) et rentrer les informations liés à l'appel et au suivi de l'enfant
- Peut créer des tâches pour le pôle logistique quand il y a un besoin


## Déploiement

[Construire une image docker localement et l'uploader sur dockerhub](https://github.com/milleetunmots/app/wiki/Construire-une-image-docker-localement-et-l'uploader-sur-dockerhub)

[Dupliquer et changer les numéros de téléphones de la base de données de prod en staging](https://github.com/milleetunmots/app/wiki/Dupliquer-et-changer-les-num%C3%A9ros-de-t%C3%A9l%C3%A9phone-la-base-de-donn%C3%A9es-de-prod-en-staging)