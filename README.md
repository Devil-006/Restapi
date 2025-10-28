# Spring Boot REST API Project

This project is a Spring Boot application that implements a RESTful API for user management.

## Project Structure

```
src/
├── main/
│   ├── java/
│   │   └── gpt/
│   │       └── frist/
│   │           ├── FristApplication.java    # Main application class
│   │           ├── User.java               # User entity
│   │           ├── UserController.java     # REST controller
│   │           └── UserRepository.java     # JPA repository
│   └── resources/
│       ├── application.properties         # Application configuration
│       └── templates/
│           ├── index.html                # Main page
│           └── welcome.html              # Welcome page
```

## Prerequisites

- Java 17 or higher
- Maven
- MySQL/PostgreSQL (configured in application.properties)

## Setup & Running

1. Clone the repository:
   ```bash
   git clone https://github.com/Devil-006/Restapi.git
   cd Restapi
   ```

2. Configure database:
   - Open `src/main/resources/application.properties`
   - Update database credentials if needed

3. Build the project:
   ```bash
   ./mvnw clean install
   ```

4. Run the application:
   ```bash
   ./mvnw spring-boot:run
   ```

The application will start on `http://localhost:8080`

## API Endpoints

### User Management

- **GET** `/api/users` - Get all users
- **GET** `/api/users/{id}` - Get user by ID
- **POST** `/api/users` - Create new user
- **PUT** `/api/users/{id}` - Update user
- **DELETE** `/api/users/{id}` - Delete user

### Sample Request

Create a new user:
```bash
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com"}'
```

## Web Interface

- **/**  - Home page (index.html)
- **/welcome** - Welcome page

## Technologies Used

- Spring Boot
- Spring Data JPA
- Spring MVC
- Thymeleaf
- Maven
- MySQL/PostgreSQL

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE)