This page serves as a guide to developers who want to install the SBTK Moodle block. **Note that this is an experimental block.**

Step 1: Clone the SocialSDK repository.

Step 2: Under the Moodle block directory (_moodle_/blocks/) create a folder called _ibmsbtk_.

Step 3: Copy the contents of SocialSDK/php/moodle-block/src into _moodle_/blocks/ibmsbtk.

Step 4: Open  _moodle_/blocks/ibmsbtk/core/sbridge.php and configure your session save path in accordance with your Moodle installation.

Step 5: Log into Moodle (or if already logged in, refresh your current page). You will be prompted by the Moodle upgrade wizard to register / install the new block. Click Accept / Install (button label may differ between versions). The block will now appear as "IBM Social Business Toolkit" under your "Add a block" tab (to make this tab visible turn editing on - see Moodle documentation for detailed instructions). Once you added a new block, you can configure it. 

Step 6: Go to "Site Administration" -> "Plugins" -> "Blocks" -> "IBM Social Business Toolkit". Ensure that your endpoint is configured correctly. Click "Save".