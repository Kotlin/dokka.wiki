## Dokka complains about "Can't find node by signature ...". What should I do?
It happens probably because you have multiple modules in your project and as documentation for each module is generated separately the Dokka plugins aren't aware of each other. You should manually point each plugin to its dependencies with `externalDocumentationLink` as documented in [README](https://github.com/Kotlin/dokka/blob/master/README.md). For example, if your project `projectB` has links to `projectA` and you are using Gradle, you should provide in projectB's `build.gradle` file this configuration: 
```
dokka {
    classpath = configurations.compile
    externalDocumentationLink {
      url = new URL("file://${project(":projectA").buildDir}/dokka/projectA/")   
      packageListUrl = new URL(url, "package-list")
    }
}
```