Mappings are the logic building block of James:
```
val block: Mapping.() -> Unit = {
    send("world")
}
map("hallo", "some text", block)
[or]
map("hallo", "some text"){
    send("world")
}
```
For details best checkout the source: [Mapping.kt](https://github.com/Ingwersaft/James/blob/master/src/main/kotlin/com/mkring/james/mapping/Mapping.kt)

# arguments 
Mappings will be matched until the first blank (ignoring the blank between James' name if set and the command. Everything after this will be considered argument(s) and provided as a List inside the Mapping extension function.

# interactive conversion aka ask the user
James' Mappings provides the feature for additional inquiries towards the user, example:
```
            map("beer-test", "todo") {
                val answer = ask("what is your favorite beer?")
                when (answer) {
                    is Ask.Timeout -> send("you didn't answer, sad")
                    is Ask.Answer -> {
                        if (answer.value == "Tannenzäpfle") {
                            send("good taste!")
                        } else {
                            send("${answer.value}?! i'll judge you hard")
                        }
                    }
                }
            }
```
There is more ask functionality, see the Mapping class for details.
