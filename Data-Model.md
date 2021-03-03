## Customer

#### Example

{

"id": 1,

"username": "achanana",

"password": "password",

"firstName": "Aditya",

"lastName": "Chanana",

"emailId": "achanana@andrew.cmu.edu",

"orders": [1],

"addresses": [1],

}

### Schema

{

"id": 1,

"username": String,

"password": String,

"firstName": String,

"lastName": String,

"emailId": String,

"orders": [Number],

"addresses": [Number],

}

## Employee

### Example

{

"id": 1,

"firstName": "Aditya",

"lastName": "Chanana",

"ordersAssigned": [1,2,3]

}

### Schema

{

"id": Number,

"firstName": String,

"lastName": String,

"ordersAssigned": [Number]

}

## Drone

### Example

{

"id": 1,

"order": 1,

}

### Schema

{

"id": Number,

"order": ?Number,

}

## Order 

### Example

{

"id": 1,

"deliveryAddressId": 1,

"customerId": 1,

"date": "15:34 March 2 2021",

"employeeAssigned": 1,

"droneId": 1,

}

### Schema

{

"id": Number,

"deliveryAddressId": Number,

"customerId": Number,

"date": Date,

"employeeAssigned": ?Number,

"droneId": ?Number,

}

## Item

### Example

{

"id": 1,

"name": "Chocolate glazed donut",

"description": "A donut glazed with chocolate",

"qtyAvailable": 1,

"orderItems": [12,21,33]

}

### Schema

{

"id": Number,

"name": String,

"description": String,

"qtyAvailable": Number,

"orderItems": [Number]

}

## OrderItem 

### Example

{

"id": 1,

"orderID": 1,

"qty": 3,

"itemId": 1,

}

### Schema

{

"id": Number,

"orderID": Number,

"qty": Number,

"itemId": Number,

}

## Address 

### Example

{

"id": 1,

"line1": "5032 Forbes Ave",

"line2": "SMC 9999",

"city": "Pittsburgh",

"state": "PA",

"zipCode": "15289",

"orders": [1,11,43],

}

### Schema

{

"id": Number,

"line1": String,

"line2": ?String,

"city": String,

"state": String,

"zipCode": String,

"orders": [Number]

}