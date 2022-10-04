## Installation

This project is only supported on a Pi 3B+ or Pi 4B.

### IMPORTANT NOTICE:
>The latest Raspberry Pi kernels have an issue with SPI transfer rates which effectively reduces the SPI bandwidth by 50%. Certain v4.x kernels and v5.x kernels are subject to this issue, and it impacts the accuracy of the power measurements. See [here](https://github.com/raspberrypi/linux/issues/3381) for the official issue. Step # 14 below will apply a known-working kernel version to address the issue.

## Custom Raspbian Lite Image Installation

My custom Pi OS image is ready to flash onto your SD card and make the initial setup and installation quicker and easier. See [further down](#manual-installation-steps) for manual installation steps if you do not want to use the custom image. Otherwise, grab your microSD card and continue reading!


1. Download the Raspberry Pi OS image. [(Click here)](https://github.com/David00/rpi-power-monitor/releases/download/v0.1.0/Raspberry-Pi-OS-Lite_powermon-v0.1.0.zip)

    > Note: My image currently ships with a v4 kernel, which prevents the Pi from using USB boot without manual intervention. When the Linux kernel contributors have a fix for the SPI issue mentioned in the important notice above, I will update this image to use a v5 kernel, which will allow you to flash the image to a USB boot drive instead.

1. Flash your microSD card with the image. I recommend using the [Raspberry Pi Imager](https://www.raspberrypi.org/software/), but other tools such as Rufus, EtcherIO, etc, will work.

1. Prepare your network connection.  The Pi will attempt to download the required Docker images on first boot, but you'll need to have the network connection ready to go.

    * Wi-Fi: remove/re-insert your microSD card into your PC. A drive should be mounted, called `Boot`. Inside the `Boot` drive, there is a file called `powermon-wpa-supplicant.txt`.  Open this file with a text editor.

        Your Wi-Fi network is hopefully using WPA2 security, so find the WPA2 section and remove all the `#` from the beginning of the lines for the network definition. For example, the section looks like this before editing:

        ```
        ## WPA/WPA2 secured
        #network={
        #  ssid="put SSID here"
        #  psk="put password here"
        #}
        ```

        And afterwards, it should look like this:

        ```
        # WPA/WPA2 secured
        network={
          ssid="Your SSID"
          psk="yourSecurePassword"
        }
        ```

        > Note: If your SSID is hidden, add the text `scan_ssid=1` on a new line below the line with `psk=`

        Save and close the file, then safely remove the microSD card from your PC.

    * Wired connection: Simply plug your network cable into the Raspberry Pi (DHCP assumed).

1. Insert the card to your Pi.  You'll need a way to find the IP address of your Pi, and if you're not sure how to do that without a monitor, connect a monitor and keyboard to your Pi now. Then, power on your Pi.

1. Your Pi should boot and connect to your network.  If it fails to boot and you see a message that says `start4.elf: is not compatible`, go to [step 15](#15-gpu-firmware-update-fixes-start4elf-is-not-compatible) and apply the GPU Firmware update. After that, your Pi should startup fine, and you can continue with the setup from here.

    Note your Pi's IP address by entering the command `ifconfig | grep -E "eth0|wlan0" -A 1`. 

    If you connected your Pi to a cable, you should see your address below the `eth0` interface. If you connected it to Wi-Fi, you should see your address below the `wlan0` interface. In either case, the IP address is listed immediately after `inet`. Example: `inet 192.168.1.123`

1. Ideally, you should assign a static IP address to your Raspberry Pi so that you can always reach it at the same IP address. This is also a necessity if you setup port forwarding on your network's router to reach the power monitor dashboard from outside your home network. Here's a guide on how to set a static IP address: ([Static IP Address](https://pimylifeup.com/raspberry-pi-static-ip-address/) )

1. Now is a good time to connect to the Pi via SSH. If you're not sure what SSH is, see [here](https://pimylifeup.com/raspberry-pi-ssh/). (You'll need SSH eventually because keeping a monitor and keyboard connected to a project like this is not reasonable. If you don't know how to use it, now is the time to learn!)

    >The credentials for SSH access use the default Raspberry Pi credentials: Username: pi Password: raspberry

1. Assuming your Pi connected to the internet when it booted up for the first time, the two Docker images should have been downloaded.  This can take several minutes even on a fast internet connection, so give it time. Check to see if the Docker images have been downloaded with the following commands:

    ```
    docker image list
    docker ps -a
    ```

    If you don't see anything in the output from either command above, you'll need to download the docker images manually with the following commands. Run one at a time.

    ```
    docker run -d --user 0 --restart always --name grafana -p 3000:3000 -v /opt/grafana:/var/lib/grafana grafana/grafana:8.1.8
    docker run -d --restart always --name influx -p 8086:8086 -v /opt/influxdb:/var/lib/influxdb influxdb:1.8.10
    ```

1. A `systemd` service file is already created for you - it just needs to be activated. This is the file that controls the automatic power monitor start on boot, and will restart the power monitor if it fails for whatever reason.  I recommend waiting to enable the systemd service file until after you've calibrated your unit and are ready for final install - that way, you avoid the all-too-common mistake of starting the software manually in calibration mode when it's already running in the background.

    To enable the systemd service file, run the following commands:

    ```
    sudo systemctl enable power-monitor
    sudo systemctl start power-monitor
    ```
   

## Manual Installation Steps

A fresh installation of Raspbian Lite is **highly recommended** before continuing.  I do not recommend using the full version of Raspbian, or any boards older than a Pi 3B+.


In summary, the following steps will:

* Update and upgrade your Pi
* Install Python 3 & pip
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

2. Install Python 3, Git, Pip, and Nginx:

        sudo apt-get install python3 python3-pip git nginx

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
        
        docker run -d --restart always --name grafana -p 3000:3000 -v /opt/grafana:/var/lib/grafana grafana/grafana:8.1.8
        docker run -d --restart always --name influx -p 8086:8086 -v /opt/influxdb:/var/lib/influxdb influxdb:1.8.10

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


#### 15. GPU Firmware Update (fixes `start4.elf is not compatible`)
After applying the kernel update, if your Pi fails to boot and displays the message `start4.elf is not compatible` on the screen, you'll have to manually upgrade the Pi GPU firmware files on your microSD card.  Reinsert your card back into your computer, and open up the boot partition on the card.  The following two files need to be replaced with newer versions: `start4.elf` and `fixup4.dat`

I've zipped the files here [(RPI 4 GPU Firmware.zip)](https://github.com/David00/rpi-power-monitor/files/8894018/RPI.4.GPU.Firmware.zip), but if you want to get them from the source, see my comment [here](https://github.com/David00/rpi-power-monitor/issues/53#issuecomment-1154356586).

Once you have the two files, copy/paste them into the root level directory of the boot partition on your microSD card.  It should ask if you want to replace the existing files, so answer yes.

After that, you should be able to boot your Pi.

