# Quick-start guide with MonoBehaviours
You can use Core Update Manager right out of the box by utilizing CoreMonoBeh instead of the traditional MonoBehaviour.

```C#
public class MyNiceBehaviour : CoreMonoBeh
{

}
```

This change binds you to a few requirements, most notably not using some of the marshalled calls. Awake, Start, OnEnable, OnDisable and OnDestroy are affected. You'll need to use override methods that start with Core (CoreAwake, CoreOnDestroy, etc.). Regular Update methods still work and you can use them for some specific stuff.

```C#
public class MyNiceBehaviour : CoreMonoBeh
{
    public override void CoreAwake()
    {
        //This is your new Awake method.
    }
}
```

Update Manager consist of several loops to which your CoreMonoBehs can subscribe. CoreMonoBeh contains structs that define how your behaviour interacts with the loops. This struct is called ```UpdateLoopSettings``` and defines if your behaviour can subscribe to a certain loop, if it needs updates from that same loop and its priority (behaviours with lower priority update earlier).

Your settings must be generated in the CoreInitSetup() method.

```C#
public class MyNiceBehaviour : CoreMonoBeh
{
    public override void CoreInitSetup()
    {
        UpdateLoopSettings_CoreUpdate = UpdateLoopSettings_Create(this); //This method also accepts an integer for its priority.
    }

    public override void CoreAwake()
    {
        //This is your new Awake method.
    }
}
```

So now, once you override the CoreUpdate() method, it will be called. Mission accomplished.

```C#
public class MyNiceBehaviour : CoreMonoBeh
{
    public override void CoreInitSetup()
    {
        UpdateLoopSettings_CoreUpdate = UpdateLoopSettings_Create(this); //This method also accepts an integer for its priority.
    }

    public override void CoreAwake()
    {
        //This is your new Awake method.
    }

    public override void CoreUpdate()
    {
        //This method WILL be executed because the settings for it WERE initialized in the CoreInitSetup()
    }

    public override void CoreFixedUpdate()
    {
        //This method WILL NOT be executed, because the settings for it WERE NOT initialized
    }
}
```

You can also access the structs in your methods and set the EligibleForUpdate value to your own, meaning that you can make the script execute when it's disabled (provided that it already registered with the update manager).

[ExecuteAlways] is also supported, but it has a few limitations. Particularly, behaviours cannot receive updates when they're disabled because of the difficulties and inconsistencies in Unity Engine's Awake, Start and OnEnable calls during assembly reloads.