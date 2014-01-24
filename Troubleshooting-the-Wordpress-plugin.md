If you are experiencing problems with the plugin, try the following:


* Log into your Wordpress administrator page and go to "Plugins" -> "Installed Plugins" and try reactivating the plugin (first click "deactivate" - this will clear any lingering settings / old plugin data - then click "activate"). **Note: You will lose any custom widgets that you created using the inbuilt SBT widgets editor.**

* Ensure that your endpoint is configured correctly. Go to "Settings" -> "SBTK Settings".

* Open _wordpress_/wp-content/plugins/sbtk-wp/config.php - Go to the bottom of the file. Ensure that the last line: `require_once ('sbridge.php');` is commented or does not exist (or delete it just to be safe - alternatively edit sbridge.php so that the path pointing to the session file is r/w by Wordpress).

* If you are experiencing trouble with OAuth, clear your browser's cache. Then run http://your-wordpress-domain.com/wp-content/plugins/sbtk-wp/samples/delete-token-sample.php  (adjust URL as needed).