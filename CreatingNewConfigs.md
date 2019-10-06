Creating new configs for your CoreMonoBeh is fairly simple.

The configs are stored in CoreMonoBeh itself and can be viewed by opening the script.

```C#
[System.NonSerialized] public LoopUpdateSettings UM_SETTINGS_UPDATE;
[System.NonSerialized] public LoopUpdateSettings UM_SETTINGS_GAMEPLAYUPDATE;
[System.NonSerialized] public LoopUpdateSettings UM_SETTINGS_FIXEDUPDATE;
```

One way of declaring a new LoopUpdateSettings variable would be to declare one in CoreMonoBeh itself and the other one being to declare them in another script, since CoreMonoBeh is a partial class. However, the first option is a much more prefereable one, you'll see why now.

As you know, LoopUpdateSettings struct contains a special value, called ```autoManageEnableDisableEvents```, which automatically enables and disables behaviours from being executed upon OnEnable and OnDisable events if it's set to true (otherwise disabled components will still receive the update calls, which is very useful in certain cituations). The behaviour of turning on and off the availability of polls is performed in CoreMonoBeh under previously mentioned methods. All you need to do is to call a method on your custom LoopUpdateSettings struct definition, like this

```C#
//In OnEnable()
UM_SETTINGS_MYCUSTOMSETTINGS.PerformEnableDisableRoutine(true);

//In OnDisable()
UM_SETTINGS_MYCUSTOMSETTINGS.PerformEnableDisableRoutine(false);
```

If all goes well, the CoreMonoBeh class will now have a new config that you can use just like the default ones.