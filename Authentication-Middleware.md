# Authentication Middleware Documentation

## Overview

This document provides documentation for the `auth.middleware.js` file, which contains middleware functions for user authentication in the `node.js-store` application. These middleware functions are used to check if a user is logged in (`checkLogin`) and to control access to the login page (`checkAccessLogin`). The middleware leverages the `userModel` from the `app/models` module for user information.

## Middleware Functions

### 1. `checkLogin`

#### Description

This middleware function checks if a user is logged in by inspecting the request for a valid authentication token. If a valid token is found, it retrieves the associated user from the database and sets it in the request object (`req.user`). If no token or user is found, it renders the login page with an error message.

#### Parameters

- `req` (Express Request Object): The Express request object.
- `res` (Express Response Object): The Express response object.
- `next` (Function): The Express next middleware function.

#### Usage

```javascript
const authMiddleware = require('./auth.middleware');

app.get('/dashboard', authMiddleware.checkLogin, (req, res) => {
    // Accessible only if the user is logged in
    res.render('pages/dashboard', { user: req.user });
});
```

### 2. `checkAccessLogin`

#### Description

This middleware function checks if a user has access to the login page by examining the request for a valid authentication token. If a valid token is found, it retrieves the associated user from the database. If the user exists, it redirects to the support page; otherwise, it proceeds to the next middleware.

#### Parameters

- `req` (Express Request Object): The Express request object.
- `res` (Express Response Object): The Express response object.
- `next` (Function): The Express next middleware function.

#### Usage

```javascript
const authMiddleware = require('./auth.middleware');

app.get('/login', authMiddleware.checkAccessLogin, (req, res) => {
    // Accessible only if the user is not logged in
    res.render('pages/login');
});
```

## Implementation Details

- **User Model**: The middleware uses the `userModel` from the `app/models` module to interact with the user data in the database.
- **Token Retrieval**: Tokens are retrieved from signed cookies in the request (`req.signedCookies["authorization"]`).
- **User Exclusion**: Sensitive user information (e.g., password, basket, products, courses) is excluded when querying the database.

## Error Handling

Any errors that occur during the execution of these middleware functions are passed to the next middleware for handling.

## Example Usage

```javascript
const express = require('express');
const authMiddleware = require('./auth.middleware');

const app = express();

// Use the checkLogin middleware for routes that require authentication
app.get('/dashboard', authMiddleware.checkLogin, (req, res) => {
    res.render('pages/dashboard', { user: req.user });
});

// Use the checkAccessLogin middleware for routes that should be accessible only if the user is not logged in
app.get('/login', authMiddleware.checkAccessLogin, (req, res) => {
    res.render('pages/login');
});
```

---

*Note: Ensure that the `userModel` is properly defined and accessible in the application for these middleware functions to work as intended.*