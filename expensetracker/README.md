# Expense Tracker — Backend

RESTful backend service for the Expense Tracker web application, built with **Java**, **Spring Boot**, **Spring Data JPA (Hibernate)**, and **MySQL**.

---

## Features
- **Full CRUD Support:** Create, read, update, and delete expense records.
- **Expense Tracking Fields:** Manage title, amount, category, payment mode, date, merchant name, location, and description.
- **Automatic ORM Mapping:** Automatic table creation and updates via Hibernate.
- **Frontend Ready:** Cross-Origin Resource Sharing (CORS) configured for React integration.

---

## Tech Stack
- **Language:** Java (JDK 17+)
- **Framework:** Spring Boot
- **ORM / Data Access:** Spring Data JPA & Hibernate
- **Database:** MySQL
- **Build Tool:** Maven

---

## Prerequisites
Before running this project, make sure you have installed:
1. **Java JDK 17** or higher
2. **MySQL Server** (and MySQL Workbench or CLI)
3. **IDE (Optional):** Eclipse or Spring Tool Suite (STS)

---

## Getting Started

1. **Clone the Repository**
   git clone https://github.com

2. **Create the MySQL Database**
   Open MySQL Workbench or your MySQL terminal and create the database:
   CREATE DATABASE sbdata;

3. **Configure Database Credentials**
   Open `src/main/resources/application.properties` and update your MySQL username and password:
   server.port=9998
   spring.datasource.url=jdbc:mysql://localhost:3306/sbdata
   spring.datasource.username=root
   spring.datasource.password=YOUR_MYSQL_PASSWORD
   spring.jpa.hibernate.ddl-auto=update

4. **Run the Spring Boot Application**
   - **In Eclipse:** Right-click the project > **Run As** > **Spring Boot App**.
   - **Using Terminal:** Open a terminal in the backend root folder and run `./mvnw spring-boot:run`.

5. **Verify the Server**
   Once started, the backend API will be running at `http://localhost:9998`.
