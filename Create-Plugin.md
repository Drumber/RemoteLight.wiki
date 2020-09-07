## Table of contents
* [Requirements](#requirements)
* [Dependencies](#dependencies)
  * [Without Maven](#without-maven)
  * [Maven](#maven)

## Requirements
The plugins are written in Java, therefore some Java knowledge and a development setup (JDK & IDE) is required.
- Java (at least JDK 8)
- [Maven](https://maven.apache.org/) (optional)
- IDE (Eclipse, IntelliJ, Netbeans...)

## Dependencies
### Without Maven
To get all the features and access to the Swing UI, download the RemoteLight jar (min v0.2.4-rc1) [from GitHub](https://github.com/Drumber/RemoteLight/releases). The jar contains all required dependencies.

#### Project
Create a new Java project in the IDE of you choice and add the RemoteLight jar to the build path.  
To do so create a folder (e.g. libs) in the project root and copy the jar file into it.  
Include external library...

**Eclipse:** Right click on project folder > `Configure Build Path` > `Libraries` Tab > `Add External Jar` > select the jar file

**IntelliJ:** `File` > `Project Structure` > `Libraries` > click on add (plus symbol) > `Java` and select the jar file

### Maven
Create a new Maven project and edit the `pom.xml`:

Add JitPack repository:
```xml
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
```

Add RemoteLight dependency:
```xml
	<dependency>
	    <groupId>com.github.Drumber</groupId>
	    <artifactId>RemoteLight</artifactId>
        <!-- set to new version if available -->
	    <version>v0.2.4-rc2</version>
	</dependency>
```

...or if you only need the plugin core interface:
```xml
	<dependency>
	    <groupId>com.github.Drumber.RemoteLight</groupId>
	    <artifactId>remotelight-plugincore</artifactId>
        <!-- set to new version if available -->
	    <version>v0.2.4-rc2</version>
	</dependency>
```

Download dependencies: `mvn install`

#### Example pom.xml
![example pom.xml file](images/plugins/example-pom-file.png)

### &#x27A5; Next: [Properties File](https://github.com/Drumber/RemoteLight/wiki/Properties-File)