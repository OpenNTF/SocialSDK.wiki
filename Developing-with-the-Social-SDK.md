## Notice for domino/xpages developers

to build the domino part of the sdk prepare and configure first the domino platform as detailed here: [Generating a notes platform](https://github.com/OpenNTF/SocialSDK/wiki/Generating-a-notes-platform)

## To work with the SDK in your own projects

### Using maven
you will need:
* java
* maven
* git

To use the SDK clone this repository and build from the command line using
* mvn install if you need the java part of the SDK
* mvn install -Dnotes-platform=file:///path-to-platform if you also need the domino/xpages plugins

You will then be able to depend from the artifacts out of your local maven repository and build maven applications in the IDE of your choice.

### Using plain java dependencies

Download and unpack the zip released here: [SocialSDK Releases](https://github.com/OpenNTF/SocialSDK/releases)

You will then be able to use the war projects and depend on the jar libraries from the IDE of your choice.


## To work on the SDK

you will need:
* Eclipse based IDE (3.8+ or RAD)
* m2eclipse http://eclipse.org/m2e/download/
* egit http://www.eclipse.org/egit/download/

Create your own fork on GitHub

Clone the repository on your local machine
Import the projects as maven projects

Refer to the egit manual for a step by step guide: http://wiki.eclipse.org/EGit/User_Guide#Starting_from_existing_Git_Repositories

## Known iussues

### Missing Lifecycle Mapping

Eclipse may not automatically resolve the m2e lifecycles. Usually right clicking on the error and applying the quick fix is enough to resolve the problem

### Missing build path folders
If you get an error about the missing .apt_generated folder go to the offending project and generate the folder.