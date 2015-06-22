## Intro  
The following is a list of requirements and steps for setting up the Eclipse Development Environment for @PaniniJ.

## Prerequisites
### Eclipse
1. Download and install Eclipse.

### Maven
1. Download the current stable version of Maven for your OS, here: https://maven.apache.org/download.cgi
2. Follow any steps for installing and setting it up on your machine
3. Ensure maven works from your command line by typing `mvn --version`

### Git
1. Download git: https://git-scm.com/downloads
2. Follow any steps for installing and setting it up on your machine
3. Ensure git works from your command line by typing `git --version`

## Setup
1. Go to your eclipse workspace directory in the command line
2. Git clone the master branch from https://github.com/hridesh/panini by running `git clone https://github.com/hridesh/panini.git`
3. Open eclipse
4. Import the recently cloned project: `File->Import->Maven->Existing Maven Projects`
5. Root Direction should be the `at-paninij` folder in your workspace directory
6. Make sure all projects are checked (There should be six projects: at-paninij, code-gen, runtime, tests, examples, benchmarks)
7. Click `finish`
8. There will be some errors in the examples and tests directories
9. Right click on the main project `at-paninij` and click `Run As->Maven->Maven clean`. Let the `clean` goal complete
10. Right click the main project `at-paninij` and click `Run As->Maven->Maven install`. Let the `install` goal complete
11. Right click on the `examples` project and click `Properties->Java Build Path->Source Tab->Add Folder->target/generated-sources`
12. Right click on the `tests` project and click `Properties->Java Build Path->Source Tab->Add Folder->target/generated-test-sources`
13. Right click on the `at-paninij` project and click `Maven->Update Project...`. Check all boxes for `at-paninij` and click `OK`.

## How to run the code generator
Code generation for the examples and tests are run through maven.

1. Right click on the `at-paninij` project, and choose `Run As->Maven clean`
2. Let the clean finish
3. Right click on the project and choose `Run As->Maven install`
4. Let the install finish (will take longer than `clean`)
5. Right click on the `at-paninij` project and choose `Maven->Update Project...`

**Note**: It is suggested to combine the `mvn clean` and `mvn install` commands by creating a custom run configuration. See below for instructions.

### Add custom run configuration
1. Right click on `at-paninij` project and choose `Run As->Run Configurations`
2. Right click Maven Build and choose `New`
3. Give your run configuration a name
4. Enter Path to at-paninij workspace for the `Base directory` field
5. Enter `clean install -e` for the `Goals` field. The `-e` flag enables extra debug messages.
6. Click `Apply`. You can now run your custom configuration. Make sure to run `Update Project` after running a clean install
