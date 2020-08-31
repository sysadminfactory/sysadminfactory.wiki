Let's give a string like this one:
`1XYZ00`

we need to change the first number at position 1, and only this one, and replace with 9.

The solution is below with SED capture Group

~~~~~~~~
#!/usr/bin/bash
set -e
set -x
FOLDER_INPUT="/home/user/"
FOLDER_OUTPUT="/home/user/"
FILE_INPUT="FILE_TO_REPLACE.xml"
FILE_OUTPUT="FILE_REPLACED.xml"
#
echo "Let's do a backup of FILE_INPUT into .bak file inside FOLDER_OUTPUT"
#
cp $FOLDER_INPUT/$FILE_INPUT $FOLDER_INPUT/$FILE_INPUT.bak;
# matches any number followed by 3 uppercase and 2 digit characters
sed -E 's/[0-9]([A-Z]{3}[0-9]{2})/9\1/' $FILE_INPUT
# matches digit '1' followed by 3 uppercase and 2 digit characters
sed -E 's/1([A-Z]{3}[0-9]{2})/9\1/' $FILE_INPUT
#
mv $FOLDER_INPUT/$FILE_INPUT $FOLDER_OUTPUT/$FILE_OUTPUT
echo "DONE"
~~~~~~~~