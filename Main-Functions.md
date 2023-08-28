## Give Node Spawners

* Run Manually: Yes
* Execute as: player
* Command: `/function maze:give_node_spawners`

Description:

Gives the executing player two spawn eggs, which spawn the start node and regular node, respectively.

Note that there is no mechanism in place to prevent the player from placing nodes in a misaligned configuration, or from placing multiple starting nodes, even though either would cause the pack's functionality to break.

In these cases:
- all nodes can be destroyed by running `/function maze:kill_nodes`
- nodes can be destroyed manually with a command such as `/kill @e[type=block_display,tag=node,sort=nearest,limit=1]`


## Start Generation

* Run Manually: Yes
* Execute as: any
* Command: `/function maze:start_generation`

Description:

Begins generation of the maze.

First, a check is done on storage `maze Generating` to see if maze generation is already in progress, and aborts with a message if so.

Otherwise, it executes `function reset_node` as every node and adds the tag "current" to the start node

It then sets data in storage `maze Generating` to allow `tick` to begin the generation loop.