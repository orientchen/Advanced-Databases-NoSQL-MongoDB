# Learn MongoDB with Code Examples

**Course:** CSCI 480 / CIS 680 Advanced Databases

## Objective

Learn basic MongoDB operations through runnable examples before completing the hands-on lab. MongoDB stores BSON documents; mongosh uses JavaScript syntax for commands and document literals.

Use the existing Codespaces environment and campus_store dataset. Read each example, predict its result, execute it, and compare the output with the explanation. These examples are separate from the graded lab.

## 1. Start MongoDB and inspect the database

Run these commands in the Linux terminal (not in mongosh).

```bash
bash scripts/reset-data.sh
docker compose exec mongo mongosh campus_store
```

**Explanation:** The reset command deletes and restores the practice database. Run it before starting, not while preserving your lab work.

## 2. Databases, collections, and documents

Run the remaining examples at the mongosh prompt.

```javascript
show dbs
use campus_store
show collections
db.customers.findOne({_id: 102});
db.orders.findOne({_id: 5002});
```

**Explanation:** A collection contains documents. Each document has a unique _id within its collection. Notice the nested address object and interests array.

## 3. Basic queries

An empty filter matches all documents; a field-value pair tests equality.

```javascript
db.customers.find({});
db.customers.find({city: "Racine"});
db.customers.findOne({city: "Milwaukee"});
```

**Explanation:** The Racine query returns Ben Rivera and Elena Moore. find() returns a cursor; findOne() returns one matching document or null.

## 4. Comparison operators

Use comparison operators inside a field filter.

```javascript
db.orders.find({total: {$gte: 65}});
db.orders.find({total: {$lt: 30}});
db.orders.find({total: {$in: [24, 36]}});
```

**Explanation:** The first query matches orders 5001 and 5003; the second matches 5004. $in tests membership in a list of possible values. $gt means strictly greater than; $lte means less than or equal to.

## 5. Logical operators

Multiple fields in a filter imply AND. Use $or for alternatives.

```javascript
db.orders.find({status: "shipped", total: {$gte: 60}});
db.customers.find({$and: [{city: "Racine"}, {interests: "sports"}]});
db.customers.find({$or: [{city: "Racine"}, {city: "Milwaukee"}]});
```

**Explanation:** The explicit AND matches Ben Rivera. The OR matches Ben, Drew, and Elena.

## 6. Projection

The second argument to find() specifies which fields to return.

```javascript
db.customers.find({city: "Racine"}, {_id: 0, name: 1, email: 1});
```

**Explanation:** 1 includes a field; 0 excludes a field. _id is included by default unless explicitly excluded. Except for _id, do not mix inclusion and exclusion in the same projection.

## 7. Nested documents

Use quoted dotted field paths to query fields inside nested objects.

```javascript
db.customers.find({"address.zip": "53403"});
db.customers.find({"address.state": "WI"}, {_id: 0, address: 1});
```

**Explanation:** The first query matches Ben Rivera. ZIP codes in this dataset are strings, not numbers.

## 8. Arrays and embedded documents

An equality filter on an array can match an individual element. Dot notation can also traverse arrays of documents.

```javascript
db.customers.find({interests: "sports"});
db.orders.find({"items.name": "Database Book"});
db.orders.find({items: {$elemMatch: {qty: {$gte: 2}, price: {$lt: 15}}}});
```

**Explanation:** The first query matches Ben and Drew; the second matches orders 5001 and 5003. $elemMatch requires both conditions to hold for the same array element; it matches orders 5001 and 5005.

## 9. Sorting and limiting

Use 1 for ascending and -1 for descending order.

```javascript
db.orders.find({}, {_id: 1, total: 1}).sort({total: 1, _id: 1}).limit(2);
```

**Explanation:** Returns orders 5004 (24) and 5002 (36). The secondary sort on _id makes ties deterministic.

## 10. Inserting documents

Use a separate practice collection so the original customers and orders remain unchanged. Run sections 10–12 in order.

```javascript
db.example_customers.deleteMany({_id: {$in: [9001, 9002, 9003]}});
db.example_customers.insertOne({_id: 9001, name: "Taylor", city: "Madison", points: 10, interests: ["music"]});
db.example_customers.insertMany([
    {_id: 9002, name: "Jordan", city: "Madison", points: 5},
    {_id: 9003, name: "Morgan", city: "Green Bay", points: 8}
]);
db.example_customers.find({});
```

**Explanation:** The first command removes only the tutorial IDs so the example can be repeated. The three inserted documents have distinct _id values.

## 11. Updating documents

$set changes or creates a field; $inc increments a number; $addToSet adds an array element only if absent.

```javascript
db.example_customers.updateOne({_id: 9001}, {$set: {city: "Green Bay"}});
db.example_customers.updateOne({_id: 9001}, {$inc: {points: 5}});
db.example_customers.updateOne({_id: 9001}, {$addToSet: {interests: "travel"}});
db.example_customers.findOne({_id: 9001});
```

**Explanation:** Taylor now has city Green Bay, 15 points, and interests music and travel. Other fields remain unchanged.

## 12. Deleting documents

deleteOne() removes one matching document; deleteMany() removes all matching documents.

```javascript
db.example_customers.deleteOne({_id: 9002});
db.example_customers.deleteMany({_id: {$in: [9001, 9003]}});
db.example_customers.find({_id: {$in: [9001, 9002, 9003]}});
```

**Explanation:** No tutorial documents remain. Always check your filter before deleting; an empty filter in deleteMany() deletes every document in that collection.

## 13. Embedding and referencing

Inspect an order with embedded items and a reference to a customer.

```javascript
db.orders.findOne({_id: 5002});
db.customers.findOne({_id: 102});
db.orders.aggregate([
    {$match: {_id: 5002}},
    {$lookup: {from: "customers", localField: "customerId", foreignField: "_id", as: "customer"}}
]);
```

**Explanation:** The items array contains embedded line-item documents. customerId refers to a separate customer document; MongoDB does not automatically enforce this as a foreign key. $lookup adds an array containing the matching customer (Ben Rivera).

## 14. Aggregation pipeline

A pipeline processes documents through successive stages. Count shipped orders per customer, rather than calculating totals by status as in the lab.

```javascript
db.orders.aggregate([
    {$match: {status: "shipped"}},
    {$group: {_id: "$customerId", orderCount: {$sum: 1}}},
    {$sort: {orderCount: -1, _id: 1}}
]);
```

**Explanation:** $match filters, $group groups by customerId and counts documents, and $sort orders the results. Customers 101, 103, and 104 each have one shipped order.

## Next step

Complete the [MongoDB hands-on practice](../exercises/lab.md). Type `exit` to leave mongosh when finished.
