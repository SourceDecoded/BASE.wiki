Futures handle asynchrony beautifully. Promises have become part of the Ecmascript spec, but Futures offer a little more. 

Here is how you create a future.

<pre>

var future = new Future(function(setValue, setError){
    setTimeout(function(){
        setValue("Boo");
    }, 1000);
});

// Wait one second and print the returned value.
future.then(function(value){
    console.log(value);
});

</pre>


Usually you are handed a future and this is how you can handle the asynchrony.

<pre>
//...
 
getMarkets().then(function(marketsArray){
    console.log(marketsArray);
}).ifError(function(networkError){
   throw new Error(networkError);
}).ifCanceled(function(){
   // Do something if the ajax call was aborted.
});    

//...
</pre>

The above example is simple but shows some of the options in handling asynchrony. Below we will show a bit more. Chaining, and Error recovery is important and Futures handle that too.

<pre>
//...

var marketsFuture = getMarkets();

marketsFuture.catch(function(networkError){
   
   // If you return a successful future here it will
   // recover from the error and hand the future to the 
   // next chain.
   return Future.fromResult([]);

}).chain(function(marketsArray){
   // Now we know that we will always have a result, 
   // regardless if the network went done or not.
}).try(); 

//...
</pre>

<pre>
//...

var marketsFuture = getMarkets();

marketsFuture.catch(function(networkError){
   
   // If you return a successful future here it will
   // recover from the error and hand the future to the 
   // next chain.
   
   // Otherwise you can modify the Error, and make a custom message.
   if (network.statusCode === 500){
       return Future.fromResult([]);
   } else {
       return Future.fromError(new Error("Custom Error Message."));
   }  

}).chain(function(marketsArray){

   // This method returns another future.
   return doAnotherQueryAccrossTheNetwork(marketsArray);

}).chain(function(results){
   // Do something substantial with the results.
}).try(); 

//...
</pre>

If you return a Future on a chain callback then it will send the value of that future to the next interest callback.

If you return a value on a chain callback then it will wrap your value into a Future, and send it to the next interested callback.

Here is an example.

<pre>

     future.chain(function(){
         return 4;
     }).chain(function(number){
         console.log(number); // --> 4
     }).try();

     // Or

     future.chain(function(){
         return Future.fromResult(4);
     }).chain(function(number){
         console.log(number); // --> 4
     }).try();
</pre>

Also the "chain" method doesn't execute the future. Only "then", and "try" methods actually get the future started.