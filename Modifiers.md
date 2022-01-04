| Modifier  | Description |
| ------------- | ------------- |
| REPLACE | Overwrites the existing effect under the same name with the one specified or applies it if one does not exist already. This is the default option if one is not specified. |
| REFRESH | Refreshes the duration of the effect, only if the remaining duration on the player is lower than the time specified in the command. If the remaining duration of the effect is higher, do nothing. |
| ADD | Adds the specified time to the remaining duration of the effect. This also keeps the value on the player and ignores the one specified in the command. |
| SUBTRACT | Subtracts the specified time from the remaining duration of the effect. This also keeps the value on the player and ignores the one specified in the command. |
| KEEP | If the player already has the specified effect, do not modify anything. If the player does not have this effect, then apply it normally. |