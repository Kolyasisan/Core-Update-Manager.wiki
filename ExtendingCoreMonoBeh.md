# Extending CoreMonoBeh to support additional loops and/or methods.

Extending CoreMonoBeh is relatively easy. However, you need to be aware of a few decisions that were made to support [ExecuteAlways] and to reduce bloat.

CoreMonoBeh has RegisterRoutine() and UnregisterRoutine() which manage the subscription of the script instance to various loops. You should override this method in order to properly support [ExecuteAlways], because internally this method is called when CoreMonoBeh figures that it's being called from the editor when not in play mode (all checks are stripped out in the player).

Likewise, there are also OnEnableRoutine() and OnDisableRoutine() that are designed for you to handle updates of your UpdateLoopSetting structs (like setting the eligibility for update mimicking the MonoBehaviour's enabled property).

# Example
Here, for example, is a GameBeh script, which extends CoreMonoBeh and adds a new update method.
```C#
public abstract class GameBeh : CoreMonoBeh, ICoreGameplayUpdatable
{
    public UpdateLoopSettings UpdateLoopSettings_CoreGameplayUpdate { get; set; }

    public virtual void CoreGameplayUpdate()
    {

    }

    protected override void RegisterRoutine()
    {
        base.RegisterRoutine();

        CoreInitSetup();

        //For editor lazy initialization.
#if UNITY_EDITOR
        CoreUpdateLoop.TryInitialize();
        CoreLateUpdateLoop.TryInitialize();
#endif

        CoreUpdateLoop.Instance.EnqueueBehaviour(this);
        CoreLateUpdateLoop.Instance.EnqueueBehaviour(this);
        CoreGameplayUpdateLoop.Instance.EnqueueBehaviour(this);
    }

    protected override void UnregisterRoutine()
    {
        base.UnregisterRoutine();

        UpdateLoopSettings settings;

        settings = UpdateLoopSettings_CoreGameplayUpdate;
        settings.ShouldBeRegistered = false;
        UpdateLoopSettings_CoreGameplayUpdate = settings;

        CoreGameplayUpdateLoop.Instance.NeedsRemovals |= UpdateLoopSettings_CoreGameplayUpdate.IsValid;
    }

    protected override void OnEnableManagementRoutine()
    {
        base.OnEnableManagementRoutine();

        UpdateLoopSettings settings;

        settings = UpdateLoopSettings_CoreGameplayUpdate;
        settings.EligibleForUpdate = true;
        UpdateLoopSettings_CoreGameplayUpdate = settings;
    }

    protected override void OnDisableManagementRoutine()
    {
        base.OnDisableManagementRoutine();

        UpdateLoopSettings settings;

        settings = UpdateLoopSettings_CoreGameplayUpdate;
        settings.EligibleForUpdate = false;
        UpdateLoopSettings_CoreGameplayUpdate = settings;
    }
}
```