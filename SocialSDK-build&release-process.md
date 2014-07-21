These are the step to manually produce a new release version:

1. update all the pom.xml versions:

    mvn org.eclipse.tycho:tycho-versions-plugin:0.19.0:set-version -DnewVersion=1.0.2 -Dnotes-platform=_url to a notes p2 repository_

2. create a full build:

    mvn clean verify -Dnotes-platform=_url to a notes p2 repository_

3. take the distribution project out of the assembly/kit folder and upload it

4. go to the com.ibm.sbt.sdk/com.ibm.sbt.web projcet folder, find the _layers folder, pick the layer files

5. fork the cdnjs project

    git clone https://github.com/cdnjs/cdnjs

6. update the layers under ajax/libs/sbt

7. create a pull request

8. create a partial build signed for central (this will not include domino build)

    mvn  clean verify javadoc:aggregate gpg:sign install:install deploy:deploy

9. go to the sonatype dashboard 

    https://oss.sonatype.org/#stagingRepositories

10. close the release and promote it

11. update the version to the next snapshot version (i.e. released 1.0.2, upgrade to 1.0.3-SNAPSHOT)

     mvn org.eclipse.tycho:tycho-versions-plugin:0.19.0:set-version -DnewVersion=1.0.3-SNAPSHOT -Dnotes-platform=_url to a notes p2 repository_

12. manually check each pom.xml and MANIFEST.MF file to see that version numbers are all changed correctly

14. create a pull request with the updated version number