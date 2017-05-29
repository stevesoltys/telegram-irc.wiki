By default, telegram-irc will look for a JSON configuration file in the home directory of the user running the 
application: ```$HOME/.config/telegram-irc/config.json```.

It can also be configured to the location of your choosing by supplying the path as the first command-line argument:

```
java -jar telegram-irc.jar /path/to/config.json
```

An example configuration file can be found [here](https://github.com/stevesoltys/telegram-irc/blob/master/deploy/config.example.json). The purpose of this guide will be to go through this example and explain each section.

### IRC
The IRC configuration section consists of a few options related to the IRC server that the relay will be connecting to.

```json
"irc": {
  "address": "127.0.0.1",
  "port": 6667,
  "password": "irc_server_password",

  "operator_nick": "TelegramIRC"
}
```

The options are fairly straightforward:
* The `address` entry is the hostname for the IRC server
* The `port` entry is the port number for the IRC server. This is optional and defaults to `6667`.
* The `password` entry is the password for the IRC server. This is optional and defaults to `null`.
* The `operator_nick` entry is the nick of the telegram-irc operator bot. This bot is utilized to ensure messages are only relayed once in group chats, and therefore will need to be in every relay channel. This is optional and defaults to `TelegramIRC`.

### Telegram
The Telegram configuration section consists of a two sections. One section is related to the Telegram bots that will be used to relay messages. The other section is configuration for the Telegram groups that will be mapped to IRC channels.

```json
"telegram": {
  "bots": [
   {
      "nick": "stevesoltys",
      "username": "stevesoltys_bot",
      "token": "123456789:AAGPk_OTCzuI-_MOD2NvcXKAo1KA1MeMzKc"
    }
  ],

  "channels": {
    "-1001071879676": "irc_channel_name"
  }
}
```

For a `bot` entry:
* The `nick` entry is the IRC nick that will be mapped to this Telegram bot.
* The `username` entry is the username of the Telegram bot.
* The `token` entry is the API key for the Telegram bot, which can be obtained from [BotFather](https://telegram.me/botfather).

For a `channel` entry:
* The key value should be the [Telegram chat ID](https://core.telegram.org/constructor/chat) of the group chat that you are trying to relay. By default you will need to send a message in the Telegram group, then `/whois` the operator bot to see what channel was joined. Then, you can take that channel ID and place it in an entry here. 
* The value of an entry here should simply be the custom channel name that you would like to map the Telegram group to on IRC.
* For example, if the operator bot is in `#-1001071879676`, the key for your entry would be `-1001071879676` and the value could be `my_chat_channel`. After restarting telegram-irc with the new configuration entry, the group chat should be mapped to `#my_chat_channel` on IRC.