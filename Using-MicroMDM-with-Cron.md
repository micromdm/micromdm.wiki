# A easy way to autostart MicroMDM with Crontab:

1. Create an mdm-start.sh script with all configurations, key, etc.
1. Test the script with `sh /root/mdm-start.sh`
1. Open `crontab -e` and add:  `@reboot sh /root/mdm-start.sh`

It's important to put the complete path to micromdm in the script file, for example: 
  `/usr/local/sbin/micromdm/micromdm`