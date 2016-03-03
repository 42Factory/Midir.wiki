Installation on clean install of Ubuntu 14.04 LTS (Adapted from Thingspeak README : https://github.com/iobridge/ThingSpeak)

```
sudo apt-get upgrade
```
```
sudo apt-get -y install build-essential mysql-server mysql-client libmysqlclient-dev libxml2-dev libxslt-dev git-core curl ruby
```
```
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
```
```
\curl -sSL https://get.rvm.io | bash -s stable
```
**Restart shell**
```
rvm install 2.1
```
```
git clone https://github.com/iobridge/thingspeak.git
```
```
cd thingspeak
```
```
gem install bundler
```
```
bundle install
```
```
cp config/database.yml.example config/database.yml
```
**Edit config/database.yml**
change user password with your credit
```
rake db:create
```
```
rake db:schema:load
```
```
rails server webrick
```

/!\ Without Webrick esp8266 request failed !

Now you just have to change the midir.ino file line 14 with your ip adress (like 172.21.3.185:3000) with the port to use or with your own domain name.