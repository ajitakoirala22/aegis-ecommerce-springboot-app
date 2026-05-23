# Aegis-ECommerce-springboot-app

A Spring Boot-based backend implementing robust authentication and authorization using JSON Web Tokens (JWT). The system features Role-Based Access Control (RBAC) to manage access between regular users and administrators, designed for an e-commerce context.

## 🚀 Key Features

- **JWT Authentication**: Secure login and registration flow.
- **RBAC (Role-Based Access Control)**: 
  - `USER`: Access to products, cart management, and payments.
  - `ADMIN`: Access to product CRUD operations and administrative oversight.
- **Built-in UI**: Simple HTML/JS frontend integrated for immediate testing.
- **Product Management**: Complete API suite for managing product listings.
- **Cart & Payments**: Integrated shopping cart logic and Razorpay payment support.
- **Security**: Password hashing using BCrypt and stateless session management.
- **Validation**: Strict request body validation using Jakarta Validation.

## 🛠️ Tech Stack

- **Lanuage**: Java 17
- **Framework**: Spring Boot 3.x (Spring Security, Spring Data JPA)
- **Database**: MySQL
- **Token Handling**: JJWT (io.jsonwebtoken)
- **Payment Gateway**: Razorpay API
- **Build Tool**: Maven

## 📋 Prerequisites

- Java 17 or higher
- MySQL Server
- Maven 3.x

## 🔧 Setup & Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd Aegis-ECommerce-springboot-app
   ```

2. **Database Configuration**:
   - Create a MySQL database named `jwtdb2`.
   - Update `src/main/resources/application.properties` with your database credentials:
     ```properties
     spring.datasource.url=jdbc:mysql://localhost:3306/jwtdb2
     spring.datasource.username=your_username
     spring.datasource.password=your_password
     ```

3. **JWT Configuration**:
   - The application uses a custom secret and expiration time. You can modify these in `application.properties`:
     ```properties
     app.jwt.secret=your_64_character_secret_key
     app.jwt.expiration-ms=3600000
     ```

4. **Run the application**:
   ```bash
   mvn spring-boot:run
   ```
   The server will start on `http://localhost:8085`.

## 🛣️ API Endpoints

### Authentication
- `POST /auth/register` - Register a new user.
- `POST /auth/login` - Authenticate and receive a JWT.

### Products (Public / Authenticated)
- `GET /products` - View all products.
- `GET /products/{id}` - View specific product details.

### Admin Operations (Role: ADMIN)
- `POST /admin/products` - Add a new product.
- `PUT /admin/products/{id}` - Update existing product.
- `DELETE /admin/products/{id}` - Remove a product.

### Customer Operations (Role: USER)
- `POST /customer/cart/add` - Add items to cart.
- `GET /customer/cart/view` - View current cart.
- `POST /customer/payment/create-order` - Initialize Razorpay order.

## 📂 Project Structure

```text
src/main/java/com/example/jwtDemo/
├── config/         # Security and App configurations
├── controller/     # REST Controllers for API endpoints
├── dto/            # Request and Response Data Transfer Objects
├── entity/         # JPA Entities (User, Product, etc.)
├── filter/         # JWT Authentication Filter
├── repository/     # Spring Data JPA Repositories
├── service/        # Business logic and JWT service
└── JwtDemoApplication.java
```

## 🔐 Security Notes

- CSRF is disabled for stateless API operation.
- Password hashing is handled by `BCryptPasswordEncoder`.
- All requests except `/auth/**` and static resources require a valid `Authorization: Bearer <token>` header.
