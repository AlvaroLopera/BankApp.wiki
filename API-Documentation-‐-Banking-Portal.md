# API Documentation - Banking Portal

## Introduction
The Banking Portal API facilitates various banking operations, including account management, fund transfers, and transaction tracking. This document offers comprehensive insights into each API endpoint, encompassing request parameters, response structures, authentication requisites, error handling mechanisms, and status codes.

## Authentication
API endpoints necessitate bearer token authentication. Users must acquire a valid access token and incorporate it into the request header's "Authorization" field with the "Bearer" scheme to access secured endpoints.

## Base URL
[http://localhost:8180](http://localhost:8180)

## 1. Account Endpoints

### 1.1. Check PIN Creation
- **Endpoint:** `/api/account/pin/check`
- **Method:** GET
- **Authorization:** Bearer Token
- **Request Body:** None
- **Description:** Verifies whether a PIN has been established for the user's account.
- **Response:**
  - **Status Code:** 200 OK
  - **Body:**
    ```json
    {
        "hasPIN": true,
        "msg": "PIN Created"
    }
    ```
    or
    ```json
    {
        "hasPIN": false,
        "msg": "Pin Not Created"
    }
    ```
- **Possible Status Codes:**
  - 200 OK: PIN status successfully retrieved.
  - 401 Unauthorized: User not authenticated. Ensure inclusion of a valid bearer token in the request header.

### 1.2. Create PIN
- **Endpoint:** `/api/account/pin/create`
- **Method:** POST
- **Authorization:** Bearer Token
- **Request Body:**
  ```json
  {
      "pin": "1234",
      "password": "secretpassword1"
  }
  ```
- **Description:** Initiates a new PIN for the user's account.
- **Response:**
  - **Status Code:** 200 OK
  - **Body:**
    ```json
    {
        "msg": "PIN created successfully"
    }
    ```
- **Possible Status Codes:**
  - 200 OK: PIN successfully created.
  - 400 Bad Request: Missing or invalid request body.
  - 401 Unauthorized: User not authenticated or provided password is incorrect. Ensure inclusion of a valid bearer token in the request header.
  - 404 Not Found: User's account not found.

### 1.3. Update PIN
- **Endpoint:** `/api/account/pin/update`
- **Method:** POST
- **Authorization:** Bearer Token
- **Request Body:**
  ```json
  {
      "oldPin": "4321",
      "newPin": "1234",
      "password": "secretpassword1"
  }
  ```
- **Description:** Modifies the existing PIN for the user's account.
- **Response:**
  - **Status Code:** 200 OK
  - **Body:**
    ```json
    {
        "msg": "PIN updated successfully"
    }
    ```
- **Possible Status Codes:**
  - 200 OK: PIN successfully updated.
  - 400 Bad Request: Missing or invalid request body.
  - 401 Unauthorized: User not authenticated, provided password is incorrect, or old PIN is incorrect. Ensure inclusion of a valid bearer token in the request header.
  - 404 Not Found: User's account not found.

### 1.4. Withdraw
- **Endpoint:** `/api/account/withdraw`
- **Method:** POST
- **Authorization:** Bearer Token
- **Request Body:**
  ```json
  {
      "amount": 10.0,
      "pin": "4321"
  }
  ```
- **Description:** Deducts the specified amount from the user's account.
- **Response:**
  - **Status Code:** 200 OK
  - **Body:**
    ```json
    {
        "msg": "Cash withdrawn successfully"
    }
    ```
- **Possible Status Codes:**
  - 200 OK: Cash withdrawal successful.
  - 400 Bad Request: Missing or invalid request body, or insufficient balance.
  - 401 Unauthorized: User not authenticated or provided PIN is incorrect. Ensure inclusion of a valid bearer token in the request header.
  - 404 Not Found: User's account not found.

### 1.5. Deposit
- **Endpoint:** `/api/account/deposit`
- **Method:** POST
- **Authorization:** Bearer Token
- **Request Body:**
  ```json
  {
      "amount": 100.0,
      "pin": "4321"
  }
  ```
- **Description:** Credits the specified amount into the user's account.
- **Response:**
  - **Status Code:** 200 OK
  - **Body:**
    ```json
    {
        "msg": "Cash deposited successfully"
    }
    ```
- **Possible Status Codes:**
  - 200 OK: Cash deposit successful.
  - 400 Bad Request: Missing or invalid request body.
  - 401 Unauthorized: User not authenticated or provided PIN is incorrect. Ensure inclusion of a valid bearer token in the request header.
  - 404 Not Found: User's account not found.

### 1.6. Fund Transfer
- **Endpoint:** `/api/account/fund-transfer`
- **Method:** POST
- **Authorization:** Bearer Token
- **Request Body:**
  ```json
  {
      "amount": 10.0,
      "pin": "4321",
      "targetAccountNumber": "556704"
  }
  ```
- **Description:** Transfers the specified amount to another user's account.
- **Response:**
  - **Status Code:** 200 OK
  - **Body:**
    ```json
    {
        "msg": "Fund transferred successfully"
    }
    ```
- **Possible Status Codes:**
  - 200 OK: Fund transfer successful.
  - 400 Bad Request: Missing or invalid request body, or insufficient balance.
  - 401 Unauthorized: User not authenticated or provided PIN is incorrect. Ensure inclusion of a valid bearer token in the request header.
  - 404 Not Found: User's source or target account not found.

### 1.7. Transactions
- **Endpoint:** `/api/account/transactions`
- **Method:** GET
- **Authorization:** Bearer Token
- **Description:** Retrieves the list of transactions for the user's account.
- **Response:**
  - **Status Code:** 200 OK
  - **Body:** List of transaction objects.
- **Possible Status Codes:**
  - 200 OK: List of transactions successfully retrieved.
  - 401 Unauthorized: User not authenticated. Ensure inclusion of a valid bearer token in the request header.

### 1.8. Account Details
- **Endpoint:** `/api/dashboard/account`
- **Method:** GET
- **Authorization:** Bearer Token
- **Description:** Retrieves details of the user's account.
- **Response:**
  - **Status Code:** 200 OK
  - **Body:** Account details object.
- **Possible Status Codes:**
  - 200 OK: Account details successfully retrieved.
  - 401 Unauthorized: User not authenticated. Ensure inclusion of a valid bearer token in the request header.
  - 404 Not Found: User's account not found.

##

 2. User Endpoints

### 2.1. Register User
- **Endpoint:** `/api/users/register`
- **Method:** POST
- **Request Body:**
  ```json
  {
      "name": "Abhishek a",
      "password": "secretpassword2",
      "email": "jonoe@gmail.com",
      "address": "123 Main Street",
      "phone_number": "134566690"
  }
  ```
- **Description:** Registers a new user with the provided details.
- **Response:**
  - **Status Code:** 200 OK
  - **Body:**
    ```json
    {
        "name": "Abhishek a",
        "email": "jonoe@gmail.com",
        "accountNumber": "236480",
        "IFSC_code": "[IFSC_CODE]",
        "branch": "[BRANCH]",
        "account_type": "[ACCOUNT_TYPE]"
    }
    ```
- **Possible Status Codes:**
  - 200 OK: User successfully registered.
  - 400 Bad Request: Missing or invalid request body.
  - 404 Not Found: User's account not found.

### 2.2. Get User Details
- **Endpoint:** `/api/dashboard/user`
- **Method:** GET
- **Authorization:** Bearer Token
- **Description:** Retrieves details of the authenticated user.
- **Response:**
  - **Status Code:** 200 OK
  - **Body:** User details object.
- **Possible Status Codes:**
  - 200 OK: User details successfully retrieved.
  - 401 Unauthorized: User not authenticated. Ensure inclusion of a valid bearer token in the request header.
  - 404 Not Found: User's account not found.

### 2.3. Login
- **Endpoint:** `/api/users/login`
- **Method:** POST
- **Request Body:**
  ```json
  {
      "accountNumber": "236480",
      "password": "secretpassword2"
  }
  ```
- **Description:** Logs in the user with the provided account number and password.
- **Response:**
  - **Status Code:** 200 OK
  - **Body:**
    ```json
    {
        "token": "[JWT_TOKEN]"
    }
    ```
- **Possible Status Codes:**
  - 200 OK: Login successful, JWT token provided in the response body.
  - 400 Bad Request: Missing or invalid request body.
  - 401 Unauthorized: Incorrect account number or password provided.
  - 404 Not Found: User's account not found.

## Error Handling
The API incorporates global exception handling for the following scenarios:
- **NotFoundException:** Returns 404 Not Found with an error message.
- **UnauthorizedException:** Returns 401 Unauthorized with an error message.
- **InsufficientBalanceException:** Returns 400 Bad Request with an error message.

Please note that while this API documentation offers an overview of available endpoints, request parameters, and response structures, detailed error messages and possible response data should be included for a comprehensive understanding of the API.
