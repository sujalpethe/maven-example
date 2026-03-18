plugins {
    id 'java-library'
    id 'maven-publish'
}

group = 'com.example'
version = '1.0-SNAPSHOT'
description = 'maven-example'

repositories {
    mavenLocal()
    mavenCentral()
}

dependencies {
    testImplementation 'junit:junit:4.13.2'
}

java {
    sourceCompatibility = JavaVersion.VERSION_1_8
    targetCompatibility = JavaVersion.VERSION_1_8
}

publishing {
    publications {
        maven(MavenPublication) {
            from components.java
        }
    }
}

task run(type: JavaExec) {
    mainClass.set('com.example.App')
    classpath = sourceSets.main.runtimeClasspath
}