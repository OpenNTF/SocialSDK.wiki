For this process, a valid, licensed installation of Notes 9+ Social Edition is required.
Eclipse 3.8+ is required as well.


# Creating the target platform in p2 format
The p2 platform creation is performed by the Eclipse FeaturesAndBundlesPublisher task, launched for all of the Domino component folders.

> eclipse -application org.eclipse.equinox.p2.publisher.FeaturesAndBundlesPublisher -metadataRepository [repository] -artifactRepository [repository] -publishArtifacts -compress -append -bundles "[notes]\osgi\rcp\eclipse\plugins"   -features  "[notes]\osgi\rcp\eclipse\features"

> eclipse -application org.eclipse.equinox.p2.publisher.FeaturesAndBundlesPublisher -metadataRepository [repository] -artifactRepository [repository] -publishArtifacts -compress -append -bundles "[notes]\osgi\shared\eclipse\plugins"   -features  "[notes]\osgi\shared\eclipse\features"

use appropriate value for:
* [repository] the location you want the repository to be created - use the **URI **sintax here, i.e. file:///
* [notes] the location of the notes installation directory

more information about this task here:
http://help.eclipse.org/indigo/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Fguide%2Fp2_publisher.html
