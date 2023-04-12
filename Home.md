## Description
Cette plateforme est utilisée pour organiser le suivi d'enfants de bas âge par les équipes de l'association 1001mots après leurs inscriptions par leurs parents ou par les professionnels de PMI partenaires. À part les ateliers qui ont lieu en présentiel, le reste de l'accompagnement se fait à distance, par l'envoie de livres par la Poste, de SMS et d'appels de spécialistes. Le contenu des messages, les informations liées aux ateliers et celles recueillies lors des appels sont gérés grâce à la plateforme.
## Principaux cas d'utilisation
* Inscription d'un enfant et son suivi
* Suivi des enfants par une spécialiste

### Inscription d'un enfant et son suivi
- Différents moyens d'inscriptions : 3 liens /inscription1 /inscription2 / inscription3 + inscription dans la base par un admin directement
- SMS qui part avec un lien typeform pour receuillir des informations sur la famille seulement lors d'une inscription via /inscription2 /inscription3
- 1 fiche de suivi par famille, si plusieurs enfants, ils sont sur la même fiche
- 1 appelante assigné à la famille (via la fiche de suivi)
- Ajout de l'enfant dans un groupe d'enfants qui sont traités durant la même période
- Assignation d'un programme à un enfant: ce programme consiste en une série de sms / contact avec l'appelante / livre envoyé à la famille + bilan final avec la famille? (Décrire le programme de facon plus précise, et préciser qu'il est maintenant automatisé)

### Suivi des enfants par une spécialiste
- assignations d'enfants à suivre
- Utilisation du module d'envoi de SMS pour envoyer au parent afin de tracker les échanges
- utilisation de la fiche suivi pour s'aider lors des appels (par exemple peut consulter l'historique des échanges sms) et rentrer les informations liés à l'appel et au suivi de l'enfant
- Peut créer des tâches pour le pôle logistique quand il y a un besoin


## Déploiement

[Construire une image docker localement et l'uploader sur dockerhub](https://github.com/milleetunmots/app/wiki/Construire-une-image-docker-localement-et-l'uploader-sur-dockerhub)

[Dupliquer et changer les numéros de téléphones de la base de données de prod en staging](https://github.com/milleetunmots/app/wiki/Dupliquer-et-changer-les-num%C3%A9ros-de-t%C3%A9l%C3%A9phone-la-base-de-donn%C3%A9es-de-prod-en-staging)