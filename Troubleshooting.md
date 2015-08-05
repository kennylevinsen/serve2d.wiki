### Rules with localhost doesn't work

Are you on Linux/OS X, using a nocgo variant? Try 127.0.0.1 instead.

### serve2d terminates immediately, but log is empty

First, check if the log is enabled and set to the path you're expecting. Check what user serve2d is being started as, and ensure that this user has access to the /var/log/serve2d.log file (or as otherwise configured). The user can be enforced by systemd using the `User=` directive. A common cause for this is that /var/log/serve2d.log is root-owned, which can be fixed with `sudo chown username /var/log/serve2d.log`

If the log is still empty after this, try to start serve2d manually - it might be complaining about the configuration file being invalid.

### serve2d terminates immediately, but log is missing

Same as above. Log isn't being created because the folder /var/log is root owned, and your user therefore do not have permissions to create the log file. Create it with `sudo touch /var/log/serve2d.log`, followed by `sudo chown username /var/log/serve2d.log`

### serve2d terminates immediately

Check the logs. It could be that you're trying to bind it to a port under 1024, which requires special privileges.

### serve2d doesn't seem to do anything

Make sure your firewall is open, and that you have protocols configured. Try locally from the server.