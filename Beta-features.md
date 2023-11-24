These are features currently being developed and can be found on the `development` branch.

### -from_limit_max and -to_limit_min
`-from_limit_max` sets a maximum amount of items that can be in the source, and if there are more, none will be hoppered at all.
`-to_limit_min` sets a minimum amount of items that there must be at the destination for anything to be hoppered.
`-refill` - alias for `-to_limit_min 1 -per_chest -per_item`

Examples:

`hopper *manip* *chest* *:rotten_flesh *:spider_eye *:bone *:string -from_limit_max 10 -per_item` - Clears the player's inventory from mob drops. Crucially, it doesn't do it if there's a lot of the same item, the goal being that if you're trying to craft things out of string or are trying to move string around, you can do so without any hassle.

`hopper *chest* *shulker* -refill` - Fills shulker boxes with items from the chests, but only if the shulker box already contains at least one of said item. This is useful for quickly sorting items into shulkers without having to run an individual instance of hopper.lua per item or per box.

### Disk drive peripheral

Any items hoppered into a disk drive will immediately be ejected out of it, essentially making it a more powerful dropper.

Example: `hopper *chest* *drive* *cobble* -from_limit 128 -per_item` - send cobblestone and its relatives to be dropped into lava