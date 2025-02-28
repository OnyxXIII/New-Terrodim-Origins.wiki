
***
# Human Origin Powers

* Good neighbor
  * You are a pleasant person for Villagers to have around.
        -Villagers give you a minor discount on goods.-
* Infection prone
  * more damage from zombies
* Crop rotation
  * Triple drops from wheat
* Mass manufacturing
  * Recipes with iron in them have a chance of returning an iron nugget or ingot
* Standardized training
  * extra armor from iron & chainmail
* Superior technology
  * Only you can craft cannons and cannonballs.
* Practice every day
  * 200% damage with swords
* Thrifty
  * You don't lose precious gems and gold, or maps when you die.
* Inventor's efficiency
  * get double TNT when crafting TNT

## Code Explanation

### Good Neighbor

```
{
    // TRADE DISCOUNT

    // Provides constant positive reputation with nearby villagers, increasing the player's discounts with those villagers over time
    "name": "\u00A7a\u00A7nGood Neighbor",
    "description": "You are a pleasant person for Villagers to have around.\n-Villagers give you a minor discount on goods.-",
    "type": "origins:multiple",

    // Add tag to player to select them as "Human"
    "apply_tag": {
        "type": "origins:action_on_callback",
        "entity_action_added": {
            "type": "origins:execute_command",
            "command": "tag @s add Human"
        },
        // Remove the tag if the player changes origin or otherwise loses the power.
        "entity_action_lost": {
            "type": "origins:execute_command",
            "command": "tag @s remove Human"
        }
    },

    // Apply positive reputation gossips to nearby villagers periodically
    "discount": {
        "type": "origins:action_over_time",
        "interval": 10,
        "entity_action": {
            "type": "origins:and",
            "actions": [
                {
                    "type": "origins:execute_command",
                    "command": "execute at @s as @e[type=villager,distance=..7] run data merge entity @s {Gossips:[{Target:[I;1,1,1,1],Type:'minor_positive',Value:110}]}",
                    "permission_level": 2
                },
                {
                    "type": "origins:execute_command",
                    "command": "execute at @s as @e[type=villager,distance=..7] run data modify entity @s Gossips[{Target:[I;1,1,1,1]}].Target set from entity @p[tag=Human] UUID",
                    "permission_level": 2
                }
            ]
        }
    }
}
```

The Good Neighbor power uses the Origins "[Multiple](https://origins.readthedocs.io/en/latest/types/power_types/multiple/)" type, because it needs two discrete actions:
1. The first action, using Origins "[Action on Callback](https://origins.readthedocs.io/en/latest/types/power_types/action_on_callback/)" ensures that the player always has the [tag](https://minecraft.wiki/w/Commands/tag) `Human`
2. The second action, using Origins "[Action Over Time](https://origins.readthedocs.io/en/latest/types/power_types/action_over_time/)" to run two "[Execute Command](https://origins.readthedocs.io/en/latest/types/entity_action_types/execute_command/)" actions every half-second (10 ticks). The commands modify each nearby Villager's [data](https://minecraft.wiki/w/Villager#Data_values) with an additional "Gossip" increasing their positive opinion of the player.