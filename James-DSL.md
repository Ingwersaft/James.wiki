James provides a small DSL API to create instances and mappings. This makes extending and scripting very easy.
All possible options:
```
james {
    name = "testbot" // instead of `<command> args` you call it with `testbot <command> args`
    slack {
        botOauthToken = "authtoken"
    }
    telegram {
        token = "bottoken"
        username = "botusername"
    }
    rocketchat {
        websocketTarget = "wss://example.org/websocket"
        sslVerifyHostname = true
        ignoreInvalidCa = false
        username = "botuser"
        password = "botpw"
        defaultAvatar = ":tophat:"
    }
    use(otherJamesInstance) // you can combine multiple james and reuse the mappings.
    autoStart = false // if you combine james instances, it might be helpful to only start the final combined on and deactivate the others

    map("hello", "returns world") {
        send("world")
    }

    addCustomChatBackend(YourCustomChatbackend())

    initiateConversation(uniqueChatTarget = "<known_chatid>"){
        send("hello there")
    }
}
```