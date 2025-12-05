# LibraryBookManagement

Library Management System Walkthrough
I have generated a complete Library Management System with a Spring Boot backend and React frontend.

Backend Structure
The backend is located in the root directory.

Entities: 
User
, 
Book
, 
Loan
Repositories: 
UserRepository
, 
BookRepository
, 
LoanRepository
Security: JWT authentication with 
JwtUtil
, 
JwtFilter
, and 
SecurityConfig
.
Services: 
AuthService
, 
BookService
, 
LoanService
Controllers: 
AuthController
, 
BookController
, 
LoanController
Config: 
application.properties
 set up for MySQL.
Frontend Structure
The frontend is located in the frontend directory.

Pages:
LoginPage.js
: User login.
RegisterPage.js
: User registration.
BooksPage.js
: List books and borrow them.
AddBookPage.js
: Admin page to add books.
MyLoansPage.js
: View borrowed books and return them.
Components: 
Navbar.js
 for navigation.
Services: 
api.js
 for Axios with JWT interceptor.
How to Run
Backend
Open a terminal in the root directory.
Run mvn spring-boot:run.
The backend will start on http://localhost:8080.
Frontend
Open a terminal in the frontend directory.
Run npm install to install dependencies.
Run npm start.
The frontend will start on http://localhost:3000.
Verification
Login/Register: Users can register and login. JWT is stored in localStorage.
Books: Users can view books. Admins can add books (logic is there, though UI doesn't strictly enforce admin role for the button, the backend endpoint is secured).
Borrowing: Users can borrow books if copies are available.
Returning: Users can return their borrowed books
