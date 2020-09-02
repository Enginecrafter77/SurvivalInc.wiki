![Sanity](https://dl.dropboxusercontent.com/s/pxfkso7938lozda/banner-sanity.png?dl=1)

Sanity is a general measure of how... well, how "not insane" you are.
Sanity is influenced by your general behaviour in your minecraft world.
Doing things that you wouldn't normally dare to do in real life results
in your sanity rising. On the other hand, doing something considered
very normal, or even psychosomatic, returns your lost sanity back.

Sanity is measured in % of your max sanity (which is kind of undefined now, but
let's say 100% is the max. Pardon the recursive definition)

## Modifiers
Sanity has currently only few modifiers that are applied to it.

### Bed time!
Just lying in bed peacefully will grant you 0.004% per tick, or 0.08% per second. At least procrastination is finally considered at least somehow useful activity.

Additionally, when you wake up, you restore 1/3 of your maximum sanity!

Also, the days of your mining for a whole month are over. Steve/Alex is a human, and humans
naturally need sleep. With Survival Inc., your sleep schedule matters. If you go without sleeping
for too long (1 minecraft day (24000 ticks) by default), you start to lose sanity. This sanity
penalty rises linearly from 0 to the value specified in config (0.04 by default), which is reached
on day 5 by default. Sleeping in a bed will reset the counter, allowing you to stay up to 1 day
awake again without losing sanity.

### Darkness
> Did I hear footsteps? Or was it just the water dripping from between the rocks?
For a long time, mojang has kept that from us. But now we know. And we are gonna tell the world.
Steve/Alex is afraid of darkness. Well, not exactly afraid. Heck, they are pretty normal, just a
little bit paranoid. Anyways, when the light level surrounding you drops below 8, you will start
to lose sanity. When the light level is just at the threshold, your sanity drops
by 0 per tick, and it rises up to 0.05% per tick (1%/s) at light level 0. That's a lot!

Both the minimum "safe" light level and the rate can be configured in the config under sanity section.

### Wetness
Having a lot of water slowing you down and dripping from you can be incredibly annoying.
When your wetness rises above 50%, you will start losing sanity at rate of 0.005% per tick,
or 0,1% per second. It's not world-breaking, but it will take it's toll on heavy swimmers.

### Entities
You're right! Cuddling with your cute wolfie can also give you a fair amount of sanity!

When you get close to any entity that can be considered friendly (such as animals and/or villagers),
your sanity starts to replenish at rate of 0,006% per tick (0,12%/s) per every such entity.

But beware of hostile mobs! Every hostile mob in your proximity zone (6x6x6 blocks) takes
away 0.003% of sanity per tick (0,06%/s). It's not much, but a horde of 16 zombies can take
0,96% per second. That's almost the same as being in complete darkness!

And at last, there are wolves. As everyone knows, wolves are the only tameable mobs in vanilla minecraft (and
if you didn't know, don't even dare to hit that download button!). In their default state, they give the same
bonus as any other friendly animal. When a player tames a wolf, he/she receives 4% of sanity back and the tamed
wolf grants 4x the amount of sanity the ordinary animals do. That is: 0,024% per tick, or 0,48% per second. Like
in the case of ordinary livestock, the bonus from all tamed wolves in an area stacks. That means if you have 4
dogs, you get 0,096% of sanity per tick (1,92%/s).

All these values can be configured under the sanity config.

> Info for modders: The checking is done by checking the superclass of the entity. Friendly mobs are considered those which inherit from _EntityCreature_, while hostile mobs are considered those which inherit from _EntityMob_. Tameable mobs
are considered those who inherit from _EntityTameable_. This approach allows for support of any (well, most) correctly implemented mobs from other mods.

### Eating
Now, when you eat raw chicken, you won't only get poison, but also an instant massive sanity drain!

That's right. Almost every food in vanilla minecraft has it's sanity buff value attached. That means eating any sort of food either boosts your sanity, or takes it away from you.

Generally, untreated food (i.e. raw food dropped from animals; without cooking first) will decrease the player's sanity, while "good" food will increase it.

Here is a table summarizing the vanilla foods and their values:
| Food            | Sanity value |
|-----------------|--------------|
| Any raw meat    | -5%          |
| Rotten Flesh    | -10%         |
| Spider Eye      | -15%         |
| Any cooked meat | +2%          |
| Pumpkin Pie     | +15%         |
| Cookie          | +2%          |
| Rabbit Stew     | +15%         |
| Mushroom Stew   | +10%         |
| Beetroot Soup   | +10%         |

> Info for modders: You can add your own sanity value to food via `SanityModifier.foodSanityMap` (_HashMap_)

## Consequences
Despite popular beliefs, low sanity can't directly kill you. But it will eventually kill you indirectly.

Low sanity causes numerous hallucinations to appear. This includes sounds of various mobs sound (such as villagers doing their "Hrrn!") when there isn't acually any such mob.

The really deadly effect of low sanity is blindness. It is inflicted randomly on the player, more frequently as the player has less sanity. This can lead to falling off edges or not seeing a skeleton shooting at you.

### Overhaul
Currently, there are plans on overhauling the whole sanity consequences, making them more deadly and even more scary. But this requires some work to be done first. So until that, the abovementioned consequences are the only ones really placed on the player.