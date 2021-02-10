# Welcome

This wiki will provide you with as much information needed to get started with **hive-db** as your database.

## Interactions

**Hive-db** provides you with 2 interaction adapters as of now, 
`mongo -> hive.mongo`, and
`sqlite -> hive.sqlite`
The sqlite, would better be said `better-sqlite3`
# Table of Content
> [Home & Sqlite](https://github.com/Rhydderchc/hive-db/wiki/Home&Sqlite)
> [More Sqlite](https://github.com/Rhydderchc/hive-db/wiki/MoreSqlite)
>[MongoDB]( [Home & Sqlite](https://github.com/Rhydderchc/hive-db/wiki/MongoDb))

# Lets Start 

## Sqlite Mode
 
### Functions
1. Initialize your key and value!
```js
db.init('name',['Lason']);

```
2. Get the value stored in the key!
```js
db.fetch('name')
```
3. Delete a key!
```js
db.del('name')
```
4. Input an element into an array value.
```js
db.input('name','Tensor')
```
5. Subtract a numeric value from a key storing a numeric value
```js
db.subtract('age',1)
// subtracting 21 from 1, where age(key) contains -> 21
```
6.  Subtract a numeric value from a key storing a numeric value
```js
db.add('age',1)
// Adding 1 to 21, where age(key) contains -> 21
```
7. Fetching all elements in an Array
```js
db.array('name')
// output => Tensor, Lason
```
8. Checks if a key stores a `value` or is `null`
```js
db.has('name')
// output => true
```
9. Outputs the datatype of the stored value in a key.
```js
db.datatype('age')
// output => int
```
