# Endpoints

I will use a command syntax for the program HTTPie because I want to promote it's usage.

## Devices

A device is just an identificator for one of your devices. It can be anything from an actual bulb to some embedded circuit which you have running. It is used basically for a logical storage of actions that can be done on some object.

### Get all devices registered
`http localhost:8000/api/v1/devices`
### Response
```json
[
  {
    "id": 1,
    "name": "Bedroom bulb 1",
    "actions": [
        {
          "id": 1,
          "name": "Turn on",
          "params": [],
          "action_link": "localhost:8000/api/v1/devices/1/actions/1/activate"
        }
    ]
  }
]
```

### Add a new device
`http POST localhost:8000/api/v1/devices name="Light bulb 1"`

### Get device info
`http localhost:8000/api/v1/devices/<id>`

### Response
```json
{
    "id": 1,
    "name": "Bedroom bulb 1",
    "actions": [
        {
          "id": 1,
          "name": "Turn on",
          "params": [],
          "action_link": "localhost:8000/api/v1/devices/1/actions/1/activate"
        },
        {
          "id": 2,
          "name": "Turn off",
          "action_link": "localhost:8000/api/v1/devices/1/actions/2/activate"
        }
    ]
}
```

## Actions

An action is any type of thing that can be done with a device. From turning it on and off, to setting the bulb's brightness or changing your AC's temperature.

### Get all actions for device
`http localhost:8000/api/v1/devices/<device_id>/actions`

### Response
```json
[
  {
    "id": 1,
    "name": "Turn on",
    "params": [],
    "action_link": "localhost:8000/api/v1/devices/1/actions/1/activate"
  },
  {
    "id": 2,
    "name": "Turn off",
    "params": [],
    "action_link": "localhost:8000/api/v1/devices/1/actions/2/activate"
  }
]
```

### Add a new action to a specific device
`http POST localhost:8000/api/v1/devices/<device_id>/actions name=<name>`


**Example**: 
```
http POST localhost:8000/api/v1/devices/<device_id>/actions name="Set Brightness"\
      params:='[{
          "name": "Level"
          "type": "percentage"
        },
        {
          "name": "Level2"
          "type": "range"
          "min": 0,
          "max": 255,
        }]'
```

Parameter types for actions can be one of these:
-`"percentage"` - allow value from 0 to 100
-`"range"` - allows value between the other two fields `"min"` and `"max"` (defaults to 0 and 100)



### Get action info
`http localhost:8000/api/v1/devices/<device_id>/actions/<id>`
```json
{
  "id": 1,
  "name": "Turn on",
  "params": [],
  "action_link": "localhost:8000/api/v1/devices/1/actions/1/activate"
}
```

### Activate action
`http POST localhost:8000/api/v1/devices/<device_id>/actions/<id>/activate`

This expects query parameters that are the same as the parameters of the action and in the correct ranges.
Returns an error otherwise.


## Scenes

Scenes are just a way to group some actions that you want to happen one after another in quick
succession.

### Get all scenes created
`http localhost:8000/api/v1/scenes`
### Response
```json
[
  {
    "id": 1,
    "name": "Movie time",
    "actions": [
        {
          "id": 1
        }
        {
          "id": 2,
          "params": [{"name": "Level", "value":10}]
        }
    ]
  }
]
```

### Add a new scene
```
http POST localhost:8000/api/v1/scenes name="Movie time" \ 
  actions:='[ \
        {"id": 1} \
        { \
          "id": 2, \
          "params": [{"name": "Level", "value":10}] \
        } \
    ]'
```

### Get scene info
`http localhost:8000/api/v1/scenes/<id>`

### Response
```json
{
  "id": 1,
  "name": "Movie time",
  "actions": [
      {
        "id": 1
      }
      {
        "id": 2,
        "params": [{"name": "Level", "value":10}]
      }
  ]
}
```

### Activate a scene
`http POST localhost:8000/api/v1/scenes/<id>/activate`

This will activate all the actions in the scene one after another.



## Automations
Automations are set of tasks that will be automatically executed without user input, given a condition is met.
Currently only time based automations will be supported.

### Create automation
```
http POST localhost:8000/api/v1/automations name="Good morning" \
  actions:='[ \
        { "id": 1 } \
        { \
          "id": 2, \
          "params": [{"name": "Level", "value":10}] \
        } \
    ] \
  scenes:='[ \
        { "id": 1 }, \
        { "id": 2 } \
    ] \
  condition:='{ \
    "type": "time-of-day", \
    "time": "9:00" \
    }'
```

### List all automations
`http localhost:8000/api/v1/automations`

### Get info about an automation
`http localhost:8000/api/v1/automations/<id>`

### Response
```json
[
  {
    "id": 1,
    "name": "Good morning",
    "actions": [
        { "id": 1 }
        {
          "id": 2,
          "params": [{"name": "Level", "value":10}]
        }
    ],
    "scenes": [
        { "id": 1 }
        { "id": 2 }
    ],
    "condition": { 
      "type": "time-of-day",
      "time": "9:00"
    }
  }
]
```

### Activate an automation
This can be used to activate an automation manually without it's condition met.

`http localhost:8000/api/v1/automations/<id>/activate`