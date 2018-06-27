Currently James ships with 3 prebuild chat backend implementations: Telegram, Rocketchat and Slack.

*James is able to handle multiple chatbackends simultaneously!*

# Backend specific prerequisites
## Rocketchat
You need username and passwort for a bot account. [See the docs here.](https://rocket.chat/docs/bots/creating-bot-users/)
## Telegram
[Create a bot here](https://core.telegram.org/bots#3-how-do-i-create-a-bot) and use the token + username.
## Slack
[See here](https://api.slack.com/bot-users) to create a new bot. James needs the OAuth token to connect to slack.

# chatbackend specific options
the `send` and `ask` methods support optional options:
```kotlin
// Mapping:
fun send(text: String, options: Map<String, String> = emptyMap())
fun ask(text: String, options: Map<String, String> = emptyMap())
```
## Rocket.Chat
Change avatar (default `:tophat:`):
```kotlin
options.put("avatar",":alien:")
```

## Telegram
Parsemode (`HTML` or `Markdown` supported)
```kotlin
options["parse_mode"] == "Markdown"
```


