![Seasons](https://dl.dropboxusercontent.com/s/noua8ah9j5tz7nh/banner-seasons.png?dl=1)

> Contrary to popular belief, the world is certainly NOT that flat and even more certainly isn't completely constant. Things change. And we change with them. Damn philosophers and their "Tempora mutantur et nos mutamur in illis". Anyways, the scientists here at Survival Inc. have proven the existence of some periods in time, which they decided together to call them the "Seasons". They are basically periods in time that change. According to one employee who states he "overheard their murmurs", they discovered they are roughly 14 days long. Also, he states that one may not want to be out in the winter. What a fool! Does he really think some "Winter" can beat a person in "full-dia", just because some nonsense called "heat conductivity"? Pfft!

Seasons are a prominent feature of Survival Inc.
Seasons are, by definition, a periodically repeating periods that are characteristic by their weather conditions.

As all of you probably know, there are 4 seasons:
 * Spring
 * Summer
 * Autumn
 * Winter

Each season has it's own characteristic weather conditions and temperature.
By default, each season lasts for 14 days.

## Temperature
Probably the most interesting feature of the seasons is the dynamic temperature.
As many of you may know, each biome in minecraft has it's own characteristic temperature.
This temperature decides the color of grass, whether to generate snow in these biomes or
if it snows instead of rains, or if it doesn't rain at all!

Yeah, all these are governed by the temperature of the biome. What Survival Inc. does
is that it basically injects new temperatures inside the biomes, causing them to
exhibit different characteristics.

> **Info for modders**: In order for a biome to be fully compatible with Survival Inc. system, it needs to stay in the vanilla temperature range. Other than that, the biome temperature controller applies to all biomes registered inside the forge registry. That means you don't have to worry about registering your biome somewhere else.

Each season has it's characteristic temperature offset that is applied to each biome's base temperature.
This offset is configurable via the mod configuration under Seasons category. Seasons are designed to
reach their designated temperature offset in their half, gradually changing the temperature between these
peak days. The temperature changes in a linear manner. For example, in Summer the temperature offset is +0.5
and in Autumn it's 0, so the days in-between will have temperatures in range 0.5 and 0, with falling linear
monotonicity.

### Terrain Generation
The season characteristics do NOT affect terrain generation, i.e. there will still be spruce wood
in taigas and so on. What it does, however, affect on terrain generation is the generation of
snow and ice. Snow and ice generally form in cold biomes. For example, during Summer you won't
be able to find a single block of snow anywhere (Well, there are some cases, read further and
you will understand).

## Temperature Effects
As the biomes' natural temperature changes, so do their conditions and so
minecraft engine responds with appropriate changes.

### Freezing
During winter, all biomes get colder. That means the minecraft engine allows for snow
to form in these biomes, creating beautiful land full of snow. The rivers and beaches
will start freezing.

This can be a little bit dangerous for your farms, since their water reserves will
freeze during winter, most probably also turning your farmland soil into dirt. But
you don't have to worry much, keep on reading!

### Melting
When the temperatures get high enough in certain biome, the snow and ice will start melting.

How the melting looks depends on the selected **Melting Controller**

> **Info for modders**: You can add your own melting transformations by extending `enginecrafter77.survivalinc.blocks.BlockMelting` and registering it to
`enginecrafter77.survivalinc.season.melting.MeltingController.meltmap` (you need
to wrap it in `MelterEntry` object first). You can see an example of registering melting block [here](https://github.com/Enginecrafter77/SurvivalInc/blob/master/src/main/java/enginecrafter77/survivalinc/CommonProxy.java#L49).

## Melting Controllers
Due to the wide nature of hardware and software available to users, performance concerns may
arise when using very performance heavy solutions. Snow melting is one of those concerns. As
such, a system of the so-called Melting Controllers were created.

Each melting controller basically describes a strategy employed to achieve snow melting.
The snow melting controller can be specified in the config under Seasons category.

Currently, there are 4 available melting controllers:
 * Fancy - Very pretty but kinda laggy (recommended)
 * Lazy - Reasonably fast and also fairly pretty
 * Simple - Very simple but also very fast
 * None - Do not melt snow (not recommended)

### Fancy melting controller
The fancy melting controller employs "random ticks" to update it's melt status.
Each day, after new biome temperatures were applied, all blocks on surface of
loaded chunks are checked. If the temperature there is above the freezing point,
they are turned into melting blocks. These melting blocks receive random ticks,
much similar to how wheat or other crops grow. After each tick, it's texture
changes. After 3 such ticks, the melting block completely disappears (or blends
into the environment).

This controller is fairly optimized, but still slower computers may struggle
with all those block updates and render updates inflicted by them. In these
cases, it's recommended to switch to either Lazy or Simple melting controller.

The controller is called fancy because you can see the blocks melting in action,
without waiting for another sunrise (see Lazy and Simple controllers)

### Lazy melting controller
Much similar in looks to the Fancy controller, and in performance to the Simple controller,
the lazy melting controller represents the bridge between these two.

Lazy melting controller employs the same strategy as Fancy in using melt phases.
As such, each melting block has 3 melt phases (4 in reality, as 0 is the same
as the source block), melting completely after the 3rd phase. But instead of
relying on random ticks, lazy melting controller relies on active chunk scanning.

Active chunk scanning is run every sunrise (Active chunk scanning is also utilised
by the Fancy controller, but only at the very begining of the cycle, after that it
goes dormant) to scan for all surface blocks in all loaded chunks. If there is a block
that allows melting, it ticks it with 90% probability so it advances it melt phase. This way, one block may
melt at least 3 days and infinitely (won't melt until next winter) at most.

### Simple melting controller
Simple melting controller utilises Active chunk scanning, and replaces each instance
of a block to be melted with it's final destination with 90% probability, completely
skipping the steps in-between in the process. This allows for much less render updates
since the process is only run once for these blocks instead of 4 times.