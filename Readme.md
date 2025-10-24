# TP6 Spring Boot Project - Student Management

This project is a simple Spring Boot REST API for managing students. Below are the available endpoints along with their descriptions and Postman test screenshots.

---

## Endpoints

### 1. Create a Student
**Endpoint:** `POST /students/save`  
**Description:** Save a new student in the database.  
**Request Body:** JSON object with student details (e.g., name, email, year).  
**Postman Screenshot:**  
![POST /students/save](screenshots/img.png)

---

### 2. Delete a Student
**Endpoint:** `DELETE /students/delete/{id}`  
**Description:** Delete a student by their ID.  
**Postman Screenshot:**  
![DELETE /students/delete/{id}](screenshots/img_4.png)

---

### 3. Get All Students
**Endpoint:** `GET /students/all`  
**Description:** Retrieve a list of all students.  
**Postman Screenshot:**  
![GET /students/all](screenshots/img_2.png)


---

### 4. Count Students
**Endpoint:** `GET /students/count`  
**Description:** Get the total number of students in the database.  
**Postman Screenshot:**  
![GET /students/count](screenshots/img_3.png)

---

### 5. Get Students by Year
**Endpoint:** `GET /students/byYear`  
**Description:** Retrieve the number of students grouped by year.  
**Postman Screenshot:**  
![GET /students/byYear](screenshots/img_3.png)

---
### 6. Interface Swagger
![GET page web ](screenshots/img_5.png)

## Notes

- Make sure your Spring Boot application is running before testing the endpoints.
- Screenshots are located in the `screenshots/` folder. Replace the paths with your actual images.
- Swagger documentation is available if you have `springdoc-openapi` enabled.

---
