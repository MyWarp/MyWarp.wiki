Every server owner may come to a point were he wants to limit how many warps a user can make. MyWarp allows you to regulate how many public warps, how many private warps and how many warps in total a user can make. This should cover every possible setup. While the system is enabled by default you can completely disable it if you do not want to use limits.

## Setup
MyWarp has a default limit that applies for all users. Additionally you can define more limits for certain users or groups and set them via permissions. In the config-file you will find a section labeled `limits`:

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

As you might have guessed, `enabled` controls if the system is enabled. `maxTotal` stands for the maximum number of warps a player can make in total, regardless if they are private or public. `maxPublic` stands for the maximum number of public warps, `maxPrivate` for the maximum number of private warps a player can make. By default, all players can make 15 warps, while 5 can be public and 10 can be private.

But what about the limits defined under user? These limits only apply for users with the corresponding `mywarp.limit.user` permission. You can define as many additional limit-set as you want here and assign them via permissions. Please note that the limits are prioritized via alphabetical order. So if a user has permissions for two limit-sets, `mywarp.limit.awesome` and `mywarp.limit.boring`, the limits defined for awesome apply.

## Bypass Creation Limits
If you want users to bypass limits, you just need to give them the corresponding permission:

|permission|description|
|----|----|
|mywarp.limit.total.unlimited|Users can disobey the total limit defined for them (only useful in combination with one of the others)
|mywarp.limit.private.unlimited|Users can disobey the private limit defined for them. Other limits still apply.
|mywarp.limit.public.unlimited|Users can disobey the public limit defined for them. Other limits still apply.
|mywarp.limit.unlimited|Users can disobey all limits and, therefore, create as much warps as they want.

## Examples
All users can create 10 warps. It's up on their own if these warps are private or public:

    default:
      maxTotal: 10
      maxPublic: 10
      maxPrivate: 10

Users with the `mywarp.limit.example` permission can create up to 10 warps, but only 2 of these can be public. However, 10 private warps are possible:

    example:
      maxTotal: 10
      maxPublic: 2
      maxPrivate: 10

Users with the `mywarp.limit.group42` permission can create 10 warps in total. However, only 8 of these warps can be public and 2 can be private:

    group42:
      maxTotal: 10
      maxPublic: 8
      maxPrivate: 2