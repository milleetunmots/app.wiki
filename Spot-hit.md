# Spot-hit

## Contexte

Spot-hit est la solution d'envoi de SMS/MMS utilisée par 1001mots. Elle sert à envoyer de façon automatisé les sms des modules attribués aux enfants, mais également aux appelantes pour communiquer avec la famille, ce qui permet de garder et de rendre disponible à tous l'historique de la conversation avec la famille.

## Documentation

[https://doc.spot-hit.fr/api/](https://doc.spot-hit.fr/api/)

## Tech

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

à compléter...
