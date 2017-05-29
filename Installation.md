The guide below was tested on a Debian based Linux distribution. Installation on other operating systems may be slightly different.

### Requirements
* JDK 1.8

### Installing
1. Set up an IRC server and configure it to allow an unlimited amount of connections from the telegram-irc host address.

2. Download the latest release from the [release page](https://github.com/stevesoltys/telegram-irc/releases).

3. Unzip the release and build the application:

```
# ./gradlew build
```

4. Copy the built application JAR to the installation path of your choosing: 
```
# mkdir /opt/telegram-irc
# cp build/libs/telegram-irc-0.1.0.jar /opt/telegram-irc/telegram-irc.jar
```

5. Create a user that will be used when running telegram-irc:
```
# useradd -m telegramirc
# chown -R telegramirc:telegramirc /opt/telegram-irc
```

6. Create your Telegram bot and edit the default config using the [configuration guide](https://github.com/stevesoltys/telegram-irc/wiki/Configuration):
```
# mkdir -p /home/telegramirc/.config/telegram-irc
# cp deploy/config.example.json /home/telegramirc/.config/telegram-irc/config.json
# $EDITOR /home/telegramirc/.config/telegram-irc/config.json
# chown -R telegramirc:telegramirc /home/telegramirc/.config/telegram-irc
```

7. Install the systemd service and ensure the settings are correct for your environment:
```
# cp deploy/telegram-irc.service /lib/systemd/system
# $EDITOR /lib/systemd/system/telegram-irc.service
```

8. Optionally enable running on boot, and start the application:
```
# systemctl enable telegram-irc.service
# systemctl start telegram-irc.service
```

#### Some notes:
* Mapped Telegram group channels will be created automatically by the operator bot when a message is received.
* When a user sends a message in a Telegram group, their IRC bot is created and will connect to the server, joining 
the channel and sending the message automatically.
* By default you will need to send a message in a Telegram group, then `/whois` the operator bot to see what channels
were joined. Then, you can map that channel ID to a channel name of your choosing in the configuration file.
* There is currently no persistence. If telegram-irc is restarted, all telegram user bots will be lost until they send
another message on Telegram.