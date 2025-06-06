** Alle Requests liegen als File in unserem Repository auf GitHub.**
Das ist der Durchgang welchen wir benutzen werden um alle CRUD-Anfragen mit Postman zu testen.

1. **Create User** (endpoint #4)
2. **Create Business Trip** (endpoint #9)
3. **Create Booking** (endpoint #15)
4. **Create Expense** (endpoint #20)
5. **Create Meeting** (endpoint #25)
6. **Test GET endpoints** to verify data
7. **Test UPDATE endpoints** to modify data
8. **Test DELETE endpoints**

### **Base URL**: `http://localhost:8080`
 
---
 
## 👥 **User Endpoints**
 
![image](https://github.com/user-attachments/assets/3516da95-c471-4fd4-9814-5735bc697433)

### **1. Get All Users**
 
```plaintext
GET http://localhost:8080/api/users
Headers: Content-Type: application/json
```
 
### **2. Get User by ID**
 
```plaintext
GET http://localhost:8080/api/users/1
Headers: Content-Type: application/json
```
 
### **3. Get User by Email**
 
```plaintext
GET http://localhost:8080/api/users/email/john.doe@example.com
Headers: Content-Type: application/json
```
 
### **4. Create User**
 
```plaintext
POST http://localhost:8080/api/users
Headers: Content-Type: application/json
Body (JSON):
{
  "email": "jane.smith@example.com",
  "firstName": "Jane",
  "lastName": "Smith",
  "department": "Marketing"
}
```
 
### **5. Update User**
 
```plaintext
PUT http://localhost:8080/api/users/1
Headers: Content-Type: application/json
Body (JSON):
{
  "email": "john.updated@example.com",
  "firstName": "John",
  "lastName": "Updated",
  "department": "IT"
}
```
 
### **6. Delete User**
 
```plaintext
DELETE http://localhost:8080/api/users/1
Headers: Content-Type: application/json
```
 
---
 
## ✈️ **Business Trip Endpoints**
 
![image](https://github.com/user-attachments/assets/4ff5ea85-a788-41db-8a4c-e6e378e24d3c)

### **7. Get All Trips**
 
```plaintext
GET http://localhost:8080/api/trips
Headers: Content-Type: application/json
```
 
### **8. Get Trip by ID**
 
```plaintext
GET http://localhost:8080/api/trips/1
Headers: Content-Type: application/json
```
 
### **9. Create Trip**
 
```plaintext
POST http://localhost:8080/api/trips
Headers: Content-Type: application/json
Body (JSON):
{
  "title": "Tech Conference Berlin",
  "description": "Annual technology conference in Berlin",
  "startTrip": "2025-07-15T09:00:00",
  "endTrip": "2025-07-17T18:00:00",
  "location": "Berlin, Germany",
  "maxParticipants": 25
}
```
 
### **10. Update Trip**
 
```plaintext
PUT http://localhost:8080/api/trips/1
Headers: Content-Type: application/json
Body (JSON):
{
  "title": "Updated Tech Conference",
  "description": "Updated description for the conference",
  "startTrip": "2025-07-16T09:00:00",
  "endTrip": "2025-07-18T18:00:00",
  "location": "Munich, Germany",
  "maxParticipants": 30
}
```
 
### **11. Delete Trip**
 
```plaintext
DELETE http://localhost:8080/api/trips/1
Headers: Content-Type: application/json
```
 
---
 
## 📋 **Booking Endpoints**
![image](https://github.com/user-attachments/assets/f5eaca5a-6f95-4108-a43f-e51d7044ce10)
 
### **12. Get All Bookings**
 
```plaintext
GET http://localhost:8080/api/bookings
Headers: Content-Type: application/json
```
 
### **13. Get Booking by ID**
 
```plaintext
GET http://localhost:8080/api/bookings/1
Headers: Content-Type: application/json
```
 
### **14. Get Bookings by User ID**
 
```plaintext
GET http://localhost:8080/api/bookings/user/1
Headers: Content-Type: application/json
```
 
### **15. Create Booking**
 
```plaintext
POST http://localhost:8080/api/bookings
Headers: Content-Type: application/json
Body (JSON):
{
  "user": {
    "id": 1
  },
  "businessTrip": {
    "id": 1
  },
  "notes": "Looking forward to this trip!",
  "status": "PENDING"
}
```
 
### **16. Update Booking**
 
```plaintext
PUT http://localhost:8080/api/bookings/1
Headers: Content-Type: application/json
Body (JSON):
{
  "status": "CONFIRMED",
  "notes": "Booking confirmed and ready to go!"
}
```
 
### **17. Delete Booking**
 
```plaintext
DELETE http://localhost:8080/api/bookings/1
Headers: Content-Type: application/json
```
 
---
 
## 💰 **Expense Endpoints**
 
![image](https://github.com/user-attachments/assets/3fc9d907-b7b7-4753-89fb-7e9e76ee54a7)

### **18. Get All Expenses**
 
```plaintext
GET http://localhost:8080/api/expenses
Headers: Content-Type: application/json
```
 
### **19. Get Expense by ID**
 
```plaintext
GET http://localhost:8080/api/expenses/1
Headers: Content-Type: application/json
```
 
### **20. Create Expense**
 
```plaintext
POST http://localhost:8080/api/expenses
Headers: Content-Type: application/json
Body (JSON):
{
  "description": "Hotel accommodation",
  "amount": 150.50,
  "date": "2025-06-06",
  "businessTrip": {
    "id": 1
  }
}
```
 
### **21. Update Expense**
 
```plaintext
PUT http://localhost:8080/api/expenses/1
Headers: Content-Type: application/json
Body (JSON):
{
  "description": "Updated hotel cost",
  "amount": 175.00,
  "date": "2025-06-06",
  "businessTrip": {
    "id": 1
  }
}
```
 
### **22. Delete Expense**
 
```plaintext
DELETE http://localhost:8080/api/expenses/1
Headers: Content-Type: application/json
```
 