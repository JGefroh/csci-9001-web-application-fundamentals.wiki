# What is a Single Page Application (SPA)?

A traditional web application requires page loads and reloads to respond to user data.
A Single Page Application loads required data in the background (asynchronously through AJAX), allowing it to appear seamless and responsive. It can also provide real-time feedback to the user.

## What is AJAX?
AJAX is a way of performing HTTP calls without reloading the page. You send the call and receive the data, which you can then act on as you wish.

## How does navigation work in a traditional web application / website?
* You are on `www.google.com/index.html`
* Browser requests `www.google.com/maps/index.html`. 
* Browser changes the page.
* Browser renders page.  

## How does navigation work in a SPA?  
* You are on `www.google.com/index.html`
* Browser requests `www.google.com/index.html#maps` (note the #)  
* The browser does not attempt to change the page. 
    * By using `#`, you tell the browser to move to a different section on the same page, not to a different page.  
* SPA detects the URL change and noticed that `#maps` is being requested.   
* SPA matches the `#maps` location id to a list of views to display (`routes`).  
* SPA swaps out a specific section of the page that is marked to change and displays the new view.  

## Bootstrapping (Starting up/Initializing) a typical SPA (Framework Agnostic)
* Create an `.html` file that will hold your application.
* Add your application's `.js` script file to your `index.html`
* Mark a section of the page, typically a `<div>` element with a special identifier, to be the 'socket' where new views are displayed.
* Create a `route` that maps `#` route names to specific `.html` views and templates to load.

## Bootstrapping an AngularJS SPA
* Create an `.html file` that will hold the AngularJS application.
* Add the AngularJS scripts to your `index.html` file.
    * If it doesn't work, check to see if you have the dependencies added as scripts as well (like JQuery).
* Create your application's `.js` file and add it to the `index.html`.
    * It should define a main module and an empty controller.
* Add the `ng-app` directive with your app's name on the root element (eg. `<html ng-app="MyAppName">`).
* Add the `ng-controller` directive with your app's controller to the body element.

Congratulations! You now have AngularJS running.