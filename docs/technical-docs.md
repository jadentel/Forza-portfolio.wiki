# Technical Documentation

## Running the application
### Installation
This application is built around docker and docker-compose. Thus you will require to have docker installed on your machine. You can find the installation instructions for docker [here](https://docs.docker.com/get-docker/). Then install docker compose by following the instructions [here](https://docs.docker.com/compose/install/).

With docker installed run the following
```bash
docker-compose up
```
This will start the application and you can access it on `http://localhost:3000`

Furthermore, in case you want to run only the backend or frontend you can run the following commands
```bash
docker-compose up flask-api

docker-compose up nextjs-app
```

## Fronted (React/Next.js)

It is REALLY important for state changing requests (log in, upload route) forms to include the hidden 'csrf_token'
All of the server actions will validate it, using schemas from zod library (in the very near future)

- [Contributing Guide](contributing)

The api spec is currently WIP...

## API Documentation

### Security

We will need to refresh our secret token (or api key) every so often for security reasons.

We also have to look at rate limiting our frontend.

---

The Flask server hosts an API which the nextjs fronted uses. We will describe the specification here.
All the requests are POST requests and have 3 headers:
```
{
    Content-Type : application/json,
    Accept       : application/json,
    APIKey       : Our secret key to authenticate nextjs (TODO: make this an env variable?)
}
```

And the responses are guaranteed to return at least an appropiat message back, for example
```json
{
    "message" : "Login Successful"
}
```

Wrong api keys should return this error:

```json
{
    "message" : "Not authenticated"
}, 401
```

Bad requests should return this error:

```json
{
    "message" : "Bad request"
}, 400
```

Any other errors should return this:

```json
{
    "message" : "An error occured"
}, 500
```

Values should be copied exactly, unless encapsulated by `__Underscores__`. This implies it is variable,
and more info on it will be provided per example, but they are straight forward.

The spec will be described as follows:

### Title: ROUTE

**REQUEST**

```json
{
    "hello" : "world"
}
```

**RESPONSE**

```json
{
    "message" : "OK"
}, STATUS_CODE
```

_Description on how to calculate the response_

---

### Login: `/api/login`

**REQUEST**

```json
{
    "username"    : "__username__",
    "password"    : "__password__",
    "forceLogout" : false | true
}
```

**RESPONSE**

```json
{   // Success
    "message"   : "User session created",
    "sessionID" : "__sessionId__"
}, 201,

{   // Success
    "message"   : "User already logged in",
    "sessionID" : ""
}, 200,

{   // Failure
    "message " : "User doesnt exist",
    "sessionID" : ""
}, 404
```

When the flask server recieves this request, it should check the username and password. If username/password is incorrect, it should
return the error object.

If the user is already logged in:
- If `forceLogout` was false, return the second response. This is to display a propmpt saying that the user will be logged out.
- If `forceLogout` was true, delete the old token, regenerate it and return the first result

If the user is not logged in, only the first and third responses are applicable, `forceLogout` doesn't matter.

On the event of a successful login, the flask server should create `sessionId` and `csrfToken`s in the `Sessions` table
with cryptographic random numbers.

### Sign Up: `api/signup`

**REQUEST**

```json
{
    "username" : "__username__",
    "password" : "__password__",
    "email"    : "__email__",
    "firstName": "__firstName__",
    "lastName" : "__lastName__",
}
```

**RESPONSE**

```json
{   // Success
    "message" : "User created successfully"
}, 201

{   // Failure
    "message" : "User with email already exists"
}, 409

{   // Invalid data provided
    "message" : "Invalid details"
}, 422
```

Upon recieving this request, we should create a new user with the details provided.
