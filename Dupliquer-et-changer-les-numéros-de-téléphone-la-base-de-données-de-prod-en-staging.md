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
- Éffacer le dossier postgres contenant la sauvegarde la base `sudo rm -rf data/postgres`
- Effacer les volumes : `docker volume prune`
- Mettre RUN_DB_MIGRATE=0 partout dans le docker-compose.yml
- Relancer les containers : `docker-compose up -d`
- Copier le dump sur le container postgres : `docker cp ~/dump.sql docker_postgres_1:/`
- Se connecter sur le container postgres : `docker-compose exec postgres bash`
- Importer la base : `psql -U USERNAME 'DATABASE' < dump.sql`
- Supprimer le dump du container postgres: `rm dump.sql` 
- Mettre RUN_DB_MIGRATE=1 sur le service rails dans le docker-compose.yml
- Relancer l'app avec le script run-upgrade.sh : `sh run-upgrade.sh`
- Supprimer le dump du serveur de staging: `cd ~ ; rm dump.sql`

## 3. Nettoyer la base de données

- Changer les numéros de téléphone & désactiver les comptes qui ne sont pas whitelist: `docker-compose exec rails bundle exec rake db:replace_phone_numbers_and_disable_accounts`
- Nettoyer les jobs sidekiq déjà programmés : `docker-compose exec rails bundle exec rake sidekiq:clear_queues`