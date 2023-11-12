Create the script in a file:

`#!/bin/bash` \
`sudo apt-get update` \
`sudo apt-get upgrade -y`

Save this file as update.sh in your home directory.

Make the Script Executable:

`chmod +x ~/update.sh`

Run with:
`sudo ./update.sh`

Automated with:
`sudo crontab -e` \
#Add the following line to run the script daily at 2 AM \
0 2 * * * /home/username/update.sh \
#Add the following to output log to a file (replace > with >> to append) \
13 10 * * * /home/nikos/cronjob/update.sh > /home/nikos/cronjob/update_log.txt 2>&1

