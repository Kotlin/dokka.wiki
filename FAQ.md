## Dokka throws `java.lang.OutOfMemoryError: Metaspace`
Some parts of Dokka require a little bit more memory. If you see such error please consider updating max metaspace size in `gradle.properties` by adding: `org.gradle.jvmargs=-XX:MaxMetaspaceSize=512m`. Exact value depends on the size of your project. 

## Search / Navigation is not working in the final documentation
Please use an HTTP server to view the documentation (the one shipped with IntelliJ IDEA is sufficient) 