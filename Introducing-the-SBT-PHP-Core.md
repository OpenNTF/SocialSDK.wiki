This page serves as a guide to developers who want to gain a general overview over the PHP core. **Note that the PHP Core is currently experimental and may change in future.**

# Introduction
In order to allow the same level of extensibility that we have in the Java API, the project uses OO PHP. The project structure follows the standard PHP MVC pattern, and therefore consists of 5 core components:

* **index.php** – The front controller. This is the only file that should be exposed to the user. Access to all other files should be restricted.

* **src/controllers** – Contains application controllers, such as Proxy.php and the various controllers for generating plugin code.

* **src/views** – Contains HTML and JavaScript (i.e. views, also known as templates)

* **src/models** – Contains data models. For example, SBTKSettings.php

* **system/** - Contains the core system components, such as the Guzzle and OAuth libraries and default configuration.

* **autoload.php** – Automatically determines the project's root directory (by searching for the root ID file ibm-sbt-sdk-root-id.php) and is responsible for loading required classes / dependencies.

* **sbridge.php** - Session bridge configuration to share session objects with third parties apps as required

The core also contains samples/ which contains sample snippets. Its structure corresponds to that of com.ibm.sbt.sample-web.

The essential concept behind MVC is to allow programmers to separate data from application logic and visual presentation. That is, the MVC pattern is based on the separation of objects into one of three categories — models for maintaining data, views for displaying all or a portion of the data, and controllers for handling events that affect the model or view(s). 

Because of this separation, multiple views and controllers can interface with the same model. Even new types of views and controllers that never existed before can interface with a model without forcing a change in the model design.

At the core of the MVC pattern lies the model, which essentially is a programmatic representation of the data that drives the application and actions that the user can apply to this data. Above the model lies what is called a “view”. Views are the application’s front end. That is,they receive data or events from the controller, consequently displaying HTML code which is sent to the client and rendered by their browser. 

For example the sbtk-wp.php calls the SBTKPlugin controller. This controller extends the BasePluginController (which in turn is based on the BaseController) 
SBTKPlugin controller handles the plugin creation - it creates the header and communityGrid (we can add other methods for bookmarksGrid etc). Such a grid is created as follows:
1. load settings 
2. generate config data 
3. load view 

The view handles the HTML generation. The config data is passed to the view (views should never have access to anything but the config data and html/js) .

As can be inferred from the above diagram, events typically cause a controller to access or change a model, or view, or both. Whenever a controller changes a model’s data or properties, all dependent views are automatically updated. Similarly, whenever a controller changes a view, for example, by revealing areas that were previously hidden, the view gets data from the underlying model to refresh itself.

# Authentication
The project currently handles basic authentication (using Guzzle) and OAuth 1.0 using a modified version of the OAuth PHP library available via http://code.google.com/p/oauth-php/ (released under the MIT licence). Both libraries in turn rely on cURL. 

**Note:** SmartCloud only supports PLAINTEXT for OAuth 1.0 – consequently the protocol will fail if other signanure methods, such as HMAC-SHA1 are used. Further more, SmartCloud does not support the x-oauth-body-signature field. 

To support callback within an object oriented setting, a frontpage controller was developed, allowing users to specify the method (and class in which this method resides) that is to be called:

	http://www.example.com/index.php?plugin=guzzle&class=OAuth1Endpoint&method=callback