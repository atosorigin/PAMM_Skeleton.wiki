The PAMM Skeleton has a distinct separation between 'front-end' and 'back-end'.

## Back-end: Play Service
All the 'back-end' code for the Play Service sits within the 'app' folder, as a normal Play application would. There should be nothing here which is surprising or out of the ordinary.

## Front-end: AngularJS/Bootstrap Web App
The front-end view is launched from within the Play 'app'

### app > views > index.scala.html
This is the HTML page which gets loaded initially. This loads all the javascript files, including all the WebJar libraries (defined in build.sbt) and all of our custom AngularJS services/controllers. This will need updating when you add new controllers etc.

No other code should go in this HTML page unless absolutely necessary. 

No other pages should be created in this views folder either. This is purely for bootstrapping the application.

### public
This folder contains all the standard web content you'd normally expect in a web application. This is the folder to update for all front-end changes