Welcome to the coffee-rest wiki!

The following examples were made using the Postman app

## POST /locations

http://localhost:3000/locations

JSON payload to POST:
```
{
    "name": "Philz Coffee",
    "address": "125 S Frances St, Sunnyvale",
    "latitude": "37.377290",
    "longitude": "-122.031438"
}
```

Result:
```
{
    "message": "Success",
    "coffeeShop": {
        "id": 57,
        "name": "Philz Coffee",
        "address": "125 S Frances St, Sunnyvale",
        "latitude": "37.377290",
        "longitude": "-122.031438"
    }
}
```
## GET /locations

http://localhost:3000/locations

Result:
```
[
    {
        "id": 1,
        "name": "Equator Coffees & Teas",
        "address": "986 Market St",
        "latitude": "37.782394430549445",
        "longitude": "-122.40997343121123"
    },
    {
        "id": 2,
        "name": "Snowbird Coffee",
        "address": "1352A 9th Ave",
        "latitude": "37.76309350825185",
        "longitude": "-122.46623159512482"
    },
    ...
   {
        "id": 56,
        "name": "Chapel Hill Coffee Co.",
        "address": "670 Commercial St",
        "latitude": "37.794096040757196",
        "longitude": "-122.40423200906335"
    }
]
```

## GET /locations/{id}

http://localhost:3000/locations/45

Result:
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

## DELETE /locations/{id}

http://localhost:3000/locations/5

Response:
```
{
    "message": "Success",
    "coffeeShop": {
        "id": 5,
        "name": "Blue Bottle Coffee",
        "address": "315 Linden St",
        "latitude": "37.776407",
        "longitude": "-122.42325067520142"
    }
}
```

## PUT /locations/{id}

http://localhost:3000/locations/2

JSON payload to POST:
```
{
    "name": "The Human Bean of Reno",
    "address": "8050 S Virginia St",
    "latitude": "39.454300",
    "longitude": "-119.777674"
}
```

Result:
```
{
    "message": "Success",
    "coffeeShop": {
        "id": 2,
        "name": "The Human Bean of Reno",
        "address": "8050 S Virginia St",
        "latitude": "39.454300",
        "longitude": "-119.777674"
    }
}
```

## GET /locations/address/{address}

http://localhost:3000/locations/address/1600 Amphitheatre Parkway, Mountain View, CA

The result of calling this endpoint currently logs the following: **Philz Coffee is 6934 meters away**

An ideal result would be the following:
```
{
    "message": "Philz Coffee is 6934 meters away",
    "nearestCoffeeShop": {
        "id": 57,
        "name": "Philz Coffee",
        "address": "125 S Frances St, Sunnyvale",
        "latitude": "37.377290",
        "longitude": "-122.031438"
    }
}
```