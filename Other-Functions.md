## Tick

* Run Manually: No
* Execute as: server
* Command: -

Description:

The server runs this function once every tick.

It constantly checks for the entities initially spawned by the spawn eggs given by `give_node_spawners` and immediately replaces them with ones that are correctly aligned with blocks.

While there is data set in storage `maze Generating`, it also calls `step` every tick.


## Reset Node

* Run Manually: No
* Execute as: Node `@e[type=block_display,tag=node]`
* Command: -

Description:

Restores the floor and walls surrounding a maze node and clears the air within those walls.

The total area affected is 7x7, centered on the node, and a total of 5 blocks in height: 1 in the floor, and 4-high walls.

Entities in the area are not affected by the function.

Also removes the tags "current", "visited", "prev_e", "prev_s", "prev_w", and "prev_n" from the node if they are present.

This function is executed by `start_generation` one time as each node present in the world.


## Step

* Run Manually: No
* Execute as: Node with tag "current" `@e[type=block_display,tag=node,tag=current]`
* Command: -

Description:

Represents one "step" of the maze generation algorithm.

It tags the executor (the node tagged "current") with the tag "visited".

Executes `forward` as a random unvisited neighbor, if one exists.

Executes `backtrack` unless an unvisited neighbor is present.


## Forward

* Run Manually: No
* Execute as: Random unvisited neighbor to node with tag "current" `@e[type=minecraft:block_display,tag=node,tag=!visited,distance=5.5..6.5,sort=random,limit=1]`
* Command: -

Description:

Represents one "forward step" of the maze generation algorithm.

Checks 6 blocks in each direction from the executing node for a node with tag "current" and adds the corresponding previous tag ("prev_e", "prev_s", etc.)

Removes tag "current" from all other nodes that have it, and adds it to the executing node.


## Backtrack

* Run Manually: No
* Execute as: Node with tag "current" `@e[type=block_display,tag=node,tag=current]`
* Command: -

Description:

If the executing node also has tag "start", calls `end_generation` to complete maze generation. Otherwise, "backtracks" one node.

The tag "current" is removed from the executing node. If the executing node has tag "prev_e", the node 6 blocks to the east is given tag "current". This check is subsequently done for the other three cardinal directions.
