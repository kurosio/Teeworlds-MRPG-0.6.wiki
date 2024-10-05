# _Scenario Steps_ Field

### **Array steps**
#### _**Information**_
> The scenario steps structure defines the sequential actions executed in the game. These actions include displaying messages, teleporting, using emotions, controlling the camera, and checking quest states. These steps can be wrapped in quest-specific events like receiving a task, completing a task, or ending the quest dialog.

#### _**Fields**_
> * **action** - required field specifying the type of action. Possible values: `"game_message"`, `"teleport"`, `"fixed_cam"`, `"check_quest_accepted"`, `"check_quest_completed"`, `"reset_quest"`.
> * **delay** - optional field specifying the delay in milliseconds before the action is executed. **_Default value: 0_**.

### **Action: game_message**
#### _**Information**_
> Sends a message to the player through the chat or broadcast system, with optional emote and emoticon support.

#### _**Fields**_
> * **chat** - (optional) the message text that will be sent to the chat system. **_Default: "\0"_**
> * **broadcast** - (optional) the message text that will be broadcasted to the player. **_Default: "\0"_**
> * **emote** - (optional) type of emotion displayed by the player's character. **_Default value: -1 (no emote)_**.
> * **emoticon** - (optional) type of emoticon shown in the chat. **_Default value: -1 (no emoticon)_**.

#### _**Example**_
```json
{
  "action": "game_message",
  "delay": 100,
  "chat": "Welcome to the tutorial!",
  "broadcast": "Prepare for your first mission.",
  "emote": 1,
  "emoticon": 2
}
```

### **Action: teleport**
#### _**Information**_
> Teleports the player's character to the specified position on the map.

#### _**Fields**_
> * **position** - an object containing the teleportation coordinates.
>   * **x** - position on the **X** axis.
>   * **y** - position on the **Y** axis.

#### _**Example**_
```json
{
  "action": "teleport",
  "delay": 300,
  "position": {
    "x": 100.0,
    "y": 200.0
  }
}
```

### **Action: fixed_cam**
#### _**Information**_
> Fixes the camera at a specified position on the map, locking the camera control for the player.

#### _**Fields**_
> * **position** - an object containing the coordinates for fixing the camera.
>   * **x** - position on the **X** axis.
>   * **y** - position on the **Y** axis.
> * **text** - the message that will be broadcasted when the camera is fixed.

#### _**Example**_
```json
{
  "action": "fixed_cam",
  "delay": 400,
  "position": {
    "x": 150.0,
    "y": 250.0
  },
  "text": "Camera is locked on your position."
}
```

### **Action: check_quest_accepted**
#### _**Information**_
> Checks whether the quest with the specified `quest_id` has been accepted. The action will only proceed if the quest has been accepted.

#### _**Fields**_
> * **quest_id** - the identifier of the quest to check, should match the ID in the database.

#### _**Example**_
```json
{
  "action": "check_quest_accepted",
  "delay": 0,
  "quest_id": 1
}
```

### **Action: check_quest_completed**
#### _**Information**_
> Checks whether the quest with the specified `quest_id` has been completed. The action will only proceed if the quest has been completed.

#### _**Fields**_
> * **quest_id** - the identifier of the quest to check.

#### _**Example**_
```json
{
  "action": "check_quest_completed",
  "delay": 0,
  "quest_id": 1
}
```

### **Action: reset_quest**
#### _**Information**_
> Resets the state of the quest with the specified `quest_id` (for example, to allow it to be done again).

#### _**Fields**_
> * **quest_id** - the identifier of the quest to reset.

#### _**Example**_
```json
{
  "action": "reset_quest",
  "delay": 0,
  "quest_id": 1
}
```

---

### Example JSON for a Scenario

```json
{
  "steps": [
    {
      "action": "game_message",
      "delay": 100,
      "chat": "Welcome to the tutorial!",
      "broadcast": "Prepare for your first mission.",
      "emote": 1,
      "emoticon": 2
    },
    {
      "action": "teleport",
      "delay": 300,
      "position": {
        "x": 100.0,
        "y": 200.0
      }
    },
    {
      "action": "fixed_cam",
      "delay": 400,
      "position": {
        "x": 150.0,
        "y": 250.0
      },
      "text": "Camera is locked on your position."
    },
    {
      "action": "check_quest_accepted",
      "delay": 0,
      "quest_id": 1
    },
    {
      "action": "check_quest_completed",
      "delay": 0,
      "quest_id": 1
    },
    {
      "action": "reset_quest",
      "delay": 0,
      "quest_id": 1
    }
  ]
}
```

---

# _Scenario Steps_ Field with Quest Wrapping

### **Quest Wrapping Example**

```json
{
  "on_recieve_task": {
    "steps": [
      {
        "action": "game_message",
        "delay": 100,
        "chat": "You have received a new task!",
        "broadcast": "Prepare to begin the quest.",
        "emote": 1,
        "emoticon": 2
      },
      {
        "action": "teleport",
        "delay": 200,
        "position": {
          "x": 120.0,
          "y": 340.0
        }
      }
    ]
  },
  "on_complete_task": {
    "steps": [
      {
        "action": "game_message",
        "delay": 100,
        "broadcast": "Congratulations, you have completed the task!"
      },
      {
        "action": "check_quest_completed",
        "delay": 0,
        "quest_id": 1
      }
    ]
  },
  "on_end": {
    "steps": [
      {
        "action": "game_message",
        "delay": 100,
        "chat": "Thank you for completing the quest!"
      }
    ]
  }
}
```

#### _**Quest Wrapping**_
> Quest scenarios are wrapped inside the following keys:
> * **on_recieve_task** - Actions triggered when the player receives the quest dialog task.
> * **on_complete_task** - Actions triggered when the player completes the quest dialog task.
> * **on_end** - Actions triggered when the quest ends or the dialog concludes.

---

Here’s the expanded description for the item event scenario, similar to the structure you provided. This handles events like receiving an item, losing it, equipping it, and unequipping it.

---

# _Item Event Scenario_ Field with Event Wrapping

### **Event Wrapping Example**

```json
{
  "on_event_got": {
    "steps": [
      {
        "action": "game_message",
        "delay": 100,
        "chat": "You have received a new item!",
        "broadcast": "A powerful artifact has been added to your inventory.",
        "emote": 3,
        "emoticon": 5
      }
    ]
  },
  "on_event_lost": {
    "steps": [
      {
        "action": "game_message",
        "delay": 100,
        "chat": "You have lost an important item!",
        "broadcast": "An artifact was lost from your inventory."
      }
    ]
  },
  "on_event_equip": {
    "steps": [
      {
        "action": "game_message",
        "delay": 200,
        "chat": "You have equipped the item.",
        "broadcast": "You are now equipped with a new artifact.",
        "emote": 2,
        "emoticon": 3
      },
      {
        "action": "teleport",
        "delay": 300,
        "position": {
          "x": 500.0,
          "y": 600.0
        },
        "text": "Teleporting to a safe zone after equipping the artifact."
      }
    ]
  },
  "on_event_unequip": {
    "steps": [
      {
        "action": "game_message",
        "delay": 100,
        "broadcast": "You have unequipped the artifact."
      }
    ]
  }
}
```

#### _**Event Wrapping**_
> Item event scenarios are wrapped inside the following keys:
> * **on_got** - Actions triggered when the player receives the item.
> * **on_lost** - Actions triggered when the player loses the item.
> * **on_equip** - Actions triggered when the player equips the item.
> * **on_unequip** - Actions triggered when the player unequips the item.

---