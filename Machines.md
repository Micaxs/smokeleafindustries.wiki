# Machines

Every powered machine in the mod, what it processes, and how to build it. Every machine below (except the Manual Grinder and Drying Rack) needs a **Hemp Core** to craft — see [Getting Started](Getting-Started) for the Hemp Core chain — and draws power from a [Generator](Power-and-Pipes).

All exact per-strain processing recipes are browsable **in JEI** (press `R` over an item, or open the recipe book) — with 25+ strains, that's a much faster reference than this page trying to list every single one. This page covers the general pattern for each machine instead.

---

## Manual Grinder *(hand tool, no power)*

Grinds a bud into weed by hand — no FE required, and no machine to build first. Craft it **together with a Bud** (any stack size, in one slot or spread across up to three) to load it with up to 3 buds, then hold it in your main hand and **hold right-click** to grind — one bud is consumed per grind. A dried bud gives a **+1 output bonus**.

**Crafting** (Stone / Hemp Fibers / Iron Ingot):

```
[Stone]       [Hemp Fibers] [Stone]
[Iron Ingot]  [Stone]       [Iron Ingot]
[Stone]       [Hemp Fibers] [Stone]
```

Once you have a real Grinder block, the Manual Grinder becomes mostly a backup — the machine version is faster, gives 2 output instead of 1, and doesn't take up your hand.

---

## Drying Rack *(unpowered)*

A free, unpowered drying block with **12 independent slots** (3 layers of 4). Each slot dries its own bud over time — slower than the powered Dryer, but costs no FE at all. Drying doesn't change a strain's effects; it just gives a bonus Weed when the dried bud is later ground.

**Crafting** (Iron Ingot / Hemp Fibers / Oak Planks):

```
[Iron Ingot]  [Hemp Fibers] [Iron Ingot]
[Iron Ingot]  [Oak Planks]  [Iron Ingot]
[Iron Ingot]  [Hemp Fibers] [Iron Ingot]
```

Buildable before you have any machine tier at all.

---

## Generator

The mod's only source of FE. See [Power & Pipes](Power-and-Pipes) for fuel values and how power distribution works.

**Crafting** (Hemp Plastic / Iron Ingot / Hemp Core / Furnace):

```
[Hemp Plastic] [Iron Ingot]  [Hemp Plastic]
[Hemp Core]    [Furnace]     [Hemp Core]
[Hemp Plastic] [Iron Ingot]  [Hemp Plastic]
```

---

## Grinder

