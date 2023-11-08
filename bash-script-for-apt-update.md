Create the script in a file:

#!/bin/bash \
sudo apt-get update \
sudo apt-get upgrade -y

Save this file as update.sh in your home directory.

Making the Script Executable:

chmod +x ~/update.sh

Run with:
sudo ./update.sh

Automated with:
sudo crontab -e \
0 2 * * * /home/username/update.sh #Add the following line to run the script daily at 2 AM
