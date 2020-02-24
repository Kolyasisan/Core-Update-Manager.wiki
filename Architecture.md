# Core Update Manager architecture
Core Update Manager consists of several key components that make it work:
* Various interfaces that inherit from IUpdatableBase (such as ICoreUpdatable). Scripts with their implementation receive update methods and provide the UpdateLoopSettings (CoreMonoBeh has three of them: ICoreUpdatable, ICoreLateUpdatable, ICoreFixedUpdatable).
* UpdateLoopSettings that are being provided by the interfaces. Those describe how a particular script should behave once registered with the system (with variables such as if it should receive update methods at this point in time and its update order/priority).
* BehaviourLoops that store and manage various script instances.
* Arbitrary pollers that ask the BehaviourLoops to iterate on their scripts. The default pollers hook into Unity's PlayerLoopSystem, but yours can coming from anywhere.
* CoreUpdateManager script that holds all the current loops and manages situations like assembly reload, loop debug with a special window and play mode exit.

It is not difficult to dig into the implementation and figure everything in order to create your own behaviours without touching the package itself.