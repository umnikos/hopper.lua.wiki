Hopper.lua can be used within scripts by importing the file as a library. This will give you a single function called `hopper`, which accepts an arguments string with the exact same syntax as the command line interface. This is better than using `shell.run()` to call hopper.lua because it allows for caching various data and thus way faster transfer. The function passes `-once -quiet` by default, use `-forever` and `-verbose` to override them.

Example program to autocraft buckets:

```
local hopper = require("hopper")
...WIP...
```

Chest `ender_storage_6958` is full of iron ingots and chest `ender_storage_6959` is where the finished buckets should go. The program is written in such a way as to not break if the turtle randomly gets rebooted or the source chest runs out of iron ingots.