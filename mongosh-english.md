# Useful MongoDB Shell Commands

This file contains a short list of useful commands for **MongoDB Shell (mongosh)**.

**MongoDB Shell (mongosh)** — the interactive terminal used to connect to MongoDB and run commands, inserts, updates, deletes, and queries.

---

## 1. Basic navigation commands

```javascript
show dbs
```

Shows the list of existing databases.

```javascript
use zeiba_pilates
```

Switches to the `zeiba_pilates` database. If the database does not exist yet, MongoDB prepares it, but it will only be physically created after inserting at least one document.

```javascript
db
```

Shows the currently selected database.

```javascript
show collections
```

Shows all collections inside the current database.

**Collection** — a group of MongoDB documents, similar to a table in a relational database, but more flexible.

---

## 2. Reading data

```javascript
db.clientes.find()
```

Shows all documents inside the `clientes` collection.

```javascript
db.clientes.find().pretty()
```

Shows all documents inside the `clientes` collection in a more readable format.

```javascript
db.clientes.findOne()
```

Shows only one document from the `clientes` collection.

```javascript
db.clientes.find({ nombre: "Ana Garcia" })
```

Searches for clients whose `nombre` field is equal to `"Ana Garcia"`.

```javascript
db.clientes.find(
  { nombre: "Ana Garcia" },
  { nombre: 1, email: 1, _id: 0 }
)
```

Searches for Ana Garcia and shows only the `nombre` and `email` fields. The `_id` field is hidden because `_id: 0` is used.

---

## 3. Inserting data

```javascript
db.clientes.insertOne({
  nombre: "Ana Garcia",
  telefono: "600111222",
  email: "ana@email.com"
})
```

Inserts one document into the `clientes` collection.

```javascript
db.clientes.insertMany([
  { nombre: "Ana Garcia", telefono: "600111222" },
  { nombre: "Marco Rossi", telefono: "600333444" }
])
```

Inserts multiple documents into the `clientes` collection at the same time.

---

## 4. Updating data

```javascript
db.clientes.updateOne(
  { nombre: "Ana Garcia" },
  { $set: { telefono: "699999999" } }
)
```

Updates one document. In this example, it changes Ana Garcia’s phone number.

**`$set`** — MongoDB operator used to set or update the value of a field.

```javascript
db.clientes.updateOne(
  { nombre: "Ana Garcia" },
  { $push: { historialAsistencia: { clase: "Pilates básico", asistio: true } } }
)
```

Adds a new item to the `historialAsistencia` array of Ana Garcia.

**`$push`** — MongoDB operator used to add a value inside an array.

---

## 5. Deleting data

```javascript
db.clientes.deleteOne({ nombre: "Ana Garcia" })
```

Deletes one document from the `clientes` collection.

```javascript
db.clientes.deleteMany({ activo: false })
```

Deletes all documents where the field `activo` is equal to `false`.

```javascript
db.clientes.deleteMany({})
```

Deletes all documents from the `clientes` collection. Use this command carefully.

---

## 6. Counting documents

```javascript
db.clientes.countDocuments()
```

Counts all documents inside the `clientes` collection.

```javascript
db.reservas.countDocuments({ asistio: true })
```

Counts all reservations where the client actually attended the class.

---

## 7. Sorting and limiting results

```javascript
db.clientes.find().sort({ nombre: 1 })
```

Shows all clients ordered by name in ascending order.

```javascript
db.clientes.find().sort({ nombre: -1 })
```

Shows all clients ordered by name in descending order.

```javascript
db.clientes.find().limit(5)
```

Shows only the first five documents returned by the query.

---

## 8. Useful aggregation commands

**Aggregation** — an advanced MongoDB query made of several steps used to filter, join, group, or transform data.

```javascript
db.reservas.aggregate([
  { $match: { asistio: true } }
])
```

Returns only reservations where the client attended the class.

**`$match`** — aggregation stage used to filter documents.

```javascript
db.reservas.aggregate([
  {
    $lookup: {
      from: "clientes",
      localField: "clienteId",
      foreignField: "_id",
      as: "datiCliente"
    }
  }
])
```

Joins the `reservas` collection with the `clientes` collection using `clienteId` and `_id`.

**`$lookup`** — aggregation stage used to join documents from another collection.

---

## 9. Useful commands for the Zeiba Pilates exercise

```javascript
use zeiba_pilates
```

Switches to the exercise database.

```javascript
show collections
```

Shows the collections created for the exercise.

```javascript
db.clientes.find()
```

Shows all clients.

```javascript
db.instructores.find()
```

Shows all instructors.

```javascript
db.clases.find()
```

Shows all classes.

```javascript
db.reservas.find()
```

Shows all reservations.

---

## 10. Cleaning data

```javascript
db.clientes.drop()
```

Deletes the entire `clientes` collection.

```javascript
db.dropDatabase()
```

Deletes the currently selected database. Use this command only if you really want to remove the full database.

---

## 11. Shell utility commands

```javascript
cls
```

Clears the screen in MongoDB Shell.

```javascript
exit
```

Exits MongoDB Shell.

---

## 12. Most important commands for this exercise

```javascript
use zeiba_pilates
show collections
db.clientes.find()
db.instructores.find()
db.clases.find()
db.reservas.find()
db.reservas.aggregate([...])
```

These are the commands you will use most often while testing the MongoDB exercise.
