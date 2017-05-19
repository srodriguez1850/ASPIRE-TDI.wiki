## What is a Subtask?

A Subtask is a block of movement that the drone executes. The combination of Subtasks form an Action. Subtasks receive the argument list and pop the necessary arguments needed for each Subtask. The following is a list of all implemented Subtasks, with the following format.

> * subtask_identifier (# of parameters): Brief description of the Subtask.
>   * Parameter 1: Parameter description
>   * Parameter 2: Parameter description
>   * Parameter n: Parameter description

## Subtask List

* move_to_home (0 parameters): Move the drone to the position specified in HOME_COORD within tdi_constants.py.
* move_to_location (3 parameters): Move the drone to an XYZ position specified within the parameters.
  * Parameter 1: Target X position
  * Parameter 2: Target Y position
  * Parameter 3: Target Z position