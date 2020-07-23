#### Note: These steps will quickly build you the exact same dashboard that you've probably seen in the [screenshot on the Wiki homepage](https://raw.githubusercontent.com/David00/rpi-power-monitor/images/docs/Energy%20Dashboard.png). This dashboard makes assumptions about the role of each current transformer in your deployment, and is only provided as a template for you to modify to work with your environment.

At this point, you should have already installed the Docker image for Grafana and InfluxDB.  Grafana is the dashboard/display software, and InfluxDB is the time-series database where the data actually lives.  Check their statuses to make sure they are running by issuing the `docker ps` command:

```
pi@raspberrypi:~ $ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                    NAMES
6a8e27177959        grafana/grafana     "/run.sh"                2 minutes ago       Up 2 minutes        0.0.0.0:3000->3000/tcp   grafana
293330153d35        influxdb            "/entrypoint.sh infl…"   2 months ago        Up 5 days           0.0.0.0:8086->8086/tcp   influx
```

You can see above in the STATUS column that both of my docker containers are up.  


## Dashboard Setup

1. Open a web browser from another device on your LAN and navigate to your Raspberry Pi's IP address, port 3000. My Pi's IP is `192.168.10.116` so I will navigate to `http://192.168.10.116:3000`

2. Enter Grafana's default credentials and login: Username: `admin`  Password: `admin`. Follow the prompts to change the admin password.

3. On the left hand side, click on the settings wheel (gear icon). Under the Data Sources tab, select Add Data Source. Find InfluxDB and select it.

4. For the URL, enter `http://172.17.0.1:8086`
    * _Note: This IP is the URL of the Docker proxy IP on your Pi. Since we are running Grafana inside of a Docker container, `localhost` will not work here. If you use a different IP address for your Docker network, enter it here followed by `:8086`._

5. Scroll down to `InfluxDB Details`. In the Database field, enter `power_monitor`. Username and password are currently not being enforced, so you can leave them blank.

6. Click the `Save & Test` button. You should get a message that says `Datasource is working`.

7. On the left hand side of the dashboard, hover over the + sign and select `Import`.  In the `Import via panel json` box, paste the entire contents of [this file](https://raw.githubusercontent.com/David00/rpi-power-monitor/master/docs/dashboard.json).

8. Click `Load`, then `Import`. You should now see the dashboard!

### Important Notes

Each data figure on the page, whether it's a graph, or a number, is setup for my unique panel installation. 
To be continued (7/23/2020)....