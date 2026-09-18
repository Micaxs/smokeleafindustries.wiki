# Growing Plants

There are two ways to grow crops in Smokeleaf Industries: outdoors in a field, or indoors in a Grow Pot.

## Field crops

Named strains (the 25 presets, and any custom strain you've bred) grow as standard two-block-tall field crops, exactly like Hemp and Tobacco. Plant a strain's Seeds on farmland (or compatible soil) with a hoe-tilled patch nearby water.

- Needs a **light level of 11 or higher** directly on the crop to progress at all.
- Growth speed follows the same rules as vanilla crops (farmland tillage/moisture bonus applies), rolled on random ticks.
- The plant has **11 age stages (0–10)**: ages 0–6 are a single short block; at age 7 a second, taller segment appears on top.
- **Bonemeal works** and instantly skips ahead several stages.

**Harvesting** a plant that isn't fully grown yet just drops 1 seed back (carrying its original strain data, so you don't lose progress). A **fully grown** plant drops:

- **1+ Bud**, count and potency driven by how well you matched its Nitrogen/Phosphorus/Potassium target — see [Nutrients](Nutrients).
- **1 Seeds**, carrying the strain's original (unscaled) data, so replanting keeps the true genetics regardless of how well/badly you fertilized.
- **1 Hemp Leaf**, always included as a byproduct.

Hemp and Tobacco are simpler utility crops (0% THC/CBD) that skip the nutrient-scaling bud-count logic and just drop their fixed items; Hemp additionally supports the 3-shear-then-harvest minigame described in [Getting Started](Getting-Started).

## The Grow Pot

The Grow Pot is a **self-contained, soil-less indoor planter** — no farmland needed.

1. Right-click the empty pot with a soil item (compatible soil types only) to fill it — this consumes 1 soil block.
2. Right-click with seeds (Hemp/Tobacco or any strain's Seeds) to plant.
3. It grows on its own from there.

It needs a **light level of 12 or higher directly above it** — this is where the Grow Light and Reflector matter for underground/enclosed grow rooms.

**Growth time depends on the soil you used:**

- **Farmland-type soil** — about **60 seconds** to fully grow.
- **Any other valid pot soil** — about **90 seconds**.

Bonemeal works here too, jumping the crop ahead by a random 2–5 stages. Fertilizer is applied the same way as an in-ground crop — right-click the pot with a fertilizer item while it's still growing.

**Harvesting:** once fully grown, right-click to harvest (or shift+right-click with an empty hand to pull the seed back out without harvesting). This pops the same bud+seed drops as an in-ground crop, scaled by nutrients the same way.

**Auto-harvest:** every second, if the crop is fully grown, the pot checks for an item-handler inventory (a hopper, an Item Pipe, another machine) directly below it and automatically pushes the harvest into it. If nothing can accept the items, it just waits and retries — nothing is lost. This makes the Grow Pot the easiest block to build a fully automated grow room around.

Right-clicking a crop (field or Grow Pot) with the **Plant Analyzer** opens a stats screen showing its current live growth/nutrient numbers without harvesting it — see [Items](Items).

## Lighting: Reflector & Lamps

The **Reflector** is an empty light fixture until you insert an **HPS Bulb** or **Dual Arc Bulb** lamp item into it. Once lit, it **accelerates growth** of crops in a small column beneath it — note that it does **not** provide the minimum light level needed to grow on its own, only a growth-speed boost. Lamps have finite durability that ticks down while installed and will eventually burn out and need replacing.

- **HPS Bulb** — durability ≈ 15 minutes of use.
- **Dual Arc Bulb** — a longer-lasting alternative, ≈ 45 minutes of use. Also found via archaeology (desert pyramids/wells, ocean ruins, trail ruins) and Trial Chamber loot — see [Structures](Structures).

The **LED Grow Light** is a standalone toggleable light block — right-click to switch it on or off. Like the Reflector, it accelerates growth of crops in a small column beneath it, but needs no lamp item or durability management, and doesn't require a Hemp Core to craft.
