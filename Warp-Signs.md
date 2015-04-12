MyWarp allows users use signs to teleport to warps. You can even connect buttons or pressure plates with signs and warp usage becomes as simple as pressing a button.

Warps signs are always detected upon interaction and never stored anywhere. Therefore there are no incompatibilities with plugins or mods that alter world and destroy the sign.

## Creation and Usage

### Simple warp signs

To create a warp sign, the user needs to place a sign and put one of the configured identifiers enclosed by brackets in the **second** line (e.g. `[MyWarp]`) and the name of the warp in the **third**. If the warp exists and the user may visits it, a warp sign is created.

To use it, user simply right click the sign. If he has the rights to visit the warp, he is teleported immediately.

>**Attention:** Warp signs do not use warmups and cooldowns, even if enabled.

### Physical warp signs

To use a warp sign with buttons, levers or pressure plates, first a simple warp sign must be created as explained above. Then the button, lever or pressure plate must be placed at the right spot:

* **Buttons or levers** need to be placed on the back of the block with the sign, so that both are facing each other:

 [[images/warp-signs_lever.png]]
* **Preassure plates** need to be placed on top of the block under witch the sign is placed:

 [[images/warp-signs_pressureplate.png]]

## Configuration

Warp signs must be enabled in the configuration file:

| Configuration Node | Effect |
| ---- | ---- |
| `warpSigns.enabled` | Controls whether warp signs are enabled. |
| `warpSigns.identifiers` | A list of _case insensitive_ strings that identify a warp sign. If a sign has one of these strings enclosed in brackets (e.g. `[MyWarp]`) in the **second** line, it is a warp sign.  |

## Permissions

To create and use warp signs, players need specific permissions:

| Permission | Effect |
|----|----|
| `mywarp.sign.create.self` | Warp signs can be created to warps owned by the user. |
| `mywarp.sign.create` | Warp signs can be created to all accessible warps. |
| `mywarp.sign.use` | Warp signs can be used. |
| `mywarp.sign.*` | Warp signs can be created and used freely. |
