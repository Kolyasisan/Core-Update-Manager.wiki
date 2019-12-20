Creating new loops is fairly easy, to the point that you can open up, for example, UpdateLoop.cs, copypaste the code and customize it to your liking.

In any case, that's how a simple update loop may look like
```C#
//All loops need to inherit from BehaviourLoopInstance.
//Nearly everything is done behind the scenes in the base class.
public class MyNiceUpdateLoop : BehaviourLoopInstance
{
    //Reference to this loop.
    public static MyNiceUpdateLoop instance { get; private set; }
 
    //Creation of the loop at the very start of the game.
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
    static void Init()
    {
        instance = (MyNiceUpdateLoop)CoreUpdateManager.RegisterBehaviourQueue<MyNiceUpdateLoop>("MyNiceUpdateLoop");
    }
 
    //Getting the relative loop settings from CoreMonoBeh.
    //Used in the Update Manager script when assigning CoreMonoBehs to loop instances.
    public override LoopUpdateSettings GetLoopSettings(CoreMonoBeh beh)
    {
        return beh.UM_SETTINGS_UPDATE;
    }

    //Writing the relative loop settings to CoreMonoBeh.
    public override void WriteLoopSettings(CoreMonoBeh beh, LoopUpdateSettings set)
    {
        beh.UM_SETTINGS_UPDATE = set;
    }

    //Polling of all valid and registered CoreMonoBehs.
    public override void Perform()
    {
        //This method is used to call some important routine functions in CoreUpdateManager script.
        //It is important and you don't want to forget about it.
        CoreUpdateManager.PerformUpdateManagerRoutine();

        //Actual filtering and polling of CoreMonoBehs.
        if (HasEntries)
        {
            for (int i = LowerBound + 1; i < UpperBound; i++)
            {
                //Remember that eligibleForUpdate is controlled by enabling and disabling of a CoreMonoBeh.
                //You can also disable the auto-management and enable/disable it yourself.
                if (queue[i].UM_SETTINGS_UPDATE.eligibleForUpdate)
                {
                    queue[i].CoreUpdate();
                }
            }
        }
    }
}
```

Let's dissect it.
* The init method is used for initializing your loop and registering it into the UpdateManager. RegisterBehaviourQueue<T>() method already takes care of initializing everything else. It also returns an object, which can be boxed to the type that you submitted, giving you a reference to the newly created loop object.
* GetLoopSettings() is used for getting correct LoopUpdateSettings structs from a CoreMonoBeh, e.g. the ones that are used by this particular loop.
* WriteLoopSettings is the same thing as above, but for writing.
* Perform is the main part of the loop. Perform is used to schedule some routine for the CoreUpdateManager via PerformUpdateManagerRoutine() and polling your CoreMonoBehs for custom functions. This is where you can do all sorts of wacky and useful stuff and customize your loops to your liking. However, Perform() is not called by anyone and is merely an injection point. You need to call Perform() yourself from somewhere else (or directly from the same script, since BehaviourLoopInstance is also a regular MonoBehaviour). Be sure to use the inherited LowerBound and UpperBound values to poll your CoreMonoBehs. Better yet, just copypaste this code and use it as a baseline.

A reminder: this is a very simple loop that uses the default CoreUpdate() method for polling and the settings tied to it. It is expected that you will generally create your own custom methods and settings specifically designed for your loops.