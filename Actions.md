## What is an Action?

An Action is an overarching command that a drone executes. It is comprised by a combination of Subtasks. The following is a list of all implemented Actions, with the following format.

> * Action Name (action_identifier) - (total # of parameters): Brief description of the Action.
>   * Subtask 1 (# parameters)
>   * Subtask 2 (# parameters)
>   * Subtask n (# parameters)

See the [Subtasks](https://github.com/srodriguez1850/ASPIRE-TDI/wiki/Subtasks) page for information about Subtask parameters.

## Subtask List

* Return Home (return_home) - 0 parameters: Move the drone to the location specified within the Task Delegation Interface's Options.  The value of HOME_COORD (Home Coordinates) can be changed in tdi_constants.py.
* Move To Position Debug (move_to_position_debug) - 3 parameters: Move to a specified XYZ coordinate in the active drone space.
  * move_to_position (3)