These are mostly my notes for what I did that worked...

sudo apt-get update  
sudo apt-get install python3-pip  
sudo apt-get install python3-dev  
sudo apt-get install libmysqlclient-dev  
sudo apt-get install mysql-server  
sudo apt-get install python3-mysqldb

cd ~  
mkdir GroundStationRepos  
cd GroundStationRepos  
git clone https://github.com/CodyAnderson/GlobalCircuitGroundStation.git  
cd GlobalCircuitGroundStation  
cd groundstation

--->>>COPY super_secrets.py IN PLACE HERE<<<---

sudo mysql  
    create database groundstation;  
    GRANT ALL PRIVILEGES ON groundstation.* TO 'groundstation'@'localhost' IDENTIFIED BY [YOUR-MYSQL-PASSWORD-HERE];  
    quit

pip3 install django  


