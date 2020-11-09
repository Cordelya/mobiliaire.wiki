# Getting Started

## Hardware

Because Mobiliaire is built on top of Django (a website framework) that is built on top of Python, it is very flexible in terms of where you can put it. Here is a short, non-exhaustive list of options:
* A Raspberry Pi _(psst~ there is a version of this app specifically for RasPi: [Mobiliaire for RasPi](http://github.com/Cordelya/mobiliaire-raspi))_
* An unused netbook with a recent version of Linux installed on it
* An older computer with a recent version of Linux installed on it
* A computer with Windows (Vista or newer) installed
* A computer with Windows 10 and WSL
* A tablet running a terminal emulator
* A webserver accessible to the Internet

## Software

Regardless of your operating system, you will need the following applications:
* Python (3.6, 3.7, or 3.8)
* git (makes obtaining the files easy and allows you to maintain your own copy)
* Python Modules: (you will be able to automatically install these)
    * Django
    * django-csvimport
* A compatible database application if you don't intend to use SQLite (the default, and not ideal for large datasets or multiple users)
* If you plan to use the app without Internet access:
    * jQuery (compressed compiled version)
    * Bootstrap 4 (compiled bundle version)
    * dataTables (compiled bundle including Bootstrap 4 styling, Buttons + all Buttons submodules, and any of the other extensions available that you want)
* If you plan to use the app with Internet access:
    * CDN links for jQuery, Bootstrap 4, and dataTables (which also depends on pdfmake and jszip)

## Procedure (written for Unix-like environments. Neither the procedure nor the application has been tested natively on Windows at this time)

1. Install dependencies
````
$ sudo apt-get install python git
````
2. In the folder where you want the application's folder to reside:
````
$ git clone https://github.com/Cordelya/inventory.git
````
3. Use pip to install Python dependencies (do this from inside the application's folder, where _manage.py_ resides). NOTE: if you are not using a Python environment, you may need to use "pip3" instead of "pip"
````
$ pip install -r requirements.txt
````
4. Copy credentials-example.py to credentials.py (duplicate and rename) and open the file in your favorite text editor. 
    1. As your favorite search engine for a "Django secret key generator", generate a key, and copy it to your clipboard.
    2. Paste the key into credentials.py, in the space indicated, replacing the placeholder text (but keeping the quotes). Save and exit.
5. If you are using a different database, edit settings.py (found in the "Inventory" folder) with your database's credentials.
6. Load static files: 
    1. If you're using downloaded css/js assets, save the jquery, Bootstrap 4, and dataTables CSS and JavaScript files into the appropriate folders in the static/inv/ directory
    2. If you're using CDN links for css/js, edit templates/inv/base.html, substituting in CDN links where necessary. CSS links are near the top of the page, while JavaScript links are near the end. 
    3. If you already have images to associate with your inventory items, put them in static/inv/img/
7. Initialize:
````
$ python manage.py migrate
$ python manage.py collectstatic
$ python manage.py createsuperuser
$ python manage.py runserver
````
If all goes well, and runserver doesn't report any errors, you can visit 127.0.0.1:8000/admin to begin adding your inventory items, and 127.0.0.1:8000 to view the site. 

You can make the site accessible to the local network by editing settings.py to allow your local IP address. 
You can customize the site's header, footer, and style in templates/inv/base.html.
You can export the Inventory data to a .json file for archiving and copying data from your "working" installation to your "event" installation so that your production data is protected.
You can export to PDF, CSV, and Excel, or print paper copies from any of the "reports" pages. 