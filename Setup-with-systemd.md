## Preparations

First, figure out where you want to stuff things. serve2d can be anywhere, as long as the binary is executable. You might want to stuff it into somewhere like /usr/local/bin. I personally don't like mixing binaries kept by a package manager with manually installed ones, so I just put it together with the configuration files and such in /srv/serve2d/.

For the rest of this article, we assume the following structure of files:

```
/srv/
   serve2d/
      serve2d
      serve2d.conf
/var/
   log/
      serve2d.log
/etc/
   systemd/
      system/
         serve2d.service
```

Remember to update the configuration file accordingly (if using log-to-file facility). If you use a different layout, such as putting serve2d.conf in /etc, and the binary in /usr/local/bin, remember to change the paths in the service and configuration files accordingly.

## Service file

First, create the service file in /etc/systemd/system/serve2d.service

```
[Unit]
Description=serve2d protocol multiplexer
After=network.target

[Service]
ExecStart=/srv/serve2d/serve2d /srv/serve2d/conf.json
Restart=always

[Install]
WantedBy=multi-user.target
```

Install it with `sudo systemctl enable serve2d.service`.

## Start and enjoy

`sudo systemctl start serve2d.service`

## Troubleshooting

### serve2d terminates immediately, but log is empty

First, check if the log is enabled and set to the path you're expecting. Check what user serve2d is being started as, and ensure that this user has access to the /var/log/serve2d.log file (or as otherwise configured). The user can be enforced by systemd using the `User=` directive. A common cause for this is that /var/log/serve2d.log is root-owned, which can be fixed with `sudo chown username /var/log/serve2d.log`

If the log is still empty after this, try to start serve2d manually - it might be complaining about the configuration file being invalid.

### serve2d terminates immediately, but log is missing

Same as above. Log isn't being created because the folder /var/log is root owned, and your user therefore do not have permissions to create the log file. Create it with `sudo touch /var/log/serve2d.log`, followed by `sudo chown username /var/log/serve2d.log`

### serve2d terminates immediately

Check the logs. It could be that you're trying to bind it to a port under 1024, which requires root privileges.

### serve2d doesn't seem to do anything

Make sure your firewall is open, and that you have protocols configured.