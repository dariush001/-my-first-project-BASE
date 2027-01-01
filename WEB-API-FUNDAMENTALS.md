

# Web API Fundamentals

## 1. What Is an API?

An Application Programming Interface (API) allows different software applications to communicate with each other.

Web APIs commonly allow applications to exchange data over HTTP.

## 2. What Is REST?

REST is an architectural style used to design web services.

Common HTTP methods include:

- `GET`: Retrieve data.
- `POST`: Create data.
- `PUT`: Replace a resource.
- `PATCH`: Update part of a resource.
- `DELETE`: Remove a resource.

## 3. Making a GET Request

JavaScript provides `fetch()` for making HTTP requests.

```javascript
async function getUsers() {
  const response = await fetch(
    "https://jsonplaceholder.typicode.com/users"
  );

  if (!response.ok) {
    throw new Error("Could not retrieve users");
  }

  return response.json();
}

getUsers()
  .then(users => console.log(users))
  .catch(error => console.error(error));
```

## 4. Understanding Status Codes

Common HTTP status codes include:

- `200`: OK
- `201`: Created
- `400`: Bad Request
- `401`: Unauthorized
- `403`: Forbidden
- `404`: Not Found
- `500`: Internal Server Error

## 5. JSON Responses

Many APIs return data in JSON format.

```json
{
  "id": 1,
  "name": "Alex",
  "role": "Developer"
}
```

## 6. API Best Practices

- Check response status codes.
- Handle network errors.
- Validate received data.
- Protect API credentials.
- Follow the API documentation.
- Respect rate limits.

## 7. Practice

Use a free public API to retrieve a list of items and display their names on a webpage.

