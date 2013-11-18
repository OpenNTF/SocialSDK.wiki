# Collecting logs
First step to diagnose issues with the SDK is to enable full logging on the server side.
This applies both to the Java SDK, which originates requests within the server, and the JavaScript SDK, that forward all requests to the proxy within the server.

These are the properties to be set on the server environment to enable logs:

>org.apache.commons.logging.Log=org.apache.commons.logging.impl.SimpleLog
>org.apache.commons.logging.simplelog.showdatetime=true
>org.apache.commons.logging.simplelog.log.httpclient.wire=debug
>org.apache.commons.logging.simplelog.log.org.apache.commons.httpclient=debug
>org.apache.commons.logging.simplelog.defaultlog=debug

## configure Tomcat
If launched from the script files, add the property to the environment variable CATALINA_OPTS as system property ( -Dname=value)
If launched as window service, add them to the java tab of the configuration application.
## configure WebSphere
Follow the steps here: http://tomcat.apache.org/tomcat-5.5-doc/config/context.html#Environment_Entries

# Fixing basic auth problems
1. check that the requests log on the server include the authorization header
2. check the authorization header content (it's base64 encoded) and ensure the credential are as put by the user
3. check that the login page is generated correctly: parameter endpoint must match the service endpoint as configured in the managed beans




# Fixing SSO auth

