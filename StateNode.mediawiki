StateNode is the base class for all state machine nodes. cozmo_fsm provides a collection of built-in node types such as Say and Turn that are subclasses (directly or indirectly) of StateNode. You can also make your own node classes by subclassing StateNode.

StateNode provides six methods that users can override:

'''def''' start(self, event=None):
: This defines the action that should be taken when the node is activated. Be sure to include a call to super().start(event) as part of your start function.

'''def''' stop(self):
: The action that should be taken when a state node is deactivated. Not usually needed, but useful for cleanup actions. Be sure to include a call to super().stop() as part of your stop function.