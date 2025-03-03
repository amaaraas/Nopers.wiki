# A first attempt on WSL2

## Prerequisites
Before setting up, make sure to have node12 and Java8
To do that, install nvm with
```
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash
```
```
source ~/.bashrc
```
You can now install node with
```
nvm install 12
```
You can install Java8 with
```
sudo apt-get install openjdk-8-jdk
```

## First naive steps
What I did right after getting node12:
First up run the following to get PSQL
```
sudo ./slave-db.sh
```
Run (and fail, no worries) to get the DB configured (without migration)
```
sudo ./master-lamp.sh
```
Do commited fixes from Nopers on `pom.xml` and `frontend/package.json`
Run the frontend (npm run start) getting the `front.url` to apply on `aplication.properties`

To this point everything is ready for the build to success

## Installing Tomcat9
Now to serve it out, we need to install tomcat
Do it as this link teaches https://phoenixnap.com/kb/install-tomcat-ubuntu
But make sure to change the version listed for this one `9.0.100`
Also, remember to change the folder from `tomcat` to `apache-tomcat9` everywhere
On the config file, make sure to use this path
```
JRE_HOME=/usr/lib/jvm/java-8-openjdk-amd64/jre
```

When you finish, do these commands on `sudo -i`
```sh
chgrp -R tomcat /opt/apache-tomcat9
chmod -R g+r conf
chmod g+x conf
chown -R tomcat webapps/ work/ temp/ logs/
```

Now you can run this, but remember to keep yourself on `sudo -i`!
```
mvn install && mv target/citizen.war /opt/apache-tomcat9/webapps/ && /opt/apache-tomcat9/bin/startup.sh
```

Now you are good to go! Everything should be set for you to be running the built server on tomcat. Just that it didn't work, surely because I was on WSL2

Now attempting to do on Docker!