# Adding a log size limit to systemd journalctl 

Prevent log files growing forever and filling up disk space. Best practice is to add some sort of limit to log file growth. 
journalctl provides a way to add custom user config without needing to edit the default config files.
That way changes should persist even if the package updates the original config files: 

Before:
```
$ journalctl --disk-usage
Archived and active journals take up 3.5G in the file system.
```

Create a drop in user file to override the default settings: 
```
sudo mkdir /etc/systemd/journald.conf.d
sudo touch /etc/systemd/journald.conf.d/journald.conf
```

Add this to the file: 
```
# User settings to prevent journal logs growing indefinitely
[Journal]
SystemMaxUse=2G
SystemMaxFiles=256 
```

I picked 2G and 256 for myself, but other options might be something like keeping one year of logs: 
`MaxRetentionSec=1year` or `MaxRetentionSec=12month`

Restart systemd-journald to apply the settings: 
`$ sudo systemctl restart systemd-journald`

After:
```
$ journalctl --disk-usage
Archived and active journals take up 1.9G in the file system.
```
