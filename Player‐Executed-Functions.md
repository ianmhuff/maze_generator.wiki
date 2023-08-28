# Main Functions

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


# Node Management Functions

## Hide Nodes

* Run Manually: Yes
* Execute as: any
* Command: `/function maze:hide_nodes`

Description:

Makes maze nodes invisible.

Does not inhibit their functionality; the change is purely visual.


## Show Nodes

* Run Manually: Yes
* Execute as: any
* Command: `/function maze:show_nodes`

Description:

Makes maze nodes visible and updates their color if necessary.

The start node will be shown as lime concrete, while other nodes are shown as purple concrete.

Does not inhibit their functionality; the change is purely visual.


## Kill Nearest Node

* Run Manually: Yes
* Execute as: any
* Command: `/function maze:kill_nearest_node`

Description:

Destroys the nearest maze node to the executing player.

Use carefully, this command cannot be undone! If you change your mind, you'll have to replace the node manually.


## Kill Nodes

* Run Manually: Yes
* Execute as: any
* Command: `/function maze:kill_nodes`

Description:

Destroys all maze nodes.

Use carefully, this command cannot be undone! If you change your mind, you'll have to replace all of the nodes manually.


## End Generation

* Run Manually: Yes, situationally
* Execute as: any
* Command: `/function end_generation`

Description:

Ends the maze generation process.

Removes the wall to the east of all nodes tagged with "prev_e" with a fill command. This is subsequently done for the other three cardinal directions.

Removes the data from storage `maze Generating`, which halts the calling of `step` every tick.

Notifies players of the completion with a message.

This function is typically run automatically. However, it can be run manually to interrupt an in-progress maze generation. In this case, the walls will be removed for all nodes that have been visited up to that point, likely resulting in an incomplete maze. This can be useful if maze generation is taking longer than expected or desired.
