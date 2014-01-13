# Warning
The APIs and functionality in this page are very much experimental and are subject to change.  The functionality provided by the SBT to build your own OpenSocial container should be considered a preview to developers.  Of course we welcome your feedback.

# About
To add the ability to render OpenSocial gadgets in the Playground the team has built an application which leverages [Apache Shindig](http://shindig.apache.org) to render OpenSocial gadgets.  This is the same technology used within Notes, iNotes and Connections to render gadgets within those applications.  The application the team built is extensible in that any web application running on the Domino server can register to also render OpenSocial gadgets.

# Installation
In order to render Opensocial gadgets you must be using Domino 9.x and have the OpenSocial Component installed on the server.  For more information on how to install the OpenSocial Component see this [technote](http://www-01.ibm.com/support/docview.wss?uid=swg21627468).  You also need the SDK installed in your Domino server.  At the very least you will need to install at least 2 plugins from the SDK on your Domino server, com.ibm.sbt.opensocial.domino and com.ibm.sbt.opensocial.domino.explorer.  These can be found in the redist/domino folder in the [download from OpenNTF](ibmsbt.openntf.org).  If you want to render gadgets in an XPages app you will also need to install com.ibm.xsp.opensocial.

# Dependencies

## OSGi Bundles
If your app consists of OSGi bundles than you will need to add a dependency on com.ibm.sbt.opensocial.domino.

## XPage Apps
If your app is an XPage app than you should can do a couple of things depending on how your XPage is designed.

* If you have an XPage library that you are using with your XPage app it may make sense to add a dependency on com.ibm.sbt.opensocial.domino to your XPage library.
* If you do not have an XPage library than you can add the XPage library com.ibm.xsp.opensocial.

# Registering Your App
After you have added a dependency to the correct plugin/library, you need to tell the app about the container(s) you want to register to render gadgets.  You can do this in one of two ways.

## Extension Point
You can use an Eclipse extension point to register your container.  This is good for static containers that will not be changing (like being added and removed dynamically by the application).  The name of the extension point is com.ibm.sbt.opensocial.domino.container.  Here is an example of how you can use this extension point in your plugin.xml file.

 ```xml
    <extension
          point="com.ibm.sbt.opensocial.domino.container">
       <container
             class="com.acme.opensocial.MyContainerExtPoint">
       </container>
    </extension>
 ```

