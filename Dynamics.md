Dynamics is a part of MyWarp that attempts to give access to several functions that should make the whole process of using, creation and managing warps more dynamic. As it is a work-in-progress, it does not contain much at the moment and will be expanded in future versions.

## Auto-Complete Warp Names
Sometimes, warps can be long and hard to remember. This is where MyWarp's auto-complete abilities come into play. It tries to find the most applicable match and sends you there. It only considers warps you have access to and will never send you somewhere unless it knows it is definitely correct.

### Example
There are the following warps: _Mob Spawner_, _Farm_, _farm_, _tkelly's house_ and _joe's house_.  
*tkelly* has access to: _Mob Spawner_, _Farm_ and _tkelly's house_.  
*joe* has access to: _Mob Spawner_, _Farm_, _farm_ and _joe's house_.  

No matter who uses _/warp spawn_, they will be sent to _Mob Spawner_  
If *tkelly* uses /warp house, he will be sent to _tkelly's house_  
If *joe* uses /warp house, he will be sent to _joe's house_  
If *tkelly* uses /warp farm or /warp arm, he'll be sent to _Farm_  
If *joe* uses /warp farm, he'll be sent to _farm_  
But if joe uses /warp arm, it equally matches both _Farm_ and _farm_, so will send him to neither.

## Warp Suggestions
Warp suggestions continues were the intelligent part described here left of. Whenever more than one possible match for a warp is found, MyWarp will try to guess what warp you could have meant and suggest this warp to you.  At the moment, these suggestions base entirely on the visit-count of the specific warp.

Warp suggestions are enabled by default:

```YAML
dynamics:
  suggestWarps: true
```

### Example
If we look at the last example above, Joe will not be send to any warp if he uses _/warp arm_ because he could have meant both, _Farm_ and _farm_. Now let us assume that _farm_ has been visited 5 times, while _Farm_ has been visited 28 times. And because of this MyWarp will ask Joe if he may have meant _Farm_.


