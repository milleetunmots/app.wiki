# Dupliquer et anonymiser la base de données de prod en staging

## 1. Télécharger la base de donnés de prod

- Se connecter en ssh au serveur de prod : `ssh mots-prod`
- Créer un dump de la base de données : `pg_dump -h DB_HOST --username DB_USERNAME DB_NAME > ./dump.sql` (remplacer les valeurs par les identifiants.)
- Télécharger le dump sur sa machine : `scp mots-prod:dump.sql .`
- Ne pas oublier de supprimer le fichier présent sur le serveur de prod : `ssh mots-prod` -> `rm dump.sql`

## 2. Installer la base de données sur le staging

- Uploader le fichier sur le serveur de staging : `scp ./dump.sql mots-staging:`
- se connecter en ssh au serveur de staging : `ssh mots-staging`
- effacer la base de données actuelle : `docker-compose exec rails rails db:drop`
- recréer une base de données vide : `docker-compose exec rails rails db:create`
- installer le dump dans la base de données :

## 3. Nettoyer la base de données

- changer les numéros de téléphone : `docker-compose exec rails bundle exec rake db:replace_phone_numbers`
- nettoyer les jobs sidekiq déjà programmés : `docker-compose exec rails bundle exec rake sidekiq:clear_queues`