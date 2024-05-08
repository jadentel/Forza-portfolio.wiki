# Task List
This list is of all the api endpoints that need to be implemented:
- [x] User API TESTED
	- [x] User ID
	- [x] User Info
	- [x] Update User Info
	- [x] User Friend Request
	- [x] User Friend Accept
	- [x] User Friend Remove
	- [x] User Friend Reject Request
- [x] Subscription API TESTED
	- [x] Subscribe
	- [x] Unsubscribe
        - [ ] Stripe
- [x] Authentication API TESTED
	- [x] Login
	- [x] Register
	- [x] Session
        - [x] Log out
- [x] Activity API 
	- [x] Get Activities
    - [ ] Get Feed
	- [x] Get Single Activity
	- [x] Get GPX String
	- [x] Get GPX String
	- [x] Upload GPX
- [x] Plan API TESTED
	- [x] Create Plan
	- [x] Remove Plan
	- [x] List Plan IDs
	- [x] Get Plan
- [x] Admin API TESTED
	- [x] Get user data
	- [x] Get fininancial Data

# Technical Documentation

- [Contributing Guide](contributing)

> :warning: **Warning!** Ensure to read the following security documentation before continuing. [Security](#security)

  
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

The api spec is currently WIP...
	
## API Documentation
### Quick Links to the API
- [User API](#user-api)
- [Subscription API](#subscription-api)
- [Authentication API](#authentication-api)
- [Plan API](#plan-api)
- [Activity API](#activity-api)
- [Admin API](#admin-api-endpoints)

### Security

Store your api keys inside the .env file for the respective project (server/client). This file is in the gitignore for security reasons, so you will need to create the file yourself. The flask api key should be stored with the name `SECRET_KEY`.

We will need to refresh our secret token (or api key) every so often for security reasons.

We also have to look at rate limiting our frontend.

The flask server should always validate and verify the input, remember to never trust user input!

---

The Flask server hosts an API which the nextjs fronted uses. We will describe the specification here.
All requests have 3 headers:
```
{
    Content-Type : application/json,
    Accept       : application/json,
    APIKey       : Our secret key to authenticate nextjs (TODO: make this an env variable?)
}
```

And the responses are guaranteed to return at least an appropiate message back, for example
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

### Template for the API Specification
The specification will be in the following format:

#### Title: ROUTE

**REQUEST : METHOD**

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

### User API
- [User ID](#user-id--apiuserid)
- [User Info](#user-info--apiuserinfo)
- [User Update Info](#user-info--apiupdateuserinfo)
- [User Friend Request](#user-info--apiuserfriendrequest)
- [User Friend Accept](#user-info--apiuserfriendaccept)
- [User Friend Remove](#user-info--apiuserfriendremove)
#### User ID : `api/user/id`

**REQUEST : POST**

```json
{
    "sessionID" : "__sessionID__"
}
```

**RESPONSE**

```json
{
    "message" : "Success",
    "userID" : "__userID__"
}

{
    "message" : "Session not found",
    "userID" : ""
}
```

#### User info : `/api/user/info`

**REQUEST : POST**

```json
{
    "userID" : "__userID__"
}
```

**RESPONSE**

```json
{
    "message" : "Success",
    "user" : {
        "userID" : "__id__",
        "username" : "__username__",
        "firstName" : "__firstName__",
        "lastName" : "__lastName__",
        "email" : "__email",
        "bio" : "__bio__",
        "planID" : "__planID__",
        "friends" : [__firendsUserIDs],
        "friendRequests":  [__UserIDs__]
    }
}, 201

{
    "message" : "User not found",
    "user" : {}
}, 404
```
#### User info : `/api/user/update`

**REQUEST : POST**

```json
{
    "userID" : "__userID__",
    "newPassword" : "__newPassword__",
    "bio" : "__bio__",
    "firstName" : "__firstName__",
    "lastName" : "__lastName__",
}
```

**RESPONSE**

```json
{
    "message" : "Success"
}, 200

{
    "message" : "User not found"
}, 404
```

#### Search User : `/api/user/search`

**REQUEST : GET**

```json
{
    "username" : "__username__",
}
```

**RESPONSE**

```json
{
    "message" : "Success",
    "users" : [{
	     "userID": _userID_,
		 "username": _username_,
		 "firstName": _firstName_,
		 "lastName": _lastName_
	}],
}, 201

{
    "message" : "User not found",
    "user" : {}
}, 404
```

#### User info : `/api/user/firend/request`

**REQUEST : POST**

```json
{
    "from" : "__userID__",
    "to" : "__userID__",
}
```

**RESPONSE**

```json
{
    "message" : "Friend request sent"
}, 201

{
    "message" : "User not found",
}, 404

{
    "message": "Request already sent"
}, 409
```

If either `from` or `to` is an invalid user id, send the error response

#### User info : `/api/user/friend/accept`

**REQUEST : POST**

```json
{
    "from" : "__userID__",
    "to" : "__userID__",
}
```

**RESPONSE**

```json
{
    "message" : "Friend request accepted",
}, 201

{
    "message" : "User not found",
}, 404
```

If either `from` or `to` is an invalid user id, send the error response. This should remove the firend request

#### User info : `/api/user/friend/remove`

**REQUEST : POST**

```json
{
    "from" : "__userID__",
    "to" : "__userID__",
}
```

**RESPONSE**

```json
{
    "message" : "Friend removed"
}, 201

{
    "message" : "User not found",
}, 404
```

#### User info : `/api/user/friend/reject`

**REQUEST : POST**

```json
{
    "from" : "__userID__",
    "to" : "__userID__",
}
```

**RESPONSE**

```json
{
    "message" : "Friend request Rejected",
}, 201

{
    "message" : "User not found",
}, 404
```

### Subscription API
- [Subscribe](#subscribe--apisubscribe)
- [Unsubscribe](#subscribe--apiunsubscribe)
#### Subscribe : `api/subscribe`

**REQUEST : POST**

```json
{
    "userID" : "__userID__",
    "planID" : "__userID__"
}
```

**RESPONSE**

```json
{
    "message" : "Success"
}, 200

{
    "message" : "User not found",
}, 404

{
    "message" : "Plan not found",
}, 404

{
    "message" : "User already has an active subscription",
}, 400

```

After subscribing successfully, make sure to update the expiriry date on the db for the subscription!

#### Subscribe : `api/unsubscribe`

**REQUEST : POST**

```json
{
    "userID" : "__userID__",
}
```

**RESPONSE**

```json
{
    "message" : "Success"
}, 200

{
    "message" : "User not found",
}, 404

{
    "message" : "User has no plan",
}, 404
```
#### Stripe : `api/stripe/register`

**REQUEST : POST**

```json
{
    "userID" : "__userID__",
    "planID" : "__planID__",
    "stripePaymentID" : "__stripePaymentId__"
}
```

**RESPONSE**

```json
{
    "message" : "Success"
}, 200

{
    "message" : "User not found",
}, 404

{
    "message" : "Plan not found",
}, 404
```

UserID is a unique column, if the same user tries to make a payment before completing, the previous stripePaymentID should be deleted and replaced with the new one.

### Authentication API
- [Login](#login--apilogin)
- [Register](#register--apiregister)
- [Session](#session--apicsrf)
- [Logout](#Logout)
#### Login: `/api/login`

**REQUEST : POST**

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
}, 404,

{   // Failure
    "message " : "Password is incorrect",
    "sessionID" : ""
}, 401
```

When the flask server recieves this request, it should check the username and password. If username/password is incorrect, it should
return the error object.

If the user is already logged in:
- If `forceLogout` was false, return the second response. This is to display a propmpt saying that the user will be logged out.
- If `forceLogout` was true, delete the old token, regenerate it and return the first result

If the user is not logged in, only the first and third responses are applicable, `forceLogout` doesn't matter.

On the event of a successful login, the flask server should create `sessionId` and `csrfToken`s in the `Sessions` table
with cryptographic random numbers. Session ID have a static expiry time of 24 hours.

#### Register: `api/register`

**REQUEST : POST**

```json
{
    "username" : "__username__",
    "password" : "__password__",
    "confirm_password" : "__confirm_password__",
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
    "message" : "Email or Username already exists"
}, 409

{   // Failure
    "message" : "Passwords do not match"
}, 400

{   // Failure
    "message" : "Invalid email format"
}, 400

{   // Failure
    "message" : "__help_message__"
}, 400
```

Upon recieving this request, we should create a new user with the details provided.
Make sure to validate the details. 
__help_message includes all input validation for emptiness



#### Session : `api/csrf`

**REQUEST : POST**

```json
{
    "sessionID" : "__sessionID__"
}
```

**RESPONSE**

```json
{   // Success
    "message" : "Success",
    "csrfToken" : "__csrfToken__"
}, 200

{   // Failure
    "message" : "Session doesn't exist",
    "csrfToken" : ""
}, 404

{   // Failure
    "message" : "Expired session id",
    "csrfToken" : ""
}, 404
```

This endpoint is responsible for returning the csrf token ascociated with a session. It will only return the csrf token if the session id is still in its validity period

#### Logout : `api/logout`

**REQUEST : POST**

```json
{
    "sessionID" : "__sessionID__"
}
```

**RESPONSE**

```json
{
    "message" : "Success"
}, 200

{
   "message" : "Session doesn't exist"
}, 404
```

### Activity API
- [Get Activities](#getting-activities-id--apiactivityids)
- [Remove Activities](#remove-activities--apiactivityremove)
- [Get Single Activity](#get-single-activity--apiactivityget)
- [Get GPX String](#get-gpx-string--apiactivitygpx)
- [Upload GPX](#upload-gpx--apiactivityupload)
#### Getting activities id: `api/activity/ids`

**REQUEST : POST**

```json
{
    "userID" : "__userID__",
}
```

**RESPONSE**

```json
{   // Success
    "message" : "Sucess",
    "activityIDs" : [__activityIDs__]
}, 200

{   // Failure
    "message" : "Error getting activities",
    "activityIDs" : []
}, 404
```

`activityIDs` is a list of only the activity ids a user has.

#### Getting feed activity ids: `api/activity/feed`

**REQUEST : POST**

```json
{
    "userID" : "__userID__",
}
```

**RESPONSE**

```json
{   // Success
    "message" : "Sucess",
    "activityIDs" : [
        {
            "username" : "__username__",
            "userID : "__userID__",
            "activityID" : "__activityID__"
        }
    ]
}, 200

{   // Failure
    "message" : "Error getting activities",
    "activityIDs" : []
}, 404
```

`activityIDs` is a list of activity ids of a user's friens' public activities

#### Get single activity: `api/activity/get`

**REQUEST : POST**

```json
{
    "userID" : "__userID__",
    "activityID" : "__activityID__",
}
```

**RESPONSE**

```json
{   // Success
    "message" : "Success",
    "activity" : {
        "activityName" : "__activityName__",
        "createDate" : "__createDate__",
        "public" : "__public__",
        "startTime" : "__startTime__",
        "duration" : "__duration",
        "distance" : "__distance__",

        // TODO: routes
        // 
        "route" : {
            "waypoints" : [
                {
                    "name" : __name__,
                    "lat" : __lat__,
                    "lon" : __lon__
                },

                // ...
            ],
            "tracks" : [
                {
                    "name" : __name__,
                    "points" : [
                        {
                            "elev" : __elev__,
                            "time" : __time__,
                            "lat" : __lat__,
                            "lon" : __lon__,
                        }

                        // ...
                    ]
                }

                // ...
            ]
        }
    }
}, 200,

{   // Failure
    "message" : "Activity not found",
    "activity" : {}
}, 404
```

TODO: add thumbnail. This can be done as a seperate endpoint in the future, for compatibility and reduce load times?

`activity.route` needs to be implemented

#### Remove activities: `api/activity/remove`

**REQUEST : POST**

```json
{
    "userID" : "__userID__",
    "activityID" : "__activityID__"
}
```

**RESPONSE**

```json
{   // Success
    "message" : "Sucess",
}, 200

{   // Failure
    "message" : "Activity not found",
}, 404
```

Make sure to double check with the user on frontend to prevent accidental deletions

#### Get gpx string : `/api/activity/gpx`

**REQUEST : POST**

```json
{
    "userID" : "__userID__",
    "activityIDs" : ["__activityId__"],
}
```

**RESPONSE**

```json
{   // Failure
    "message" : "Success",
    "gpxData" : [
        {
            "error" : "Success" | "Activity doesn't exist",
            "activityID" : "__activityID__",
            "gpxData" : "__gpxData__"
    ]
}, 201
```

If `sessionID` is invalid, return the same status code and message as the csrf endpoint.

#### Upload gpx : `/api/activity/upload`

**REQUEST : POST**

```json
{
    "sessionID" : "__userID__",
    "gpxData" : "__gpxData__",
    "activityName" : "__activityName__",
    "public" : "__public__",
    
}
```

**RESPONSE**

```json
{
    "message" : "Success"
}, 201

{
    "message" : "Maximum activities for current plan."
}, 402
```

Invalid session ids should return the same message and status code in the csrf response.

The gpx data is just the gpx data string. The flask server then should process the gpx data (for example generate a thumbnail)

**IMPORTANT** Uploading should check the user's current plan and make sure the plan allows it.

### Plan API
- [Create Plan](#create-a-plan--apiplancreate)
- [Remove Plan](#remove-a-plan--apiplanremove)
- [List Plan IDs](#list-plan-ids--apiplanids)
- [Get Plan](#get-a-plan--apiplanget)
#### Create a plan : `api/plan/create`

**REQUEST : POST**

```json
{
    "planName" : "__planName__",
    "monthlyPrice" : "__monthlyPrice__",
    "weeklyActivities" : "__weeklyActivities__",
    "displayFreeBadge" : "__displayFreeBadge__",
    "friendsAllowed" : "__friendsAllowed__",
}
```

**RESPONSE**

```json
{
    "message" : "Success"
}, 200

{
    "message" : "Weekly activities count cannot be negative."
}, 400

{
    "message" : "Monthly price cannot be negative"
}, 400
```

if `__weeklyActivities__` is set to -1, the plan has infinite weekly activities.

In case of an error, return an appropiate `message` with an appropiate http status code

#### Remove a plan : `api/plan/remove`

**REQUEST : POST**

```json
{
    "planID" : "__planID__",
}
```

**RESPONSE**

```json
{
    "message" : "Success"
}, 200

{
    "message" : "Plan not found."
}, 404
```
#### List plan ids : `api/plan/ids`

**REQUEST : GET**

```json
{
    // Empty
}
```

**RESPONSE**

```json
{
    "message" : "Success",
    "planIDs" : [__planIDs__]
}, 200
```
This gets the list of plans similar to `api/activity/ids`

#### Get a plan : `api/plan/get`

**REQUEST : POST**

```json
{
    "planID" : "__planID__"
}
```

**RESPONSE**

```json
{
    "message" : "Success",
    "plan" : {
        "planName" : "__planName__",
        "monthlyPrice" : "__monthlyPrice__",
        "weeklyActivities" : "__weeklyActivities__",
        "displayFreeBadge" : "__displayFreeBadge__",
        "friendsAllowed" : "__friendsAllowed__"
    }
}, 200

{
    "message" : "Plan not found",
    "plan" : {}
}, 404
```

### Admin API endpoints:

#### Get User info: `api/admin/userinfo`

**REQUEST : POST**

```json
{
    // empty
}
```

```json
{
    "message" : "Success",
    "numRegisteredUsers" : "__numRegisteredUsers__"
}, 200
```

**RESPONSE**

#### Get financial info: `api/admin/finance`

**REQUEST : POST**

```json
{
    // empty
}
```

**RESPONSE**

```json
{
    "message" : "Success"
    "data" : [
        {
            "planID" : "__planID__",
            "numSubscribers" : "__numSubscibers__",
            "monthlyRevenue" : "__monthlyRevenue__"
        }
    ]
}, 200
```
