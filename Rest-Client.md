#The SBT Rest Client
The RestClient is a lightweight HTTP library for performing most types of HTTP requests.
Features 
*  GET, POST ,PUT and DELETE operations.
*  Handles JSON, XML, and Atom responses as well as String/Raw responses. 
*  Supports URL parameters, file uploads and custom body entities.
*  Supports Basic Authentication.
*  Supports custom headers. 

## Set Up Your Project
### With Maven
You need the com.ibm.sbt.core.jar dependency. You can add this to your project by creating a maven project and listing the sbt.core.jar as a dependency.Below is the dependency you need to add to the POM.xml

    <dependency>
    <groupId>com.ibm.sbt</groupId>
    <artifactId>com.ibm.sbt.core</artifactId>
    <version>1.1.1.20141111-1200</version>
    </dependency>

Here is an example of the full POM.xml including the sbt.core dependencies 

<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <artifactId>com.ibm.sbt.core</artifactId>
    <packaging>eclipse-plugin</packaging>
 
    <parent>
        <groupId>com.ibm.sbt</groupId>
        <artifactId>com.ibm.sbt.sdk</artifactId>
        <version>1.1.1.20141111-1200</version>
    </parent>
    <dependencies>
 
        <dependency>
            <groupId>commons-logging</groupId>
            <artifactId>commons-logging</artifactId>
        </dependency>
        <dependency>
            <groupId>commons-codec</groupId>
            <artifactId>commons-codec</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.httpcomponents</groupId>
            <artifactId>httpclient</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.httpcomponents</groupId>
            <artifactId>httpmime</artifactId>
        </dependency>
        <dependency>
            <groupId>commons-io</groupId>
            <artifactId>commons-io</artifactId>
        </dependency>
        <dependency>
            <groupId>commons-fileupload</groupId>
            <artifactId>commons-fileupload</artifactId>
        </dependency>
 
 
        <dependency>
            <groupId>com.ibm.sbt</groupId>
            <artifactId>com.ibm.commons.runtime</artifactId>
            <version>1.1.1.20141111-1200</version>
        </dependency>
        <dependency>
            <groupId>com.ibm.sbt</groupId>
            <artifactId>com.ibm.commons.xml</artifactId>
            <version>9.0.0</version>
        </dependency>
        <dependency>
            <groupId>com.ibm.sbt</groupId>
            <artifactId>com.ibm.commons</artifactId>
            <version>9.0.0</version>
        </dependency>
        <dependency>
            <groupId>org.apache.james</groupId>
            <artifactId>apache-mime4j</artifactId>
        </dependency>
    </dependencies>
</project>

### Without Maven
Download the Social Business Toolkit From [OpenNTF](http://ibmsbt.openntf.org/main.nsf/project.xsp?r=project/Social%20Business%20Toolkit%20SDK/releases/D3F5118F9F548FA186257D270031074E).
Go to the Redist/Jar directory, You will need to add following jars from this directory. 

* com.ibm.commons.runtime
* com.ibm.commons.xml
* com.ibm.commons
* com.ibm.sbt.core

You will also need to download add the following publicly available jars, all of which can be downloaded from [maven central](http://search.maven.org).

* commons-logging
* commons-codec
* commons-io
* commons-fileupload
* httpclient (apache)
* httpcore   (apache)
* httpmime
* apache-mime4j

## Use The Rest Client 

    `RestClient restClient = new RestClient("serverUrl","username","password");`
    `Response<AtomFeed> responseFeed = restClient.doGet("/api/resource").asAtomFeed();`

Or Statically
 
    `RestClient.get("http://server/api/resource").basicAuth("username","password").asJson();`

You can also create a client using an existing endpoint.

    `BasicEndpoint endpoint = new BasicEndpoint();`
    `endpoint.setUrl("http://serverUrl.com");`
    `endpoint.setUser("username");`
    `endpoint.setPassword("password");`
    `RestClient client = new RestClient(endpoint);`

Or you can create the RestClient using an endpoint defined in a ManagedBeans.xml file.

    `RestClient restClient = new RestClient("IBMConnections");`

## Create Requests and Get Responses 
To create a request using a static client call the clients get(), post(), put() or delete() methods or 
doGet(), doPost(), doPut() and doDelete() if using non statically.
Then call one of the Data handler methods to return the response. For example asString(), asXML().

    `Response<String> response = RestClient.get("Http://server.com/api/resource").asString();`

##Add Parameters, Headers and Request Body
To add a URL Parameter

    `RestClient.get("Http://server.com/api/resource").parameter("email","frankAdams@renovations.com");`

Or if you have multiple parameters you can create a map of parameters and add this to the request.

    `Map<String, String> params = new HashMap<String, String>();`
    `params.put("email", "frankadams@renovations.com");`
    `params.put("name", "frank adams");`
    `RestClient.get("http://server/api/resource").parameters(params);`

To add headers
 
    `RestClient.get("Http://server.com/api/resource").header("Content-type","application/xml");`

You can also add a map of headers in the same way as adding a map of parameters.

To add the request body, pass the body as a string as well as the Content Type.

    `RestClient.post("http://server/api/resource").body(requestBody, "Application/XML");`

##Add Basic Authentication 

    `RestClient.get("http://server/api/resource").basicAuth("username", "password");`

 