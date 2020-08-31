Here below a bash script to backup a Redmine website. <br></br>
[Redmine](https://redmine.org/) is a flexible project management web application. Written using the Ruby on Rails framework, it is cross-platform and cross-database. 
The script makes a local backup into /home/redmine folder (but you can adapt to your needs of course) and then push it to a FTP server.

~~~~~~~~
#!/bin/bash
#
NOW=`date +'%Y.%m.%d %T'`
#
echo $NOW' Start'
DB_USERNAME='sql_user'
DB_PASSWORD='PASSWORD'
DB_NAME='redmineDB'
REDMINE_ROOT='/var/www/3.2-stable'
BACKUP_ROOT='/home/redmine/Documents/backup_redmine'
BACKUP_ROOT_REDMINE=$BACKUP_ROOT/redmine
BACKUP_ROOT_REDMINE_TMP=$BACKUP_ROOT/redmine/tmp
#FINAL_FILE='$GS_FILENAME_'`date +%Y%m%d`'.tar.gz'
#
# FTP SETTINGS
#
loginftp=FTP_LOGIN
passftp=FTP_PASSWORD
#hostftp=your.ftp.com
hostftp=FTP_ip
portftp=21
REMOTE_FTP_FOLDER=/redmine-back
#
GS_FILENAME='redmine_winmedia_full_backup_'`date +%Y%m%d`'.tar.gz'
NOW=`date +'%Y.%m.%d %T'`
# BUILDING BACKUP DIRECTORIES
#LOCAL_BACKUP_FOLDER=/home/redmine/Documents/backup_redmine/
echo $NOW' Setting up directories'
mkdir $BACKUP_ROOT -p
mkdir $BACKUP_ROOT_REDMINE -p
rm -rf $BACKUP_ROOT_REDMINE_TMP/db
mkdir $BACKUP_ROOT_REDMINE_TMP/db -p
rm -rf $BACKUP_ROOT_REDMINE_TMP/files
mkdir $BACKUP_ROOT_REDMINE_TMP/files -p
mkdir $BACKUP_ROOT_REDMINE/full -p
#
# BACKUP AND COMPRESSION OF DB AND ATTACHMENTS
NOW=`date +'%Y.%m.%d %T'`
echo $NOW' Backing up database'
/usr/bin/mysqldump -u $DB_USERNAME --password=$DB_PASSWORD $DB_NAME | gzip > $BACKUP_ROOT_REDMINE_TMP/db/mysql_`date +%Y%m%d`.sql.gz
NOW=`date +'%Y.%m.%d %T'`
echo $NOW' Backing up attachments'
rsync -a $REDMINE_ROOT/files/ $BACKUP_ROOT_REDMINE_TMP/files/
NOW=`date +'%Y.%m.%d %T'`
# COMPRESSION
echo $NOW' Packing into single archive'
cd $BACKUP_ROOT_REDMINE_TMP
tar -czf $BACKUP_ROOT_REDMINE/full/$GS_FILENAME ./
#
#CONNECT AND TRANSFERT TO FTP
#
NOW=`date +'%Y.%m.%d %T'`
echo $NOW' ncftp to ftp server'
ncftpput -u $loginftp -p $passftp -P $portftp -F $hostftp $REMOTE_FTP_FOLDER $BACKUP_ROOT_REDMINE/full/'redmine_winmedia_full_backup_'`date +%Y%m%d`'.tar.gz';
NOW=`date +'%Y.%m.%d %T'`
#
echo $NOW' BACKUP AND TRANSFER FINISHED'
#
~~~~~~~~
