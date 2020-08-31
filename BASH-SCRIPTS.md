# Bash Scripts

* SERVER TO SERVER WORDPRESS MIGRATION

~~~~~~~~
#!/bin/bash
NOW=`date +'%Y.%m.%d'`
echo $NOW' Start'
#################################### LOCAL ####################################
############ local credentials SQL ####################

SITE_NAME="site-name"
DB_USERNAME="db-username"
DB_PASSWORD="secret_password"
DB_NAME="db-name"
############ local files ###########################################################
##dossier local WP
WP_ROOT="/var/www/root-folder"
##Dossier root Backup
LOCAL_ROOT_BACK='/home/path/site_backup'
##Dossier local SQL backup
LOCAL_SQL_BACK="/home/path/site_backup/sql/"
#################################### REMOTE #############
############ SSH crendentials ####################################
##remote host
REMOTE_HOST="backup_server"
##if no ssh config file
#USER_SSH="root"
#PASSWORD_SSH="secret_password"
############ remote files ####################################
##remote files
REMOTE_BACKUP_ROOT="/home/path/remote_site-bck"
##remote sql folder
REMOTE_BACKUP_SQL="/home/path/remote_db-bck/sql"
#####################################################################
##  This step is only if you have configured on your sql server the mysql.cnf file. 
## Under Debian it's /etc/mysql/debian.cnf
echo $NOW 'Backing up database'
/usr/bin/mysqldump --defaults-file=/etc/mysql/debian.cnf $DB_NAME > $LOCAL_SQL_BACK$DB_NAME_$NOW.sql
#####################################################################
echo "transfering db to $REMOTE_HOST"
rsync -avz --progress -e ssh $LOCAL_SQL_BACK $REMOTE_HOST:$REMOTE_BACKUP_SQL
##if no ssh config file
#rsync -avz --progress -e ssh $LOCAL_SQL_BACK $USER_SSH@$REMOTE_HOST:$REMOTE_BACKUP_SQL
#####################################################################
echo "transfering wp_root to $REMOTE_HOST"
rsync -avz --progress -e ssh $WP_ROOT $REMOTE_HOST:$REMOTE_BACKUP_ROOT
##if no ssh config file
#rsync -avz --progress -e ssh $WP_ROOT $REMOTE_HOST:$REMOTE_BACKUP_ROOT
echo "migration $SITE_NAME completed"
~~~~~~~~

