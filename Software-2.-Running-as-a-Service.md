The following instructions should be used **after** you've finished calibrating your Pi power monitor.

---

The python program and both Docker images should be setup a service so they can run automatically at boot and recover automatically from any potential errors. Follow the steps below to set this up on your Raspberry Pi using systemd.


1. Create three `.service` files in `/etc/systemd/system/`: 
    
    ```
    sudo su
    cd /etc/systemd/system
    touch power-monitor.service influx.service grafana.service
    ```

2. Edit each file to contain the following contents. Simply use nano <filename> to edit the file, like so:

    `nano power-monitor.service`

    Copy and paste the contents for each file below. To save a file with nano, press Ctrl-o, then Enter, then Ctrl-x. Repeat this for each of the three files outlined below.



    > NOTE: If your username is not `pi`, you'll need to replace the `User=` and the `ExecStart=` directory in each of the three files.



    **power-monitor.service** contents:

	```
	[Unit]
	Description=Raspberry Pi Power Monitor
	After=influx.service
	Requires=influx.service                                                                                                                         

	[Service]
	Restart=always
	RestartSec=1
        StartLimitInterval=120
        StartLimitBurst=5
	User=pi
       	ExecStart=/usr/bin/python3.7 /home/pi/rpi-power-monitor/power-monitor.py

	[Install]
	WantedBy=multi-user.target
	```


    **influx.service** contents:


	```
	[Unit]
	Description=Influx container
	Requires=docker.service
	After=docker.service

	[Service]
	User=pi
	Restart=always
	ExecStart=/usr/bin/docker start influx
	Type=simple

	[Install]
	WantedBy=power-monitor.service
	```


    **grafana.service** contents:

	```
	[Unit]
	Description=Grafana container
	Requires=docker.service
	After=docker.service

	[Service]
	User=pi
	Restart=always
	ExecStart=/usr/bin/docker start grafana
	Type=simple

	[Install]
	WantedBy=power-monitor.service
	```

3. Enable the services with:

    `systemctl enable power-monitor influx grafana`

4. Run `systemctl daemon-reload` to update systemd with the new services.

5. Reboot the system with:

    `reboot 0`

The entire application suite should start automatically now on boot.  When the Pi comes back up, check the status of each application with the following commands:


    sudo systemctl status influx
    sudo systemctl status grafana
    sudo systemctl status power-monitor

You can also confirm that the docker containers are running by issuing the `docker ps` command. Example:

```
pi@raspberrypi:~ $ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                    NAMES
51a0a348c111        grafana/grafana     "/run.sh"                8 days ago          Up 7 minutes        0.0.0.0:3000->3000/tcp   grafana
013caaf13240        influxdb            "/entrypoint.sh infl…"   8 days ago          Up 7 minutes        0.0.0.0:8086->8086/tcp   influx

```

---

### Troubleshooting systemd

You can view the logs from each of the three services by issuing the following command, where `UNIT_NAME` is the name of the service (either `power-monitor`, `influx`, or `grafana`)

`sudo journalctl -b -n 100 -u UNIT_NAME`

> NOTE: The -b flag shows the logs for the current boot.  The -n 100 flag shows the last 100 lines of the log file. You can remove or adjust either of these flags to change the timeframe of the output you want to see.