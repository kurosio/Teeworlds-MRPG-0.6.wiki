## Data Structure

### 1. **Properties**
The `properties` object contains main position data (`position`), text position data (`text_position`), and a `radius` value for the designated area.

#### Example JSON:

```json
{
    "position": {
        "x": 10,
        "y": 20
    },
    "text_position": {
        "x": 5,
        "y": 15
    },
    "radius": 500
}
```

#### Field Descriptions:
- **position** (object): The primary coordinates of the property.
  - **x** (int): The X coordinate of the property.
  - **y** (int): The Y coordinate of the property.

- **text_position** (object): Coordinates for the text display.
  - **x** (int): The X coordinate for the text display.
  - **y** (int): The Y coordinate for the text display.

- **radius** (int): The radius of the area in meters.

---

### 2. **Doors**
The `doors` array contains objects representing different doors, their positions, and names.

#### Example JSON:

```json
[
    {
        "name": "Front Door",
        "position": {"x": 10.5, "y": 20.3}
    },
    {
        "name": "Back Door",
        "position": {"x": 15.0, "y": 25.0}
    },
    {
        "name": "Side Door",
        "position": {"x": 5.2, "y": 30.1}
    }
]
```

#### Field Descriptions:
- **name** (string): The name of the door.
- **position** (object): The position of the door.
  - **x** (float): The X coordinate of the door.
  - **y** (float): The Y coordinate of the door.

---

### 3. **Farmzones**
The `farmzones` array contains objects representing different farm zones. Each zone includes a name, position, item ID, and radius.

#### Example JSON:

```json
[
    {
        "name": "FarmZone 1",
        "position": {
            "x": 10.5,
            "y": 20.3
        },
        "item_id": 101,
        "radius": 150
    },
    {
        "name": "FarmZone 2",
        "position": {
            "x": 50.0,
            "y": 60.0
        },
        "item_id": 102,
        "radius": 300
    },
    {
        "name": "FarmZone 3",
        "position": {
            "x": 70.2,
            "y": 80.1
        },
        "item_id": 103,
        "radius": 450
    }
]
```

#### Field Descriptions:
- **name** (string): The name of the farm zone.
- **position** (object): The position of the farm zone.
  - **x** (float): The X coordinate of the farm zone.
  - **y** (float): The Y coordinate of the farm zone.
- **item_id** (int): A unique identifier for the item associated with the farm zone.
- **radius** (float): The radius of the farm zone in meters.

---

## Summary of JSON Structure

### Properties
```json
{
    "position": {"x": 10, "y": 20},
    "text_position": {"x": 5, "y": 15},
    "radius": 500
}
```

### Doors
```json
[
    {
        "name": "Front Door",
        "position": {"x": 10.5, "y": 20.3}
    },
    {
        "name": "Back Door",
        "position": {"x": 15.0, "y": 25.0}
    },
    {
        "name": "Side Door",
        "position": {"x": 5.2, "y": 30.1}
    }
]
```

### Farmzones
```json
[
    {
        "name": "FarmZone 1",
        "position": {"x": 10.5, "y": 20.3},
        "item_id": 101,
        "radius": 150
    },
    {
        "name": "FarmZone 2",
        "position": {"x": 50.0, "y": 60.0},
        "item_id": 102,
        "radius": 300
    },
    {
        "name": "FarmZone 3",
        "position": {"x": 70.2, "y": 80.1},
        "item_id": 103,
        "radius": 450
    }
]
```

---

### How to Update the JSON

To update the JSON data, simply modify the values in each section:
1. **For Doors**: Update the `"name"`, `"x"`, and `"y"` properties to represent the new door and its position.
2. **For Farmzones**: Adjust the `"name"`, `"position"`, `"item_id"`, and `"radius"` to update the farm zone configurations.
3. **For Properties**: Modify the `"position"`, `"text_position"`, and `"radius"` to reflect the updated layout and display information.