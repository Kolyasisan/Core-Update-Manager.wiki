# Extending CoreMonoBeh to support additional loops and/or methods.

Extending CoreMonoBeh is relatively easy. However, you need to be aware of a few decisions that were made to support [ExecuteAlways] and to reduce bloat.

CoreMonoBeh has RegisterRoutine() and UnregisterRoutine() which manage the subscription of the script instance to various loops. You should override this method in order to properly support [ExecuteAlways], because internally this method is called when CoreMonoBeh figures that it's being called from the editor when not in play mode (all checks are stripped out in the player).

Likewise, there are also OnEnableRoutine() and OnDisableRoutine() that are designed for you to handle updates of your UpdateLoopSetting structs (like setting the eligibility for update mimicking the MonoBehaviour's enabled property).

# Example
Here is an example of implementing a full new loop and an extension of a CoreMonoBeh (without polling though).

An interface
```C#
public interface ICoreGameplayUpdatable : IUpdatableBase
{
    void CoreGameplayUpdate();
    UpdateLoopSettings UpdateLoopSettings_CoreGameplayUpdate { get; set; }
}
```

A loop
```C#
[ExecuteAlways]
public class CoreGameplayUpdateLoop : BehaviourLoopInstance<ICoreGameplayUpdatable>
{
    public static CoreGameplayUpdateLoop Instance { get; private set; }

    public static bool IsInited { get; set; }


    //Creation of the loop.
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
    public static void TryInitialize()
    {
        if (IsInited)
            return;

        IsInited = true;
        Instance = new CoreGameplayUpdateLoop();
        Instance.RegisterLoopToUpdateManager();

        GameplayUpdatePoller.CoreGameplayUpdatePoller.Hook();
    }

    //Called when exiting the play mode.
    //Necessary because of the C# state changes.
    public override void Reinitialize()
    {
        if (IsInited)
        {
            IsInited = false;
            TryInitialize();
        }
    }

    //Used for sorting and other internal processes.
    public override UpdateLoopSettings GetSettings(ICoreGameplayUpdatable beh)
    {
        return beh.UpdateLoopSettings_CoreGameplayUpdate;
    }

    public override void WriteSettings(UpdateLoopSettings config, ICoreGameplayUpdatable beh)
    {
        beh.UpdateLoopSettings_CoreGameplayUpdate = config;
    }

    //Call this to iterate over all of the entries
    public override void UpdateLoop()
    {
        //Perform various management routine on loops, like addition processing, sorting, etc.
        CoreUpdateManager.PerformManagingRoutineOnLoops();

        if (HasEntries)
        {
            for (int i = LowerBound + 1; i < UpperBound; i++)
            {
                if (Queue[i].UpdateLoopSettings_CoreGameplayUpdate.EligibleForUpdate)
                {
                    try
                    {
                        Queue[i].CoreGameplayUpdate();
                    }
                    catch (Exception e)
                    {
                        Debug.LogException(e);
                    }
                }
            }
        }

        CoreUpdateManager.PerformManagingRoutineOnLoops();
    }
```

A CoreMonoBeh extension
```C#
//ICoreGameplayUpdatable is created externally.
public abstract class GameBeh : CoreMonoBeh, ICoreGameplayUpdatable
{
    //The interface provides the settings struct and a method to override.
    public UpdateLoopSettings UpdateLoopSettings_CoreGameplayUpdate { get; set; }

    //This should be called from within our custom loop.
    public virtual void CoreGameplayUpdate()
    {

    }

    //Here we enqueue our behaviour to be added to the loop.
    protected override void RegisterRoutine()
    {
        base.RegisterRoutine();
        CoreGameplayUpdateLoop.Instance.EnqueueBehaviour(this);
    }

    //Here we instruct a custom made loop that this behaviour should be removed.
    protected override void UnregisterRoutine()
    {
        base.UnregisterRoutine();

        UpdateLoopSettings settings;

        settings = UpdateLoopSettings_CoreGameplayUpdate;
        settings.ShouldBeRegistered = false;
        UpdateLoopSettings_CoreGameplayUpdate = settings;

        CoreGameplayUpdateLoop.Instance.NeedsRemovals |= UpdateLoopSettings_CoreGameplayUpdate.IsValid;
    }

    //Here we set our settings struct's EligibleForUpdate to false, meaning that it won't be updated.
    protected override void OnDisableManagementRoutine()
    {
        base.OnDisableManagementRoutine();

        var settings = UpdateLoopSettings_CoreGameplayUpdate;
        settings.EligibleForUpdate = false;
        UpdateLoopSettings_CoreGameplayUpdate = settings;
    }

    //Here we set our settings struct's EligibleForUpdate to true, meaning that it can be updated
    //(Provided that it is already registered).
    protected override void OnEnableManagementRoutine()
    {
        base.OnEnableManagementRoutine();

        var settings = UpdateLoopSettings_CoreGameplayUpdate;
        settings.EligibleForUpdate = true;
        UpdateLoopSettings_CoreGameplayUpdate = settings;
    }
}
```