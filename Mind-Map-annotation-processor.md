
# Description

Since 1.6.0 it is possible to mark Java code by source level annotations. Special annotation processor can find source level annotations during compilation phase and generate MMD files.

Annotation processor provided in maven central repository as __`com.igormaznitsa:mind-map-annotation-processor:1.6.0`__ and should be attached to build process.

## Annotation processor options
Processor provides number of options which allow tune process and result.

- __mmd.target.folder__ - parameter provides target folder where all generated MMD files should be collected, if it is not provided then MMD files will be generated next to files contain their source _MmdFile_ annotation.
- __mmd.file.link.base.folder__ - parameter allows define base project root folder which is very important if you going to use SciaReto editor or plug-ins to view content and jump through file links, because the folder will be used as base to calculate relative path.
- __mmd.file.root.folder__ - folder resticts possibility to create new files, play security role if defined and close way to create files in unexpected places. If not defined then value from __mmd.target.folder__ will be used.
- __mmd.dry.start__ - boolean flag if true then process will be started in dry mode, i.e. all annotations and files will be processed but no any result will be created, can be used for diagnostic purposes. Default is __false__
- __mmd.folder.create__ - boolean flag allows create folder defined in __mmd.target.folder__ if true, else process failed if target folder not exists. Default is __false__
- __mmd.file.overwrite__ - boolean flag if true then it allows overwrite existing files during processing. By default is __true__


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