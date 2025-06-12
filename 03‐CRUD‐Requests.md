# BusinessTrips API – CRUD Tests mit Postman

> **Ziel:** Alle CRUD-Endpoints der BusinessTrips API wurden mit Postman getestet und die Ergebnisse hier dokumentiert.

> Hier findet Ihr die [Postman Collection](https://github.com/SelinaMogicato/Business_Trip_SeLy/blob/develop/Business_Trip.postman_collection.json)

## Das Request-File befindet sich im Git-Repo

## Testaufbau

- **Tool:** Postman  
- **Base URL:** `http://localhost:8080`  
- **Reihenfolge:** User → Trips → Booking → Expenses → Meeting  
- **Dokumentation:** Screenshot je Endpoint  

---

## User Endpoints

### Create User

- **Endpoint:** `POST /api/users`  
- **Beispiel-Request:**

```json
{
  "email": "jane.smith@example.com",
  "firstName": "Jane",
  "lastName": "Smith",
  "department": "Marketing"
}
```

### Get All Users

- **Endpoint:** `GET /api/users`  

### Get User by ID

- **Endpoint:** `GET /api/users/{id}`  

### Update User

- **Endpoint:** `PUT /api/users/{id}`  
- **Beispiel-Request:**

```json
{
  "email": "john.updated@example.com",
  "firstName": "John",
  "lastName": "Updated",
  "department": "IT"
}
```

### Delete User

- **Endpoint:** `DELETE /api/users/{id}`  

![image](https://github.com/user-attachments/assets/3516da95-c471-4fd4-9814-5735bc697433)

---

## Business Trip Endpoints

### Create Trip

- **Endpoint:** `POST /api/businesstrips`  
- **Beispiel-Request:**

```json
{
  "title": "Tech Conference Berlin",
  "description": "Annual technology conference in Berlin",
  "startTrip": "2025-07-15T09:00:00",
  "endTrip": "2025-07-17T18:00:00",
  "location": "Berlin, Germany",
  "maxParticipants": 25
}
```

### Get All Trips

- **Endpoint:** `GET /api/businesstrips`  

### Get Trip by ID

- **Endpoint:** `GET /api/businesstrips/{id}`  

### Update Trip

- **Endpoint:** `PUT /api/businesstrips/{id}`  

### Delete Trip

- **Endpoint:** `DELETE /api/businesstrips/{id}`  

![image](https://github.com/user-attachments/assets/4ff5ea85-a788-41db-8a4c-e6e378e24d3c) 

---

## Booking Endpoints

### Create Booking

- **Endpoint:** `POST /api/bookings`  
- **Beispiel-Request:**

```json
{
  "user": { "id": 1 },
  "businessTrip": { "id": 1 },
  "notes": "Looking forward to this trip!",
  "status": "PENDING"
}
```

### Get All Bookings

- **Endpoint:** `GET /api/bookings`  

### Get Booking by ID

- **Endpoint:** `GET /api/bookings/{id}`  

### Get Bookings by User ID

- **Endpoint:** `GET /api/bookings/user/{userId}`  

### Update Booking

- **Endpoint:** `PUT /api/bookings/{id}`  

### Delete Booking

- **Endpoint:** `DELETE /api/bookings/{id}`  

![image](https://github.com/user-attachments/assets/f5eaca5a-6f95-4108-a43f-e51d7044ce10)

---

## Expense Endpoints

### Create Expense

- **Endpoint:** `POST /api/expenses`  
- **Beispiel-Request:**

```json
{
  "description": "Hotel accommodation",
  "amount": 150.50,
  "date": "2025-06-06",
  "businessTrip": { "id": 1 }
}
```

### Get All Expenses

- **Endpoint:** `GET /api/expenses`  

### Get Expense by ID

- **Endpoint:** `GET /api/expenses/{id}`  

### Update Expense

- **Endpoint:** `PUT /api/expenses/{id}`  

### Delete Expense

- **Endpoint:** `DELETE /api/expenses/{id}`  

![image](https://github.com/user-attachments/assets/3fc9d907-b7b7-4753-89fb-7e9e76ee54a7)

---

## Meeting Endpoints

### Create Meeting

- **Endpoint:** `POST /api/meetings`  
- **Beispiel-Request:**

```json
{
  "title": "Client Presentation",
  "description": "Presenting our new product to the client",
  "businessTrip": { "id": 1 }
}
```

### Get All Meetings

- **Endpoint:** `GET /api/meetings`  

### Get Meeting by ID

- **Endpoint:** `GET /api/meetings/{id}`  

### Update Meeting

- **Endpoint:** `PUT /api/meetings/{id}`  

### Delete Meeting

- **Endpoint:** `DELETE /api/meetings/{id}`  

