Here is the default configuration-file created by MyWarp. Should an update add new nodes, your own configuration will be updated automatically, so you should never need to add missing values by yourself.

## General Settings
In addition to all the settings from the different functions of MyWarp which are explained in the corresponding articles, there are also two general settings you might want to change:

    loadChunks: false
    warpEffect: true

* `loadChunks` if enabled, MyWarp will force loading the chuck that contains the warp. You should enable it if your players are suffocating in walls or falling into the void after warping .
* `warpEffect`if enabled, players who warp themselves will disappear in a poof of smoke, when warping themselves. The effect is only visible for other players.

## Default Configuration
    settings:
      controlWorldAccess: false
      loadChunks: false
      warpEffect: true
    dynamics:
      suggestWarps: true
    locale:
      locale: en_US
    warpSafety:
      enabled: true
      searchRadius: 5
      verticalTolerance: 5
    limits:
      enabled: true
      default:
        maxTotal: 15
        maxPublic: 5
        maxPrivate: 10
      user:
        maxTotal: 8
        maxPublic: 4
        maxPrivate: 4
    timers:
      enabled: false
      coolDownNotify: false
      warmUpNotify: true
      abortOnMove: false
      abortOnDamage: false
      cooldowns:
        default: 15
        user: 30
      warmups:
        default: 15
        user: 30
    mysql:
      enabled: false
      host: 'localhost'
      port: 3306
      database: 'minecraft'
      table: 'warpTable'
      username: 'root'
      password: 'password'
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