## Intro  
The following is a list of requirements and steps for setting up the Eclipse Development Environment for @PaniniJ.

## Prerequisites
### Eclipse
1. Download Eclipse. We recommend http://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/lunasr2 as it comes with both Maven and Git pre-installed.
2. Install Eclipse to the desired location.

### Maven
1. Download the current stable version of Maven for your OS, here: https://maven.apache.org/download.cgi
2. Follow any steps for installing and setting it up on your machine.
3. Ensure maven works from your command line.

## Importing the Project
1. Fetch the master branch from the git repository located at: https://github.com/hridesh/panini
2. From the command line in the folder to which the repository was downloaded, execute the following commands:

      `mvn clean install`  
      `mvn eclipse:eclipse`

3. In Eclipse, go to `file->import->Maven->Existing Maven Projects`, using the repository directory as the project location. Be sure both projects are checked when importing. (capsule-generation and examples)

## Project Configuration
For the examples to work the annotation processor must be enabled.

1. Right click on the `panini` project in Eclipse and choose `Properties`
2. Go to `Java Compiler->Annotation Processing` and check "Enable project specific settings", "Enable annotation processing" and "Enable processing in editor."
3. Go to `Java Compiler->Annotation Processing->Factory Path` and check "Enable project specific settings".
4. Click "Add JARs..." and choose `capsule-generation->target->capsule-generation-0.0.1-SNAPSHOT.jar`
5. Click "Apply", the project will rebuild
