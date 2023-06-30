## ChildrenSupportModule::ProgramFirstSupportModuleJob

Assign et programme le 1er choix (un module de lecture dépendant de l’age de l’enfant) à tous les parents des enfants de la cohorte.

=> Tous les enfants de la cohorte ont un module de lecture pour chacun de leur parents (soit un ChildrenSupportModule avec un support_module_id, is_programmed: true)

## ChildrenSupportModule::FillParentsAvailableSupportModulesJob

Calcul et rempli les choix possibles pour le prochain module en se basant sur l'age, si la famille est bilingue, les choix précédents, etc...

=> Tous les enfants de la cohorte doivent avoir ces champs remplis:
![image](https://github.com/milleetunmots/app/assets/4288271/845b14c2-59c2-449a-b41e-95482b05ef64)


## ChildrenSupportModule::CreateChildrenSupportModuleJob

Ce module créé pour chacun des enfants de la cohorte un ChildrenSupportModule "vide" (cad avec support_module_id: nil, is_programmed: false). Ce ChildrenSupportModule sera rempli, soit par l'appelante, soir par le parent via le lien sms, soit par le choix de module par défaut.

=> Tous les enfants doivent avoir un ChildrenSupportModule vide par parent après l'exécution de ce job.
![image](https://github.com/milleetunmots/app/assets/4288271/04951810-19fd-4650-a4cb-c4614b321af9)

## ChildrenSupportModule::ProgramSupportModuleSmsJob

Ce module programme les sms pour le parent en fonction du module choisi.

=> Tous les parents doivent avoir une 15zaine de sms/mms programmés 
![image](https://github.com/milleetunmots/app/assets/4288271/ab662bd7-5e38-405e-83bc-570b92ce7eca)

Si ce n'est pas le cas, il faut refaire la programmation à la main pour les enfants en question via la page "Programmer des envois > module" (Cette action peut-être faite par le pôle logistique mais il faut les prévenir!)

## Erreur 500

Si il y a une exception rollbar qui pop sur un des ces modules, en + de corriger l'erreur il faut s'assurer que tous les enfants de la cohorte ont bien les données dans l'état attendu et corriger via la console les données érronées ou manquantes.
