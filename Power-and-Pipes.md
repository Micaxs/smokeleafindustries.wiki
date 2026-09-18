# Power & Pipes

Generating FE (Forge Energy) and automating item, fluid, and energy transfer between machines.

## Powering your factory

The **Generator** is the only source of FE in this mod. Feed it Weed, Bud, Hemp Coal, or a bucket of Hash Oil and it burns the fuel to fill its own **64,000 FE** internal buffer.

Fuel values (total FE per item):

| Fuel | Total FE |
|---|---|
| Bud (any strain) | 6,400 |
| Weed (any strain) | 3,200 |
| Hemp Coal | 32,000 |
| Hash Oil Bucket | 64,000 |

Once it has power, the Generator automatically pushes **40 FE per tick** to every one of its 6 neighboring blocks that can accept energy — including an Energy Pipe placed directly against it.

Every processing machine (Grinder, Extractor, Liquifier, Mixer, Mutator, Strain Identifier, Synthesizer, Sequencer, Dryer, Confectioner) has its own **64,000 FE** buffer and draws **20 FE per tick** while actively crafting. Keep at least one Generator running, or your machines will simply sit idle once their buffers run dry.

## Item, Fluid & Energy Pipes

Pipes automate moving items, fluids, and FE between machines instead of you carrying everything by hand.

There are 3 separate pipe types — **Item Pipe**, **Fluid Pipe**, and **Energy Pipe** — and **all three can occupy the same block position at once**, each running its own independent network.

A freshly placed pipe isn't connected to anything yet. Every face of a pipe segment is one of:

- **NONE** — capped, not connected.
- **PIPE** — joined to a neighboring pipe of the same type.
- **IMPORT** — pulling from an adjacent machine into the network.
- **EXPORT** — pushing from the network into an adjacent machine.

Use the **Pipe Wrench** to set these.

| Pipe | Moves |
|---|---|
| Item Pipe | Items between inventories (machine slots, chests) |
| Fluid Pipe | Fluids between tanks (oils, mixture fluids) |
| Energy Pipe | FE onward from a Generator to machines it isn't directly touching |

## Using the Pipe Wrench

What happens depends on exactly where you click:

- **Plain right-click** on an empty (capped) connector grows a new connection toward the face you clicked — it becomes **PIPE** if you're facing another pipe of the same type, or **IMPORT** if you're facing a machine.
- **Plain right-click** on an **existing** connector: if it links to another pipe, it disconnects; if it links to a machine, it cycles **IMPORT → EXPORT → disconnected**.
- **Shift + right-click** anywhere on one pipe type removes that whole type from the block — it drops the pipe item, and removes the block entirely if it was the last type present.

Since Item/Fluid/Energy Pipes can share one position, you can right-click the same spot with a different pipe item to add a second or third type there, then wrench each type's connections independently.

The Pipe Wrench has durability just like a diamond pickaxe (and can take Unbreaking and Mending) — every successful wrench action costs 1 durability, but a no-op click (nothing to connect to) doesn't.

## Worked example: automating a line

**Goal:** feed a Grinder's ground weed straight into an Extractor without touching it by hand.

1. Place an **Item Pipe** between the Grinder's output side and the Extractor's input side.
2. Right-click the pipe's connector facing the **Grinder** with the Pipe Wrench so it's set to **EXPORT** (right-click again, plain, if it comes up Import first — shift+right-click would remove the whole pipe type instead) so items leave the Grinder.
3. Right-click the connector facing the **Extractor** and set it to **IMPORT** so the network pushes into the Extractor's input.

The same pattern works for Fluid Pipes between tanks, and Energy Pipes carrying power from a Generator onward to a machine several blocks away.
