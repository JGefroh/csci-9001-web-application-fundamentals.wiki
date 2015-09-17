[AngularJS Promises Explained as a Cartoon](http://andyshora.com/promises-angularjs-explained-as-cartoon.html)  
[Using and Chaining Promises in AngularJS](https://www.airpair.com/angularjs/posts/angularjs-promises)

Promises are basically an object that has a callback method that is executed when that promise is resolved.

They are used to perform an action after an asynchronous method returns a result.
The premise is, instead of working with the returned data directly (which means you have to keep track of when it returns, when it fails, etc.), you work with a promise object that automatically does things when the data returns.

# Definitions  
* `promise` - an object with several methods that is returned by anything that has to run asynchronously (that isn't able to give the requested return value immediately). The callback functions passed to the promise via `then`, `catch`, or `finally` are executed automatically when the promise resolves.
* `callback` - a method that is executed after something has happened. In this context, it is a method that is executed after a promise resolves. It can have parameters.
* `resolves` - it means that whatever has made the promise has finished its work and has a return value (or error) to provide
* `then(callback)` - a method available on a promise. Used to declare a callback function that is executed when the promise resolves with a success.
* `finally(callback)` - a method available on a promise. Used to declare a callback function that is always executed regardless of how the promise resolved (with a success or error).
* `catch(callback)` - a method available on a promise. Used to declare a callback function that is executed when the promise resolves with an error.


# Things to remember:  
A callback can have parameters.  
The return value of a callback is sent to the next callback in the chain.  

# Synchronous Methods
Say you have a getPotato() method that returns a potato.
```
PotatoService.getPotato = function() {
   return potato; //This returns the object directly.
}
```

If you attempt to use potato directly, it will only work if potato is not null.
```
$scope.potato = PotatoService.getPotato();
$scope.potato.mash(); //If potato is null, it will crash.
```

Your code will then look like this to prevent it from crashing:
```
$scope.potato = PotatoService.getPotato();
if ($scope.potato != null) {
   $scope.potato.mash();
}
```

### Asynchronous Method   
Let's say that you get your potato from an asynchronous call.
```
PotatoService.getPotatoFromInternet = function() {
   var potato = null;
   var promise = $http.get("takes5seconds.com/getmypotato").then(function(response) {
      potato = response.data;
   }
   //Below executes immediately after $http.get()
   return potato; //Potato is null here because the $http call has not returned yet.
}
```

As you can see, we have a problem. Because it is executed asynchronously, potato is null. Luckily, there's a promise we can use that is returned by the `$http.get()` method. We're actually already using it by calling `.then(callback)` on it. Promises can be chained, which means that you can do... `promise.then().then().then()` because `then()` returns the promise.   

Instead, we change it to below:
```
PotatoService.getPotatoFromInternet = function() {
   var potato = null;
   var promise = $http.get("takes5seconds.com/getmypotato").then(function(response) {
      potato = response.data;
      return potato; //notice we return the potato
   }
   //Below executes immediately after $http.get()
   return promise; //Notice we return the promise!
}
```

That means that out `PotatoService.getPotatoFromInternet()` method now returns a `promise` instead of a potato object directly. This means our calling code will now look like below:

```
PotatoService.getPotatoFromInternet().then(function(potato) { 
   //potato is the value of whatever was returned from the last callback (last `then()` method).
   $scope.potato = potato;
   if ($scope.potato != null) {
      $scope.potato.mash();
   }

});
console.info($scope.potato) //$scope.potato is still null here!
```
Notice a few things:  
* We add a callback via `then()` to the promise returned by `getPotatoFromInternet()`.  
* We are assigning `$scope.potato = potato` INSIDE the callback function.  
* `$scope.potato` is still null even after immediately executing `getPotatoFromInternet()` because it hasn't returned yet.  
* We moved our`if null` check to inside the callback because `getPotatoFromInternet()` always returns a promise. However, `potato` can still be null inside the callback.   


What does this mean? We now load data from our application asynchronously (which is required if we make a web request) without stalling the application or breaking the code.