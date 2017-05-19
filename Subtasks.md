## What is a Subtask?

A Subtask is a block of movement that the drone executes. The combination of Subtasks form an Action. Subtasks receive the argument list and pop the necessary arguments needed for each Subtask.

## Subtask List

* move_to_home (0 parameters): Move the drone to the position specified in HOME_COORD within tdi_constants.py.
* move_to_location (3 parameters): Move the drone to an XYZ position specified within the parameters.
  * 1st parameter: Target X position
  * 2nd parameter: Target Y position
  * 3rd parameter: Target Z position