Grinds a bud into **2× Weed** (double the Manual Grinder's output). Dried buds give a **+1 output bonus** over fresh ones, so drying before grinding is worth the extra step. Draws 20 FE/tick while running.

**Crafting** (Hemp Plastic / Iron Ingot / Hemp Core / Grindstone):

```
[Hemp Plastic] [Iron Ingot]  [Hemp Plastic]
[Hemp Core]    [Grindstone]  [Hemp Core]
[Hemp Plastic] [Iron Ingot]  [Hemp Plastic]
```

---

## Extractor

Turns raw plant items into intermediate reagents, carrying the strain's data along with them:

| Input | Output |
|---|---|
| Weed / Bud (any strain) | Extract |
| Hemp Seeds | DNA Strand |
| Hemp Leaf | Bio Composite |
| Milk Bucket | Butter |

Draws 20 FE/tick while running. This is the first machine you'll want once your hand-tool chain is running.

**Crafting** (Hemp Plastic / Hemp Core / Iron Ingot / Glass Bottle):

```
[Hemp Plastic] [Hemp Core]    [Hemp Plastic]
[Iron Ingot]   [Glass Bottle] [Iron Ingot]
[Hemp Plastic] [Hemp Core]    [Hemp Plastic]
```

---

## Liquifier

Melts a solid item into an oil fluid, still carrying the source strain's data:

| Input | Output |
|---|---|
| Weed (any strain) | 250 mB Hash Oil |
| Hemp Leaf | 50 mB Hash Oil |
| Hemp Seeds | 100 mB Hash Oil |
| Extract (any strain) | 250 mB Unidentified Mixture Fluid |

This is the machine that turns solid strain items into the oil "currency" used by the Mixer, Mutator, and Confectioner. Right-click the machine with an empty bucket once it's accumulated enough fluid to fill one.

**Crafting** (Hemp Plastic / Hemp Core / Gold Ingot / Bucket):

```
[Hemp Plastic] [Hemp Core] [Hemp Plastic]
[Gold Ingot]   [Bucket]    [Gold Ingot]
[Hemp Plastic] [Hemp Core] [Hemp Plastic]
```

---

## Mixer

The strain-breeding step. Pour two **different** strains' oils into Tank A and Tank B; the Mixer blends their colors, THC/CBD, N-P-K targets, and effect lists (amount-weighted) into one new **unidentified** hybrid oil. See [Making Your Own Strain](Making-Your-Own-Strain) for the full walkthrough.

**Crafting** (Hemp Plastic / Hemp Core / Iron Ingot / Cauldron):

```
[Hemp Plastic] [Hemp Core] [Hemp Plastic]
[Iron Ingot]   [Cauldron]  [Iron Ingot]
[Hemp Plastic] [Hemp Core] [Hemp Plastic]
```

---

## Mutator (Seed Mutator)

Takes **Hemp Seeds** + a **Base Extract** + an oil fluid in its tank, and crafts a brand-new seed stamped with that oil's strain data.

- If the oil is a **known preset strain's own oil** (straight from Sequencer → Liquifier, not blended), the resulting seeds come out **already identified** and ready to plant.
- If the oil is a **blended hybrid** (from the Mixer), the resulting seeds come out **unidentified** — you'll need to finalize them in the Strain Identifier.

**Crafting** (Hemp Plastic / Hemp Core / Hemp Stick / Diamond Block):

```
[Hemp Plastic] [Hemp Core]     [Hemp Plastic]
[Hemp Stick]   [Diamond Block] [Hemp Stick]
[Hemp Plastic] [Hemp Core]     [Hemp Plastic]
```

One of the two "end-game" machines, alongside the Synthesizer.

---

## Strain Identifier (Strain Modifier)

Spend **Hemp Leaf** as currency (a "leaf meter", capped at 256) to preview and nudge an unidentified custom strain's THC (0–35), CBD (0–30), leaf color, and strain color, then give it a name. Saving deducts leaf cost based on how far you pushed the stats, marks the seed **identified**, works out its N-P-K growing target from the final THC/CBD (higher THC demands a harder target, higher CBD makes it easier), and registers it server-wide so every copy of that strain updates everywhere.

**Crafting** (Hemp Plastic / Hemp Core / Iron Ingot / Comparator):

```
[Hemp Plastic] [Hemp Core]  [Hemp Plastic]
[Iron Ingot]   [Comparator] [Iron Ingot]
[Hemp Plastic] [Hemp Core]  [Hemp Plastic]
```

---

## Synthesizer (DNA Synthesizer)

Embeds 3 specific reagent items into a DNA Strand to make a **Filled DNA Strand** targeting one exact preset strain — each of the 25 base strains has its own reagent recipe (see [Strains](Strains)). Feed the Filled DNA Strand into the Sequencer next.

**Crafting** (Hemp Plastic / Hemp Core / Diamond / Iron Block):

```
[Hemp Plastic] [Hemp Core]  [Hemp Plastic]
[Diamond]      [Iron Block] [Diamond]
[Hemp Plastic] [Hemp Core]  [Hemp Plastic]
```

---

## Sequencer (DNA Sequencer)

Takes a Filled DNA Strand plus a **Base Extract** and outputs a guaranteed, already-identified Extract of that exact preset strain — the deterministic alternative to gambling on villager trades. Needs a Base Extract per operation — keep a stock crafted ahead of time.

**Crafting** (Hemp Plastic / Hemp Core / Glass Bottle / Glowstone):

```
[Hemp Plastic] [Hemp Core] [Hemp Plastic]
[Glass Bottle] [Glowstone] [Glass Bottle]
[Hemp Plastic] [Hemp Core] [Hemp Plastic]
```

---

## Drying Rack → Dryer *(upgrade)*

The **Dryer** is the powered version of the Drying Rack — dries a single bud much faster using FE instead of just time. Its crafting recipe uses an **already-built Drying Rack** as a component, so build that first.

**Crafting** (Hemp Plastic / Hemp Core / Magma Block / Drying Rack):

```
[Hemp Plastic] [Hemp Core]   [Hemp Plastic]
[Magma Block]  [Drying Rack] [Magma Block]
[Hemp Plastic] [Hemp Core]   [Hemp Plastic]
```

---

## Confectioner (Gummy Machine)

Needs a reusable **mold** (never consumed — Gummy Bear Mold or Gummy Worm Mold), a **catalyst** item consumed per craft (Sugar for gummy bears, Honey Bottle for gummy worms), and **250 mB** of any strain's oil in its tank. Produces a gummy stamped with that oil's strain, effects and all. See [Edibles & Consumables](Edibles-and-Consumables) for the two molds' own crafting recipes.

**Crafting** (Hemp Plastic / Hemp Core / Iron Ingot / Hopper):

```
[Hemp Plastic] [Hemp Core] [Hemp Plastic]
[Iron Ingot]   [Hopper]    [Iron Ingot]
[Hemp Plastic] [Hemp Core] [Hemp Plastic]
```

---

## Grow Pot

Not a processing machine, but shares the Hemp Core frame — see [Growing Plants](Growing-Plants) for how it works.

**Crafting** (Hemp Plastic / Hemp Core / Water Bucket):

```
[Hemp Plastic] [ ]              [Hemp Plastic]
[Hemp Plastic] [Hemp Core]      [Hemp Plastic]
[Hemp Plastic] [Water Bucket]   [Hemp Plastic]
```
