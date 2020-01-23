With MyWarp, you can use signs to teleport to warps. You can even connect buttons or pressure plates to signs and teleporting becomes as simple as pressing a button.

Signs are dynamically detected, i.e. not stored in a database. Thus, there are no incompatibilities with other plugins or mods which alter the world.

## Creation and Usage

### Regular Warp Signs

To create a warp sign, first, place a sign. Then, enter one of the configured identifiers enclosed by brackets in the **second** line (e.g. `[MyWarp]`) and the name of the warp in the **third**. If the warp exists and you may visit it, the warp sign is created.

To use the newly created warp sign, players can right-click on the sign. If the player has the rights to access the warp, she is teleported. Otherwise, an error message is shown.

### Physical Warp Signs

To connect a warp sign to a button, a lever or a pressure plate, first create a warp sign as described above. Then, place a button, lever or pressure plate in the correct position relative to the sign:

**Buttons or levers** need to be placed on the back of the block with the sign, so that both are facing each other:

[[images/warp-signs_lever.png]]

**Pressure plates** need to be placed on top of the block under which the sign is placed. The facing does not matter:

[[images/warp-signs_pressureplate.png]]

> **Note:** Using pressure plates may result in (minor) problems when teleporting to a warp located in an __unloaded chunk__, such as wrong facing after teleport ([#223](https://github.com/MyWarp/MyWarp/issues/223)) or command blocks connected to the pressure plate not triggering ([#232](https://github.com/MyWarp/MyWarp/issues/232)).
>
> If you use Spigot, you can prevent such problems by increasing `settings.moved-too-quickly-multiplier` in [`spigot.yml`](https://www.spigotmc.org/wiki/spigot-configuration/).

## Warmups and Cooldowns

Warmups and cooldowns can optionally be used for warp signs, too. See the corresponding [article](Warmups-and-Cooldowns).

## Configuration

Warp signs must be enabled in the configuration file:

| Configuration Node | Effect |
| ---- | ---- |
| `warpSigns.enabled` |Controls whether warp signs are enabled. |
| `warpSigns.identifiers` |A list of _case insensitive_ strings that identify a warp sign. If a sign has one of these strings enclosed in brackets (e.g. `[MyWarp]`) in the **second** line, it is a warp sign.  |

## Permissions

To create and use warp signs, players need specific permissions:

| Permission | Effect |
|----|----|
| `mywarp.sign.create.self` | Warp signs can be created to warps owned by the user. |
| `mywarp.sign.create` | Warp signs can be created to all accessible warps. |
| `mywarp.sign.use` | Warp signs can be used. |
| `mywarp.sign.*` | All of the above. |
