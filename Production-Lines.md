A `Pioneer` sets up a `Production Line` to produce an `Item` using a `Recipe`.

Wondering if there are 2 different directions to approach this. 
1. Pioneer has some iron ore and they want to process it into items. In which case they start from the source and move down the line producing more complex items until the resources run out. (Input first)
2. Pioneer wants to build 200 iron plates and then decides whether to build its components on site or to import them to the production line. (Output first)

# Use Cases

## Process resource from node
Pioneer has extracted 300 iron ore from the 'Iron Ore - Blue Crater 1' node that they want to process into some items.

1. Pioneers sets up a production line to process iron ore
1. Pioneers selects recipe 'Standard Iron Ingot' (1 iron ore => 1 iron ingot)
1. Pioneers selects the Iron Ore - Blue Crater 1 resource node as ingredient source for iron ore ingredient
1. Pioneer indicates they want to process 300 of the iron ore from the node
1. Warehouse shows that there is 0 iron ore left to process from the 'Iron Ore - Blue Crater 1' node.
1. Warehouse shows that there is 300 iron ingots available to process.

Q: Let's say this node was using a Mk2 miner and I finally upgraded it so now I can get 780 iron from this node. Would I want to automatically upgrade the production to 780 ingots?

**Process 2 nodes of iron ore totaling 600 iron ore into 600 iron ingots**

Set up a production line to build iron ingots using the standard recipe of 1 iron ore -> 1 iron ingot. Import items from multiple resource nodes and build as many iron ingots as possible from the number of iron ore available.


**Process 1 node of iron ore using 300 out of 600 ore into 300 iron ingots**

Set up a production line to build iron ingots using the standard recipe of 1 iron ore -> 1 iron ingot. Import items from a single resource node and customize how much to use.

**Process 1 node of 600 iron ore into 600 iron ingots and those 600 iron ingots into 400 iron plates**

Set up a production line to build:
1. Iron ingots using the standard recipe of 1 iron ore -> 1 iron ingot. Import 600 of single iron ore node.
2. Iron plates using the standard recipe of 3 iron ingots -> 2 iron plates. Import 600 iron ingots from current production line.

**Process 1 iron ore node into 300 iron ingots and 300 steel ingots**

Set up a production line to build:
1. Iron ingots using the standard recipe of 1 iron ore -> 1 iron ingot. Import 300 of single iron ore node.
2. Steel ingots using the standard recipe of 3 iron ore -> 3 steel ingots. Import 300 of single iron ore node.