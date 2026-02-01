# MongoDB-Basic-Practice-Task

1. Database & Collection Setup:
 
 o Create a new database 
   =>use studentDB
   
 o Create a collection  
   =>db.createCollection("students")


 
 2.Insert Operations:

o Insert one document into the students collection.
 =>  =>db.students.insertOne({name:"renganathan",age:20,coures:"fullstack"})
 
 o Insert multiple documents
 =>db.students.insertMany([{name:"renganathan",age:20,coures:"fullstack"},{name:"hari",age:17,course:"UI/UX"},{name:"manoj",age:22,course:"AIagent"}])



 3. Read Operations:

o Fetch all documents from the collection.
=>db.students.find()

o Use filters to fetch specific data (e.g., students enrolled in “MERN Stack”).

=>db.students.find({course:"fullstack"})



4. Update Operations:

o Update a single document (e.g., change the age of a student).
=>db.students.updateOne({name:"renganathan"},{$set:{age:25}})

o Update multiple documents at once.
=>db.students.updateMany({age:20},{$set:{course:"MERN Stack"}})



5. Delete Operations:

o Delete one document based on a condition.
=>db.students.deleteOne({name:"hari"})

o Delete all documents in the collection (for practice purpose only).
=>db.students.deleteMany({})



6. Query Operators:

o Practice using $gt, $lt, $in, $and, $or, $exists in different queries.
=>$gt(greater than)
db.students.find({ age: { $gt: 21 } })

=>$lt(less than)
db.students.find({ age: { $lt: 21 } })

=>$in
db.students.find({ course: { $in: ["Java", "Python"] } })

=>$and
db.students.find({$and: [{ course: "MERN Stack" }, { status: "completed" }]})

=>$or
db.students.find({$or: [{ age: 20 }, { age: 23 }]})

=>exists
db.students.find({ status: { $exists: true } })



7. Use Case:

o Create a small use case like a Library System or E-Commerce product listing and apply insert, update, and search operations.

=>collection(books)
db.createCollection("books")

=>Insert Books
db.books.insertMany([
  { title: "MongoDB Basics", author: "John", available: true },
  { title: "Node.js Guide", author: "David", available: false }
])

=>Search books
db.books.find({ available: true })

=>update book avability
db.books.updateOne(
  { title: "MongoDB Basics" },
  { $set: { available: false } }
)





