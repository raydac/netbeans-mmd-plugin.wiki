During my career, very often I saw projects which were absolutely non-transparent ones and it was very hard to detect "input", "output" and "processing parts" in them. It was very often to hear that "Some programmer developed that but then he left company and we don't have contacts and nobody knows how it works". Also it was often to met situation in own projects when switching between many of them and in some moment you can just forgot what did you do in a project and be surprised to see yourself as the author of changes which can't be recognized by you. In the case we need some map of project just like sailors and pirates wanted maps of seas and treasures.

# Preword

In 2015 I was working in a company which didn't make well project documentation and I made own both [IDE plugin and editor](https://www.igormaznitsa.com/netbeans-mmd-plugin/) to make some project documentation and keep it just among project sources. My solution uses mind-mapping approach and saves documentation in Markdown compatible text format ,called MMD in the case.  

My mind-map processing plugin allows to create and edit them but there can be some problems with file links in mind-maps which can lost their targets during refactoring. I had idea to add support for refactoring API of IDEs but it looks hard and too much work and support. So, I decided to use a standard Java approach - annotation processors. It provides IDE-independent way to work with sources in Java.  
![image](https://github.com/raydac/netbeans-mmd-plugin/assets/3008810/fdedeb63-ce78-4571-8ebc-8d91954ce076)   
So, I made set of annotations to mark important parts of sources and generate mind-maps to show the marked places on generated maps with special annotation processor. An annotation processor can be easily embedded into build process for Maven and Gradle for instance.   

Well, let see work of my solution with well known Sprint test project called Pet Clinic. I will show how to mark sources and inject annotation processor into Maven build process.   

# Prepare project

As the first one let's clone the example project from GitHub.   
```
git clone git@github.com:spring-projects/spring-petclinic.git
```  
The project allows to use both Gradle and Mave but in the tutorial I am going to show only Maven way (but you can find info for Gradle in [Wiki](https://github.com/raydac/netbeans-mmd-plugin/wiki/Mind-Map-annotation-processor)).   

Lets build the project to be sure that it works. In Maven you can use it with `mvn package` (it should be executed in the folder contains __pom.xml__).   
```
mvn package
```

# Add dependencies

As the first one we should add dependencies into __pom.xml__ (it is Maven project file descriptor).
```xml
<dependency>
  <groupId>com.igormaznitsa</groupId>
  <artifactId>mind-map-annotations</artifactId>
  <version>1.6.3</version>
  <scope>provided</scope>
</dependency>
```
Added dependency contains all required annotation set and all them marked as source level only, it means that the annotations will not be presented in compiled files.

# Compiler tuning

The next step is to create special maven profile which will be executing the annotation processor during compilation phase. The processor extracting information from our annotations and create documents if the profile is activated. The profile is needed to avoid annotation processor call every build.
```xml
<profile>
  <id>mmddoc</id>
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <configuration>
          <annotationProcessorPaths combine.children="append">
            <annotationProcessorPath>
              <groupId>com.igormaznitsa</groupId>
              <artifactId>mind-map-annotation-processor</artifactId>
              <version>1.6.3</version>
            </annotationProcessorPath>
          </annotationProcessorPaths>
        </configuration>
      </plugin>
    </plugins>
  </build>
</profile>
```
The code snippet above adds Maven-profile __mmddoc__ which can be activated through profile list during build.
```
mvn clean package -Pmmddoc
```
So lets execute the command. Our project built well but we don't see any changes.

# Let the Mapping Begin

The first important annotation which should be added is __com.igormaznitsa.mindmap.annotations.MmdFile__. The annotation starts the magic and tell the annotation processor to create a MMD document. Lets add it into the main starting application class __ PetClinicApplication__. But also we should add some attributes into the annotation.
```java
@MmdFile(fileName = "PetClinic", uid = "MAIN_APP", 
         rootTopic = @MmdTopic(title = "Pet clinic application"))
@SpringBootApplication
@ImportRuntimeHints(PetClinicRuntimeHints.class)
public class PetClinicApplication {

	public static void main(String[] args) {
		SpringApplication.run(PetClinicApplication.class, args);
	}

}
```
We have provided the target file name __PetClinic__, added some unique identifier __MAIN_APP__ for the target document and defined the root mind-map element with text ___Pet clinic application___. Lets try build the project with __mmddoc__ profile again, everything looks working and we get new MMD file just next to the source file where we defined the annotation. The file can be rendered by special plugins for NetBeans, Intellij IDEA or SciaReto editor.   
![image](https://github.com/raydac/netbeans-mmd-plugin/assets/3008810/3c924f23-2f9b-4535-97ae-f7e0db4e970b)   

# Tune file link paths

We can see some file link incon on the root element in generated mind map file but during click on it we get error message that the file not found. It is because we need to tune relative paths for annotation processor. The IDE plugin expects that links will be relative ones to the project root folder. Lets add some special parameter for annotation processor to provide the project root folder. Because it is single-module project we can just use __project.basedir__.
```xml
<compilerArgs combine.children="append">
  <compilerArg>-Ammd.file.link.base.folder=${project.basedir}</compilerArg>
</compilerArgs>
```
Lets rebuild our project again and now we have correctly working link in the MMD file. We can navigate through project through just click on the file link on the mind map root and IDE shows the file and place where the annotation is provided.

# Add more info on the map

