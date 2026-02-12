# Express Server with Test Cases

A simple Express.js server with dummy endpoints and comprehensive test coverage using Jest and Supertest.

## Features

- RESTful API endpoints for users and products
- Health check endpoint
- Full CRUD operations
- Comprehensive test suite with 18 test cases
- ES6 modules support
- Jenkins CI/CD pipeline for automated testing

## Installation

```bash
npm install
```

## Available Scripts

### Start the server
```bash
npm start
```
The server will run on `http://localhost:3000` by default.

### Run tests
```bash
npm test
```

### Run tests in watch mode
```bash
npm test:watch
```

## API Endpoints

### Health Check
- **GET** `/health` - Check server status

### Users
- **GET** `/api/users` - Get all users
- **GET** `/api/users/:id` - Get user by ID
- **POST** `/api/users` - Create a new user
  - Body: `{ "name": "string", "email": "string" }`
- **DELETE** `/api/users/:id` - Delete a user

### Products
- **GET** `/api/products` - Get all products
- **GET** `/api/products/:id` - Get product by ID
- **PUT** `/api/products/:id` - Update product price
  - Body: `{ "price": number }`

## Test Coverage

The test suite includes:
- Health check validation
- User CRUD operations testing
- Product CRUD operations testing
- Error handling (404, 400 responses)
- Input validation
- Response structure validation

All 18 tests are passing with comprehensive coverage of all endpoints.

## Jenkins Pipeline

The project includes a `Jenkinsfile` for CI/CD automation. The pipeline:

1. **Checkout** - Pulls code from the GitHub repository
2. **Install Dependencies** - Runs `npm install`
3. **Run Tests** - Executes the test suite
4. **Archive Results** - Saves test coverage reports

### Setting up Jenkins

1. Install Jenkins and required plugins:
   - NodeJS Plugin
   - Git Plugin
   - Pipeline Plugin

2. Configure NodeJS in Jenkins:
   - Go to `Manage Jenkins` → `Global Tool Configuration`
   - Add NodeJS installation (name it "NodeJS")

3. Create a new Pipeline job:
   - Select "Pipeline" project type
   - Under "Pipeline" section, choose "Pipeline script from SCM"
   - Select "Git" as SCM
   - Repository URL: `https://github.com/wak75/dummy_project.git`
   - Branch: `main`
   - Script Path: `Jenkinsfile`

4. Run the pipeline to automatically test your code!

## Project Structure

```
dummy_project/
├── server.js          # Express server with all endpoints
├── server.test.js     # Comprehensive test suite
├── jest.config.js     # Jest configuration
├── Jenkinsfile        # Jenkins CI/CD pipeline
├── package.json       # Project dependencies and scripts
└── README.md          # This file
```

## Technologies Used

- **Express.js** - Web framework
- **Jest** - Testing framework
- **Supertest** - HTTP assertions library
- **ES6 Modules** - Modern JavaScript module system
- **Jenkins** - CI/CD automation

## Repository

GitHub: https://github.com/wak75/dummy_project