# Permission Guard Middleware Documentation

## Overview

This document provides documentation for the `permission.guard.middleware.js` file, which contains the `permissionGuard` middleware function. The middleware is designed to check if a user has the required permissions to access a particular route. It leverages the `adminRole` and associated permissions of the user to determine access.

## Middleware Function

### 1. `permissionGuard`

#### Description

This middleware function checks if a user has the required permissions for accessing a route. It validates the user's permissions based on their `adminRole` and associated permissions. If the user has the required permission or full access, the middleware allows access to the route; otherwise, it throws a Forbidden error.

#### Parameters

- `requiredPermissions` (Array): An array of required permissions for accessing the route.

#### Returns

A middleware function that can be used in an Express route.

#### Usage

```javascript
const permissionGuardMiddleware = require('./permission.guard.middleware');
const { permissionConstants } = require('app/utils/constants');

app.get('/admin/dashboard', permissionGuardMiddleware.permissionGuard([permissionConstants.READ]), (req, res) => {
    // Accessible only if the user has the 'READ' permission
    res.render('admin/dashboard');
});
```

## Implementation Details

- **User Information**: Retrieves user information from the request and populates it with the `adminRole`.
- **Role Permissions**: Populates the `adminRole` with its associated permissions.
- **Required Permissions Check**: Compares the user's permissions with the required permissions for the route.
- **Full Access**: If the user has full access (`permissionConstants.fullAccess`), they are granted access to the route.
- **Error Handling**: Throws a Forbidden error if the user does not have the required permission.

## Example Usage

```javascript
const express = require('express');
const permissionGuardMiddleware = require('./permission.guard.middleware');
const { permissionConstants } = require('app/utils/constants');

const app = express();

// Use the permissionGuard middleware for routes that require specific permissions
app.get('/admin/dashboard', permissionGuardMiddleware.permissionGuard([permissionConstants.READ]), (req, res) => {
    // Accessible only if the user has the 'READ' permission
    res.render('admin/dashboard');
});
```

---

*Note: Ensure that the required permissions and constants are properly defined in the application for these middleware functions to work as intended.*