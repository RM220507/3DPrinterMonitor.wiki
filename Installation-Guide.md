1. Use [Raspberry Pi Imager](https://www.raspberrypi.com/software/) to install Raspberry Pi OS Lite (with SSH enabled - I recommend setting the hostname to `3dprint`) onto a Raspberry Pi Zero W (in theory any Pi can be used - but my testing showed that a Zero worked well).

2. Boot up the Raspberry Pi and SSH into it. <br/>
`ssh pi@3dprint.local`

3. Install the Apache2 webserver <br/>
`sudo apt-get install apache2 -y`

4. Grant the `pi` user access to the directory <br/>
`sudo usermod -a -G www-data pi` <br/>
`sudo chown -R -f www-data:www-data /var/www/html`

5. Install PHP <br/>
`sudo apt install php7.4 libapache2-mod-php7.4 php7.4-mbstring php7.4-mysql php7.4-curl php7.4-gd php7.4-zip -y`

6. Clone this repository into the `/var/www/html` directory <br/>
`git clone https://github.com/RM220507/3DPrinterMonitor.git /var/www/html`

7. Add `python3 /var/www/html/camera.py` to `/etc/rc.local` to execute the camera script on boot (it will take an image and upload it every 30 seconds)

8. Connect a Raspberry Pi Camera Module to your Raspberry Pi (you may also need to install the `picamera` module - `sudo pip install picamera`) and position it to face the print bed of your 3D printer.

9. Whenever you use your 3D printer, boot the Pi up and point a web browser on a different device to `3dprint.local` to see the images taken.