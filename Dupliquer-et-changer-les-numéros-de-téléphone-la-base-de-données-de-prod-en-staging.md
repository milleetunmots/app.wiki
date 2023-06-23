# Dupliquer et anonymiser la base de données de prod en staging

## 1. Télécharger la base de donnés de prod

- Se connecter en ssh au serveur de prod : `ssh mots-prod`
- Créer un dump de la base de données : `pg_dump -h DB_HOST --username DB_USERNAME DB_NAME > ./dump.sql` (remplacer les valeurs par les identifiants.)
- Télécharger le dump sur sa machine : `scp mots-prod:dump.sql .`
- Ne pas oublier de supprimer le fichier présent sur le serveur de prod : `ssh mots-prod` -> `rm dump.sql`

## 2. Installer la base de données sur le staging

- Uploader le fichier sur le serveur de staging : `scp ./dump.sql mots-staging:`
- Se connecter en ssh au serveur de staging : `ssh mots-staging`
- Se déplacer dans le dossier de l'application : `cd /opt/docker`
- Arrêter l'application de staging : `docker-compose down --remove-orphans`
- Effacer la base de données actuelle : `docker-compose run -e RUN_DB_MIGRATE=0 -e DISABLE_DATABASE_ENVIRONMENT_CHECK=1 rails rails db:drop`
- Recréer une base de données vide : `docker-compose run -e RUN_DB_MIGRATE=0 rails rails db:create`
- Installer le dump dans la base de données :

## 3. Nettoyer la base de données

- Changer les numéros de téléphone : `docker-compose exec rails bundle exec rake db:replace_phone_numbers`
- Nettoyer les jobs sidekiq déjà programmés : `docker-compose exec rails bundle exec rake sidekiq:clear_queues`