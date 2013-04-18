MyWarp allows you use an economy plugin to charge users for using commands or features that are provided by it. This is done on 'per-action', meaning you can charge a user for a action (like creating or using a warps), but not for using a special warp. The system is very flexible and disabled by default.

MyWarp uses [Vault](http://dev.bukkit.org/server-mods/vault/) for economy support, so you can use all economy plugins that integrate themselves into Vault. Note that MyWarp will use per-world bank accounts if supported by the economy plugin.

## Setup

First, make sure that Vault is correctly installed and that you have a working economy plugin supported by Vault. MyWarp will automatically deactivate every economy support if it is unable to hook into Vault correctly!

    economy:
      enabled: false
      informAfterTransaction: true
      fees:
        default:
          create: 25
          create-private: 25
          delete: 25
          give: 25
          help: 0
          invite: 25
          list: 0
          listall: 0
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
          create: 50
          create-private: 50
          delete: 50
          give: 25
          help: 0
          invite: 25
          list: 0
          listall: 0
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

* `enabled` controls if the system is enabled,
* `informAfterTransaction` controls, if the user should be informed by MyWarp when he was charged (some economy plugins so this by themselves, some not)
* `fees` all defined warp fees (see below):

The way fees are assign to users is very similar to the way used to assign creation [limits](https://github.com/TheE/MyWarp/wiki/Creation-Limits). The values defined under `default` apply for all users, those defined under other terms such as `user` apply only for those who have the corresponding `mywarp.economy.[FEE-NAME]`  (here: `mywarp.economy.user`) permission. You can define as much individual fees here as you need. The individual fees are named after there usage:
* `create` used when a public warp is created via `/warp create`
* `create-private` used when a private warp is created via `/warp pcreate`
* `delete` used when a warp is deleted via `/warp delete`
* `give` used when a warp is given to another user via `/warp give`
* `help` used when the help is accessed via `/warp help`
* `invite` used when a player or a group is invited via `/warp invite`
* `list` used when warps are listed page-wise (`/warp list`)
* `listall` used when all warps are listed (`/warp alist`)
* `point` used when the compass is pointed on a warp via `/warp point`
* `private` used when a warp is privatized via `/warp private`
* `public` used when a warp is publicised via `/warp public`
* `search` used when the search command is executed (`/warp search`)
* `uninvite` used when a player or a group is uninvited via `/warp univite`
* `update` used when a warp's location is updated via `/warp update`
* `warp-player` used when a player is warped to a warp (`/warp player`)
* `warp-sign-create` used when a warp sign is created
* `warp-sign-use` used when a warp is accessed via a warp sign
* `warp-to` used when a arp is accessed via the warp command (`/warp`)
* `welcome` used when the welcome-message is changed via `/warp welcome`

The number represents the currency used by your economy plugin. While you can use decimal numbers (such as 25.50, 15.99...), negative numbers are ignored for obvious reasons. If you do not want to charge users for a certain action, just set the corresponding fee to `0`.

## Bypass Fees completely
If you want some users to bypass all set fees, you just need to give them the corresponding permission:

|permission|description|
|----|----|
|mywarp.economy.free|Users are not charged for anything, regardless what fees are set up