## Installation and first run

1. Extract files to a location of your choice
2. Run **HyperSearch.exe**
3. Open HyperSearch by double clicking its icon on the system tray and click the Settings button. Alternatively you can just press **F10** to bring up the Settings window directly.
4. Configure the settings to your preference. Exiting the Settings window will save all your changes.

#### Important default key bindings

Take note of the following to effectively navigate the settings screen on the first run.

Operation|Binding
---|------
Action/Confirm|Enter
Up,Down,Left,Right|Corresponding direction keys
Close window|Escape
Clear setting|Delete


#### Non-UI supported settings 

Most of the settings can be configured using the built-in UI but some require manually changing the settings in the file.

>**NOTE:** When specifying paths with backslashes be sure to double-up on each slash, e.g. "C:\\\Foo\\\Bar"

```javascript
{
    "General": {
        // Controls the width and height of the main HyperSearch windows if Standalone mode is enabled.
        "StandaloneWidth": 1600,
        "StandaloneHeight": 900,

        // Controls how long the balloon tooltip is shown for. Set to 0 to disable completely.
        "BalloonToolTipTimeOutInMilliseconds": 0
    }
}
```

```javascript
{
    // The following controls how long (in milliseconds) a certain trigger key needs to be held down before it fires. Set to 0 to fire immediately.
    "Input": {
        "Triggers": {
            "SearchTriggerDelayInMilliseconds": 0,
            "FavouritesTriggerDelayInMilliseconds": 0,
            "GenreTriggerDelayInMilliseconds": 0,
            "SettingsTriggerDelayInMilliseconds": 0,
    }
}

```

```javascript
{
    "Misc": {
        // Controls how long to wait after game selection before showing the game video
        "GameVideoPopupTimeoutInMilliseconds": 1600,

        // Controls the location of System wheel images. If not specified, uses Hyperspin\Media\Main Menu\Images\Wheel by default
        "AlternativeSystemWheelImagePath": "c:\\SystemImagesPath",

        // If not specified uses the default Hyperspin\Media\[System]\Images\Wheel
        // If specified uses Hyperspin\Media\[SystemName]\Images\[AlternativeGameWheelSourceFolder]
        "AlternativeGameWheelSourceFolder": "AltWheelImages",
    
        // Specify one or more locations to source the Genre wheel images from. Paths may be relative
        "GenreWheelImageLocations": ["c:\\Path1", "c:\\Path2" ]
    }
}
```