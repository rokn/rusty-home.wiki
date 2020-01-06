#Endpoints

# Devices
### Get all devices registered
`curl localhost:8080/devices` 
### Response
```json
[
  {
    "id": 1,
    "device_name": "Bedroom bulb 1",
    "actions": [
        {
          "id": 1,
          "name": "Turn on",
          "action_link": "localhost:8080/devices/1/actions/1"
        },
        {
          "id": 2,
          "name": "Turn off",
          "action_link": "localhost:8080/devices/1/actions/2"
        }
        ...
    ]
  ...
  }
]
```