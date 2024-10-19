## HarvestingContext

**Information**  
The harvesting context structure defines the properties associated with harvesting items, specifically for ores and plants. This includes the player's harvesting skill level and the health required for harvesting tasks.

**Fields**  
- **level** - (required) the skill level for harvesting. Default value: 1.  
- **health** - (required) the amount of health for harvesting tasks. Default value: 100.  

**Example**  
```json
{
  "harvesting": {
    "level": 3,
    "health": 150
  }
}
```

---

## PotionContext

**Information**  
The potion context structure defines the properties related to potions, specifically healing and mana potions. This includes the potion's value and recast time.

**Fields**  
- **value** - (required) the value of the potion. Default value: 0.  
- **recast** - (required) the recast time for using the potion. Default value: 0.  

**Example**  
```json
{
  "potion": {
    "value": 50,
    "recast": 5
  }
}
```

---

## Random Box

**Information**  
The random box structure defines a collection of used items that can be randomly obtained by the player. Each item in the box has its own ID, value, and drop chance.

**Fields**  
- **item_id** - (required) the identifier for the item. Default value: -1.  
- **value** - (required) the value of the item. Default value: 1.  
- **chance** - (required) the probability of the item dropping, expressed as a percentage. Default value: 100.0.  

**Example**  
```json
{
  "random_box": [
    {
      "item_id": 201,
      "value": 3,
      "chance": 75.0
    },
    {
      "item_id": 202,
      "value": 2,
      "chance": 50.0
    }
  ]
}
```

---

### Conclusion

These JSON structures are used to initialize various contexts in the game related to harvesting ores and plants, managing healing and mana potions, and handling used items in random boxes. Ensure that any modifications to the JSON structure are handled correctly in the corresponding code.