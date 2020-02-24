# Extending CoreMonoBeh to support additional loops and/or methods.

Extending CoreMonoBeh is relatively easy. However, you need to be aware of a few decisions that were made to support [ExecuteAlways] and to reduce bloat.

CoreMonoBeh has RegisterRoutine() and UnregisterRoutine() which manage the subscription of the script instance to various loops. You should override this method in order to properly support [ExecuteAlways], because internally this method is called when CoreMonoBeh figures that it's being called from the editor when not in play mode (all checks are stripped out in the player).

Likewise, there are also OnEnableRoutine() and OnDisableRoutine() that are designed for you to handle updates of your UpdateLoopSetting structs (like setting the eligibility for update mimicking the MonoBehaviour's enabled property).