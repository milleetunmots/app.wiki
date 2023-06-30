## Description
Cette plateforme est utilisée pour organiser le suivi d'enfants de moins de 3 ans par les équipes de l'association 1001mots après leurs inscriptions par leurs parents ou par les professionnels de PMI partenaires. À part les ateliers qui ont lieu en présentiel, le reste de l'accompagnement se fait à distance, par l'envoie de livres par la Poste, de SMS et d'appels de spécialistes. Le contenu des messages, les informations liées aux ateliers et celles recueillies lors des appels sont gérés grâce à la plateforme.
## Principaux cas d'utilisation
La plateforme est principalement utilisée pour les cas suivants :

### Inscription d'un enfant et son suivi
- Les parents peuvent inscrire leur enfant en utilisant les liens `app.1001mots.org/inscription1` ou `app.1001mots.org/inscription2`, ou bien un professionnel de PMI partenaire peut le faire via le lien `app.1001mots.org/inscription3`. Les membres de l'association peuvent également inscrire des enfants via la plateforme.
- Lorsque l'inscription est effectuée par un parent via le lien `app.1001mots.org/inscription2` ou par un professionnel de PMI partenaire, un SMS contenant un lien typeform est envoyé pour recueillir des informations sur la famille.
- Chaque enfant inscrit se voit attribuer **une fiche de suivi**. Si l'enfant a des frères et sœurs également inscrits, ils seront tous sur la même fiche.
- Chaque enfant a une appelante responsable (spécialiste de la petite enfance) qui lui est assignée pour les appels de suivi avec les parents. Les appelantes remplissent les fiches de suivi avec les informations recueillies lors de ces appels.
- Pour accompagner les enfants pendant une période donnée, des groupes appelés "**cohortes**" sont créés. Chaque cohorte a une date de début et est composée de plusieurs **modules**, qui sont des séries de SMS sur un même thème.
- Le programme d'accompagnement est automatisé et permet aux parents de choisir les modules, de recevoir les SMS correspondants, ainsi que des appels.

### Suivi des enfants par l'orthophoniste
- Avant le début de l'accompagnement, une spécialiste est assignées à chaque enfant.
- Les spécialistes ont la possibilité d'envoyer des SMS aux parents via la plateforme, ce qui permet d'enregistrer les échanges dans l'historique des parents. Les parents peuvent également répondre aux différents SMS envoyés par la plateforme (ceux de l'appelante comme ceux programmés dans le module) ; c'est leur appelante responsable qui les consulte régulièrement et qui leur répond si besoin.
- Les fiches de suivi des enfants sont remplies au cours des appels à les parents. 
- Les appelantes ont aussi la possibilité de créer des tâches pour les membres du pôle logistique en cas de besoin.

## Fonctionnalités clés
[Spot-hit](https://github.com/milleetunmots/app/wiki/Spot-hit)

## Déploiement

[Construire une image docker localement et l'uploader sur dockerhub](https://github.com/milleetunmots/app/wiki/Construire-une-image-docker-localement-et-l'uploader-sur-dockerhub)

[Dupliquer et changer les numéros de téléphones de la base de données de prod en staging](https://github.com/milleetunmots/app/wiki/Dupliquer-et-changer-les-num%C3%A9ros-de-t%C3%A9l%C3%A9phone-la-base-de-donn%C3%A9es-de-prod-en-staging)

## Notes
[Automatisation du suivi des cohortes](https://github.com/milleetunmots/app/wiki/Notes-sur-l'automatisation-du-suivi-des-cohortes)