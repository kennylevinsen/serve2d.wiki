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
