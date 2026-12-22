# Experiment 8 - REST API Testing with Postman and Docker

## Aim

To perform REST API operations using Postman and Docker and validate HTTP responses using test scripts.

## Requirements

- Docker Desktop
- Postman Desktop
- Windows PowerShell or CMD

## Procedure

### Step 1 - Pull Docker Image

Start Docker Desktop and run:

```powershell
docker pull anilkumarbh/abh-json:1.0
docker images
```

### Step 2 - Run the Docker Container

```powershell
docker run -d --name devops-api -p 4000:3000 anilkumarbh/abh-json:1.0
docker ps
```

Open http://localhost:4000/posts in your browser. It should display the initial JSON record. Port 4000 on the PC maps to port 3000 in the container.

### Step 3 - Test APIs in Postman

Open Postman Desktop. For each request, select the method, enter the URL, and add the test script under **Scripts → Post-response** (or **Tests** in older versions). Click **Send** and check the test results.

## 1. POST - Create a Post

**URL**

```text
http://localhost:4000/posts
```

**Body → raw → JSON**

```json
{
  "title": "DevOps Lab Exam",
  "body": "Testing POST via Docker",
  "userId": 1
}
```

**Test Script**

```javascript
pm.test("Status 201", () => pm.response.to.have.status(201));
pm.test("Check Title", () =>
  pm.expect(pm.response.json().title).to.eql("DevOps Lab Exam"));
```

Expected output - **201 Created**, 2/2 tests passed.

Note the ID returned in the response. The following requests assume ID `2`. Replace it if your response differs.

## 2. GET - Retrieve All Posts

**URL**

```text
http://localhost:4000/posts
```

**Test Script**

```javascript
pm.test("Status 200", () => pm.response.to.have.status(200));
```

Expected output - **200 OK**, 1/1 tests passed.

## 3. GET - Retrieve One Post

**URL**

```text
http://localhost:4000/posts/2
```

**Test Script**

```javascript
pm.test("Status 200", () => pm.response.to.have.status(200));
pm.test("Check Title", () =>
  pm.expect(pm.response.json().title).to.eql("DevOps Lab Exam"));
```

Expected output - **200 OK**, 2/2 tests passed.

## 4. PUT - Update a Post

**URL**

```text
http://localhost:4000/posts/2
```

**Body → raw → JSON**

```json
{
  "title": "Updated Local Post",
  "body": "Updated via PUT",
  "userId": 1
}
```

**Test Script**

```javascript
pm.test("Status 200", () => pm.response.to.have.status(200));
pm.test("Check Update", () =>
  pm.expect(pm.response.json().title).to.eql("Updated Local Post"));
```

Expected output - **200 OK**, 2/2 tests passed.

## 5. DELETE - Delete a Post

**URL**

```text
http://localhost:4000/posts/2
```

**Test Script**

```javascript
pm.test("Status 200", () => pm.response.to.have.status(200));
```

Expected output - **200 OK**, 1/1 tests passed.

## 6. GET - Verify Deletion

**URL**

```text
http://localhost:4000/posts/2
```

**Test Script**

```javascript
pm.test("Status 404", () => pm.response.to.have.status(404));
```

Expected output - **404 Not Found**, 1/1 tests passed.

## 7. Demonstrate a Failed Test

Create another post using POST if the original has already been deleted. Repeat PUT using the new ID and the body above. Change the title validation to:

```javascript
pm.test("Check Update", () =>
  pm.expect(pm.response.json().title).to.eql("Wrong Title"));
```

Expected output - **FAIL** because the actual title is `Updated Local Post`. Screenshot the failure and restore the correct test.

## Expected Results

| Request | Status | Tests Passed |
|---|---|---|
| POST /posts | 201 Created | 2/2 |
| GET /posts | 200 OK | 1/1 |
| GET /posts/2 | 200 OK | 2/2 |
| PUT /posts/2 | 200 OK | 2/2 |
| DELETE /posts/2 | 200 OK | 1/1 |
| GET /posts/2 after deletion | 404 Not Found | 1/1 |

Save screenshots of each request's test results.

## Docker Cleanup

```powershell
docker rm -f devops-api
```

### Reset the API

To start again with fresh data:

```powershell
docker run -d --name devops-api -p 4000:3000 anilkumarbh/abh-json:1.0
```

### Troubleshooting

- **Connection refused** - Check the container using `docker ps`.
- **Port already allocated** - Check port 4000 using `netstat -ano | findstr :4000`.
- **404 on DELETE** - Verify the ID using GET /posts.
- **Empty request body** - Select Body → raw → JSON in Postman.
- **Container logs** - Run `docker logs devops-api`.

## Result

Successfully performed POST, GET, PUT, and DELETE operations using Postman and Docker. Validated HTTP status codes and response data using Postman test scripts.
