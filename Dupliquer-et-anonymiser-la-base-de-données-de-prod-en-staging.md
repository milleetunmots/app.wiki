# Dupliquer et anonymiser la base de données de prod en staging

## 1. Télécharger la base de donnés de prod

- Se connecter en ssh au serveur de prod : `ssh mots-prod`
- Créer un dump de la base de données : `pg_dump -h DB_HOST --username DB_USERNAME DB_NAME > ./dump.sql` (remplacer les valeurs par les identifiants.)
- Télécharger le dump sur sa machine : `scp mots-prod:dump.sql .`
