# Spot-hit

## Contexte

Spot-hit est la solution d'envoi de SMS/MMS utilisée par 1001mots. Elle sert à envoyer de façon automatisé les sms des modules attribués aux enfants, mais également aux appelantes pour communiquer avec la famille, ce qui permet de garder et de rendre disponible à tous l'historique de la conversation avec la famille.

## Documentation

[https://doc.spot-hit.fr/api/](https://doc.spot-hit.fr/api/)

## Programmation manuel de SMS/MMS

Depuis le menu `Programmer des envois` > `Message`
![image](https://github.com/milleetunmots/app/assets/4288271/5c4dd0db-125d-430e-9846-52e1eda314fb)
L'utilisateur peut choisir une image de la base, la présence d'une image ou non détermine si c'est un SMS ou un MMS qui est envoyé.

Code pertinent:
* [app/admin/message.rb](https://github.com/milleetunmots/app/blob/develop/app/admin/message.rb)
* [app/services/program_message_service.rb](https://github.com/milleetunmots/app/blob/develop/app/services/program_message_service.rb)