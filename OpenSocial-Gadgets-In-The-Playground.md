# About
The IBM Social Business Toolkit Playground now contains a page for experimenting with OpenSocial gadgets.  OpenSocial gadgets can be used to integrate apps into IBM Notes Social Edition 9.x, IBM iNotes Social Edition 9.x, and IBM Connections 4.x.  One of the more common use cases is for embedded experiences in emails and activity entries.  Regardless of your use case for building an OpenSocial gadget the OpenSocial gadget section of the Playground can be used as a place to learn and experiment with OpenSocial gadgets.  It also gives you a place to start building and testing your own gadgets before trying them out in IBM's Social Business Platform.

# Importing OpenSocial Gadgets
If you have a fresh version of the IBM Social Business Toolkit Playground and there are no gadgets in the OpenSocial section, you can import sample gadgets into the Playground.  There are two locations to import gadgets from.

1. The OpenSocial Explorer project.
2. The SDK sample app.

To import the gadgets follow the below steps.

1. Log into the Playground with an ID that has manager access.
2. On the left hand side click the Import OpenSocial Gadgets link.
3. Click the New Import Source... button at the top of the page.
4. In the Source Name field of the Import Source dialog type OpenSocial Explorer.
5. In the Source Type drop down select GitHub Repository.
6. In the Location field enter https://api.github.com/repos/OpenSocial/explorer/contents/gadget-specs/src/main/specs.
7. In the User field enter your GitHub user name.
8. In the password field enter your GitHub password.
9. Click Save to save the import source.
10. Click the New Import Source... button again.
11. In the Source Name field of the Import Source dialog type SBT SDK.
12. In the Source Type drop down select GitHub Repository.
13. In the Location field enter https://api.github.com/repos/OpenNTF/SocialSDK/contents/samples/j2ee/snippets/com.ibm.sbt.sample.web/src/main/webapp/samples/gadgets.
14. In the User field enter your GitHub user name.
15. In the password field enter your GitHub password.
16. Click Save to save the import source.

You should not have both gadget import sources in the view.  For each source click the Import from Source link to begin the import process.  While the import is in progress you will see a status message at the top of the page telling you which gadgets are being imported and then a success message once the import completes.  Now if you go back to the OpenSocial gadgets section of the Playground you should see several gadgets in the tree on the left hand side.