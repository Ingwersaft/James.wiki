TODO
# Backend specific prerequisites

## Rocketchat
TODO: chatbot credentials
## Telegram
TODO: chatbot credentials
## Slack
TODO: chatbot credentials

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


