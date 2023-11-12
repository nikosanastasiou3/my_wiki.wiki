Add a job using terminal:

`$ sudo crontab -e` \
or \
`$ crontab -e #for current user`

Check the logs with:

`$ grep CRON /var/log/syslog`

Example job with output log file:

`$ 13 10 * * * /home/nikos/cronjob/update.sh > /home/nikos/cronjob/update_log.txt 2>&1
`

