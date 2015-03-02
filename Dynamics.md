Dynamics is a part of MyWarp that tries to simplify the process of creating, managing and using warps. It is on of the core features of MyWarp, all commands make use of it.

## Auto-Complete Warp Names
Sometimes warp names can be long and hard to remember. This is where MyWarp's auto-complete abilities come into play: It tries to find the most applicable match and uses it. It only considers warps the user can view, edit or use, depending on the desired action.

### Example
Assume the following example:
* There are the following warps: `Mob Spawner`, `sheep-farm`, `farm`, `tkelly's house` and `joe's house`.
 * _tkelly_ has access to: `Mob Spawner`, `sheep-farm`, and `tkelly's house`.
 * _joe_ has access to: `Mob Spawner`, `sheep-farm`, `farm` and `joe's house`.


* No matter who uses `/to spawn`, they will be sent to `Mob Spawner`.
* If _tkelly_ uses `/to house`, he will be sent to `tkelly's house`.
* If _joe_ uses `/to house`, he will be sent to `joe's house`.
* If _tkelly_ uses `/to farm` or `/to arm`, he'll be sent to `sheep-farm`.
* If _joe_ uses `/to farm`, he'll be sent to `farm`. But if joe uses `/to arm`, it equally matches both `sheep-farm` and `farm`, so will send him to neither.

## Warp Suggestions
Warp suggestions continues were the auto-complete abilities end. Whenever more than one possible match is found, MyWarp will try to guess what warp you could have meant and suggest this warp to you.

The suggestion is based on a calculation that takes visits and days since creation into account: MyWarp calculates how often a warp has been visited each day since its creation. The more it has been visited, the popular it is. However, older warps are downgraded: If two warps have the same visits day ratio, the newer one is regarded as more popular.

### Example
If we look at the last example above, _joe_ will not be send to any warp if he uses `/to arm` because he could have meant both, `sheep-farm` and `farm`. Now let us assume that:
* `farm` has been visited 5 times and exists for 5 days
* `sheep-farm` has been visited 28 times and exists for 7 days.

`sheep-farm` seems to be a more popular than `farm` and therefore MyWarp will suggest it.
