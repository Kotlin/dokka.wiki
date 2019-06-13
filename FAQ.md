### Migrating from older versions to 0.9.19

##### Maven:
If you use maven, please rename your parameters:

1. in `sourceLinks`:
    - `dir` to `path`
    - `urlSuffix` to `lineSuffix`
      ```
      <sourceLinks>
          <link>
              <dir>...</dir>
              <url>...</url>
              <urlSuffix>...</urlSuffix>
          </link>
      </sourceLinks>
      ```
      to
      ```
      <sourceLinks>
          <link>
              <path>...</path>
              <url>...</url>
              <lineSuffix>...</lineSuffix>
          </link>
      </sourceLinks>
      ```
2. `samplesDirs` to `samples` 

##### Dokka Fat Jar:
If you have `dokkaFatJar` in your gradle build script you need to change format of `dokkaFatJar` value and add `dokkaRuntime`. For example from:

```groovy
buildscript {
    repositories {
        ...
    }
    dependencies {
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"
        classpath "org.jetbrains.dokka:dokka-gradle-plugin:0.9.18"
    }
}
...
repositories {
  ...
}
dependencies {
  ...
}

dokka {
    dokkaFatJar = "org.jetbrains.dokka:dokka-fatjar:0.9.18"
    outputFormat = 'html'
    outputDirectory = "$buildDir/dokkaHtml"
}

```
to:
```groovy
buildscript {
    repositories {
        ...
    }
    dependencies {
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"
        classpath "org.jetbrains.dokka:dokka-gradle-plugin:0.9.19"
    }
}
...
repositories {
  ...
}
dependencies {
    ...
    dokkaRuntime files("/path/to/fatjar/dokka-fatjar-0.9.19.jar")
}

dokka {
    dokkaFatJar = "dokka-fatjar-0.9.19"
    outputFormat = 'html'
    outputDirectory = "$buildDir/dokkaHtml"
}
```

### When using Gradle plugin, I get "Could not resolve all files for configuration ':dokkaRuntime'. Could not find ..."
Since 0.9.18 the Dokka runtime configuration has changed. You probably don't have `jcenter()` or Dokka repository in your `repositories` block. Please see the example in [README](https://github.com/Kotlin/dokka/blob/master/README.md).

### Migrating from older versions to 0.9.18
If you use Gradle, please make sure, that you have a `repositories` block with some Dokka repository in it:
```groovy
buildscript {
    ...
}
repositories {
    jcenter() // or maven { url 'https://dl.bintray.com/kotlin/dokka' } 
}
```

### Dokka complains about "Can't find node by signature ..."
It happens probably because you have multiple modules in your project and as documentation for each module is generated separately the Dokka plugins aren't aware of each other. You should manually point each plugin to its dependencies with `externalDocumentationLink` as documented in [README](https://github.com/Kotlin/dokka/blob/master/README.md). For example, if your project `projectB` has links to `projectA` and you are using Gradle, you should provide in projectB's `build.gradle` file this configuration: 
```groovy
dokka {
    classpath = configurations.compile
    externalDocumentationLink {
      url = new URL("file://${project(":projectA").buildDir}/dokka/projectA/")   
      packageListUrl = new URL(url, "package-list")
    }
}
```