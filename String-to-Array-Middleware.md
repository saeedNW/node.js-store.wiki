# String to Array Middleware Documentation

## Overview

This document provides documentation for the `string.to.array.middleware.js` file, which contains the `stringToArray` middleware function. This middleware is designed to convert a specified field in the request into an array. It provides flexibility by allowing you to specify the location of the string input (body, params, or query).

## Middleware Function

### 1. `stringToArray`

#### Description

This middleware function converts a specified field in the request into an array based on certain delimiters. It is particularly useful when dealing with input strings that represent multiple values. The delimiters used are '#' and ','.

#### Parameters

- `field` (String): The field in the request to be converted to an array.
- `location` (String, Default: 'body'): The location of the string input ('body', 'params', or 'query').

#### Returns

A middleware function that can be used in an Express route.

#### Usage

```javascript
const stringToArrayMiddleware = require('./string.to.array.middleware');

// Convert 'tags' field in the request to an array
app.post('/create', stringToArrayMiddleware.stringToArray('tags'), (req, res) => {
    // Access req.body.tags as an array
    const tagsArray = req.body.tags;
    // Continue with route logic
});
```

## Implementation Details

- **Field Existence Check**: Checks if the specified field exists in the request.
- **String Conversion**: If the field exists and is a string, it converts it into an array based on '#' and ',' delimiters.
- **Array Trimming**: If the field is already an array, it trims each item in the array.
- **Default Empty Array**: If the field is not present, it sets it to an empty array.

## Example Usage

```javascript
const express = require('express');
const stringToArrayMiddleware = require('./string.to.array.middleware');

const app = express();

// Convert 'genres' field in the request body to an array
app.post('/movie', stringToArrayMiddleware.stringToArray('genres'), (req, res) => {
    // Access req.body.genres as an array
    const genresArray = req.body.genres;
    // Continue with route logic
});
```

---

*Note: Ensure that the specified field exists in the appropriate location (body, params, or query) of the request for this middleware function to work as intended.*