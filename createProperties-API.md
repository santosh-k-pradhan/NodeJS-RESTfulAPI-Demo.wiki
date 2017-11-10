## ****URL****
http://localhost:9000/createProperties

## **METHOD***
POST

## **REQUEST PAYLOAD***

{
  "propertyTitle": "aaa",
  "price": 111,
  "pricePostFix": "222",
  "bedRooms": 2,
  "bathRooms": 3,
  "garages": 4,
  "area": 5,
  "areaPostFix": "6",
  "propertyDescription": "desc...",
  "address": "delhi",
  "property_latitude": "l1",
  "property_longitude": "l2",
  "agentDisplay": "agent",
  "amenities": {
    "balcony": false,
    "ac": true,
    "parking": true,
    "fridge": true
  },
  "customAgentDetails": {}
}


## **RESPONSE ***

{
  "status": true,
  "desc": "Property details inserted successfully"
}