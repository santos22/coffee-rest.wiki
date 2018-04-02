Welcome to the coffee-rest wiki!

The following examples were made using the Postman app

POST /locations - Adds a new coffee shop to the list

GET /locations - Finds all coffee shops

## GET /locations/{id}

http://localhost:3000/locations/45
```
{
    "message": "Success",
    "coffeeShop": {
        "id": 45,
        "name": "Pinhole Coffee",
        "address": "231 Cortland Ave",
        "latitude": "37.73955564148793",
        "longitude": "-122.41907167072054"
    }
}
```

DELETE /locations/{id} Deletes a coffee shop

PUT /locations/{id} - Updates an existing coffee shop

GET /locations/address/{address} - Finds the nearest coffee shop based on entered address