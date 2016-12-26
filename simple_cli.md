# simple_cli tool

simple_cli is a simple Command Line Interface (CLI) that allows you to evaluate Python expressions while maintaining an active connection to a robot.

## Invoking simple_cli
* From the shell, type "simple_cli" to start Python and connect to the robot. Note: cozmo-tools must be on your search path.
* Type "simple_cli VIEWER" to start the SDK's camera viewer (tkviewer) along with the robot connection.

## simple_cli Commands
* exit: quit all the running activities

* monitor(robot[, Event]):
.. Monitor all SDK events in the dispatch table, or a specific type of SDK Event.

* unmonitor(robot[, Event]): Turn offf monitoring.

* viewer(robot): Start a 3D real-time model of the World around Cozmo. See the world_viewer documentation for a list of commands.

* runfsm(module_name): Import or reload a state machine module and run the state machine (which must have the same name as the module.)

* tracefsm([trace_level]): Sets the FSM trace level, from 0 to 9. With no argument, returns the current trace level.
** 0 : No tracing.
** 1 : State node start.
