If you know the target chat target (e.g. in RocketChat the room/user id), james can initiate the conversation:
```
initiateConversation(uniqueChatTarget = "<known_chatid>"){
        send("hello there")
}
```
If you have some trigger (maybe something time based?), you can call this method on james. The actual logic uses the same Mapping class as the normal mappings.