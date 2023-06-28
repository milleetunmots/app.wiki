# Spot-hit

## Contexte

Spot-hit est la solution d'envoi de SMS/MMS utilisée par 1001mots. Elle sert à envoyer de façon automatisé les sms des modules attribués aux enfants, mais également aux appelantes pour communiquer avec la famille, ce qui permet de garder et de rendre disponible à tous l'historique de la conversation avec la famille.

## Documentation

[https://doc.spot-hit.fr/api/](https://doc.spot-hit.fr/api/)

## Tech

### Environnement

Il y a 3 environnements : Production / Staging / Local avec chacun leur crédits et leur clé API.

Il y a un compte Spot-hit par environnement. Les comptes se staging et Local sont des sous-comptes de Production. Depuis le compte de production il est possible de se connecter aux sous-comptes également.

### Envoi de message

Le service le plus important

**[ProgramMessageService](https://github.com/milleetunmots/app/blob/develop/app/services/program_message_service.rb)** : Ce service a la responsabilité de récupérer tous les paramètres utiles à l'envoi d'un message : (le texte, les destinataires, les images, les liens, etc...), de les formater et d'appeler le bon service plus bas niveau [Spothit::SendSmsService](https://github.com/milleetunmots/app/blob/develop/app/services/spot_hit/send_sms_service.rb) ou [Spothit::SendMmsService](https://github.com/milleetunmots/app/blob/develop/app/services/spot_hit/send_mms_service.rb) pour envoyer le message.


[SpotHit::SendMessageService](https://github.com/milleetunmots/app/blob/develop/app/services/spot_hit/send_message_service.rb) : Class de base dont [Spothit::SendSmsService](https://github.com/milleetunmots/app/blob/develop/app/services/spot_hit/send_sms_service.rb) et [Spothit::SendMmsService](https://github.com/milleetunmots/app/blob/develop/app/services/spot_hit/send_mms_service.rb) héritent. Ces 3 services font les appels à l'API à Spot-hit.

**ATTENTION** un traitement du paramètre `destinataires` est requis, car différent en fonction de l'utilisation de variables dynamiques dans le corps du message, voir le code et la [documentation](https://doc.spot-hit.fr/api/envoyer.html#envoyer-un-sms):
```
if @recipients.instance_of?(Array)
  form.delete('destinataires_type')
  form['destinataires'] = Parent.where(id: @recipients).pluck(:phone_number).join(', ')
elsif @recipients.instance_of?(Integer)
  form.delete('destinataires_type')
  form['destinataires'] = Parent.find(@recipients).phone_number
else
  @recipients.each do |parent_id, keys|
    parent = Parent.find(parent_id)
    keys.each { |key, value| form.store("destinataires[#{parent.phone_number}][#{key}]", value) }
  end
end
``` 


### Upload d'image / MMS

Lors de la création d'une [image](https://github.com/milleetunmots/app/blob/develop/app/models/media/image.rb) dans la médiatèque de la base, un callback est appelé pour Uploader cette image dans spot-hit [SpotHit::UploadMediaService](https://github.com/milleetunmots/app/blob/develop/app/services/spot_hit/upload_media_service.rb). Un ID est retourné par spot-hit et stocké dans la base. Lors de l'envoi d'un MMS, on fait référence à cet ID dans le call API .

### Vérification du nombre de crédits

[app/services/children_support_module/check_credits_service.rb](https://github.com/milleetunmots/app/blob/develop/app/services/children_support_module/check_credits_service.rb) : Service permettant de checker si il y a assez de crédits sur Spot-hit pour programmer tous les SMS/MMS d'un ensemble de modules choisis par les parents.

### Whitelist

Pour éviter les accidents et envoi de sms à des parents ou des personnes qui ne sont pas 1001mots depuis les tests, on a mis en place un code dans [SpotHit::SendMessageService](https://github.com/milleetunmots/app/blob/develop/app/services/spot_hit/send_message_service.rb
pour filtrer les numéros de téléphones et n'autoriser que ceux présent dans uen variable d'environnement SAFE_PHONE_NUMBERS

Cette protection concerne les environnements locaux et de staging.

## Programmation manuel de SMS/MMS

Depuis le menu `Programmer des envois` > `Message`
![image](https://github.com/milleetunmots/app/assets/4288271/5c4dd0db-125d-430e-9846-52e1eda314fb)
L'utilisateur peut choisir une image de la base, la présence d'une image ou non détermine si c'est un SMS ou un MMS qui est envoyé.

Code pertinent:
* [app/admin/message.rb](https://github.com/milleetunmots/app/blob/develop/app/admin/message.rb)
* [app/services/program_message_service.rb](https://github.com/milleetunmots/app/blob/develop/app/services/program_message_service.rb)

## Programmation manuel de module

_Utilisé pour les cohortes v1, doit disparaître à terme_

Depuis le menu `Programmer des envois` > `Module`

Similaire à la programmation manuel de SMS, on choisit d'abord un module de la médiatèque:

![image](https://github.com/milleetunmots/app/assets/4288271/1bbfdc7c-5f99-4342-b4ba-39edeed68404)

puis on édite le contenu et les dates de l'ensemble des sms liés à ce module

![image](https://github.com/milleetunmots/app/assets/4288271/58389e03-8ee3-4381-a0bf-59d1f79c5fb1)

Code pertinent:
* [app/admin/module.rb](https://github.com/milleetunmots/app/blob/develop/app/admin/module.rb)
* [app/admin/module_message.rb](https://github.com/milleetunmots/app/blob/develop/app/admin/module_message.rb)
* [app/services/program_message_service.rb](https://github.com/milleetunmots/app/blob/develop/app/services/program_message_service.rb)

## automatisation des envois de message d'une cohorte

_Utilisé pour les cohortes v2_

Lors du suivi d'un enfant, celui-ci est placé dans une cohorte(_Group_) et un ensemble de tâches asynchrones sont programmées sur plusieurs semaines.

Une de ces Tâches [app/jobs/children_support_module/program_support_module_sms_job.rb](https://github.com/milleetunmots/app/blob/develop/app/jobs/children_support_module/program_support_module_sms_job.rb) est chargée de programmer pour les 5 semaines suivantes les SMS/MMS pour tous les enfants de la cohorte.

Code pertinent:
* [app/jobs/children_support_module/program_support_module_sms_job.rb](https://github.com/milleetunmots/app/blob/develop/app/jobs/children_support_module/program_support_module_sms_job.rb)
* [app/services/children_support_module/check_credits_service.rb](https://github.com/milleetunmots/app/blob/develop/app/services/children_support_module/check_credits_service.rb)
* [app/services/child_support/program_chosen_modules_service.rb](https://github.com/milleetunmots/app/blob/develop/app/services/child_support/program_chosen_modules_service.rb)

## Event et Webhooks

À chaque envoi d'un SMS ou MMS, un event est créé dans la base afin de garder l'historique des messages sur plateforme. Cet historique est accessible depuis le menu : Évenements > SMS envoyé

![image](https://github.com/milleetunmots/app/assets/4288271/f2fdbcb4-a5d6-4b9c-9f89-37910c7026b8) 

Des webhooks ont été configuré sur Spot-Hit afin de mettre à jour le statut des messages : https://www.spot-hit.fr/espace-client/parametres/api

Il y a 3 webhooks : 
* un pour la mise à jour des statuts (`['En attente', 'Livré', 'Envoyé', 'En cours', 'Echec', 'Expiré']`)
* un pour récupérer les réponses des parents aux sms, ces sms sont enregistrés également en tant qu'event, avec `originated_by_app` à false pour faire la distinction avec les SMS envoyés par l'APP
* un pour récupérer les parents qui veulent arrêter de recevoir les SMS (qui répondent STOP)

![image](https://github.com/milleetunmots/app/assets/4288271/16d9fca6-3cde-42e5-ac6e-18210da4ab83)

**Attention, lors d'un envoi d'un gros volume de SMS**, Spot-hit DDos l'app avec des centaines/milliers de requêtes notre webhook pour mettre à jour le statut de ces sms. Pour éviter ce problème on a mis en place du rate-limiting sur les webhooks, voir [config/initializers/rack_attack.rb](https://github.com/milleetunmots/app/blob/develop/config/initializers/rack_attack.rb)

Pour s'occuper des events qui n'auraient pas été mis à jour via webhooks, à cause du rate-limiting par exemple, on a mis en place une tâche asynchrone qui s'exécute tous les matins: [Events::TextMessage::RemoveUnprogrammedJob](https://github.com/milleetunmots/app/blob/develop/app/jobs/events/text_message/remove_unprogrammed_job.rb)

Son nom est un peu mal porté, au début ce job servait à supprimer de la base les events correspondant à des SMS déprogrammés depuis Spot-Hit. Il faut toujours cela mais également met à jour les statuts des events qui sont encore `En attente` dans la base.

**Attention**, la liste des statuts retourné par l'endpoint de Spot-hit https://www.spot-hit.fr/api/campaign/list n'utilise pas les mêmes valeurs de statut que via webhook (Merci Spot-hit). D'où le code suivant qui réajuste les statuts.

![image](https://github.com/milleetunmots/app/assets/4288271/8d4b2fd9-746d-4fd8-9a59-c1e05dab08f1)

_(De façon général, l'API de Spot-hit est assez mal conçue et a de nombreuses incohérences paramètre en français, réponse en anglais, statuts par cohérent entre les différents endponits, etc...)_