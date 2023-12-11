# Verify Access Token Middleware Documentation

## Overview

This document provides documentation for the `verify.access.token.middleware.js` file, which contains middleware functions related to user access token verification. The file includes functions for verifying access tokens (`accessTokenVerification` and `graphqlAccessTokenVerification`), checking user roles (`checkRole`), and extracting access tokens from request headers (`getToken`). These functions contribute to securing routes and controlling access based on user authentication and roles.

## Middleware Functions

### 1. `accessTokenVerification`

#### Description

This middleware function verifies the user access token from the request headers. It decodes the token, extracts the phone number from the payload, and retrieves user data from the database. The user data is then added to the request object for subsequent middleware and route handlers.

#### Parameters

- `req` (Express Request Object): The Express request object.
- `res` (Express Response Object): The Express response object.
- `next` (Function): The Express next middleware function.

#### Usage

```javascript
const verifyTokenMiddleware = require('./verify.access.token.middleware');

app.get('/secured-route', verifyTokenMiddleware.accessTokenVerification, (req, res) => {
    // Accessible only if the user access token is valid
    res.render('pages/secured');
});
```

### 2. `graphqlAccessTokenVerification`

#### Description

This middleware function is designed for GraphQL environments where there is no direct access to the `next` function. It performs the same verification steps as `accessTokenVerification` but returns the user data directly.

#### Parameters

- `context` (GraphQL Context Object): The GraphQL context object.

#### Usage

```javascript
const verifyTokenMiddleware = require('./verify.access.token.middleware');

const resolvers = {
    Query: {
        getUserInfo: async (parent, args, context, info) => {
            // Accessible only if the user access token is valid
            return verifyTokenMiddleware.graphqlAccessTokenVerification(context);
        },
    },
};
```

### 3. `checkRole`

#### Description

This middleware function checks if the user has a specific role required for accessing certain routes. If the user's role matches the given role, access is granted; otherwise, a Forbidden error is thrown.

#### Parameters

- `role` (String): The role that the user needs to access certain routes.

#### Returns

A middleware function that can be used in an Express route.

#### Usage

```javascript
const verifyTokenMiddleware = require('./verify.access.token.middleware');

app.get('/admin-panel', verifyTokenMiddleware.accessTokenVerification, verifyTokenMiddleware.checkRole('admin'), (req, res) => {
    // Accessible only if the user has the 'admin' role
    res.render('admin/panel');
});
```

### 4. `getToken`

#### Description

This function extracts the user access token from the request headers, ensuring it is a valid Bearer token.

#### Parameters

- `headers` (Object): The request headers.

#### Returns

The user access token.

#### Usage

```javascript
const verifyTokenMiddleware = require('./verify.access.token.middleware');

app.get('/some-route', (req, res) => {
    try {
        const token = verifyTokenMiddleware.getToken(req.headers);
        // Use the token for further processing
        // ...
    } catch (error) {
        // Handle unauthorized error
        // ...
    }
});
```

## Error Handling

Errors, such as unauthorized or forbidden access, are appropriately handled using the `createHttpError` module.

## Example Usage

```javascript
const express = require('express');
const verifyTokenMiddleware = require('./verify.access.token.middleware');

const app = express();

// Use the accessTokenVerification middleware for routes that require a valid access token
app.get('/secured-route', verifyTokenMiddleware.accessTokenVerification, (req, res) => {
    // Accessible only if the user access token is valid
    res.render('pages/secured');
});

// Use the checkRole middleware for routes that require a specific user role
app.get('/admin-panel', verifyTokenMiddleware.accessTokenVerification, verifyTokenMiddleware.checkRole('admin'), (req, res) => {
    // Accessible only if the user has the 'admin' role
    res.render('admin/panel');
});
```

---

*Note: Ensure that the required constants and modules are properly defined in the application for these middleware functions to work as intended.*