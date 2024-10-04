# _Scenario Steps_ Field

### **Array steps**
#### _**Information**_
> The scenario steps structure describes sequential actions that are executed in the game, such as displaying messages, teleporting, using emotions, controlling the camera, and checking quest states. These steps are wrapped in specific quest events such as receiving a task, completing a task, or ending the interaction with the quest.

#### _**Fields**_
> * **action** - required field, specifying the type of action. Possible values: `"message"`, `"emote_message"`, `"teleport"`, `"fixed_cam"`, `"check_quest_accepted"`, `"check_quest_completed"`, `"reset_quest"`.
> * **delay** - optional field that defines the delay in milliseconds before the action is executed. **_Default value: 0_**.

### **Action: message**
#### _**Information**_
> Sends a message to the player through the game's broadcast system.

#### _**Fields**_
> * **text** - the message text that will be sent to the player.

#### _**Example**_
```json
{
  "action": "message",
  "delay": 100,
  "text": "Welcome to the tutorial!"
}
```

### **Action: emote_message**
#### _**Information**_
> Sends a message along with an emotion and an emoticon that is displayed in the player’s interface.

#### _**Fields**_
> * **emote_type** - the type of emotion to be displayed on the player's character. **_Default value: EMOTE_NORMAL_**.
> * **emoticon_type** - the type of emoticon to be displayed in the chat. **_Default value: -1 (no emoticon)_**.
> * **text** - the message text that will be sent to the player.

#### _**Example**_
```json
{
  "action": "emote_message",
  "delay": 200,
  "emote_type": 1,
  "emoticon_type": 2,
  "text": "Let's get started!"
}
```

### **Action: teleport**
#### _**Information**_
> Teleports the player's character to a specified position on the map.

#### _**Fields**_
> * **position** - an object containing the teleportation coordinates.
>   * **x** - position on the **X** axis.
>   * **y** - position on the **Y** axis.
> * **text** - the message that will be sent to the player after teleportation.

#### _**Example**_
```json
{
  "action": "teleport",
  "delay": 300,
  "position": {
    "x": 100.0,
    "y": 200.0
  },
  "text": "You have been teleported!"
}
```

### **Action: fixed_cam**
#### _**Information**_
> Fixes the camera at a specified position on the map, locking the camera control for the player.

#### _**Fields**_
> * **position** - an object containing the coordinates for fixing the camera.
>   * **x** - position on the **X** axis.
>   * **y** - position on the **Y** axis.
> * **start_text** - the message that will be sent to the player when the camera is locked.
> * **end_text** - the message that will be sent to the player when the camera control is restored.

#### _**Example**_
```json
{
  "action": "fixed_cam",
  "delay": 400,
  "position": {
    "x": 150.0,
    "y": 250.0
  },
  "start_text": "Camera is locked on your position.",
  "end_text": "Camera control is restored."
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

### Example JSON for a scenario:
```json
{
  "steps": [
    {
      "action": "message",
      "delay": 100,
      "text": "Welcome to the tutorial!"
    },
    {
      "action": "emote_message",
      "delay": 200,
      "emote_type": 1,
      "emoticon_type": 2,
      "text": "Let's get started!"
    },
    {
      "action": "teleport",
      "delay": 300,
      "position": {
        "x": 100.0,
        "y": 200.0
      },
      "text": "You have been teleported!"
    },
    {
      "action": "fixed_cam",
      "delay": 400,
      "position": {
        "x": 150.0,
        "y": 250.0
      },
      "start_text": "Camera is locked on your position.",
      "end_text": "Camera control is restored."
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

# _Scenario Steps_ Field with Quest Wrapping

### Example JSON for a quest scenario:

```json
{
  "on_recieve_task": {
    "steps": [
      {
        "action": "message",
        "delay": 100,
        "text": "You have received a new task!"
      },
      {
        "action": "teleport",
        "delay": 200,
        "position": {
          "x": 120.0,
          "y": 340.0
        },
        "text": "Let's begin the task!"
      }
    ]
  },
  "on_complete_task": {
    "steps": [
      {
        "action": "message",
        "delay": 100,
        "text": "Congratulations, you have completed the task!"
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
        "action": "message",
        "delay": 100,
        "text": "Thank you for completing the quest!"
      }
    ]
  }
}
```

#### _**Quest Wrapping**_
> Quest scenarios are wrapped inside the following keys:
> * **on_recieve_task** - Actions triggered when the player receives the quest dialog task.
> * **on_complete_task** - Actions triggered when the player completes the quest dialog task.
> * **on_end** - Actions triggered when the quest ends or the dialog concludes end.