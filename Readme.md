# Expense Tracker API Specification

## Challenge Overview
Build a secure and robust financial expense  tracking API.

---

## Technology Requirements
- **Language**: PHP, Golang, NodeJs, Python
- **Database**: SQLite

---

## API Endpoints

### 1. User Signup
**Endpoint**: `POST /api/auth/signup`

**Description**: Create a new user account

**Request Example**:
```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "password": "MySecurePass123"
}
```

**Success Response Example** (201):
```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "user": {
      "id": 1,
      "name": "John Doe",
      "email": "john.doe@example.com",
      "createdAt": "2024-10-24T10:30:00.000Z"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

**Error Response Example** (409):
```json
{
  "success": false,
  "error": {
    "code": "EMAIL_EXISTS",
    "message": "Email address is already registered"
  }
}
```

---

### 2. User Login
**Endpoint**: `POST /api/auth/login`

**Description**: Authenticate user and receive access token

**Request Example**:
```json
{
  "email": "john.doe@example.com",
  "password": "MySecurePass123"
}
```

**Success Response Example** (200):
```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "user": {
      "id": 1,
      "name": "John Doe",
      "email": "john.doe@example.com"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expiresIn": 86400
  }
}
```

**Error Response Example** (401):
```json
{
  "success": false,
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "Invalid email or password"
  }
}
```

---

### 3. Create Expense
**Endpoint**: `POST /api/expenses`

**Description**: Record a new expense transaction

**Authentication**: Required

**Request Headers**:
```
Authorization: Bearer <token>
```

**Request Example**:
```json
{
  "activityName": "Grocery Shopping",
  "total": 150.75,
  "date": "2024-10-24"
}
```

**Success Response Example** (201):
```json
{
  "success": true,
  "message": "Expense created successfully",
  "data": {
    "expense": {
      "id": 1,
      "userId": 1,
      "activityName": "Grocery Shopping",
      "total": 150.75,
      "date": "2024-10-24",
      "createdAt": "2024-10-24T10:30:00.000Z"
    }
  }
}
```

**Error Response Example** (401):
```json
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Authentication required"
  }
}
```

---

### 4. Create Income
**Endpoint**: `POST /api/incomes`

**Description**: Record a new income transaction

**Authentication**: Required

**Request Headers**:
```
Authorization: Bearer <token>
```

**Request Example**:
```json
{
  "source": "Monthly Salary",
  "total": 5000.00,
  "date": "2024-10-01"
}
```

**Success Response Example** (201):
```json
{
  "success": true,
  "message": "Income created successfully",
  "data": {
    "income": {
      "id": 1,
      "userId": 1,
      "source": "Monthly Salary",
      "total": 5000.00,
      "date": "2024-10-01",
      "createdAt": "2024-10-24T10:30:00.000Z"
    }
  }
}
```

**Error Response Example** (401):
```json
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Authentication required"
  }
}
```

---

### 5. Get Monthly Statement
**Endpoint**: `GET /api/statement/monthly`

**Description**: Retrieve a banking-style monthly statement showing all transactions, running balance, and summary for a specific month and year

**Authentication**: Required

**Request Headers**:
```
Authorization: Bearer <token>
```

**Query Parameters**:
```
month: 10
year: 2024
```

**Request Example**:
```
GET /api/statement/monthly?month=10&year=2024
```

**Success Response Example** (200):
```json
{
  "success": true,
  "message": "Monthly statement retrieved successfully",
  "data": {
    "statement": {
      "period": {
        "month": 10,
        "year": 2024,
        "monthName": "October"
      },
      "summary": {
        "totalIncome": 5000.00,
        "totalExpenses": 1250.75,
        "netBalance": 3749.25
      },
      "transactions": [
        {
          "date": "2024-10-01",
          "description": "Monthly Salary",
          "type": "INCOME",
          "amount": 5000.00
        },
        {
          "date": "2024-10-05",
          "description": "Grocery Shopping",
          "type": "EXPENSE",
          "amount": 150.75
        },
        {
          "date": "2024-10-10",
          "description": "Electric Bill",
          "type": "EXPENSE",
          "amount": 100.00
        },
        {
          "date": "2024-10-15",
          "description": "Restaurant",
          "type": "EXPENSE",
          "amount": 75.50
        },
        {
          "date": "2024-10-20",
          "description": "Gas Station",
          "type": "EXPENSE",
          "amount": 50.00
        }
      ]
    }
  }
}
```

**Error Response Example** (400):
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid month or year"
  }
}
```

---