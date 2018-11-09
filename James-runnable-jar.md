# gradle
```
[...]
apply plugin: 'application'
mainClassName = "com.example.package.MainKt"
[...]
jar {
    manifest {
        attributes 'Main-Class': "com.example.package.MainKt"
    }

    from { configurations.compile.collect { it.isDirectory() ? it : zipTree(it) } }
}
[...]
```
The resulting jar will know be runnable.

***Beware:*** This is a really nasty hack breaking all kinds of gradle-internals, for a real build use the [Shadow Plugin](https://imperceptiblethoughts.com/shadow/introduction/) instead.

# maven
[See the maven shade plugin](https://maven.apache.org/plugins/maven-shade-plugin/).