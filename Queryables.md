Queryables create a common way to describe a query acrossed multiple data stores. This allows you to switch databases without touching your application queries. Its extremely powerful.

<pre>
BASE.require([
    "BASE.query.Queryable",
    "BASE.query.ArrayProvider"
], function(){
    var Queryable = BASE.query.Queryable;
    var ArrayProvider = BASE.query.ArrayProvider

    var queryable = new Queryable();
 
    // The queryable gives you another instance of
    // queryable everytime you modify the queryable. 
    // So make sure you assign it to the variable you want.

    // We'll just reassign it to queryable.
    queryable = queryable.where(function(expressionBuilder){

        return expressionBuilder.property("name").isEqualTo("John");

    });

    var array = [{name: "John"}, {name: "Jane"}];
    var arrayProvider = new ArrayProvider(array);

    queryable.provider = arrayProvider;

    queryable.toArray().then(function(array){
        console.log(array.length); // --> 1
    });
});

</pre>

This example is silly because most of the time its not a local array you are trying to query. But just know that you can switch that provider at anytime and not change any of the existing code.

Queryables are not tightly coupled to their providers. So you can assign new providers on the fly and the queryable will try to get the values from the new provider.

Property Operators
---

Here is a full list of the property comparative operators.

For strings, numbers, booleans, dates, null.
* isEqualTo(value)
* isNotEqualTo(value)

For strings.
* startsWith(value)
* endsWith(value)
* contains(value)

For numbers, dates.
* isGreaterThan(number)
* isGreaterThanOrEqualTo(number)
* isLessThan(number)
* isLessThanOrEqualTo(number)


For comparing to multiple values.
* isIn([1,2,3]) The property is one of these values
* isNotIn([1,2,3])


Using And and Or
---

<pre>
     //...

    queryable.where(function(expressionBuilder){
        
        // You use expressionBuilder.or as well.
        return expressionBuilder.and(
            expressionBuilder.property("age").isGreaterThan(20),
            expressionBuilder.property("name").isEqualTo("John")
        ); 

    });

    //...
</pre>

Nested.

<pre>
     //...

    queryable.where(function(expressionBuilder){
        
        // You use expressionBuilder.or as well.
        return expressionBuilder.or(
            expressionBuilder.and(
                expressionBuilder.property("age").isGreaterThan(20),
                expressionBuilder.property("name").isEqualTo("John"),
            ),
            expressionBuilder.and(
                expressionBuilder.property("age").isLessThan(20),
                expressionBuilder.property("name").isEqualTo("Jane"),
            ),
        ); 

    });

    //...
</pre>