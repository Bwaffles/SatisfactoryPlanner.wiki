A `Pioneer` sets up a `Production Line` to produce an `Item` using a `Recipe`.

Wondering if there are 2 different directions to approach this. 
1. Pioneer has some iron ore and they want to process it into items. In which case they start from the source and move down the line producing more complex items until the resources run out. (Input first)
2. Pioneer wants to build 200 iron plates and then decides whether to build its components on site or to import them to the production line. (Output first)

# Use Cases

## Process all resources from node

Pioneer has extracted 300 iron ore from the 'Iron Ore - Blue Crater 1' node that they want to process into some items.

1. Pioneer sets up 'Production Line 1' to process iron ore
1. Pioneer selects recipe 'Standard Iron Ingot' (30 iron ore => 30 iron ingots)
1. Pioneer selects the 'Iron Ore - Blue Crater 1' resource node as ingredient source for iron ore ingredient
1. Pioneer indicates they want to process 300 of the iron ore from the node

**Warehouse**
* Iron Ore: 0
  - Blue Crater 1: 0
* Iron Ingot: 300
  - Production Line 1: 300

## Process some resources from node

Pioneer has extracted 300 iron ore from the 'Iron Ore - Blue Crater 1' node that they want to process into some items.

1. Pioneer sets up 'Production Line 1' to process iron ore
1. Pioneer selects recipe 'Standard Iron Ingot' (30 iron ore => 30 iron ingots)
1. Pioneer selects the 'Iron Ore - Blue Crater 1' resource node as ingredient source for iron ore ingredient
1. Pioneer indicates they want to process 150 of the iron ore from the node

**Warehouse**
* Iron Ore: 150
  - Blue Crater 1: 150
* Iron Ingot: 150
  - Production Line 1: 150

## Process resources from multiple nodes

Pioneer has extracted 300 iron ore from the 'Iron Ore - Blue Crater 1' and 300 iron ore from 'Iron Ore - Blue Crater 2' nodes that they want to process into some items.

1. Pioneer sets up 'Production Line 1' to process iron ore
1. Pioneer selects recipe 'Standard Iron Ingot' (30 iron ore => 30 iron ingots)
1. Pioneer selects the 'Iron Ore - Blue Crater 1' resource node as ingredient source for iron ore ingredient
1. Pioneer indicates they want to process 300 of the iron ore from the node
1. Pioneer selects the 'Iron Ore - Blue Crater 2' resource node as ingredient source for iron ore ingredient
1. Pioneer indicates they want to process 300 of the iron ore from the node

**Warehouse**
* Iron Ore: 0
  - Blue Crater 1: 0
  - Blue Crater 2: 0
* Iron Ingot: 600
  - Production Line 1: 600

## Process multiple items in single production line

Pioneer has extracted 300 iron ore from the 'Iron Ore - Blue Crater 1' node that they want to process into some items.

1. Pioneer sets up 'Production Line 1' to process iron ore
1. Pioneer selects recipe 'Standard Iron Ingot' (30 iron ore => 30 iron ingots)
1. Pioneer selects the 'Iron Ore - Blue Crater 1' resource node as ingredient source for iron ore ingredient
1. Pioneer indicates they want to process 300 of the iron ore from the node to make 300 iron ingots
1. Pioneer indicates they want to process the produced iron ingots
1. Pioneer selects recipe 'Standard Iron Plate' (30 iron ingots => 20 iron plates)
1. Pioneer indicates they want to process 300 of the iron ingots to make 200 iron plates

**Warehouse**
* Iron Ore: 0
  - Blue Crater 1: 0
* Iron Ingot: 0
  - Production Line 1: 0
* Iron Plate: 200
  - Production Line 1: 200

## Process items using ingredients from other production lines

Pioneer has extracted 300 iron ore from the 'Iron Ore - Blue Crater 1' node that they want to process into some items.

1. Pioneer sets up 'Production Line 1' to process iron ore
1. Pioneer selects recipe 'Standard Iron Ingot' (1 iron ore => 1 iron ingot)
1. Pioneer selects the 'Iron Ore - Blue Crater 1' resource node as ingredient source for iron ore ingredient
1. Pioneer indicates they want to process 300 of the iron ore from the node to make 300 iron ingots
1. Pioneer sets up 'Production Line 2' to process iron ingots
1. Pioneer selects recipe 'Standard Iron Plate' (30 iron ingots => 20 iron plates)
1. Pioneer selects 'Production Line 1' as ingredient source for iron ingot ingredient
1. Pioneer indicates they want to process 300 of the iron ingots to make 200 iron plates

**Warehouse**
* Iron Ore: 0
  - Blue Crater 1: 0
* Iron Ingot: 0
  - Production Line 1: 0
* Iron Plate: 200
  - Production Line 2: 200
