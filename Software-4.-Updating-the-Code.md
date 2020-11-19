## Updating via Git

<ins>Caution: Following this procedure will update your local `config.py` file and overwrite your calibration constants! We will backup your `config.py` file before updating your code.  If you have not calibrated your unit yet, you don't need to worry about steps 1, 2, or 4.

1. Login to your Pi's terminal, and navigate to the project root directory:

        cd ~/rpi-power-monitor

2. Copy your current `config.py` file to create a backup:
    
        cp config.py config.py.backup


3. Stash any changes that you've made to the files in this folder with:


        git stash

4. Update the code from Git and merge the changes into your local folder:

        git pull


5. Update Python package dependencies:

        pip3 install -r requirements.txt

6. Replace the values for `ct_phase_calibration` and `GRID_VOLTAGE` in the new `config.py` file.

7. If you've already set the software up as a service, restart the service with:

        sudo systemctl restart power-monitor 


8. Verify that the software is running:
  
        sudo systemctl status power-monitor