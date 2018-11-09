James is coroutine based an uses channels for incoming and outgoing messages.
# howto
You have to extend the abstract `ChatBackend` class. Use the `start()` method to setup the connection and prerequisites for connecting to your backend.

Incomingm messages must be send to the `backendToJamesChannel` channel, for outgoing messages, you have to consume the `fromJamesToBackendChannel` channel.
*The start method must terminate*
*Failure to consume backendToJamesChannel will block after the channel buffer is full*

See the [Channel documentation](https://github.com/Kotlin/kotlinx.coroutines/blob/master/coroutines-guide.md#channels) for additional infos.

Another thing you have to consider since the adaptation to structured concurrency: `ChatBackend` now implements CoroutineScope, so your custom backend must do so too.

The easiest way to get going is just to reuse `JamesPool`, the dispatcher used by james internally:
```
class ExampleBackend : ChatBackend() {
    private val job = Job()
    override val coroutineContext: CoroutineContext
        get() = job + JamesPool
[...]
```


# incoming payload
This is the object James expects when receiving messages. For a custom `ChatBacken`, you have to translate incoming messages to this format and send it using the `backendToJamesChannel` channel.

* `target: UniqueChatTarget`: This is used to track messages. This is basically the unique identifier to correlate incoming messages with outgoing messages. This is up to the individual chatbackend, e.g. for RocketChat it is the `room / user id`.
* `username: String?`: Optional username, only usecase inside mapping but James itself doesn't care for this.
* `text: String`: The actual message received.

# outgoing payload
This is the object James sends out and which you have to handle and send to the actual backend. If you know/store the UniqueChatTarget in your mapping logic, James is able to initiate the conversation.

* `target: UniqueChatTarget`: Conversation identifier, see target @ outgoing payload
* `text: String`: text to be sent to the target
* `options: Map<String, String>`: [see](https://github.com/Ingwersaft/James/wiki/Chatbackends#chatbackend-specific-options)

# basic example
```
class ExampleBackend : ChatBackend() {
    private val job = Job()
    override val coroutineContext: CoroutineContext
        get() = job + JamesPool

    val someChatBackendFakeClient = TODO("for a real example see the existing chatbackends").apply {
        onMessageReceive = { payload ->
            async {// or runBlocking {
                // this is the incoming channel
                backendToJamesChannel.send(IncomingPayload(payload.id, payload.username, payload.messageText))
            }
        }
    }

    // before 1.0.5 start must be a suspending function
    override fun start() {
        launch { // this will stay inside your ExampleBackend CoroutineContext
            // fromJamesToBackendChannel.consumeEach blocks indefinitely so it needs to be detached,
            // otherwise start won't finish
            fromJamesToBackendChannel.consumeEach {
                println("received on james-to-backend: $it")
                // TODO: send to actual chat backend
            }
        }
    }
}
```
