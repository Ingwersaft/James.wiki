```
    james { 
        name = "bot"
        map("command","help"){
            send("answer")
        }
    }
```
This will trigger with `bot command`. Without the name, it will be triggered with `command`.