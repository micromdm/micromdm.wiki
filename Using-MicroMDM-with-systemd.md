# A easy way to autostart MicroMDM with Crontab:

1. Create a mdm-start.sh script with all configurations, key, etc.
1. Test the script bei simple `sh /root/mdm-start.sh`
1. Open `crontab -e` and put in:  `@reboot sh /root/mdm-start.sh`

Important is to put the complete path to micromdm in die script file, for example: 
  `/usr/local/sbin/micromdm/micromdm`