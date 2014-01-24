If you are experiencing problems with the Moodle block, try the following:

* Ensure that your endpoint is configured correctly. Go to "Site Administration" -> "Plugins" -> "Blocks" -> "IBM Social Business Toolkit". Click "Save".

* Ensure that the session bridge is configured correctly: Open moodle/blocks/ibmsbtk/core/sbridge.php

* If you are experiencing trouble with OAuth, clear your browser's cache. Then run http://your-moodle-domain.com/moodle/blocks/ibmsbtk/core/samples/delete-token-sample.php  (adjust URL as needed. For example if Moodle is installed under http://localhost/moodle/ then you can execute the "Delete Token Sample" by following http://localhost/moodle/blocks/ibmsbtk/core/samples/delete-token-sample.php).