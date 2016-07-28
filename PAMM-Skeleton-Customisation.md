Once you've taken a copy of the relevant PAMM Skeleton release, you'll probably want to customise it so that your application isn't called "PAMM Skeleton" :) The below steps assume you've already got a working version of the PAMM Skeleton.

## built.sbt
* Change the "name" at the top of the build script

## public > script > app.js
* In the angular module 'app' definition at the top of the file, replace all instances of "pammSkeleton"
* At the bottom of the file, where the angular controller and services modules are created, replace "pammSkeleton"

## README.MD
Delete the contents of the README and replace with your own project README

