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
The resulting jar will know be runnable

# maven
[See the maven shade plugin](https://maven.apache.org/plugins/maven-shade-plugin/).