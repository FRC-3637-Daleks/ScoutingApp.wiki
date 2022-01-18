#### Install With Docker Compose
 - Install [Docker](https://docs.docker.com/engine/installation/)
 - Install [Docker Compose](https://docs.docker.com/compose/install/)
 - Clone the repo `git clone https://github.com/FRC-3637-Daleks/ScoutingApp` and cd into it
 - Run the app `docker-compose up` or `docker-compose up -d` to run it detached
 - Note: Sometimes the app does not start correctly the first time after a fresh install so start it with `docker-compose up`, kill it with Ctrl-C, run `docker-compose down`, then `docker-compose up` again
 
##### Install systemd service
 - Move the `ScoutingApp` directory to `/opt/ScoutingApp`
 - Copy `scoutingapp.server` (`scoutingapp.service`) to `/usr/lib/systemd/system/scoutingapp.service`
 
##### Install system V service
 - Move the `ScoutingApp` directory to `/opt/ScoutingApp`
 - Copy `scoutingapp.sh` to `/etc/init.d/scoutingapp`

#### Update
 - cd into the Scouting App directory `cd /opt/ScoutingApp`
 - Pull the lastes chnages `git pull`
 - Pull the latest docker images `docker-compose pull`
 - Stop the service `systemctl stop scoutingapp.service` or `service scoutingapp stop`
 - Delete old containers `docker-compose down`
 - Restart server `systemctl start scoutingapp.service` or `service scoutingapp start`

#### Install with Docker w/o Compose
 - Install [Docker](https://docs.docker.com/engine/installation/)
 - Create a volume to store persistent data `docker volume create --name scoutingapp`
 - Create a network for them `docker network create --driver bridge scoutingapp`
 - Run MySQL `docker run -it -v scoutingapp:/var/lib/mysql --net=scoutingapp -e MYSQL_DATABASE=scoutingtags -e MYSQL_USER=team3637 -e MYSQL_PASSWORD=turing mysql`
 - Run the image `docker run -it -p 80:80 --net=scoutingapp team3637/scoutingapp`
 - Note swap `-it` for `-d` to run detached
 
#### Install Without Docker
##### Install Required Software
- Install [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html)
- Install [Apache Tomcat](https://tomcat.apache.org/download-80.cgi)
- Install [MySQL Community Server](https://dev.mysql.com/downloads/mysql/)

##### Setup Database
- Open command line and run `mysql -u root -p`
- Type the password you set during installation
- Enter the following commands
- `CREATE USER 'team3637'@'localhost' IDENTIFIED BY 'turing';`
- `create schema scoutingtags;`
- `grant all on scoutingtags.* to 'team3637'@'localhost';`
- `exit;`

##### Install Scouting App
- Build the app as specified below
- Copy `dist/ScoutingApp.war` into tomcat's `webapps` directory
- Start MySQL
- Start tomcat
- All done!
 
### Build
#### Build the Scouting App with [Apache Ant](https://ant.apache.org)
 - Install [JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
 - Clone the repo `git clone https://github.com/FRC-3637-Daleks/ScoutingApp`
 - Cd into the directory `cd ScoutingApp`
 - Run ant `ant`
 - Also make sure to set the `CATALINA_HOME` enironment variable to the location tomcat installed.  This is need for building so ant can find the tomcat libraries. To this vairble permanity set I would recommed something like `echo "export CATALINA_HOME=/usr/share/tomcat7" > /etc/profile.d/tomcat.sh`.  Just correct to path to tomcat.