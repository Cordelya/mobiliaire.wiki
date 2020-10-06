# Taking Mobiliaire to an Event #

***

Mobiliaire is meant to be taken with you to events or inventory days, even if your destination is lacking in Internet access.

_Don't forget to fetch compiled copies of your css/javascript dependencies and adjust the links in `mobiliaire/templates/inv/base.html`._

This page assumes that you already have a database export file ready to import. If not, you can skip the database import, log in to the admin side (assuming you have at least one user set up), and enter or import csv data by hand.

Here are some ways you can make Mobiliaire portable:

1. On a Tablet or Smartphone
   1. Install a Terminal app (try Termux) on the device.
   2. Follow the install instructions in [[Getting Started|getStarted]]
   3. Fetch and load your inventory database JSON file `python manage.py loaddata db.json` (replace "db.json" with the name of the exported file)
   4. Run the server from the terminal app, then point the device's browser to 127.0.0.1:8000 
2. On a computer running Linux
   1. Follow the install instructions in [[Getting Started|getStarted]]
   2. Fetch and load your inventory database .json file `python manage.py loaddata db.json` (replace "db.json" with the name of the exported file)
   3. Run the server, then point the notebook's browser to 127.0.0.1:8000
3. On a computer running Windows
   1. WSL
      1. If you don't have WSL, follow this guide: [Install Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10)
      2. Follow the install instructions in [[Getting Started|getStarted]]
      3. Fetch and load your inventory database .json file `python manage.py loaddata db.json` (replace "db.json" with the name of the exported file)
      4. Run the server, then point the notebook's browser to 127.0.0.1:8000
   2. Python on Windows
      1. Follow Python.org's guide to [Using Python on Windows](https://docs.python.org/3/using/windows.html)
         1. You can install any version of Python that [Django 3.1 supports](https://learndjango.com/tutorials/whats-new-django-31#navbarDropdown:~:text=Django%203.1%20requires%20Python)
      2. Use [Powershell](https://cloudskills.io/blog/python-powershell) to follow the install instructions in [[Getting Started|getStarted]]
      3. Use Powershell to run the server, then point the notebook's browser to 127.0.0.1:8000
4. On a Raspberry Pi computer
   1. If you are starting with a brand new RasPi with or without a pre-flashed card, read the [Raspberry Pi Setup Guide](https://projects.raspberrypi.org/en/projects/raspberry-pi-setting-up)
   2. Follow the install instructions in [[Getting Started|getStarted]]
   3. Adjust the Raspberry Pi's IP config so that it has a static local IP address (192.168.1.x), and make a note of it.
   4. Adjust mobiliaire/inventory/settings.py to allow access via the RasPi's IP address
````python
ALLOWED_HOSTS = ['127.0.0.1','192.168.1.xxx'] # where "xxx" matches the final portion of the static IP address you set in step iii)
````
   5. Fetch and load your inventory database .json file `python manage.py loaddata db.json` (replace "db.json" with the name of the exported file)
   6. Run the server, then point any networked browser to the Pi's IP address specifying port 8000.
   7. You can choose among the following ways to serve the application:
      1. Connect a mouse, keyboard, and monitor for a local stand-alone terminal. The manufacturer recommends that you use an externally-powered USB hub to connect USB peripherals to the Pi because powering peripherals via the Pi's USB ports can cause the voltage to drop below levels needed to run the computer.
         1. Some companies offer cases that integrate the official Raspberry Pi 7" touchscreen, allowing you to set up a small station that can even be hung up on a wall. You will need to install and enable an on-screen keyboard to fully eliminate the need for a hardware keyboard.
      2. You can set the Pi up as a [routed access point](https://www.raspberrypi.org/documentation/configuration/wireless/access-point-routed.md) and allow event staff to connect directly to the pi via wifi to access the app. 
      3. You can also bring a wireless router and run all traffic to and from the RasPi through the router's local network. Using this method will eliminate the need to fuss with the RasPi's networking settings. It may also provide a better wifi range than the RasPi will. You will need to provide staff with the network SSID and Password, plus the Pi's local IP address, including the port (:8000).
   8. You can choose how to start the server on bootup after arrival at the event:
      1. Log in, access the Terminal, and manually start the server.
      2. Connect to the Pi via SSH (hint: smartphone SSH apps exist, make sure SSH is enabled on the Pi) and manually start the server.
      3. Add the necessary Terminal commands (minimally, that would be `python manage.py runserver`) to the end of /etc/rc.local to automatically run the server when the RasPi boots up. You'll need to refer to manage.py by its absolute path if it isn't in the RasPi's home directory.

***
If you have used your portable copy of Mobiliaire to make updates to the database (for example, you took it to an inventory day), and your portable copy isn't also your working copy, you will need to export the database from the portable copy and import it to your working version after you return home. Then, don't forget to generate new reports!

Tips: 
* Bring a printer with you to Inventory day and you can print new packing sheets for your boxes before they get put back where they live. 
* An external USB webcam pointed at a backdrop or even a makeshift photo booth, plus capturing software can also make adding photos to your item records a snap. Rename each photo (as it is taken) with the item's ID number (and perhaps the word "item" so you can differentiate from box and warehouse ID numbers) so you don't have to do it later.