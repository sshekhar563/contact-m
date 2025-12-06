# 📁 Backend Beginner Project No. 2  
## 📇 Contact Management System  

### 📝 Description  
Build a backend system to manage and store contact information. Users should be able to perform the following operations:  
- **Add** new contacts  
- **Update** contact details (e.g., phone number, email)  
- **Delete** contacts when no longer needed  

The system focuses on organizing personal data efficiently and practicing essential backend concepts like CRUD operations and user data handling.

---

### 🛠️ Technology Stack (JavaScript Stack)

- **Backend Framework**: Express.js  
- **Runtime**: Node.js  
- **Database**: MongoDB  

---

### ✅ Key Features  
- Full CRUD (Create, Read, Update, Delete) functionality  
- Structured contact entries  
- Support for storing names, emails, phone numbers  
- Scalable database architecture  

---

### 📂 Folder Structure

```
contact-management/
├── models/
│   └── Contact.js
├── routes/
│   └── contacts.js
├── app.js
├── package.json
└── README.md
```

---

### 🚀 Getting Started

1. Clone the repository  
2. Run `npm install` to install dependencies  
3. Set up MongoDB (local or Atlas) and update the connection string  
4. Run the server with `node app.js` or `nodemon app.js`

---

### 📌 Endpoints (CRUD)

- `GET /api/contacts` - Get all contacts  
- `POST /api/contacts` - Add a new contact  
- `PUT /api/contacts/:id` - Update a contact  
- `DELETE /api/contacts/:id` - Delete a contact  

---

Happy Coding! 🚀