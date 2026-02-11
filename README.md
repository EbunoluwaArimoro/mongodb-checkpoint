# MongoDB Checkpoint

## Student Information
GitHub Username: EbunoluwaArimoro
Course: Advanced Back End Development
Project: MongoDB CRUD Operations (MongoDB Atlas)

---

## Database Information

Database Name: contact  
Collection Name: contactlist  

---

## Inserted Documents

The following documents were inserted into the contactlist collection:

1. Last Name: Ben  
   First Name: Moris  
   Email: ben@gmail.com  
   Age: 26  

2. Last Name: Kefi  
   First Name: Seif  
   Email: kefi@gmail.com  
   Age: 15  

3. Last Name: Emilie  
   First Name: brouge  
   Email: emilie.b@gmail.com  
   Age: 40  

4. Last Name: Alex  
   First Name: brown  
   Age: 4  

5. Last Name: Denzel  
   First Name: Washington  
   Age: 3  

---

## CRUD Operations Performed

### 1. Display all contacts

Query used:

{}

---

### 2. Display one contact by ID

Query used:

{ _id: ObjectId("PASTE_THE_ID_HERE") }

---

### 3. Display contacts with age greater than 18

Query used:

{ age: { $gt: 18 } }

---

### 4. Display contacts with age greater than 18 and name containing "ah"

Query used:

{
  age: { $gt: 18 },
  $or: [
    { firstName: { $regex: "ah", $options: "i" } },
    { lastName: { $regex: "ah", $options: "i" } }
  ]
}

---

### 5. Update Operation

Updated the contact:

Kefi Seif → Kefi Anis

---

### 6. Delete Operation

Deleted contacts with age less than 5.

Query used:

{ age: { $lt: 5 } }

---

## Final Result After Deletion

The remaining contacts in the database are:

- Ben Moris (Age: 26)
- Kefi Anis (Age: 15)
- Emilie brouge (Age: 40)

---

## Screenshots

All screenshots showing the database creation, document insertion, queries, update, and delete operations are included in this repository as proof of completion.
