# Wiki for Map Rules Implementation

This documentation describes how to configure various game rules and map elements through configuration files. These rules and configurations are used for defining zones, text messages, and gathering nodes (where players can harvest ores, plants, and other resources) within the game.

## 1. **Zones**

Zones on the map are used to define specific areas where certain rules apply, such as enabling/disabling PvP or other behaviors specific to that zone. Each zone has a unique ID and a customizable name.

### Example:
```
#zone switch_id "name" pvp_status
```
![{16DFD92F-7045-43D5-BED3-5F09D3134AD3}](https://github.com/user-attachments/assets/8fc6c2c1-6aba-4e5d-984a-3ca5da73151d)

- `switch_id`: The zone identifier (e.g., zone number).
- `name`: The zone name.
- `pvp_status`: Whether PvP is enabled in this zone (`1` or `0`).

**Example usage:**
```
#zone 1 "Adventure guild" 0
#zone 2 "Log" 1
```
![{18820A13-6DD3-4720-8E30-3E30FD1E79C7}](https://github.com/user-attachments/assets/67a199cc-a093-45b5-aebd-5545fe2924da)

- Zone 1: Name "Spawn area" PvP disabled.
- Zone 2: Name "Log" PvP enabled.

## 2. **Text Zones**


Text zones allow you to display text entities within specific areas of the map.

### Example:
```
#text switch_id "Text"
```
![{63A44CBD-822B-4805-98C7-711E3A805ACD}](https://github.com/user-attachments/assets/d86069f8-76e4-4cef-be24-ee2c06415f26)

- `switch_id`: The text zone identifier (e.g., zone number).
- `"Text"`: The message that will be displayed to players within this zone.

**Example usage:**
```
#text 1 "Hello"
#text 2 "PvP zone ahead!"
```
![{9108BD88-CED1-42AF-9F79-308E4D88EB8F}](https://github.com/user-attachments/assets/14e7f1e2-40c4-40ea-8884-2949fec5ad6b)

- Zone 1: Displays the message "Hello"
- Zone 2: Displays the message "PvP zone ahead!"

## 3. **Gathering Nodes**

Gathering nodes are specific points on the map where players can harvest resources, such as ore or plants. These nodes have a type (ore or plant), level, health, and a list of items that can be gathered, each with a specific drop chance.

### Example:
```
#node_ore switch_id "Node Name" level health "[ItemID1/chance],[ItemID2/chance]"
#node_plant switch_id "Node Name" level health "[ItemID1/chance],[ItemID2/chance]"
```
![{4C65C221-B5C2-483D-BEE3-3F064FE6406C}](https://github.com/user-attachments/assets/e829bf46-5703-4da1-bda7-6be7cd645579)

- `switch_id`: The node identifier (e.g., node number).
- `"Node Name"`: The name of the node (e.g., "Ore Node" or "Plant Node").
- `level`: The level of the node (integer).
- `health`: The health of the node (integer).
- `"ItemID1/chance ItemID2/chance"`: A list of items and their chances of being harvested, where `ItemID` is the item ID and `chance` is the probability (between 0 and 1).

**Example usage:**
```
#node_ore 1 "Low ore node" 25 10 "[56/5.5],[55/15.7],[54/25.1],[50/80.2]"
#node_plant 2 "Plant Node" 2 50 "[200/0.7],[201/0.2]"
```
![{F21086BE-2AAD-418D-B491-5D59F6F9DE28}](https://github.com/user-attachments/assets/216d6c7f-c839-4e85-84e3-3fb8d4be6ffe)

The odds are normalized to 100% by the server
- Ore Node 1: Name — "Low ore node", Level — 25, Health — 10, Items:
  - Item 56: Drop chance 5.5%.
  - Item 55: Drop chance 15.7%.
  - Item 54: Drop chance 25.1%.
  - Item 50: Drop chance 80.2%.
- Plant Node 2: Name — "Plant Node", Level — 2, Health — 50, Items:
  - Item 200: Drop chance 70%.
  - Item 201: Drop chance 20%.

## Conclusion

This documentation provides a foundation for configuring map rules and behaviors. By utilizing simple configuration commands, you can modify zones, entities, gathering nodes, and various other aspects of the game world. This allows for flexible and dynamic map setups, providing both the game developers and players with an engaging environment.