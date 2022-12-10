* sudo apt update
* sudo apt upgrade
* sudo apt install vim.gtk
* cd ~
* vi .bashrc
* source .bashrc
* sudo apt install git
* git clone https://github.com/WillYiWu/CNLGreaterWMS.git
* sudo apt install nodejs  
* sudo apt npm
* sudo npm install n -g
* sudo npm install npm -g
* //Make sure nodejs is under version 12 or 14(sudo n install 12/14)
* sudo npm install yarn -g
* sudo npm install -g @quasar/cli
* quasar -v  make sure quasar version is within 1
* python3 make sure python version is with 3.8
* sudo apt install python3-pip
* pip3 list
* python3 -m venv GreaterWMS
* cd GreaterWMS
* sudo pip3 install -r requirements.txt
* sudo Daphne -p 8008 greaterwms.asgi:application
* Ctrl + C
* sudo python3 manage.py makemigrations
* sudo python3 manage.py migrate
* cd templates
* sudo yarn install
* cd src/boot
* sudo vim axis_request.js modify baseurl to your local IP
* sudo quasar build
* cd ..  back to GreaterWMS
* sudo Daphne -b 0.0.0.0 -p 8008 greaterwms.asgi:application
* Visit your local ip:8008 in browser to use the service