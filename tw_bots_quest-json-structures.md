# _TasksData_ Field 

### **Array reward_items**
#### _**Information**_
> Reward structure. Upon completion of the dialog with the bot (1 step point), the specified items are given out.

#### _**Fields**_
> * **id** - itemID from database **tw_items_list**.
> * **count** - required amount.

#### _**Examples**_
```json
"reward_items": [
  {
    "id": 1,
    "count": 1
  }
]
```

***

### **Array required_items**
#### _**Information**_
> Required structure. Upon completion of the dialog with the bot (1 step point), the specified items are will be required depending on the type.

#### _**Fields**_
> * **id** - itemID from database **tw_items_list**.
> * **count** - required amount.
> * **?type** - type of item required. Might make a difference. **Show**, **Pickup**, **Default**. **_Default value: Default_**.

#### _**Examples**_
```json
"required_items": [
  {
    "id": 1,
    "count": 1,
    "type": "pickup"
  }
]
```

***

### **Array defeat_bots**
#### _**Information**_
> Defeat structure. List of required defeat over bots. To complete the step point.

#### _**Fields**_
> * **id** - botID from database **tw_bots_info**.
> * **count** - required amount.

#### _**Examples**_
```json
"defeat_bots": [
  {
    "id": 1,
    "count": 10
  }
]
```

***

### **Array move_to**
#### _**Information**_
> Move structure. It will take passing dots to complete a step point's.

#### _**Fields**_
> * **x** - position by **X**.
> * **y** - position by **Y**.
> * **?world_id** - worldID from database **enum_worlds**. **_Default value: world in which the bot is located is set_**.
> * **?step** - is set ordered through required steps, in the unordered case the steps will be ignored. **_Default value: 1_**.
> * **?pick_up_item** - Pick up an item when reaching a location by action. It's **JSON Object Item data**
> * **?required_item** - Required item for complection. It's **JSON Object Item data**
> * **?navigator** - add a navigator to move to a point. **_Default value: true_**.
> * **?use_in_chat** - end the point after using the chat with the set text.
> * **?end_text** - send a chat msg to the player upon completion of a point.
> * **?finish_quest_step_by_end** - finish quest step by end move to, will automatically move to the last step. **_Default value: false_**.

#### _**Examples**_
```json
"move_to": [
  {
    "step": 1,
    "x": 5690,
    "y": 6353,
    "end_text": "You surveyed the area and saw a suspicious spot a little further away."
  },
  {
    "x": 5962,
    "y": 7505,
    "navigator": false
  },
  {
    "step": 2,
    "x": 9791,
    "y": 8561,
    "use_in_chat": "popa",
    "end_text": "You pochesali popky."
  },
  {
    "x": 5891,
    "y": 7505,
    "pick_up_item":
    {
      "id": 29,
      "enchant": 5
    },
    "use_in_chat": "pick up",
    "finish_quest_step_by_end": true
  },
  {
    "step": 3,
    "world_id": 2,
    "x": 5600,
    "y": 7605,
    "pick_up_item":
    {
      "id": 13,
      "value": 20
    }
  }
]
```
**_Everything can be merged into a single JSON object for multi task._**
