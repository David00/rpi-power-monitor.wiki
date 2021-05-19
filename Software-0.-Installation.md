## Installation

A fresh installation of Raspbian Lite is **highly recommended** before continuing.  I do not recommend using the full version of Raspbian, or any boards older than a Pi 3B+.

### IMPORTANT NOTICE:
>The latest Raspberry Pi kernels have an issue with SPI transfer rates which effectively reduces the SPI bandwidth by 50%. Certain v4.x kernels and v5.x kernels are subject to this issue, and it impacts the accuracy of the power measurements. See [here](https://github.com/raspberrypi/linux/issues/3381) for the official issue. Step # 14 below will apply a known-working kernel version to address the issue.

In summary, the following steps will:

* Update and upgrade your Pi
* Install Python 3.7 & pip
* Install Git
* Install Nginx (optional, but recommended for viewing raw data - more on this in the project Wiki)
* Install Docker
* Download the InfluxDB and Grafana docker images
* Download the source code for this project
* Install the Python dependencies for the source code
* Install a specific kernel known to **not** exhibit the known SPI sampling rate issues.

You should assign a static IP address to your Pi and issue the following commands over an SSH connection. There are countless guides on the internet to do this... 
* [Static IP Address](https://pimylifeup.com/raspberry-pi-static-ip-address/) 
* [Enable SSH](https://pimylifeup.com/raspberry-pi-ssh/)

---

1. Update and upgrade your system:

        sudo apt-get update && sudo apt-get upgrade

2. Install Python 3.7, Git, Pip, and Nginx:

        sudo apt-get install python3.7 python3-pip git nginx

3. Install Docker

        curl -fsSL https://get.docker.com -o get-docker.sh
        sudo sh get-docker.sh

4. Add the default Pi user to the docker group. If you are using a different username, replace Pi with your username:

        sudo usermod -aG docker pi

5. Setup log rotation for Docker containers so the logs don't fill the disk. Create a text file at /etc/docker/daemon.json and add the following contents.

        sudo nano /etc/docker/daemon.json

    File contents:

        {
        "log-driver": "json-file",
        "log-opts": {
            "max-size": "10m",
            "max-file": "3"
            }
        }

    Close your text editor with Ctrl-x, then a "Y" to save the file.
    

5. Enable the SPI interface on the Pi

        sudo raspi-config
        
    Use the arrow keys and the Enter key to:
    * Select "Interfacing Options"
    * Select "P4 SPI"
    * Enable the SPI interface
    * Press Tab twice to move the selector to Finish
        
6. Modify the permissions of the webroot so that Python can write to it. If you're not using the `pi` username, be sure to change it before executing the commands below:

        sudo chown -R pi /var/www/html/
        sudo chgrp -R www-data /var/www/html/
        sudo chmod -R 750 /var/www/html/

7. Update the Nginx configuration to turn file indexing on, and remove the default Nginx index file:
        
        sudo nano /etc/nginx/sites-enabled/default
        
    Find the section that looks like:

        location / {
                 # First attempt to serve request as file, then
                 # as directory, then fall back to displaying a 404.
                 try_files $uri $uri/ =404;
                 }
                 
    ... and add `autoindex on;` underneath the `try_files` line. The block should look like this:
    
        location / {
                 # First attempt to serve request as file, then
                 # as directory, then fall back to displaying a 404.
                 try_files $uri $uri/ =404;
                 autoindex on;
                 }
                 
    Close your text editor with Ctrl-x, then a "Y" to save the file.  Then, remove the default index.html file:
    
        rm /var/www/html/index.nginx-debian.html
        
        
8. Reboot your Pi:

        sudo reboot 0

7. Download and run the Grafana and InfluxDB Docker images
        
        docker run -d --restart always --name grafana -p 3000:3000 grafana/grafana:7.3.7
        docker run -d --restart always --name influx -p 8086:8086 -v /opt/influxdb:/var/lib/influxdb influxdb:1.8.3

8. Run `docker ps` and confirm that the two docker containers are running. Here is what the output should look like. Your container IDs will be different, but the rest should be the same.

        pi@raspberrypi:~ $ docker ps
        CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                               NAMES
        013caaf13240        influxdb            "/entrypoint.sh infl…"   19 seconds ago      Up 16 seconds       0.0.0.0:8086->8086/tcp              influx
        8e763709b515        grafana/grafana     "/run.sh"                3 minutes ago       Up 3 minutes        3000/tcp, 0.0.0.0:3000->3000/tcp   grafana


    >Note: If you get a permission error when executing the `docker ps` command, make sure you entered the correct username in step #4 and that you have either logged out and back in, or simply rebooted your Pi.

9. Download the source code for this project

        git clone --single-branch -b master https://github.com/David00/rpi-power-monitor.git


10. Navigate into the `rpi-power-monitor` directory and install the Python library dependencies.

        cd rpi-power-monitor
        pip3 install -r requirements.txt 

#### 14. Kernel Update to resolve the SPI sample rate issue mentioned above. Execute the following command in your terminal:

        sudo rpi-update e1050e94821a70b2e4c72b318d6c6c968552e9a2

    Then, when the download is finished, press `y` to apply. After it applies, reboot your Pi with:

        sudo reboot 0

