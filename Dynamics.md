MyWarp simplifies creating, managing and using warps via commands by dynamically choosing the appropriate warp for every action. This is one of MyWarp's core features and it is available in all commands.

## Auto-Complete Warp Names
Sometimes warp names can be long and hard to remember. To help with this, MyWarp auto-completes names by finding the most applicable match. Of course, only warps a user can view, edit or use are taken into account, depending on the desired action.

### Example
The following table shows a list of warps and whether two players, `tkelly` and `joe` can access them.

| Warp           | Accessible by tkelly? | Accessible by joe? |
|----------------|-----------------------|--------------------|
| Mob Spawner    | ✅                     | ✅                  |
| sheep-farm     | ✅                     | ✅                  |
| farm           | ❌                     | ✅                  |
| tkelly's house | ✅                     | ❌                  |
| joe's house    | ❌                     | ✅                  |

Autocompletion  will send both players to the appropriate locations:
* No matter who uses `/to spawn`, they will be sent to `Mob Spawner`.
* If _tkelly_ uses `/to house`, he will be sent to `tkelly's house`.
* If _joe_ uses `/to house`, he will be sent to `joe's house`.
* If _tkelly_ uses `/to farm` or `/to arm`, he will be sent to `sheep-farm`.
* If _joe_ uses `/to farm`, he'll be sent to `farm`. But if joe uses `/to arm`, it equally matches both `sheep-farm` and `farm`, so he will be sent to neither.

## Warp Suggestions
Suggestions continue were the auto-complete abilities end. Whenever more than one possible match is found, MyWarp takes a guess which warp may have been meant and suggest this warp.

The suggestion is based on a calculation that takes visits and days since creation into account: MyWarp calculates how often a warp has been visited per day since its creation. The more it has been visited, the more popular it is. Older warps are downgraded: If two warps have the same visits day ratio, the newer one is regarded as more popular.

### Example
If we look at the last example above, `Joe` will not be sent to any warp if he uses `/to arm` because he could have meant both, `sheep-farm` and `farm`. Now let us assume that:
* `farm` has been visited 5 times and exists for 5 days
* `sheep-farm` has been visited 28 times and exists for 7 days.

Thus, `sheep-farm` seems to be more popular than `farm` and MyWarp will suggest it.