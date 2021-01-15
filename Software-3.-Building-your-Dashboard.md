## Dashboard Options

The following is a list of available dashboards. I have provided the "Home Power" and the "Individual CT Data" dashboards. If you made your own dashboard for this project and you'd like to see it added to the list, send me an email with the JSON content and your InfluxDB/Grafana versions!

You can use any one of these (or all of them, if you'd like!)

* Home Power Dashboard: Ideal for an overview of home power usage and supports solar panel integration. ([Screenshot](https://raw.githubusercontent.com/David00/rpi-power-monitor/images/docs/Energy%20Dashboard.png)) ([JSON Model](https://raw.githubusercontent.com/David00/rpi-power-monitor/master/docs/dashboard.json))

* Individual CT Data: This displays the power and power-factor for individual CTs. Ideal if you are measuring individual circuits. ([Screenshot](https://raw.githubusercontent.com/David00/rpi-power-monitor/660acf2ff5717f9c49e74fa23ebdeae5306b4712/docs/Individual%20CT%20Data%20Dashboard.png)) ([JSON Model](https://raw.githubusercontent.com/David00/rpi-power-monitor/master/docs/Individual%20CT%20%20Voltage%20Dashboard.txt))

To use these dashboards, you need to first check the prerequisites below, and then go through the [Initial Grafana Setup](#initial-grafana-setup) below.  Once you've completed the initial Grafana setup, you can import any of the dashboards above.

## Prerequisites 

At this point, you should have already installed the Docker image for Grafana and InfluxDB.  Grafana is the dashboard/display software, and InfluxDB is the time-series database where the data actually lives.  Check their statuses to make sure they are running by issuing the `docker ps` command:

```
pi@raspberrypi:~ $ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                    NAMES
6a8e27177959        grafana/grafana     "/run.sh"                2 minutes ago       Up 2 minutes        0.0.0.0:3000->3000/tcp   grafana
293330153d35        influxdb            "/entrypoint.sh infl…"   2 months ago        Up 5 days           0.0.0.0:8086->8086/tcp   influx
```

You can see above in the STATUS column that both of my docker containers are up.  

---

## Initial Grafana Setup

1. Open a web browser from another device on your LAN and navigate to your Raspberry Pi's IP address, port 3000. My Pi's IP is `192.168.10.116` so I will navigate to `http://192.168.10.116:3000`

2. Enter Grafana's default credentials and login: Username: `admin`  Password: `admin`. Follow the prompts to change the admin password.

3. On the left hand side, click on the settings wheel (gear icon). Under the Data Sources tab, select Add Data Source. Find InfluxDB and select it.

4. For the URL, enter `http://172.17.0.1:8086`
    * _Note: This IP is the URL of the Docker proxy IP on your Pi. Since we are running Grafana inside of a Docker container, `localhost` will not work here. If you use a different IP address for your Docker network, enter it here followed by `:8086`._

5. Scroll down to `InfluxDB Details`. In the Database field, enter `power_monitor`. Username and password are currently not being enforced, so you can leave them blank.

6. Click the `Save & Test` button. You should get a message that says `Datasource is working`.  If you get an error that says `database not found: power_monitor`, you most likely haven't started the power monitor software yet. Simply start the program in either regular or [terminal mode](https://github.com/David00/rpi-power-monitor/wiki/Software-1.-Overview#terminal-mode) to initialize the database, then try this step again.

---

## Importing Dashboards

1 . Login to Grafana, and navigate to the left hand side of the screen. Hover over the + sign and select `Import`.  In the `Import via panel json` box, paste the entire text contents of one of the [dashboard options from above](#dashboard-options).

2. Click `Load`, then `Import`. You should now see the dashboard!

## Building Your Own

TBD
