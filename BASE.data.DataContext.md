The DataContext helps developers handle changes to models. Think of the DataContext as a transaction handler. If you need to query for data and modify some of the data and the relationships among that model, then the DataContext is your answer. It handles relationships for you, so you don't have to think about updating foreign keys, or primary keys from a service. The DataContext wants you to think about data as it should be, just data, not so much about the storage structure for persisting the data. 

Rhett's suggested alternative:
The DataContext helps developers handle changes to models. Think of the DataContext as a transaction handler. It meets users' need to query and modify data/relationships. The DataContext handles relationships so users don't need to update foreign or primary keys from a service. The DataContext allows users to think about data as it should be, just data, not so much about the storage structure for persisting the data. 


The DataContext uses many of the other technologies to handle complexity. It uses Queryables for querying your Service, Futures for asynchrony while interacting with the Service, and Observables for knowing whether or not properties have changed on a instance of a model. 

Rhett's suggested alternative:
The DataContext uses several other technologies to handle complexity. It uses Queryables for querying the Service, Futures for asynchrony while interacting with the Service, and Observables for checking whether properties have changed on a instance of a model.



Here is a list of the other technologies that you need to understand when using the DataContext.

Rhett's suggested alternative:
Here is a list of the other technologies the DataConext uses:

* [BASE.async.Future](https://github.com/SourceDecoded/BASE/wiki/BASE.async.Future)
* [BASE.query.Queryable](https://github.com/SourceDecoded/BASE/wiki/BASE.query.Queryable)
* [BASE.data.Edm](https://github.com/SourceDecoded/BASE/wiki/BASE.data.Edm)

The DataContext is perfect to use behind a form. Forms usually consist of related data on one or more models. The changes that happen on the form should be handled with the DataContext on a save button click. Here is how it might look:

<pre>
//...
var edm = new Edm();
var service = new Service(edm);
//...

saveButton.addEventListener("click", function(){
    var firstName = firstNameInput.value;
    var lastName = lastNameInput.value;
    var id = idInput.value;

    var dataContext = new BASE.data.DataContext(service);

    dataContext.people.firstOrDefault(function(expBuilder){
        return expBuilder.property("id").isEqualTo(id);
    }).then(function(person){
        person.firstName = firstName;
        person.lastName = lastName;

        dataContext.saveChangesAsync().then(function(response){
            console.log("Saved Data!");
        });
    });

});

//...

</pre>

You'll notice that the life of the DataContext is with in the click function. A Service on the other hand is a long lived object that keeps no memory of the objects that are being queried for. It's simple the portal to the persistent data layer. The DataContext uses the service to maintain the data in a transaction.

Rhett's suggested alternative:
Notice the life of the DataContext is contained within the click function. A service, alternatively, is a long lived object that keeps no memory of the objects being queried for. The service is simply the portal to the persistent data layer. The DataContext uses the service to maintain the data in a transaction.

The DataConext requires a service and a service requires an [edm]
(https://github.com/SourceDecoded/BASE/wiki/BASE.data.Edm) (Entity Data Model) . The edm describes the model as it appears in storage, and how the data is associated. 

#DataSet

DataSets are added automatically from the definitions of the model in the edm. The edm relies on the "collectionName" property found on the model description. 

<pre>
//...
var edm = new BASE.data.Edm();

var personModel = {
    type: Person,
    collectionName: "people",
    properties: {
        id: {
            type: Integer,
            primaryKey: true,
            autoIncrement: true
        },
        firstName: {
            type: String
        },
        lastName: {
            type: String
        }
    } 
};

edm.addModel(personModel);

var service = new BASE.data.services.InMemoryService(edm);

//...

var dataContext = new BASE.data.DataContext(service);

console.log(dataContext.people); // ==&gt; DataSet

//...
</pre>

DataSets are queryables. This means users can start a query like so:

<pre>

//...
dataContext.people.where(function(expBuilder){
    return expBuilder.property("firstName").isEqualTo("John");
}).toArray();

</pre>

#DataSet Instance Methods

dataSet.add(entity)
===
Adds an entity to the dataContext. This is like INSERT.

<pre>

../

var person = new Person();
dataContext.people.add(person);

dataContext.saveChangesAsync().try();

../

</pre>

dataSet.remove(entity)
===
Removes an entity to the dataContext. This is like DELETE.

<pre>

../

dataContext.people.remove(person);

dataContext.saveChangesAsync().try();

../

</pre>

dataSet.attach(entity)
===
Attaches an entity to the dataContext without causing any change tracker changes. There may be an error thrown if the entity or any of the associated entities connected to this entity are already loaded into the dataContext. Use dataSet.load if you need to just load it.

Rhett's suggested alternative:
Attaches an entity to the dataContext without causing any change tracker changes. It may throw an error if the entity or any of the associated entities connected to this entity are already loaded into the dataContext. Use dataSet.load to just load it.

<pre>

../

var person = new Person();
person.id = 3;

dataContext.people.attach(person);

../

</pre>

dataSet.load(entity)
===
This is used to load dto's, unlike attach, it will clone the object passed and return the newly loaded entity. 

Rhett's suggested alternative:
Used to load data transfer objects (dto's). Unlike attach, it will clone the object passed and return the newly loaded entity.
<pre>

../

var person = new Person();
person.id = 3;

var loadedPerson = dataContext.people.load(person);

../

</pre>

dataSet.createInstance(entity)
===
Creates an instance of the dataSet Type and loads it into the DataContext.

<pre>

../

var person = dataContext.people.createInstance();
person.firstName = "John";
person.lastName = "Doe";

dataContext.saveChangesAsync().try();

../

</pre>

# DataContext instance methods

dataContext.addEntity
===
Adds entities to the dataContext. This method will place the entity into the added bucket, and upon saving will put the entity into the loaded bucket.

dataContext.addEntity(entity) ==&gt; undefined
<pre>
var person = new Person();

dataContext.addEntity(person:any);
</pre>

dataContext.loadEntity
===
This loads entities to the dataContext. This method will clone the entity that was supplied and return the entity that was loaded. This is useful if you need to load an entity, but don't know it is already loaded.

Rhett's suggested alternative:
Loads entities to the dataContext. It will clone the entity that was supplied and return the entity that was loaded. This is useful if you need to load an entity, but don't know if it is already loaded.

dataContext.loadEntity(Type: Function, entity:any) ==&gt; loadedEntity

<pre>
var dto = {
    id: 1,
    firstName: "John",
    lastName: "Doe"
};

var loadedEntity = dataContext.loadEntity(Person, dto);
</pre>

dataContext.attachEntity
===
This attaches entities to the dataContext. This method will not clone any entities but throw errors if any of the entities attached are already loaded into the DataContext instance.

Rhett's suggested alternative:
Attaches entities to the dataContext. It will not clone any entities, but it will throw errors if any of the entities attached are already loaded into the DataContext instance.

dataContext.attachEntity(entity:any) ==&gt; undefined

<pre>
var person = new Person();
person.id = 1;
person.firstName = "John";
person.lastName = "Doe";

dataContext.attachEntity(person);
</pre>

dataContext.removeEntity
===
This removes entities from the dataContext. This method will place the entity into the remove bucket, and upon saving will be put into the loaded bucket.

Rhett's suggested alternative:
Removes entities from the dataContext. It will place the entity into the remove bucket, and upon saving will put the entity into the loaded bucket.

dataContext.removeEntity(entity:any) ==&gt; undefined

<pre>
dataContext.people.firstOrDefault(function(expBuilder){
    return expBuilder.property("firstName").isEqualTo("John");
}).then(function(person){
    dataContext.removeEntity(person);
    dataContext.saveChangesAsync().try();
});
</pre>

dataContext.detachEntity
===
This will forget the entity was ever loaded into the data context.

dataContext.detachEntity(entity:any) ==&gt; undefined

<pre>
dataContext.people.firstOrDefault(function(expBuilder){
    return expBuilder.property("firstName").isEqualTo("John");
}).then(function(person){
    dataContext.detachEntity(person);
    // The entity is now not part of this data context.

    var dataContext2 = new BASE.data.DataContext(service);
    dataContext.attachEntity(person);
});
</pre>


dataContext.syncEntity
===
Allows you to update an entity with a newer version without causing change tracker changes. This would be useful in a web socket environment.

Rhett's suggested alternative:
Updates an entity with a newer version without causing change tracker changes. This is useful in a web socket environment.

dataContext.syncEntity(entity:any, dto: any) ==&gt; undefined

<pre>
dataContext.people.firstOrDefault(function(expBuilder){
    return expBuilder.property("firstName").isEqualTo("John");
}).then(function(person){
    var dto = {firstName:"Jane"};
    dataContext.syncEntity(person, dto);
    console.log(dataContext.getPendingEntities().updated.length);
});
</pre>

dataContext.saveEntity
===
Saves the entity and the entities that it depends on. This returns a future.

dataContext.saveEntity(entity:any) ==&gt; Future&lt;any&gt;

<pre>
var person = dataContext.people.createInstance();

person.firstName = "John";
person.lastName = "Doe";

dataContext.saveEntity(person).then(function(){
    console.log("Saved");
}).ifError(function(error){
    console.log("Error");
});
</pre>

dataContext.saveChangesAsync
===
Saves all changes in the change tracker buckets.

<pre>

var person = dataContext.people.createInstance();
person.firstName = "John";

dataContext.saveChangesAsync().try();

</pre>

dataContext.saveChangesSequentially
===
Saves all the entities sequentially. There are times when the order in which you save them matters. The data context remembers which order things where added, updated and deleted.

Rhett's suggested alternative:
Saves all the entities sequentially. There are times when the order in which you save them matters. The data context remembers which order things where added, updated and deleted.

<pre>

var person = dataContext.people.createInstance();
var address = dataContext.address.createInstance();

person.firstName = "John";
person.address = address;

dataContext.saveChangesSequentially().try();

</pre>

dataContext.asQueryableLocal
===
Allows you to query all the loaded entities of that type.

Rhett's suggested alternative:
Queries all the loaded entities of that type.

<pre>

dataContext.people.asQueryableLocal().toArray().then(function(people){
    people.forEach(function(person){
        // Do something special
    });
});

</pre>

dataContext.asQueryable
===
Allows you to query all the entities in the persistent database.

Rhett's suggested alternative:
Queries all the entities in the persistent database.

<pre>
dataContext.people.asQueryable().toArray().then(function(people){
    people.forEach(function(person){
        // Do something special
    });
});
</pre>

dataContext.getQueryProvider
===
Gets the query provider for the specified Type.

<pre>
var provider = dataContext.getQueryProvider(Person)
var queryable = new BASE.query.Queryable();

queryable.provider = provider;

queryable.where(function(expBuilder){
    return expBuilder.property("firstName").isEqualTo("Jared");
}).toArray().then(function(people){
    //Do something.
});
</pre>

dataContext.getOrm
===
Returns the orm used to maintain relationships.

<pre>
var orm = dataContext.getOrm();
</pre>

dataContext.getService
===
Returns the service used by the data context.

<pre>
var service = dataContext.getService();
</pre>

dataContext.getLoadedEntities
===
Return a BASE.collections.MultiKeyMap<Type, Hashmap> of loaded entities.

<pre>

var loadedEntities = dataContext.getLoadedEntities();

var hashmapPeople = loadedEntities.get(Person);
var loadedPeople = hashmap.getValues();

</pre>

dataContext.getPendingEntities
===
Gives you the meta data concerning which entities needed to be added, updated and removed.

Rhett's suggested alternative:
Provides (or returns?) the meta data concerning which entities needed to be added, updated and removed.

<pre>
var buckets = dataContext.getPendingEntities();

var addedEntitiesMetaData = buckets.added;

var metaData = addedEntitiesMetaData [0];
var entity = metaData.entity;
var timeChanged = metaData.timestamp;
</pre>

dataContext.dispose
===
This terminates the data context and allows you to hold on to entities that were part of the data context and hand them off to other data context instances.

Rhett's suggested alternative:
Terminates the data context, but holds on to entities that were part of the data context and hands them off to other data context instances. **note: I removed allows, but we can add it back in if that was instructive. I did similar things in some of the others.

<pre>

var dataContext1 = new BASE.data.DataContext(service);
var person = dataContext1.people.createInstance();

dataContext1.dispose();

dataContext2.people.add(person);
dataContext2.saveChangesAsync().try();

</pre>

dataContext.purgeChangeTracker
===
This restores all entities to their initial state. Updated, and Removed go to loaded, and Added go to detached. This doesn't however change the entities back to their initial property values. 

Rhett's suggested alternative:
Restores all entities to their initial state. Updated and Removed go to loaded; Added go to detached. This doesn't change the entities back to their initial property values. 

<pre>

var person = dataContext.people.createInstance();
var address = dataContext.people.createinstance();

var pendingEntities = dataContext.getPendingEntities().added;

console.log(pendingEntities.length); // 2

dataContext.purgeChangeTracker();

pendingEntities = dataContext.getPendingEntities().added;

console.log(pendingEntities.length); // 0

</pre>