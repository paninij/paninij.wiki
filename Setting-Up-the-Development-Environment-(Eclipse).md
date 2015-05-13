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

### Update the Maven Project
1. Right click on the `panini` project in Eclipse and choose `Maven->Update Maven Project`
2. Check `panini` and the two sub-projects: `capsule-generation` and `examples`
3. Click OK

### Add the generated source folder to build path
1. Right click on the `example` project in Eclipse and choose `Properties`
2. Go to `Java Build Path` and click `Add Folder`.
3. Check `generated-src/actual` (do not check `generated-src` or `generated-src/expected`) and click OK.

### Run Maven Clean and Install
1. Right click on the `panini` project in Eclipse and choose `Run As->Maven Clean`
2. After the clean is complete, right click on the `panini` project and choose `Run As->Maven Install`



