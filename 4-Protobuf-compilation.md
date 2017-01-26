Here is an example gradle.build file which compiles .proto files withing a src/protobuf folder to Java and Javascript.

```gradle
import javax.annotation.Generated

group 'H'
version '1.0-SNAPSHOT'

apply plugin: 'idea' //intelliJ specific plugin
apply plugin: 'com.google.protobuf'
apply plugin: 'java'

sourceCompatibility = 1.8

repositories {
    maven { url "https://plugins.gradle.org/m2/" }
}

buildscript {
    repositories {
        maven { url "https://plugins.gradle.org/m2/"
        }
    }
    dependencies {
        classpath 'com.google.protobuf:protobuf-gradle-plugin:0.8.0'
    }
}

dependencies {
    testCompile group: 'junit', name: 'junit', version: '4.11'
    compile group: 'com.google.guava', name: 'guava', version: '19.0'
    compile 'org.apache.commons:commons-collections4:4.1'
    compile 'com.google.protobuf:protobuf-java:3.1.0'

}

sourceSets {
    main {
        proto {
            srcDir 'src/main/protobuf'
        }
        java {
            srcDirs 'src/main/java'
        }
    }
}

protobuf {
    protoc {
        // The artifact spec for the Protobuf Compiler
        artifact = 'com.google.protobuf:protoc:3.1.0'
    }

    generateProtoTasks {
        all().each { task ->
            task.builtins {
                js {} // Will compile to javascript also
            }
        }
    }
    generateProtoTasks.generatedFilesBaseDir = 'src'
}
```