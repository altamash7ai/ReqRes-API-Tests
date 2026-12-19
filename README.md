# ReqRes API Tests (Postman)

Postman collection with automated tests for https://reqres.in, made for the ZACFF QA Tester Intern task (Part 4).

## Files

- `ReqResApiTest.postman_collection.json`: the collection (2 requests, each with test scripts)

## Setup

1. Import the collection into Postman (**Import → select the JSON file**).
2. Open the collection → **Variables** and set:

   | Variable | Value |
   |----------|-------|
   | `base` | `https://reqres.in` |
   | `api_key` | your free key from https://app.reqres.in/?next=/api-keys |

3. Run it with **Run collection**.

## Run with Newman (command line)

```bash
npm install -g newman
newman run postman/ReqResApiTest.postman_collection.json --env-var base=https://reqres.in --env-var api_key=YOUR_KEY
```

## What is tested

### GET - Get data (`{{base}}/api/users?page=2`)

| Check | Type |
|-------|------|
| Status code is 200 | Status |
| Content-Type is `application/json` | Header |
| Response time is under 2000 ms | Performance |
| `page`, `per_page`, `total`, `total_pages` exist and are numbers; `page` equals 2 | Body shape and types |
| `data` is a non-empty array | Body shape |
| Every user has a numeric `id`, a valid `email`, non-empty `first_name` and `last_name`, and an `avatar` URL | Field types and format |

### POST - Post data (`{{base}}/api/users`)

Body: `{"name": "morpheus", "job": "leader"}`

| Check | Type |
|-------|------|
| Status code is 201 Created | Status |
| Content-Type is `application/json` | Header |
| Response time is under 2000 ms | Performance |
| `name` and `job` in the response match what was sent | Body content |
| `name`, `job` and `createdAt` are strings | Field types |
| `id` exists and is not empty | Body shape |

## Notes

- reqres.in now asks for a free API key (`x-api-key` header). Add this header to each request: `x-api-key: {{api_key}}`.
- reqres.in is a mock API: it returns the data you send without saving it, and it does not validate POST bodies.
- Do not commit your real API key. Keep it in a collection variable and leave the value empty before exporting.
