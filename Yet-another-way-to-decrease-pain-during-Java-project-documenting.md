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

It is time to enrich our map and add more important info on it, for instance info about HTTP controllers and their published methods. Lets start from the class __VetController__ describes vets. Go to the class and add annotations to its header.
```java
@MmdFileRef(uid = "MAIN_APP")
@MmdTopic(title = "Vet", path = { "Controllers" })
@Controller
class VetController {
...
}
```
What do they mean? The first one __MmdFileRef__. It tells the annotation processor to use the file with identifier __MAIN_APP__ for all mind map nodes found among child elements. Recall that the identifier we set to the annotation in __PetClinicApplication__ so the file will be in use. The next annotation is __MmdTopic__. It creates some record on the mind map with text __Vet__ and file link exactly to the file place where it is defined. But to highlight "controller" and keep it apart, I added path with a node titled as "Controllers" (the annotation processor will create such mind map node automatically). The result of new project build shown below.
  
![image](https://github.com/raydac/netbeans-mmd-plugin/assets/3008810/c9ad4cb6-46cb-443e-9372-4edc50ef7d1e)   
Our map now carrying important information and any use can open it and very quickly to figure out where the application root is, and where the Vet controller is. But lets add more information about controllers. The Vet class contains HTTP  methods, they should be added to the map. To do it, we should add MmdTopic annotations to the methods in VetController.
```java
@MmdTopic(title = "showVetList", note = "GET /vets.html")
@GetMapping("/vets.html")
public String showVetList(@RequestParam(defaultValue = "1") int page, 
Model model) {
...
}

@MmdTopic(title = "showResourcesVetList", note = "GET /vets")
@GetMapping({ "/vets" })
public @ResponseBody Vets showResourcesVetList() {
...
}
```
After rebuild, the document changed
![image](https://github.com/raydac/netbeans-mmd-plugin/assets/3008810/6ed1ed7c-f78b-430c-94bf-3185975da1eb)   
So, now in any moment we can open our map and find required HTTP methods through one click.

# Add one more controller

Let add one more controller into the map. It is the controller processing pet owners defined in the __OwnerController__ class. As the first one we will add MMD file link to define the target MMD file.
```java
@MmdFileRef(uid = "MAIN_APP")
@MmdTopic(title = "Owner", path = { "Controllers" })
@Controller
class OwnerController {
...
}
```
We see new info on the map.
![image](https://github.com/raydac/netbeans-mmd-plugin/assets/3008810/3eaa3223-2457-46c0-8efe-4152c0b570ff)
After mark of its HTTP methods, we see rich map.
![image](https://github.com/raydac/netbeans-mmd-plugin/assets/3008810/50dbab83-3d88-494a-afb3-8a56ad551ff5)

# Lets examine marks for methods

Let examine our mark for method __showOwner__ in class __OwnerController__
```java
@MmdTopic(title = "showOwner", note = "GET /owners/{ownerId}")
@GetMapping("/owners/{ownerId}")
public ModelAndView showOwner(@MmdTopic(title = "ownerId") 
@PathVariable("ownerId") int ownerId) {
...
}
```
I would like to highlight that there is __MmdTopic__ annotation marking __ownerId__ method argument and the annotation added on the map as a child node for the method.

# Tune folder for generated documents

Currently MMD documents generated just in the source folder among Java files. It is no so good to mix generated files and sources so we should move them into special folder. Lets add pair additional parameters to the annotation configuration.
```xml
<compilerArg>-Ammd.target.folder=${project.basedir}/.projectKnowledge</compilerArg>
<compilerArg>-Ammd.folder.create=true</compilerArg>
```
The first parameter defines the folder where we're going to keep generated files. I have chosen __.projectKnowledge__ because historically my ID plugins automatically recognizing the folder.
![image](https://github.com/raydac/netbeans-mmd-plugin/assets/3008810/779f796b-b467-40ff-9ec2-10596652b898)
So above I have described minimal use of the tool. It is possible to change map node colors, add URLs, emoticons, internal jumps between nodes. It is very important understand that now we have some project map, it can be refreshed in any moment or even every build and anyone can quickly find information about implementation places. Any changes in source file names, any refactoring, after mind map rebuild will be correctly represented.

# Multi-module project processing

__PetClinic__ is some easy single module project. It is very seldom situation in Java world. Usually developers work with multi-module deep hierarchical projects. My IDE plugins calculate paths relatively to the project root and as the root they use the top project folder. It is not very compatible with use of maven parameter _project.basedir_ and needs more complex approach. To get the top project folder, I use a special Maven plugin. If to improve our Maven profile to process multi-module hierarchy it will look like so
```xml
<profile>
  <id>mmddoc</id>
  <properties>
    <mmdDoc.folder>.projectKnowledge</mmdDoc.folder>
  </properties>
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
          <compilerArgs combine.children="append">
            <compilerArg>-Ammd.file.link.base.folder=${mmd.basedir}</compilerArg>
            <compilerArg>-Ammd.target.folder=${project.basedir}${file.separator}${mmdDoc.folder}</compilerArg>
            <compilerArg>-Ammd.folder.create=true</compilerArg>
          </compilerArgs>
        </configuration>
      </plugin>
    </plugins>
  </build>
</profile>
```
The [directory-maven-plugin](https://github.com/jdcasey/directory-maven-plugin) finds the highest project folder in hierarchy and place the found folder into __mmd.basedir__ property.
Also it is useful to add folder cleaning.
```xml
<plugin>
  <artifactId>maven-clean-plugin</artifactId>
  <configuration>
    <filesets>
      <fileset>
        <directory>${project.basedir}${file.separator}${mmdDoc.folder}</directory>
        <followSymlinks>false</followSymlinks>
      </fileset>
    </filesets>
  </configuration>
  <executions>
    <execution>
      <id>clear-mmd-folder</id>
      <phase>initialize</phase>
      <goals>
        <goal>clean</goal>
      </goals>
      <configuration>
        <excludeDefaultDirectories>true</excludeDefaultDirectories>
      </configuration>
    </execution>
  </executions>
</plugin>
```
