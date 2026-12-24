# Neural Net Planning

## Configuration Paramters
- `reward`
    - `kill <int>`: points for a player kill
    - `attack <int>`: points for doing damage to a player
    - `damage <int>`: points for taking damage
    - `death <int>`: points for dying
    - `shield_hit <int>`: points for attacking a blocking shield
    - `shield_break <int>`: points for disabling a shield
    - `block <int>`: points for a successful shield block
- `target`: username of the player to target

## Input
| Neuron Count | Relevance | Encoding |
| --- | --- | --- |
| 3 | relative target player position | raw coord for every neuron |
| 1 | distance to target | raw distance scalar |
| 2 | relative angle to target | pitch and yaw in degrees |
| 1 | active hotbar slot | raw 0-8 |
| 9 | hotbar items | [item encoding](#item-encoding) |
| 9 | hotbar item durabilities | normalized to 0-1 (tentative) |
| 4 | armor slots | [item encoding](#item-encoding) |
| 4 | armor slot durabilities | normalized to 0-1 (tentative) |
| 4 | target armor slots | [item encoding](#item-encoding) |
| 1 | target active weapon | [item encoding](#item-encoding) |
| 1 | hit count on target | raw |
| 1 | health | raw (might normalize to 0-1) |
| undetermined | environment blocks | [environment encoding](#environment-encoding) |
| undetermined | environment entities | [environment encoding](#environment-encoding) |


## Output
Notes:
- outputs will all be activated, meaning 0-1 values only
- All changes are applied in the same frame

| Neuron Count | Relevance | Use (output as `o`) |
| --- | --- | --- |
| 2 | mouse x and y movement | `(o * 2) - 1` for both neurons to obtain values between -1 and 1, map those to a range of acceptable rotation speeds |
| 9 | active hotbar slot | weighted random based on values |
| 2 | click | `round(o)` where 0 is no click and 1 is click, for both mouse buttons |
| 1 | jump | `round(o)` where 0 is no jump and 1 is jump |
| 1 | crouch | `round (o)` where 0 is no crouch and 1 is crouch |
| 2 | movement | `round(o * 2) - 1` where -1 is left or back, 0 is no movement, and 1 is forward or right. one neuron for each axis |


## Item Encoding
**TODO**

## Environment Encoding
Only put in blocks and entities we can raytrace to.
