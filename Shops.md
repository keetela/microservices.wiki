# API Documentation for shop microservice :tada: :confetti_ball: :balloon: :tada: :confetti_ball: :balloon:

## :bank: Shops

### :heavy_plus_sign: Create shop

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
  "message": "You have created a shop successfully",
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

### Edit shop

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
  "message": "You have updated this shop successfully",  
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

### Delete shop

Description: This endpoint allows a user to delete a shop  
Path: `/shops/:id`   
Method: DELETE   
Status: 200  

> Response
```
{
  "message": "You have deleted the shop successfully",
  "status": 200
}
```

> Node: Don't delete shop, just change status of the shop, from active to inactive


### Get one shop

Description: This endpoint allows a user to get one shop  
Path: `/shops/:id`    
Method: GET    
Status: 200  

> Response
```
{
  "message": "The shop has been retrieved successfully",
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


### Get list of shops

Description: This endpoint allows users to get list of shops  
Path: `/shops`    
Method: GET    
Status: 200  

> Response
```
{
  "message": "You have retrieved shops successfully",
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

##  :open_file_folder: Categories

### :heavy_plus_sign: Create a category

Description: This endpoint allows a admin to create a category 
Path: `/categories`  
Method: POST  
Status: 201

> Request body
```
{
  "name": "Electronics",
  "description": "description of the category",
  "avatar": "avatar",
  "userId": 1,
}
```

> Response
```
{
  "message": "You have created a category successfully",
  "category": {
    "id": 1,
    "name": "Electronics",
    "description": "description of the category",
    "avatar": "avatar.png",
    "userId": 1,
  },
  "status": 201
}
```

### :heavy_plus_sign: Create a sub category

Description: This endpoint allows a admin to create a sub category 
Path: `/categories/:id`  
Method: POST  
Status: 201

> Request body
```
{
  "name": "Phones",
  "description": "description of a sub category",
  "avatar": "avatar",
  "userId": 1,
}
```

> Response
```
{
  "message":"You have created a sub category successfully",
  "category": {
    "id": 2,
    "parentCategoryId": 1,
    "name": "Electronics",
    "description": "description of the category",
    "avatar": "avatar.png",
    "userId": 1,
  },
  "status": 201
}
```

### Edit a category

Description: This endpoint allows a admin to edit a category  
Path: `/categories/:id`  
Method: PUT or PATCH  
Status: 200

> Request body
```
{
  "name": "Electronics Updated",
  "description": "description of the category",
  "avatar": "avatar"
}
```

> Response
```
{
  "message": "You have edited a category successfully",
  "category": {
    "id": 1,
    "name": "Electronics Updated",
    "parentCategoryId": 1 or NULL,
    "description": "description of the category",
    "avatar": "avatar.png",
    "userId": 1,
  },
  "status": 200
}
```

### Delete a category

Description: This endpoint allows a admin to delete a category  
Path: `/categories/:id`  
Method: DELETE  
Status: 200

> Response
```
{
  "message": "You have deleted a category successfully",
  "status": 200
}
```

Note: Don't allow to delete a category when it has products


### Get one category

Description: This endpoint allows a user to category 
Path: `/categories/:id`    
Method: GET    
Status: 200  

> Response
```
{
  "message": "A category has been fetched successfully",
  "category": {
    "id": 1,
    "name": "Electronics",
    "description": "Description of the category",
    "avatar": "avatar",
    "userId": 1,
  },
  "products": [
    {
      // list of first 30 products,
    }
  ]
  "status": 200
}
```

### Get one category

Description: This endpoint allows a user to category 
Path: `/categories/:id`    
Method: GET    
Status: 200  

> Response
```
{
  "message": "A category has been fetched successfully",
  "category": {
    "id": 1,
    "name": "Electronics",
    "description": "Description of the category",
    "avatar": "avatar",
    "userId": 1,
  },
  "subCategories": [
    {
      "id": 1,
      "name": "Electronics",
      "description": "Description of the category",
      "avatar": "avatar",
      "userId": 1,
    },
    {
      "id": 1,
      "name": "Fashion",
      "description": "Description of the category",
      "avatar": "avatar",
      "userId": 1,
    },
  ]
  "status": 200
}
```

## :pushpin: Brands

### :heavy_plus_sign: Create a brand

Description: This endpoint allows a user to create a brand 
Path: `/brands`  
Method: POST  
Status: 201

> Request body
```
{
  "name": "Huawei",
  "description": "description of the brand",
  "avatar": "avatar",
  "userId": 1,
}
```

> Response
```
{
  "message": "You have created a brand successfully",
  "brand": {
    "id": 1,
    "name": "Huawei",
    "description": "description of the brand",
    "avatar": "avatar.png",
    "userId": 1,
  },
  "status": 201
}
```

### Edit a brand

Description: This endpoint allows a user to update the information of a brand  
Path: `/brands/:id`  
Method: PUT // Or PATCH  
Status: 200  

> Request body
```
{
  "name": "Huawei Industries",
  "description": "description of the brand",
  "avatar": "avatar.png"
}
```

> Response
```
{
  "message": "You have updated this brand successfully",
  "brand": {
    "id": 1,
    "name": "Huawei Industries",
    "description": "description of the brand: Updated",
    "avatar": "avatar.png"
    "userId": 1,
  },
  "status": 200
}
```

### Delete a brand

Description: This endpoint allows a user to delete a brand  
Path: `/brands/:id`   
Method: DELETE   
Status: 200  

> Response
```
{
  "message": "You have deleted the brand successfully",
  "status": 200
}
```

### Get one brand

Description: This endpoint allows a user to get one brand  
Path: `/brands/:id`    
Method: GET    
Status: 200  

> Response
```
{
  "message": "The shop has been retrieved successfully",
  "brand": {
    "id": 1,
    "name": "Huawei Industries",
    "description": "description of the brand",
    "avatar": "avatar.png"
    "userId": 1,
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

## :dart: Tags
> Tags will be used as an other way of extend product categories

### :heavy_plus_sign: Create a tag

Description: This endpoint allows a user to create a tag 
Path: `/tags`  
Method: POST  
Status: 201

> Request body
```
{
  "name": "Woman",
  "description": "description of the tag",
  "avatar": "avatar",
  "userId": 1,
}
```

> Response
```
{
  "message": "You have created a tag successfully",
  "tag": {
    "id": 1,
    "name": "Woman",
    "description": "description of the tag",
    "avatar": "avatar.png",
    "userId": 1,
  },
  "status": 201
}
```

### Edit a tag

Description: This endpoint allows a user to update the information of a tag  
Path: `/tags/:id`  
Method: PUT // Or PATCH  
Status: 200  

> Request body
```
{
  "name": "Woman",
  "description": "description of the tag",
  "avatar": "avatar.png"
}
```

> Response
```
{
  "message": "You have updated this tag successfully",
  "tag": {
    "id": 1,
    "name": "Women",
    "description": "description of the tag: Updated",
    "avatar": "avatar.png"
    "userId": 1,
  },
  "status": 200
}
```

### Delete a tag

Description: This endpoint allows a user to delete a tag  
Path: `/tags/:id`   
Method: DELETE   
Status: 200  

> Response
```
{
  "message": "You have deleted the tag successfully",
  "status": 200
}
```

### Get one tag

Description: This endpoint allows a user to get one tag  
Path: `/tags/:id`    
Method: GET    
Status: 200  

> Response
```
{
  "message": "A tag has been retrieved successfully",
  "tag": {
    "id": 1,
    "name": "Women",
    "description": "description of the tag",
    "avatar": "avatar.png"
    "userId": 1,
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


### Assign a tag to a product

Description: This endpoint allows a user to create a tag 
Path: `/tags/assign/:productId/:tagId`  
Method: POST  
Status: 201

> Response
```
{
  "message": "This tag has been assigned to the product successfully",
  "product": {
    // check product object
  },
  "status": 201
}
```

### remove a tag from a product

Description: This endpoint allows a user to create a tag 
Path: `/tags/remove/:productId/:tagId`  
Method: POST  
Status: 200

> Response
```
{
  "message": "This tag has been removed from the product successfully",
  "product": {
    // check product object
  },
  "status": 200
}
```

## :necktie: Products
> Manage products

## :necktie: Category Options
> Possible options in a category

## :necktie: Product Options
> Options assigned to a products

## :necktie: Product Options
> Options assigned to a products

## :necktie: Feedback/Comments
> Customer feedback and comments on products