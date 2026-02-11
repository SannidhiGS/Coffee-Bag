# ☕ Coffee-Bag

Coffee-Bag is a **farmer-to-consumer coffee selling platform** built using **Spring Boot, Spring MVC, Hibernate, JPA, JSP, CSS, and JavaScript**. The goal of this project is to empower coffee farmers to directly sell their coffee products to customers without intermediaries, ensuring fair pricing and transparency.

---

## 🚀 Project Overview

Coffee-Bag bridges the gap between **coffee farmers** and **buyers** by providing a simple web-based marketplace where:

* Farmers can list and manage their coffee products
* Customers can browse, view, and purchase coffee directly from farmers
* Admins can manage users, products, and platform operations

This project is ideal for demonstrating **full-stack Java web development** using Spring Boot and related technologies.

---

## 🛠️ Tech Stack

### Backend

* Java
* Spring Boot
* Spring MVC
* Hibernate
* JPA

### Frontend

* JSP
* HTML5
* CSS3
* JavaScript

### Database

* MySQL

### Tools & Server

* Apache Tomcat
* Maven
* IntelliJ IDEA / Eclipse

---

## 👥 User Roles

### 🌱 Farmer

* Register and log in
* Add coffee products (type, price, quantity, description)
* Update or remove listed products
* View orders placed by customers

### 🛒 Customer

* Register and log in
* Browse available coffee products
* View product details
* Place orders directly from farmers

### 🛡️ Admin

* Manage farmers and customers
* Monitor products and orders
* Maintain platform integrity

---

## ✨ Features

* Secure user authentication
* Role-based access (Farmer / Customer / Admin)
* Coffee product listing and management
* Farmer-to-customer direct selling
* Order management
* Responsive UI with JSP, CSS, and JavaScript

---

## 🗂️ Project Structure (High Level)

```
coffee-baggie
│
├── src/main/java/com/xworkz/coffebag
│   ├── config
│   │   └── CoffeConfiguration.java
│   │
│   ├── controller
│   │   └── FarmerController.java
│   │
│   ├── service
│   │   ├── FarmerService.java
│   │   └── impl/FarmerServiceImpl.java
│   │
│   ├── repository
│   │   ├── FarmerRepository.java
│   │   └── impl/FarmerRepositoryImpl.java
│   │
│   ├── entity
│   │   └── FarmerEntity.java
│   │
│   └── dto
│       └── FarmerRegisterDTO.java
│
└── src/main/webapp
    ├── register.jsp
    └── success.jsp

```

---

## ⚙️ Setup & Installation

1. Clone the repository

   ```bash
   git clone https://github.com/your-username/coffee-bag.git
   ```

2. Import the project into IntelliJ IDEA or Eclipse as a **Maven project**

3. Configure MySQL database in `application.properties`

   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/coffee_bag
   spring.datasource.username=root
   spring.datasource.password=your_password
   spring.jpa.hibernate.ddl-auto=update
   ```

4. Run the application using Spring Boot

5. Access the app in browser

   ```
   http://localhost:8080/
   ```

---

## 🎯 Use Case

Coffee-Bag is designed to:

* Support **local coffee farmers**
* Eliminate middlemen
* Promote fair trade and transparency
* Provide customers with fresh, authentic coffee

---

## 📌 Future Enhancements

* Online payment integration
* Product reviews and ratings
* Order tracking
* Farmer analytics dashboard
* Cloud deployment

---

## 🤝 Contribution

Contributions are welcome! Feel free to fork the repository and submit pull requests.

---

## 📄 License

This project is for educational purposes and personal learning.

---

**Made with ☕ and Java to empower coffee farmers.**
