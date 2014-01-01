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
    mysql:
      enabled: false
      host: 'localhost'
      port: 3306
      database: 'minecraft'
      table: 'warpTable'
      username: 'root'
      password: 'password'
    localization:
      defaultLocale: en_US
      perPlayer: true
    warpSafety:
      enabled: true
      searchRadius: 5
      teleportHorses: true
      teleportLeashed: false
    warpSigns:
      enabled: true
      identifiers:
      - MyWarp
      - Warp
    limits:
      enabled: true
      configured-limits:
        default:
          totalLimit: 15
          publicLimit: 5
          privateLimit: 10
        user:
          totalLimit: 8
          publicLimit: 4
          privateLimit: 4
          affectedWorlds:
          - test-world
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
    economy:
      enabled: false
      informAfterTransaction: true
      fees:
        default:
          assets: 0
          accept: 0
          create: 25
          create-private: 25
          delete: 25
          give: 25
          help: 0
          info: 0
          invite: 25
          list: 0
          point: 25
          private: 25
          public: 25
          search: 0
          uninvite: 25
          update: 25
          warp-player: 25
          warp-sign-create: 25
          warp-sign-use: 25
          warp-to: 25
          welcome: 25
        user:
          assets: 0
          accept: 25
          create: 50
          create-private: 50
          delete: 50
          give: 25
          help: 0
          info: 0
          invite: 25
          list: 0
          point: 25
          private: 25
          public: 25
          search: 0
          uninvite: 25
          update: 50
          warp-player: 50
          warp-sign-create: 25
          warp-sign-use: 25
          warp-to: 50
          welcome: 25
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