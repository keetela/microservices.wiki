# API Documentation for shop microservice

## Create shop

Description: This endpoint allows a user to create a shop  
Path: `/shops`  
Method: POST   
Status: 201

> Request body
```
{
  "name": "Samsung Supermarket",
  "description": "description of the shop",
  "tin" 123123,
  "photos": ["arrayOfPhotos"],
  "location": "province, district, sector",
  "map": "google-map code pin",
  "userId": 1,
}
```

> Response
```
{
  "message": {
    "names": "You have created a shop successfully"
  },
  "shop": {
    "id": 1,
    "name": "John Doe",
    "description": "description of the shop",
    "tin" 123123,
    "photos": ["arrayOfPhotos"],
    "location": "province, district, sector",
    "map": "google-map code pin",
    "userId": 1,
    "status": "active", // [active or inactive] shops with inactive status will not appear on public[excepts when admins are listing shops], 
  },
  "status": 201
}
```


## Edit shop

Description: This endpoint allows a user to update the information of a shop  
Path: `/shops/:id`   
Method: PUT // Or PATCH   
Status: 200  

> Request body
```
{
  "name": "Samsung Supermarket",
  "description": "description of the shop",
  "tin" 123123,
  "photos": ["arrayOfPhotos"],
  "location": "province, district, sector",
  "map": "google-map code pin"
}
```

> Response
```
{
  "message": {
    "names": "You have updated this shop successfully"
  },
  "shop": {
    "id": 1,
    "name": "John Doe",
    "description": "description of the shop",
    "tin" 123123,
    "photos": ["arrayOfPhotos"],
    "location": "province, district, sector",
    "map": "google-map code pin",
    "userId": 1,
    "status" : "active"
  },
  "status": 200
}
```


## Delete shop

Description: This endpoint allows a user to delete a shop  
Path: `/shops/:id`   
Method: DELETE   
Status: 200  

> Response
```
{
  "message": {
    "names": "You have deleted the shop successfully"
  },
  "status": 200
}
```

> Node: Don't delete shop, just change the status of the shop, from active to inactive


## Get one shop

Description: This endpoint allows a user to get one shop  
Path: `/shops/:id`    
Method: GET  
Status: 200  

> Response
```
{
  "message": {
    "names": "The shop has been retrieved successfully"
  },
  "shop": {
    "id": 1,
    "name": "John Doe",
    "tin" 123123,
    "photos": ["arrayOfPhotos"],
    "location": "province, district, sector",
    "map": "google-map code pin",
    "userId": 1,
    "status" : "active"
  },
  "owner": {
    "id": 1,
    "names": "John Doe",
    "email": "john@doe.com",
    "phone_number": "078------",
    "profile": "image",
    "username": "username",
    "bio": "bio"
  },
  "products": [
    {
      // list of first 30 products,
    }
  ]
  "status": 200
}
```


## Get a list of shops

Description: This endpoint allows users to get a list of shops  
Path: `/shops`   
Method: GET   
Status: 200  

> Response
```
{
  "message": {
    "names": "You have retrieved shops successfully"
  },
  "shops": [
    {
      "id": 1,
      "name": "John Doe",
      "tin" 123123,
      "photos": ["arrayOfPhotos"],
      "location": "province, district, sector",
      "map": "google-map code pin",
      "userId": 1,
      "status" : "active",
      "owner": {
        "id": 1,
        "names": "John Doe",
        "email": "john@doe.com",
        "phone_number": "078------",
        "profile": "image",
        "username": "username",
        "bio": "bio"
      },
    }
  ],
  "status": 200
}
```
