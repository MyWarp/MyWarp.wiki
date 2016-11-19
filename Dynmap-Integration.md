The Bukkit version of MyWarp can hook into Dynmap to display and automatically update Markers for public warps.

To use the integration, the Dynmap plugin needs to be installed and configured. MyWarp will automatically disable the Dynmap integration if the plugin is not found.

## Configuration

The Dynmap integration needs to enabled in the configuration file:

| Configuration Node | Effect |
| ---- | ---- |
| `dynmap.enabled` | Controls whether the Dynmap integration is enabled. |
| `dynmap.layer.displayName` | The name of the layer as displayed by Dynmap. |
| `dynmap.layer.hiddenByDefault` | If set, the layer is hidden by default. |
| `dynmap.layer.priority` | The priority of the layer. |
| `dynmap.marker.showLabel` | If set, the label for each marker is visible by default and not only on mouse-over. |
| `dynmap.marker.iconID` | The internal identifier of the marker icon. The default (`mywarp_warp-32`) is automatically created by MyWarp. |
| `dynmap.marker.minZoom` |The minimal zoom level to show warp markers at. If `0`, they are always visible. |

Also check the [Dynmap wiki entry](https://github.com/webbukkit/dynmap/wiki/Using-markers) on markers for details on how these are managed and what other configuration options Dynmap provides.
