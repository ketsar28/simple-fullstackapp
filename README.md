# 🚀 Employee Management System - Full Stack Application

<div align="center">
  <img src="https://i2.wp.com/allhtaccess.info/wp-content/uploads/2018/03/programming.gif?fit=1281%2C716&ssl=1" alt="Programming GIF" width="600"/>

  <p><strong>A modern, full-stack web application for managing employee records with a powerful RESTful API backend and responsive React frontend.</strong></p>

  ![Java](https://img.shields.io/badge/Java-17-007396?style=for-the-badge&logo=java&logoColor=white)
  ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.0-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
  ![React](https://img.shields.io/badge/React-18.2.0-61DAFB?style=for-the-badge&logo=react&logoColor=black)
  ![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
  ![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.2-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
</div>

---

## 📋 Table of Contents

- [About the Project](#-about-the-project)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Architecture](#-project-architecture)
- [Prerequisites](#-prerequisites)
- [Installation & Setup](#-installation--setup)
- [API Documentation](#-api-documentation)
- [Project Structure](#-project-structure)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)
- [Connect With Me](#-connect-with-me)
- [License](#-license)

---

## 🎯 About the Project

Employee Management System adalah aplikasi web full-stack yang dirancang untuk mengelola data karyawan dengan mudah dan efisien. Aplikasi ini menyediakan antarmuka pengguna yang intuitif untuk melakukan operasi CRUD (Create, Read, Update, Delete) pada data karyawan, dengan backend yang robust dan scalable.

### 💡 Motivation

Proyek ini dikembangkan untuk mendemonstrasikan kemampuan dalam membangun aplikasi full-stack modern dengan best practices dalam software development, termasuk:
- RESTful API design
- Component-based architecture
- Separation of concerns
- Clean code principles
- Modern UI/UX design

---

## ✨ Features

- ✅ **CRUD Operations** - Create, Read, Update, and Delete employee records
- 🔍 **View Employee Details** - Detailed view of individual employee information
- 📋 **List All Employees** - Display all employees in a responsive table
- 🎨 **Modern UI** - Clean and intuitive user interface built with React and Bootstrap
- 🔄 **Real-time Updates** - Instant reflection of changes in the UI
- 🛡️ **Input Validation** - Both client-side and server-side validation
- 🌐 **RESTful API** - Well-structured API endpoints
- 📱 **Responsive Design** - Works seamlessly on desktop and mobile devices
- ⚡ **Fast Performance** - Optimized for speed and efficiency

---

## 🛠️ Tech Stack

### Backend
- **Java 17** - Programming language
- **Spring Boot 3.2.0** - Framework for building the REST API
- **Spring Data JPA** - Data persistence layer
- **MySQL** - Relational database
- **Lombok** - Reduce boilerplate code
- **ModelMapper** - Object mapping library
- **Maven** - Dependency management and build tool
- **Spring Boot Validation** - Request validation

### Frontend
- **React 18.2.0** - JavaScript library for building user interfaces
- **React Router DOM 6.20.0** - Client-side routing
- **Axios 1.6.2** - HTTP client for API requests
- **Bootstrap 5.3.2** - CSS framework for responsive design
- **JavaScript (ES6+)** - Programming language

### Development Tools
- **Spring Boot DevTools** - Hot reloading for development
- **React Scripts** - Development and build tools
- **Git** - Version control

---

## 🏗️ Project Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         Frontend                            │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  React Components (UI Layer)                         │   │
│  │  - HeaderComponent                                   │   │
│  │  - FooterComponent                                   │   │
│  │  - ListEmployeeComponent                             │   │
│  │  - CreateEmployeeComponent                           │   │
│  │  - UpdateEmployeeComponent                           │   │
│  │  - ViewEmployeeComponent                             │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Services Layer                                      │   │
│  │  - EmployeeService (Axios HTTP Client)               │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ HTTP/REST API
                            │
┌─────────────────────────────────────────────────────────────┐
│                         Backend                             │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Controller Layer (REST Endpoints)                   │   │
│  │  - EmployeeController                                │   │
│  │  - ErrorController                                   │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Service Layer (Business Logic)                      │   │
│  │  - EmployeeService & Implementation                  │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Repository Layer (Data Access)                      │   │
│  │  - EmployeeRepository (JPA)                          │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Entity/Model Layer                                  │   │
│  │  - Employee Entity                                   │   │
│  │  - Request/Response DTOs                             │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ JPA/Hibernate
                            │
                    ┌───────────────┐
                    │  MySQL DB     │
                    └───────────────┘
```

---

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **Java Development Kit (JDK) 17** or higher
  ```bash
  java -version
  ```

- **Node.js and npm** (v14 or higher)
  ```bash
  node --version
  npm --version
  ```

- **MySQL Server** (v8.0 or higher)
  ```bash
  mysql --version
  ```

- **Maven** (v3.6 or higher)
  ```bash
  mvn --version
  ```

- **Git**
  ```bash
  git --version
  ```

---

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/ketsar28/simple-fullstackapp.git
cd simple-fullstackapp
```

### 2. Database Setup

Create a MySQL database and configure the connection:

```sql
CREATE DATABASE employee_management_db;
```

Update the database configuration in `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/employee_management_db
spring.datasource.username=your_mysql_username
spring.datasource.password=your_mysql_password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
```

### 3. Backend Setup

```bash
# Install dependencies and build the project
./mvnw clean install

# Run the Spring Boot application
./mvnw spring-boot:run
```

The backend server will start at `http://localhost:8080`

### 4. Frontend Setup

Open a new terminal and navigate to the frontend directory:

```bash
cd frontend

# Install dependencies
npm install

# Start the React development server
npm start
```

The frontend application will start at `http://localhost:3000`

### 5. Access the Application

Open your browser and navigate to:
- **Frontend:** http://localhost:3000
- **Backend API:** http://localhost:8080/api/employees

---

## 📡 API Documentation

### Base URL
```
http://localhost:8080/api/employees
```

### Endpoints

#### 1. Get All Employees
```http
GET /api/employees
```
**Response:**
```json
[
  {
    "id": 1,
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@example.com"
  }
]
```

#### 2. Get Employee by ID
```http
GET /api/employees/{id}
```
**Response:**
```json
{
  "id": 1,
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com"
}
```

#### 3. Create Employee
```http
POST /api/employees
Content-Type: application/json

{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com"
}
```

#### 4. Update Employee
```http
PUT /api/employees/{id}
Content-Type: application/json

{
  "firstName": "John",
  "lastName": "Smith",
  "email": "john.smith@example.com"
}
```

#### 5. Delete Employee
```http
DELETE /api/employees/{id}
```

---

## 📂 Project Structure

```
simple-fullstackapp/
│
├── src/
│   ├── main/
│   │   ├── java/com/javaguides/fullstackapplication/
│   │   │   ├── config/           # Configuration classes
│   │   │   ├── controllers/      # REST controllers
│   │   │   ├── entities/         # JPA entities
│   │   │   ├── models/           # Request/Response DTOs
│   │   │   ├── repositories/     # JPA repositories
│   │   │   ├── services/         # Service layer
│   │   │   └── FullstackApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/          # React components
│   │   │   ├── CreateEmployeeComponent.jsx
│   │   │   ├── ListEmployeeComponent.jsx
│   │   │   ├── UpdateEmployeeComponent.jsx
│   │   │   ├── ViewEmployeeComponent.jsx
│   │   │   ├── HeaderComponent.jsx
│   │   │   ├── FooterComponent.jsx
│   │   │   └── InputField.jsx
│   │   ├── services/            # API service
│   │   │   └── EmployeeService.js
│   │   ├── App.js
│   │   ├── App.css
│   │   ├── index.js
│   │   └── index.css
│   └── package.json
│
├── pom.xml
├── mvnw
└── README.md
```

---

## 📸 Screenshots

### Employee List View
> Display all employees in a responsive table with action buttons

### Create Employee Form
> Add new employee with form validation

### Update Employee Form
> Edit existing employee information

### View Employee Details
> Detailed view of employee information

*(Screenshots will be added soon)*

---

## 🤝 Contributing

Contributions are welcome! If you'd like to contribute to this project, please follow these steps:

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 🌐 Connect With Me

<div align="center">

### 👨‍💻 Ketsar Ali - Full Stack Developer

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ketsar28/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ketsarali/)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/ketsar.aaw/)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/ketsar)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://share.streamlit.io/user/ketsar28)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://api.whatsapp.com/send/?phone=6285155343380&text=Hello%20Ketsar!)

</div>

---

## 📜 License

<div align="center">

### Copyright © 2024 Ketsar Ali. All Rights Reserved.

This project and all of its contents are the intellectual property of **Ketsar Ali**.

**Terms:**
- ✅ You may view and fork this project for learning purposes
- ✅ You may use this project as a reference for your own projects
- ❌ You may not distribute or sell this project without explicit permission
- ❌ You may not claim this work as your own
- ⚠️ Any commercial use requires written permission from the author

For permissions or inquiries, please contact via [LinkedIn](https://www.linkedin.com/in/ketsarali/) or [WhatsApp](https://api.whatsapp.com/send/?phone=6285155343380&text=Hello%20Ketsar!)

---

**Made with ❤️ by Ketsar Ali**

⭐ If you find this project useful, please consider giving it a star!

</div>
