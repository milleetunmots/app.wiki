## Contexte
Les images docker sont créées de façon automatisée et par le workflow **build** des actions github. (voir le fichier .github/workflows/build.yml)

Cependant, en cas de dysfonctionnement des actions github, il est nécessaire d'être capable de construire l'image docker de production localement et de l'uploader sois-même sur dockerhub.

## Construire l'image docker
1. Lancer docker
2. Se placer à la racine du dossier de son application : `cd /path/to/milleetunmots`
3. Construire l'image de production en utilisant le fichier Dockerfile.release : `docker build -t milleetunmots/app -f Dockerfile.release .`
4. Tager l'image créé afin de pouvoir la différencier sur dockerhub, ici nous allons lui ajouter le tag `develop_local` :  `docker tag milleetunmots/app:latest milleetunmots/app:develop_local`

## Uploader l'image sur dockerhub
Il est requis d'avoir un compte dockerhub et d'être membre de l'organisation milleetunmots afin d'obtenir les droits pour uploader une image.

Si besoin, contacter la personne responsable du compte dockerhub pour demander une invitation.

Une fois connecté à son compte dockerhub sur ca machine, utiliser la commande suivante :
`docker push milleetunmots/app:develop_local`

Sur dockerhub on peut maintenant voir notre image 
<img width="1404" alt="image" src="https://user-images.githubusercontent.com/4288271/215446888-35c78d7a-3ff9-484c-bf95-a2b8aa8d4b05.png">


## Déployer l'image sur staging
1. Se connecter en ssh : `ssh mots-staging`
2. Se placer à la racine de l'app : `cd /opt/docker`
3. Éditer la variable **DOCKER_TAG_RAILS** du fichier **.env** et lui mettre comme valeur le nom de notre tag `develop_local`
4. Lancer le script de mise à jour : `sh run-upgrade.sh`