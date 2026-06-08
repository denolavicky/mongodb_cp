# MongoDB CRUD Checkpoint

A structured demonstration of MongoDB CRUD operations using the `contact` database and `contactlist` collection.

## Database Setup

- **Database:** contact
- **Collection:** contactlist

## Documents Inserted

| Last Name | First Name | Email | Age |
|-----------|------------|-------|-----|
| Ben | Moris | ben@gmail.com | 26 |
| Kefi | Seif | kefi@gmail.com | 15 |
| Emilie | brouge | emilie.b@gmail.com | 40 |
| Alex | brown | — | 4 |
| Denzel | Washington | — | 3 |

## Operations Performed

### 1. Create Database & Insert Documents
```bash
use contact
db.createCollection("contactlist")
db.contactlist.insertMany([...])
```

### 2. Display All Contacts
```bash
db.contactlist.find()
```

### 3. Find One Contact by ID
```bash
db.contactlist.findOne({ _id: ObjectId("your_id_here") })
```

### 4. Display Contacts with Age > 18
```bash
db.contactlist.find({ age: { $gt: 18 } })
```

### 5. Display Contacts with Age > 18 and Name Containing "ah"
```bash
db.contactlist.find({
  age: { $gt: 18 },
  $or: [
    { firstName: { $regex: "ah", $options: "i" } },
    { lastName:  { $regex: "ah", $options: "i" } }
  ]
})
```

### 6. Update Kefi's First Name from "Seif" to "Anis"
```bash
db.contactlist.updateOne(
  { lastName: "Kefi", firstName: "Seif" },
  { $set: { firstName: "Anis" } }
)
```

### 7. Delete Contacts Aged Under 5
```bash
db.contactlist.deleteMany({ age: { $lt: 5 } })
```

### 8. Display Final Contact List
```bash
db.contactlist.find()
```

## Final Contact List (After Delete)

| Last Name | First Name | Email | Age |
|-----------|------------|-------|-----|
| Ben | Moris | ben@gmail.com | 26 |
| Kefi | Anis | kefi@gmail.com | 15 |
| Emilie | brouge | emilie.b@gmail.com | 40 |

## Technologies Used

- MongoDB
- MongoDB Shell (mongosh)

## How to Run

1. Start your MongoDB server
2. Open MongoDB Shell
3. Run the commands in order as listed above