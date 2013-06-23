If you are using [Dynmap](http://dev.bukkit.org/server-mods/dynmap/), you might want to use MyWarp's build in support that shows all public warps on the map and updates all markers directly when anything is changed. The system relies in Dynmap's API to do all the work, so features depend on what the API allows and what not.

## Usage
You can fully customize the way MyWarp's marker will look in `DynMap` section of the configuration-file:

    dynmap:
      enabled: false
      layer:
        displayName: 'MyWarp'
        hideByDefault: false
        priority: 10
      marker:
        showLabel: false
        iconID: 'mywarp_warp-32'
        minZoom: 0

Most settings are divided between `layer` and `marker`, depending on their effect:
* `enabled` controls if the support is enabled,
* `layer.displayName` sets the name of the layer as it is displayed in the layer-box on the left,
* `layer.hideByDefault` controls if the layer (and therefore all markers on it) is hidden by default. Note that, even if this is set to `true`, user can still unhide it by checking it in the layer-box,
* `layer.priority` sets the priority if the layer. This controls if the layer is visible on top or below other layers,
* `marker.showLabel` controls if the label of the marker (the tiny black box with name and creator) is visible or if users need to mouse-over the marker to see it,
* `marker.iconID` sets the icon that is used by all markers. If you do not use the default, you will need to create the icon in Dynmap first and than enter the corresponding ID here (check the [Dynmap-Wiki](https://github.com/webbukkit/dynmap/wiki/Using-markers#Marker-Icons) for more informations),
* `minZoom` sets from which zoom the markers are visible - `0` means that they are always visible.

If the system is enabled and Dynmap is not used, you will see an error-message in the console and support will be disabled until the next server (re)start or reload.

### Configure the label-text
MyWarp gives you full control over the text visible on each warp's label. All you need to do is editing the corresponding entry in the active [language-file](Translations):

    dynmap.marker:<b>%warp%</b></br><i>Created by %creator%</i>

The used variables are the same that are usable in [welcome messages](Translations#welcome-messages). Also note that Dynmap allows usage of HTML here - formatting and everything except replacing the values is handled by Dynmap!