# API Documentation for the Authenticator app

## User registration

Description: This endpoint allows a user to post a product review  
Path: `/auth/register`  
Method: POST  
Status: 201

> Request body
```
{
  "names": "John Doe",
  "email": "john@doe.com",
  "username": "johndoe", //no required
  "password": "Abc123!@#" // Alpha-Numeric-Characters,
}
```

> Response
```
{
  "message": {
    "names": "You have created your account successfully. Please, check your email to activate it"
  },
  "status": 201
}
```