# BASE URL
All API access is over HTTP and accessed from `http://35.225.248.174`. All data is sent and received as JSON.

# ERRORS
There are multiple errors that might happen, and this section is intended to capture all those error, the cause, and possibly some ways to resolve the issue.
### 500: Internal Server Error
* The server encountered an unexpected condition which prevented it from fulfilling the request.
### 409: Conflict
* Occur when Sign Up, this is because the email that user input are already exist at database. 
### 404: Not Found
* This error could happen when server could find the data that you ask.
### 400: Bad Request
* User validation error: Often happens on Sign Up. Require you to check whether you've enter correct data, all required fields were filled, and all validation passed. Change all fields causing error, and resend your data. Example message: username and password is required, Password min length 6 and max 12.
### 401: Unauthorized
* This might happen when you try to access some endpoint that require authentication (such as create, update, etc)
### 403: Forbidden
* This happen when you want to delete and/or update some data that not belong to you.

# API reference

### Register User
> POST /user/register

body: {
  username: 'string',
  password: 'string',
}

### Login User
> POST /user

body: {
  username: 'string',
  password: 'string',
}

### GET Questions
> GET /questions

### Post new question
> POST /questions

required: 
* headers: { token: <token> }

### Delete question
> DELETE /questions/:id

required: 
* headers: { token: <token> }

### Upvotes question
> PATCH /questions/:id/upvotes

required: 
* headers: { token: <token> }

### Downvotes question
> PATCH /questions/:id/downvotes

required: 
* headers: { token: <token> }

### GET Answer
> GET /questions/:id/answer

### Post new question
> POST /questions/:id/answer

required: 
* headers: { token: <token> }


### Upvotes answer
> PATCH /answer/:id/upvotes

required: 
* headers: { token: <token> }

### Downvotes answer
> PATCH /answer/:id/downvotes

required: 
* headers: { token: <token> }