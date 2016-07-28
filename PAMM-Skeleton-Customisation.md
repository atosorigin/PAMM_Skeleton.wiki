Once you've taken a copy of the relevant PAMM Skeleton release, you'll probably want to customise it so that your application isn't called "PAMM Skeleton" :) The below steps assume you've already got a working version of the PAMM Skeleton.

## built.sbt
* Change the "name" at the top of the build script

`name := """PAMM Skeleton"""`

## public > script > app.js
* In the angular 'app' definition (and dependency definition) at the top of the file, replace all instances of "pammSkeleton"

`var app = angular.module('pammSkeleton', [
        'pammSkeleton.controllers',
        'pammSkeleton.services', 
...`

* At the bottom of the file, where the angular controller and services modules are created, replace "pammSkeleton"

`angular.module('pammSkeleton.services', []);
angular.module('pammSkeleton.controllers', []);`

## app > views > index.html.scala
* Update the HTML title

`<title>PAMM Skeleton</title>`

* Update the reference to the angular app, replacing "pammSkeleton"

`<body ng-app="pammSkeleton">`

* Update the navigation bar title _(v0.1 only)_

`<a class="navbar-brand" href="#">PAMM Skeleton</a>`

## public > script > services > helloWorldService.js
* Update the reference to the angular 'app', replacing "pammSkeleton"

`var module = angular.module('pammSkeleton.services');`

## public > script > controllers > ALL CONTROLLERS
* Update the reference to the angular 'app', replacing "pammSkeleton"

`var module = angular.module('pammSkeleton.controllers');`

## public > script > partials > navbar.html
_(v0.2 only)_
* Update the title used in the navigation bar

`<a class="navbar-brand" ui-sref="app.home">PAMM Skeleton</a>`

## public > script > partials > titlebar.html
_(v0.2 only)_
* Update the title used in the titlebar bar

`<a class="navbar-brand" ui-sref="app.home">PAMM Skeleton</a>`

## Mongo
The default mongoDB database is called "pamm_skeleton" - you'll want to change this also in the Controller and Service classes of the app.

## README.MD
Delete the contents of the README and replace with your own project README