# Bash Scripts

* Delete the subfolder of a directory

`#!/bin/sh
FOLDER='/path/to/FOLDER'
echo $FOLDER
for i in `ls $FOLDER`
do
for j in {'.bash_logout','.bash_profile','.bashrc','.mozilla'}
do
 echo $FOLDER/$i/$j
 rm -rf $FOLDER/$i/$j
done
done
`