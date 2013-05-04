If you want to use MyWarp on your server, you will need to have some basic knowledge on how warps are managed, how this allows you and your players to create a social network and where the difference to other warp-plugins are.

## A Global Warp Network
The first thing that might surprise you is that all warps, regardless if they are private or public, are part of a global network. Since warps are identified by their name this means that every warp's name needs to be absolutely **unique**.

Apart from that, MyWarp allows any possible name you can imagine. Names are case-sensitive (so you can have a warp called _farm_ and a warp called _Farm_), may contain special characters (as long as supported by Minecraft itself) and can contain spaces.

## Who May Access A Warp
MyWarp knows two types of warps that determine directly how the warp can be used: public and private. 
* A **public warp** is effectively a warp that everyone on the server can use. This might be what you know from simple warp plugins such as Essentials or CommandBook. 
* A **private warp** is a warp, the only the creator can use. This is what you might know from other plugins as _home_.

Now why should you want to fuse homes and warps in one big system? The answer is easy: social functions. You can change the type of any warp at any time, you can invite individual players and whole permission groups to a warp, uninvite them, make the warp public, privatize it again, give it to other players - as a matter of fact, this creates a dynamic system were players create warps to their spots all over the world(s), share them, invite each other to work together or just show off their newest creation, communicate on who provides a warp close to a spot...

The whole system is designed around this idea, so everything you do, listing or searching warps, using warps with the build-in auto complete, will always respect which warps you may visit and which not. You will not even see warps you cannot use, so everything stays fast and clean.  
The auto-complete feature is worth an extra notice. Sometimes, warp names get long and hard to remember. Therefore MyWarp has a build-in function that will auto-complete warp names, depending on the query and which warps you can access. It is explained in detail in the ["Dynamics"](https://github.com/TheE/MyWarp/wiki/Dynamics)-article.

## Who can Modify A Warp
Modification of warps is extremely easy: The owner may do everything with the warp, everyone else can do nothing but using it (if invited or public). As mentioned above, warps can also be given to other users, so the original creator is not forced to keep a warp forever and another user may receive the right to edit the warp.

## Admin Overrides
As a server admin, you might want to have access to all warps, and probably you might want to be able to modify all warps, too, without being the creator. MyWarp provides you with two easy permissions that allow you exactly that:

|permission|description|
|----|----|
|mywarp.admin.accessall|Allows to access all warps, regardless if they are private or public.
|mywarp.admin.modifyall|Allows are able to modify all warps, regardless if they were created by them.

## Controlling your players
While the system may work amazingly, you may want to set your users certain margins complexer than allowing or disallowing a certain command. MyWarp allows you [limit](https://github.com/TheE/MyWarp/wiki/Creation-Limits) how many warps users may create, you can create [warmups and/or cooldowns](https://github.com/TheE/MyWarp/wiki/Warmups-and-Cooldowns) for warps and you can control who may use warps in a [world](https://github.com/TheE/MyWarp/wiki/World-Access) and who can warp to a world in an other world.

## Other Notable Features
MyWarp has some more features, that should be mentioned in this brief overview, like warp signs that allow you to create [clickable signs](https://github.com/TheE/MyWarp/wiki/Warp-Signs) that can even be connected to levers, buttons or pressure plates to use warps, the build-in [Dynmap](https://github.com/TheE/MyWarp/wiki/Dynmap-Support) and [Economy-Support](https://github.com/TheE/MyWarp/wiki/Economy-Support) or the ability to alter every [message](https://github.com/TheE/MyWarp/wiki/Translations) a user may see when using the plugin.