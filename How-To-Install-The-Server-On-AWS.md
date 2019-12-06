These are mostly my notes for what I did that worked...

sudo apt-get update  
sudo apt-get install python3-pip  
sudo apt-get install python3-dev  
sudo apt-get install libmysqlclient-dev  
sudo apt-get install mysql-server  
sudo apt-get install python3-mysqldb  
sudo apt-get install python3-venv  

cd ~  
mkdir GroundStationRepos  
cd GroundStationRepos  
git clone https://github.com/CodyAnderson/GlobalCircuitGroundStation.git  
cd GlobalCircuitGroundStation  
git checkout develop  
cd groundstation


--->>>COPY super_secrets.py IN PLACE HERE<<<---

sudo mysql  
    create database groundstation;  
    GRANT ALL PRIVILEGES ON groundstation.* TO 'groundstation'@'localhost' IDENTIFIED BY [YOUR-MYSQL-PASSWORD-HERE];  
    quit


pip3 install django-background-tasks==1.2.0  
pip3 install django-cors-headers==3.0.2  
pip3 install django-graphos==0.3.41  
pip3 uninstall Django  
pip3 install Django==2.2.2  

nano /home/ubuntu/.local/lib/python3.6/site-packages/django/db/backends/mysql/base.py  
    --->>>[Change line 36 from 'if version < (1, 3, 13):' to 'if version < (1, 3, 10):']<<<---  
    --->>>[Press Ctrl+X]<<<---  
    --->>>[Press Enter ]<<<---  

nano groundstation/settings.py  
    --->>>[On line 29, add the server's IP address and domain name(s) to the ALLOWED_HOSTS array]<<<---  
    --->>>[Press Ctrl+X]<<<---  
    --->>>[Press Enter ]<<<---  

python3 manage.py migrate  
screen -d -m python3 manage.py process-tasks  
screen -d -m sudo python3 manage.py runserver 0.0.0.0:80  


----->>>>>THINGS TO ADD<<<<<-----  
----->>>>>THINGS TO ADD<<<<<-----  
----->>>>>THINGS TO ADD<<<<<-----  
----->>>>>THINGS TO ADD<<<<<-----  
----->>>>>THINGS TO ADD<<<<<-----  
https://www.youtube.com/watch?v=Sa_kQheCnds  
https://www.youtube.com/watch?v=NhidVhNHfeU  





cd ~/GroundStationRepos/GlobalCircuitGroundStation  
python3 -m venv groundstation/venv --system-site-packages  


sudo apt-get install apache2  
sudo apt-get install libapache2-mod-wsgi-py3  

cd /etc/apache2/sites-available/  
sudo cp 000-default.conf django_project.conf  

sudo nano django_project.conf  
    --->>>[ADD THE FOLLOWING TO AROUND LINE 30:
        <Directory /home/ubuntu/GroundStationRepos/GlobalCircuitGroundStation/groundstation/groundstation/>
                <Files wsgi.py>
                        Require all granted
                </Files>
        </Directory>

        WSGIScriptAlias / /home/ubuntu/GroundStationRepos/GlobalCircuitGroundStation/groundstation/groundstation/wsgi.py
        WSGIDaemonProcess GroundStationApp python-path=/home/ubuntu/GroundStationRepos/GlobalCircuitGroundStation/groundstation
        WSGIProcessGroup GroundStationApp
    ]<<<---



sudo a2ensite django_project.conf  
sudo a2dissite 000-default.conf  

cd ~/GroundStationRepos/GlobalCircuitGroundStation/  
sudo chown :www-data groundstation/  

