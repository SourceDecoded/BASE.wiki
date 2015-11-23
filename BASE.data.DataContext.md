The DataContext helps developer with changes happening to models. Think of the DataContext as a transaction handler.
If you have the need to query for data and modify some of the data and the relationships among the model, then the DataContext is your answer. It handles relationships for you, so you don't have to think about updating foreign keys, or primary keys from a service. The DataContext wants you to think about data as it should be, just data, not so much about the storage structure for persisting the data. 

The DataContext uses many of the other technologies to handle complexity. It uses Queryables for querying your data store, Futures for asynchrony, and Observables for knowing whether or not properties have changed on a instance of a model. Here is a list of the other technologies needed to know about when using DataContext.

* [BASE.async.Future](https://github.com/SourceDecoded/BASE/wiki/BASE.async.Future)
* [BASE.query.Queryables](https://github.com/SourceDecoded/BASE/wiki/BASE.query.Qureyable) 