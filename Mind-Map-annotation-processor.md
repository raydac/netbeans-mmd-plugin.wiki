
# Description

Since 1.6.0 it is possible to mark Java code by source level annotations. Special annotation processor can generate MMD files from sources.

Keep in mind that file links are built from root maven project for it I use special plugin which finds and provide root folder as property.

# Build tool integration

## Gradle

In case Gradle, just add one more task into your `build.gradle`. Task called `mmddoc`. Call of the task will generate __mmdDoc__ folder in root project directory tree and all MMD files will be collected there. It is better to use external folder instead of direct source folder (which in use by default) because IDE can detect changes and result can be different for incremental build.

```gradle
dependencies {
    implementation 'com.igormaznitsa:mind-map-annotations:1.6.0'
}

tasks.register('mmddoc') {
    group 'Documentation'
    description 'Find MMD annotations among source files and generate MMD maps based on found annotations'

    var mmdTargetFolder = new File(rootProject.projectDir, 'mmdDoc')
    delete(mmdTargetFolder)

    logger.info("Target MMD doc folder: {}", mmdTargetFolder)

    dependencies {
        annotationProcessor 'com.igormaznitsa:mind-map-annotation-processor:1.6.0'
    }

    compileJava.outputs.upToDateWhen {false}
    compileJava.doFirst {
        tasks.withType(JavaCompile).tap {
            configureEach {
                configure(options) {
                    // base folder for file links in mind map
                    options.compilerArgs << '-Ammd.file.link.base.folder=' + rootProject.projectDir.getAbsolutePath()
                    // target folder where place result of work
                    options.compilerArgs << '-Ammd.target.folder=' + mmdTargetFolder.getAbsolutePath()
                    // allow create mmd folder if not exists
                    options.compilerArgs << '-Ammd.folder.create=true'
                }
            }
        }
    }
    finalizedBy compileJava
}
```

## Maven

Some code-snipet for maven pom.xml
```xml
    <dependencies>
        <dependency>
            <groupId>com.igormaznitsa</groupId>
            <artifactId>mind-map-annotations</artifactId>
            <version>1.6.0</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.commonjava.maven.plugins</groupId>
                <artifactId>directory-maven-plugin</artifactId>
                <version>1.0</version>
                <executions>
                    <execution>
                        <id>directories</id>
                        <goals>
                            <goal>highest-basedir</goal>
                        </goals>
                        <phase>initialize</phase>
                        <configuration>
                            <property>mmd.basedir</property>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
            <plugin>
                <artifactId>maven-clean-plugin</artifactId>
                <configuration>
                    <filesets>
                        <fileset>
                            <directory>${project.basedir}</directory>
                            <includes>
                                <include>**/*.mmd</include>
                            </includes>
                            <followSymlinks>false</followSymlinks>
                        </fileset>
                    </filesets>
                </configuration>
                <executions>
                    <execution>
                        <id>remove-all-mindmaps</id>
                        <phase>initialize</phase>
                        <goals>
                            <goal>clean</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <configuration>
                    <annotationProcessorPaths>
                        <annotationProcessorPath>
                            <groupId>com.igormaznitsa</groupId>
                            <artifactId>mind-map-annotation-processor</artifactId>
                            <version>1.6.0</version>
                        </annotationProcessorPath>
                    </annotationProcessorPaths>
                    <compilerArgs>
                        <compilerArg>-Ammd.file.link.base.folder=${mmd.basedir}</compilerArg>
                    </compilerArgs>
                </configuration>
            </plugin>
        </plugins>
    </build>
```