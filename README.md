# CRUD REST API & Postman Automation Testing

## Overview

This project demonstrates CRUD (Create, Read, Update and Delete) operations using a REST API. Postman is used to send HTTP requests and test API responses manually and through automated test scripts.

## Features

- Create new records using POST.
- Retrieve records using GET.
- Update existing records using PUT.
- Delete records using DELETE.
- Test API endpoints using Postman.
- Automate CRUD testing using Postman scripts and Collection Runner.
- Optionally run automated tests from the terminal using Newman.

## Tools and Technologies

- REST API
- Postman
- JSON
- Git and GitHub
- JavaScript (Postman test scripts)
- Newman (optional command-line runner)

## API Endpoints

The following are example endpoints for a CRUD API. Replace `/api/items` with the actual resource path used in your backend.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/items` | Retrieve all records |
| GET | `/api/items/{id}` | Retrieve a record by ID |
| POST | `/api/items` | Create a new record |
| PUT | `/api/items/{id}` | Update an existing record |
| DELETE | `/api/items/{id}` | Delete a record |

## Example Request Body

For POST and PUT requests, select **Body > raw > JSON** in Postman. An example body is:

```json
{
  "name": "Sample Item"
}
```

Use the fields required by your actual API.

## How to Run and Test

1. Download or clone this repository.
2. Start the backend server using its project-specific startup command.
3. Open Postman and click **Import**.
4. Select the exported `.postman_collection.json` file included in the repository.
5. Configure the base URL to match your running server.
6. Send the POST, GET, PUT and DELETE requests to test CRUD operations.

## CRUD API Automation

Configure requests in a Postman collection in the following order. The paths and expected status codes are examples; adjust them to your backend.

| Step | Request | Automated validation |
| --- | --- | --- |
| 1 | POST `/api/items` | Verify 201 and save the created ID |
| 2 | GET `/api/items/{{itemId}}` | Verify 200 and matching ID |
| 3 | PUT `/api/items/{{itemId}}` | Verify 200 and updated name |
| 4 | DELETE `/api/items/{{itemId}}` | Verify 200 or 204 |
| 5 | GET `/api/items/{{itemId}}` | Verify 404 after deletion |

Set a collection variable named `baseUrl` to the running server URL. Use URLs such as `{{baseUrl}}/api/items`. Add the following example scripts under **Scripts > Post-response** for each request.

### Create (POST)

```javascript
pm.test("Record created", function () {
    pm.response.to.have.status(201);
    const data = pm.response.json();
    pm.expect(data.id).to.exist;
    pm.collectionVariables.set("itemId", data.id);
});
```

### Read (GET)

```javascript
pm.test("Record retrieved", function () {
    pm.response.to.have.status(200);
    pm.expect(String(pm.response.json().id))
        .to.eql(String(pm.collectionVariables.get("itemId")));
});
```

### Update (PUT)

Send a JSON body containing `"name": "Updated Item"` and any other required fields.

```javascript
pm.test("Record updated", function () {
    pm.response.to.have.status(200);
    pm.expect(pm.response.json().name).to.eql("Updated Item");
});
```

### Delete (DELETE)

```javascript
pm.test("Record deleted", function () {
    pm.expect(pm.response.code).to.be.oneOf([200, 204]);
});
```

### Verify deletion (GET)

```javascript
pm.test("Deleted record is not found", function () {
    pm.response.to.have.status(404);
});
```

## Run Automated Tests

### Using Postman Collection Runner

1. Start the backend server and import the collection.
2. Configure the `baseUrl` collection variable.
3. Select the collection and click **Run collection**.
4. Select the requests in CRUD order and run the collection.
5. Review passed and failed assertions in the test results.

### Using Newman (Optional)

Install Node.js and run:

```bash
npm install -g newman
newman run CRUD_API.postman_collection.json --env-var "baseUrl=http://localhost:3000"
```

Replace the filename and server URL as needed. If `baseUrl` is already configured in the collection, the override is optional. Newman returns a nonzero exit code when assertions fail, allowing integration with CI pipelines.

## Suggested Repository Structure

```text
CRUD-API-Automation/
├── README.md
├── CRUD_API.postman_collection.json
└── backend/  (if applicable)
```

Do not commit credentials, API keys, or access tokens. Export the collection after adding the automation scripts. The scripts above are examples and have not been verified against a specific backend.

## Common HTTP Status Codes

| Status Code | Meaning |
| --- | --- |
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 404 | Not Found |
| 500 | Internal Server Error |

Actual response codes depend on the backend implementation.

## Learning Outcomes

- Understanding REST API architecture and HTTP methods.
- Performing CRUD operations.
- Sending JSON requests and testing responses in Postman.
- Managing and sharing projects using GitHub.
- Automating API tests, validating responses and chaining requests.

## Conclusion

This project provides practical experience in REST API development and testing using Postman.
