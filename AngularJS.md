## What is AngularJS?
AngularJS is a Javascript client-side single-page application framework.

Client-side means that AngularJS lives and operates on the user's browser.  
Single-page application means that it does not reload the page to provide interactivity.  
Framework means that it is opinionated and rather large because it encompasses many aspects of client-side development.  


## How is AngularJS different from JQuery?
JQuery is a library that helps abstract away browser differences and provides common functionality to manipulate the DOM (Document Object Model - the HTML page represented as nodes). There are multiple plugins available that give it more functionality.  

AngularJS is a framework that helps create single-page applications. It provides tools for DOM manipulation tools, server communication, page-routing, input handling, validation, styling, and more. It uses a small subset of JQuery.

They are different tools and work differently.

## AngularJS Basics

### Moustache/Handlebars
In your HTML file, you can have pairs of braces with Javascript expressions in them:
```  
<p class="math-answer">{{ 5 + 5 }} </p>  
<p class="math-answer">{{ getSum(5, 5) }} </p>  
<p class="math-answer">{{ problem.answer }} </p>  
```  
AngularJS will execute these expressions and display the result.

### 2-Way Binding
When data changes, you do not have to be concerned with keeping the data between the view and the model synchronized. AngularJS provides 2-way data binding, which will update the view (what the user sees) when the model changes, and will update the model when the user changes the data.

### $scope
You use the $scope in a controller to communicate with view variables. IT is basically a shared object instantiated by AngularJS that both the view and the controller point to. Some directives create their own scope objects - this may cause confusion with 2 way binding.

### Dependency Injection
AngularJS is like Java EE, in that you don't have to instantiate any of your controllers or services. You define a list of things you need, and AngularJS will handle their lifecycle.


### Directives
AngularJS provides HTML helpers known as `directives`. Directives are encapsulated pieces of functionality that have various effects. There are provided ones, or you can make your own.
Some common ones are:  
* ng-model  
  * Usually added to an `<input>` of some kind, this tells Angular to take user input and synchronize data.
* ng-click
  * Executes the expression when an element is clicked on.
* ng-repeat  
  * Tells Angular to repeat a section of the HTML for as many times as needed - like a for loop for HTML
* ng-bind  
  * Tells Angular to display the value of the variable or expression.
* ng-class  
  * Tells Angular to apply a specific CSS class to an element depending on boolean values.

### Controllers
Controllers hold presentation logic for your views. They are attached to specific views. Things like determining whether to show a popup or not would go here.

### Services
Services hold business logic of your application. They are singletons. They also handle all communication with the server, typically using the $http service.

