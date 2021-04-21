## How does documenting multiplatform projects work?

** Multiplatform support has changed in 1.4.30, a detailed description will be available shortly. **

Since version 0.10.0 dokka supports multiplatform projects by introducing a concept named 'pass'. A 'pass' is just a single execution of the Kotlin analyzer on a set of sources. Then, after all passes have been executed, dokka merges the outputs into a final result. For example, when you have `jvm` and `js` platforms defined in dokka configuration: 
```groovy
dokka {
  multiplatform {
    js {}
    jvm {}
  }
}
```
the documentation is generated for the `js` sources, then for the `jvm` sources and then it is merged into one. The separation of documentation causes duplication of configuration options for each platform. 

For convenience, there is also a reserved block called `global`, which is a top-level configuration of `perPackageOptions`, `externalDocumentationLinks`, and `sourceLinks` shared by every platform. Eg.
```groovy
dokka {
  multiplatform {
    global {
      perPackageOption {
        prefix = "com.somePackage"
        suppress = true
      }
    }
    js {}
    jvm {}
  }
}
```
will result in suppressing packages with the `com.somePackage` prefix on every platform.

## Migrating to 1.4.0
Please take a look at [the migration guide in the repository](https://github.com/Kotlin/dokka/blob/master/runners/gradle-plugin/MIGRATION.md)

## Migrating to 1.4.0-rc

There are two main changes between dokka 0.10.x and 1.4.0-rc

The first is the introduction of plugability - new documentation creating process is divided into several steps and each step provides extension points to be used. To learn more about new dokka pipeline and possible plugins, please read Developer's guide.

Second difference comes with the change with the subject of dokka pass. Previously, separate dokka passes where set for every targeted platform, now every source set has its own pass and the name itself changed to `sourceSet`.

### Gradle

With changing the approach from platform-based to source-set-based, we replace both `configuration` and `multiplatform` blocks with `dokkaSourceSets`. It's still a collection of dokka passes configuration, so the structure stays as it was.
Format selection is now done using plugins with dokka providing preconfigured tasks for different formats: `dokkaHtml`, `dokkaJavadoc`, `dokkaGfm` and `dokkaJekyll`.

* `moduleName` has changed to `moduleDisplayName`
* `targets` has been dropped. Declaration merging is now done by the source set mechanism. Name customization can be done using `displayName` property
* `outputFormat` has been dropped. Format can be selected with appropriate plugins, please refer to the README
* `outputDirectory` has default value `"$buildDir/dokka"` and does not need to be specified unless custom output directory is needed 

#### Groovy
##### Old
```groovy
dokka {
    outputFormat = 'html'
    outputDirectory = "$buildDir/dokka"
    multiplatform {
        js {
            includes = ["src/jsMain/resources/doc.md"]
            samples = ["src/jsMain/resources/Samples.kt"]
            sourceLink {
                path = "src/jsMain/kotlin"
                url = "https:/dokka.documentation.com/jsMain/kotlin"
                lineSuffix = "#L"
            }
        }
        jvm {
            includes = ["src/jvmMain/resources/doc.md"]
            samples = ["src/jsMain/resources/Samples.kt"]
            sourceLink {
                path = "src/jvmMain/kotlin"
                url = "https:/dokka.documentation.com/jvmMain/kotlin"
                lineSuffix = "#L"
            }
        }
    }
}
```
##### New
```groovy
dokkaHtml { // or dokkaGfm, dokkaJekyll, ...

    dokkaSourceSets {
        commonMain {}
        jsMain {
            includes = ["src/jsMain/resources/doc.md"]
            samples = ["src/jsMain/resources/Samples.kt"]
            sourceLink {
                path = "src/jsMain/kotlin"
                url = "https:/dokka.documentation.com/jsMain/kotlin"
                lineSuffix = "#L"
            }
        }

        jvmMain {
            includes = ["src/jvmMain/resources/doc.md"]
            samples = ["src/jsMain/resources/Samples.kt"]
            sourceLink {
                path = "src/jvmMain/kotlin"
                url = "https:/dokka.documentation.com/jvmMain/kotlin"
                lineSuffix = "#L"
            }
        }
    }
}
```

#### Kotlin

##### Old
```kotlin
kotlin {  // Kotlin Multiplatform plugin configuration
    jvm()
    js("customName")
}

val dokka by getting(DokkaTask::class) {
    outputDirectory = "$buildDir/dokka"
    outputFormat = "html"

    multiplatform { 
        val customName by creating { // The same name as in Kotlin Multiplatform plugin, so the sources are fetched automatically
            includes = listOf("packages.md", "extra.md")
            samples = listOf("samples/basic.kt", "samples/advanced.kt")
        }

        register("differentName") { // Different name, so source roots must be passed explicitly
            targets = listOf("JVM")
            platform = "jvm"
            sourceRoot {
                path = kotlin.sourceSets.getByName("jvmMain").kotlin.srcDirs.first().toString()
            }
            sourceRoot {
                path = kotlin.sourceSets.getByName("commonMain").kotlin.srcDirs.first().toString()
            }
        }
    }
}
```

##### New
```kotlin
kotlin {  // Kotlin Multiplatform plugin configuration
    jvm()
    js("customName")
}

dokkaHtml { // or dokkaGfm, dokkaJekyll, ...

    dokkaSourceSets { 
        val customNameMain by creating { // The same source set name as in Kotlin Multiplatform plugin, so the sources are fetched automatically
            includes = listOf("packages.md", "extra.md")
            samples = listOf("samples/basic.kt", "samples/advanced.kt")
        }
        
        val commonMain by creating {} // Document commonj source set

        create("differentName") { // Different name, so source roots must be passed explicitly
            sourceSetName = listOf("JVM")
            platform = "jvm"
            sourceRoot {
                path = kotlin.sourceSets.getByName("jvmMain").kotlin.srcDirs.first().toString()
            }
            dependsOn(commonMain) // The jvm source set depends on the common source set 
        }
    }
}
```

#### Multimodule page

There is a new task, `dokkaMultimodule`, that creates an index page for all documented subprojects. It is available only for top-level project.

```groovy
dokkaMultimodule {
    // File to be used as an excerpt for each subprojects
    documentationFileName = "README.md"
    // output format for rendering multimodule page (accepts the same values as regular dokka task)
    outputFormat = "html"
}
```

### Maven

There are no changes in maven configuration API for dokka, all previous configurations should work without issues.
The default platform label is "JVM", `sourceSetName` can be used to change it.

### Ant
Support for the Ant plugin has been dropped, dokka should be used with CLI in Ant instead.  
 
### Command Line 
Dokka fajtar has been dropped, thus the command line interface has changed slightly.
Most importantly, all plugins and their dependencies have to be provided in the `-pluginsClasspath` argument (paths are seperated with ';').
A build tool like Gradle or Maven is recommended to resolve and download all required artifacts.
Instead of creating a long configuration command, dokka can be configured with a JSON file. Please refer to the README.
# ## 

## Migrating from older versions to 0.10.0
Please note that this version introduces two new blocks for configuring dokka - `configuration` and `multiplatform`. This means that configurations from older dokka versions have to be changed appropriately.

#### Gradle
In this release the dokka Android plugin was merged into the default `dokka-gradle-plugin`. 
Due to the multiplatform projects support, some parameters were moved from the top-level task scope to the `configuration` and `multiplatform` blocks. There can be only one `configuration` or `multiplatform` block in the task configuration. Inside the `multiplatform` block you can specify parameters for each platform. Each platform configuration is a named closure inside the block. The name is arbitrary, but to use the automatic extraction of source roots and classpath, the name must be the same as in Kotlin Gradle Plugin. The parametes are the same as in the `configuration` block and are listed in the README.md. Please see the example projects for reference.

As an example, this configuration:
```groovy
[Old]
dokka {
    moduleName = 'data'
    outputFormat = 'html'
    outputDirectory = "$buildDir/dokka"
    reportUndocumented = true 
    classpath = [new File("$buildDir/other.jar")]
    sourceRoot {
        // Path to source root
        path = "src" 
        // See platforms section of documentation 
        platforms = ["JVM"] 
    }
    jdkVersion = 6
}
```
changed to this: (if the project is a single-platform one)
```groovy
[New]
dokka {
    outputFormat = 'html'
    outputDirectory = "$buildDir/dokka"
    
    configuration {
        moduleName = 'data'
        reportUndocumented = true 
        platform = "JVM"  
        classpath = [new File("$buildDir/other.jar")]
        sourceRoot {
            path = "src" 
        }
        jdkVersion = 6 
    }
}
```

Dokka Android plugin was merged into the default Gradle plugin:
```groovy
[Old]
buildscript {
    repositories {
        jcenter()
    }
    dependencies {
        classpath "org.jetbrains.dokka:dokka-android-gradle-plugin:${dokka_version}"
    }
}
```
```groovy
[New]
buildscript {
    repositories {
        jcenter()
    }
    dependencies {
        classpath "org.jetbrains.dokka:dokka-gradle-plugin:${dokka_version}"
    }
}
```


Other changes:
* `linkMapping` changed to `sourceLink`:
```groovy
[Old]
    linkMapping {
        dir = "src/main/kotlin" 
        url = "https://github.com/cy6erGn0m/vertx3-lang-kotlin/blob/master/src/main/kotlin" 
        suffix = "#L"
    }
```

```groovy
[New]
    sourceLink {
        path = "src/main/kotlin"
        url = "https://github.com/cy6erGn0m/vertx3-lang-kotlin/blob/master/src/main/kotlin"
        lineSuffix = "#L"
    }
```
* `packageOptions` changed to `perPackageOption`:
```groovy
[Old]
    packageOptions {
        prefix = "kotlin" 
        skipDeprecated = false
        reportUndocumented = true 
        includeNonPublic = false
    }
```
```groovy
[New]
    perPackageOption {
        prefix = "kotlin" 
        skipDeprecated = false
        reportUndocumented = true
        includeNonPublic = false
    }
```
* `sourceDirs` changed to `sourceRoots`:
```groovy 
[Old]
    sourceDirs = files('src/main/kotlin')
```
```groovy
[New]
    sourceRoots = [files('src/main/kotlin')]
```
* `platforms` was dropped from `sourceRoot` due to the multiplatform support. Please refer to the `Platforms` section of the README 
```groovy
[Old]
    sourceRoot {
        path = "src" 
        platforms = ["JVM"] 
    }
```
```groovy
[New]
    sourceRoot {
        path = "src" 
    }
```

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
3. `reportNotDocumented` to `reportUndocumented` 

##### Dokka FatJar:
If you have `dokkaFatJar` in your Gradle build script you have to pass it in the `dokkaRuntime` configuration. For example from:

```groovy
[Old]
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
[New]
buildscript {
    repositories {
        ...
    }
    dependencies {
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"
        classpath "org.jetbrains.dokka:dokka-gradle-plugin:0.10.0"
    }
}
...
repositories {
  ...
}
dependencies {
    ...
    dokkaRuntime "org.jetbrains.dokka:dokka-fatjar:0.10.0"
}

dokka {
    outputFormat = 'html'
    outputDirectory = "$buildDir/dokkaHtml"
}
```

## Migrating from older versions to 0.9.18
If you use Gradle, please make sure, that you have a `repositories` block with some Dokka repository in it:
```groovy
buildscript {
    ...
}
repositories {
    jcenter() // or maven { url 'https://dl.bintray.com/kotlin/dokka' } 
}
```

## When using Gradle plugin, I get "Could not resolve all files for configuration ':dokkaRuntime'. Could not find ..."
Since 0.9.18 the Dokka runtime configuration has changed. You probably don't have `jcenter()` or Dokka repository in your `repositories` block. Please see the example in [README](https://github.com/Kotlin/dokka/blob/master/README.md).


## Dokka complains about "Can't find node by signature ..."
It happens probably because you have multiple modules in your project and as documentation for each module is generated separately the Dokka plugins aren't aware of each other. You should manually point each plugin to its dependencies with `externalDocumentationLink` as documented in [README](https://github.com/Kotlin/dokka/blob/master/README.md). For example, if your project `projectB` has links to `projectA` and you are using Gradle, you should provide in projectB's `build.gradle` file this configuration: 
```groovy
dokka {
  configuration{
    classpath = configurations.compile
    externalDocumentationLink {
      url = new URL("file://${project(":projectA").buildDir}/dokka/projectA/")   
      packageListUrl = new URL(url, "package-list")
    }
  }
}
```

## Dokka throws `java.lang.OutOfMemoryError: Metaspace`
Some parts of Dokka require a little bit more memory. If you see such error please consider updating max metaspace size in `gradle.properties` by adding: `org.gradle.jvmargs=-XX:MaxMetaspaceSize=512m`. Exact value depends on the size of your project. 

## Search / Navigation is not working in the final documentation
Please use an HTTP server to view the documentation (the one shipped with IntelliJ IDEA is sufficient) 