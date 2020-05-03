![Body Heat](https://dl.dropboxusercontent.com/s/7h83qaqsjrdaqsb/banner-heat.png?dl=1)

Body heat states, well, how warm you feel. Or how warm you really are. It's just a point of view.
Anyways, body heat is calculated from numerous factors. But at first, let's get some terminology clear, shall we?

 * **External Temperature** The temperature of your surrounings.
 * **Heat exchange rate** The rate at which you accept/dissipiate heat from/to the surroundings.
 * **Body heat** The stat you see, and which is relevant to you.

## External Temperature
Okay. So how is the body heat calculated? Well, at the begining of the chain, the **External Temperature** is calculated. The main factor providing a numerical base for External Temperature is the *Biome temperature*. Every biome has it's own default temperature. This temperature may also be influenced by seasons (if enabled). So after we have the base value for **External Temperature**, the so-called modifiers are applied to it. Currently, there is only one type of modifier available. It basically checks your surroundings for "hot blocks", or blocks that emmit more heat than ordinary blocks.
 * Lava: 400 oC
 * Flowing lava: 350 oC
 * Magma: 300 oC
 * Fire: 200 oC
 * Working furnace: 80 oC
 * Jack'o'lantern: 10 oC

The values associated with the "hot blocks" represent their temperature. The temperature increases in non-linear manner with your proximity.

Here is a graph representing the function used to calculate the radiant heat by these blocks based on proximity:
![Graph](https://dl.dropboxusercontent.com/s/v73ebqudih8bwa0/HeatRadiation.png?dl=1)

In the graph, you can see the distance form the block (X axis) and the radiant heat (Y axis). There are also two variables. The first variable (red) is the value associated to the target "hot block". The second value, the so-called "gauss scaling" is the measure of how smooth the curve is. The less the scale, the steeper the curve becomes.

Due to performance concerns, the maximum range from these sources is capped at 4, but it can be configured in the mod config. Be aware that rising the value causes the server to scan 12n^2 blocks every tick, so it can be a huge performance hitter.

After all that, the value of the radiant heat is then added to the **External Heat** value.

## Heat Exchange Rate
The heat exchange rate is the next step in the calculation pipeline. It basically defines "how quickly your body heat equalizes with the environment". The base value used in this calculation can be configured in *Heat/Heat Exchange Rate* config. The value has currently two defined modifiers:
 * Wetness (If wetness is enabled)
 * Armor type

As we know, water is conductive. That means too much water may help you dissipate your body heat more quickly, but it will also allow you to heat up more quickly.

Also, armor type effects this. All materials have a value called thermal conductivity. There is no exception to armor materials. All of the vanilla armor materials have associated their conductivity:
 * Leather: 25%
 * Chain: 110%
 * Iron: 120%
 * Gold: 150%
 * Diamond: 225%

These value modifiers are applied to the base exchange using simple multiplications. As a result, it may be extremely dangerous to go bathing in your full-dia armor during Winter.

![Armor](https://dl.dropboxusercontent.com/s/xplscnr1wpf9q0s/armordiff.png?dl=1)

## Final calculation
The process of calculating your body heat can be described as "equalization". Your body temperature will adapt to the **External Temperature** by small steps (**Heat Exchange rate**) each tick.

At first, the external temperature is calculated. Then, the difference between the external temperature and body heat is calculated (using absolute value). Afterwards, the difference is multiplied by the **Heat Exchange rate**. The resulting value is the change applied every tick.