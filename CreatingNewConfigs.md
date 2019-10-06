Creating new configs for your CoreMonoBeh is fairly simple.

The configs are stored in CoreMonoBeh itself and can be viewed by opening the script.

```C#
    [System.NonSerialized] public LoopUpdateSettings UM_SETTINGS_UPDATE;
    [System.NonSerialized] public LoopUpdateSettings UM_SETTINGS_GAMEPLAYUPDATE;
    [System.NonSerialized] public LoopUpdateSettings UM_SETTINGS_FIXEDUPDATE;
```

One way of declaring a new LoopUpdateSettings variable would be to declare one in CoreMonoBeh itself. Howver, since CoreMonoBeh is a partial class, a much more preferable way would be to declare them in another script.

Here's an example of declaring a new LoopUpdateSettings variable in another script via the partial class
```C#
public partial class CoreMonoBeh : MonoBehaviour
{
    [System.NonSerialized] public LoopUpdateSettings UM_SETTINGS_MYNEWSETTINGS;
}
```

If all goes well, the CoreMonoBeh class will now have a new config that you can use just like the default ones.