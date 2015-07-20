### Create Room
* **Method:** POST
* **URL:** `"/rooms/create/:password"`
* **Request params:** password
* **Response:** id

***
### Connect Room
* **Method:** POST
* **URL:** `"/rooms/connect"`
* **Request body:** `{"id": 1, "password": "password"}`
* **Response body** `[
   {
      "id": 1,
      "productName": "potato",
      "room": 1,
      "bought": false
   },
   {
      "id": 2,
      "productName": "apple",
      "room": 1,
      "bought": false
   }
]`

***
### Add to Product list
* **Method:** POST
* **URL:** `"/productlists/add"`
* **Request body:** `[
   {
      "id": 0,
      "productName": "potato",
      "room": 1,
      "bought": false
   },
   {
      "id": 0,
      "productName": "apple",
      "room": 1,
      "bought": false
   }
]`
* **Response body:** `[
   {
      "id": 1,
      "productName": "potato",
      "room": 1,
      "bought": false
   },
   {
      "id": 2,
      "productName": "apple",
      "room": 1,
      "bought": false
   }
]`

***

### Remove the Product from the list
* **Method:** POST
* **URL:** `"/productlists/remove"`
* **Request body** `[
   {
      "id": 1,
      "productName": "potato",
      "room": 1,
      "bought": false
   },
   {
      "id": 2,
      "productName": "apple",
      "room": 1,
      "bought": false
   }
]`
* **Response body** `[
   {
      "id": 3,
      "productName": "cheese",
      "room": 1,
      "bought": false
   },
   {
      "id": 4,
      "productName": "milk",
      "room": 1,
      "bought": false
   }
]`