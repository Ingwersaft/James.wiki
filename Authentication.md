James doesn't ship with native authentication support, but it's easy to implement your own.
For example:

```
val allowedUsers = setOf("dieter","max")
//
fun com.mkring.james.James.secMap(pattern: String, helpTest: String, block: Mapping.() -> Unit) {
    map(pattern, helpTest) {
        if (username isNotIn allowedUsers) {
            send("warning, user `$username` is not authenticated, will abort")
            return@map
        }
        MDC.put("user", username ?: "<nouser>")
        try {
            block()
        } catch (e: Exception) {
            // you can even do unified error handling like this:
            send("$pattern block: something went wrong: ${e.message} - sorry about that")
        }
        MDC.remove("user")
    }
}
private infix fun String?.isNotIn(allowedUsers: Set<String>) = allowedUsers.contains(this).not()
```
