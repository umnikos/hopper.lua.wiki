As an abstraction over cc inventory methods, hopper.lua can afford to add a few more useful peripheral names to the roster, or to simplify the way existing peripherals work

### 1. `self` peripheral

If hopper.lua is ran on a turtle that is connected to a wired modem, the `self` peripheral name will be present and will represent the turtle's own inventory (16 slots). It can then transfer items to and from any chests connected to that wired modem

Example: `hopper *chest* self *iron_ingot* -to_slot 1 -to_slot 3 -to_slot 6 -to_limit 16 -per_slot` - Transfer iron ingots from a connected chest to the turtle's inventory in the shape of a bucket, in preparation for crafting buckets with `turtle.craft()`

### 2. Bound introspection module in a manipulator

Supplying the peripheral name of a manipulator with a bound introspection module in it will act as the inventory of the player the module is bound to (36 slots). If the player is offline it will instead represent a chest with 0 slots, and thus no transfers to and from it will be attempted.

Example: `hopper *chest* *manipulator* *steak* -to_slot 9` - Keep the last slot in your hotbar constantly full of steak to eat 