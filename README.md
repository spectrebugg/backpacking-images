# Backpacking

*By spectreBugg*

Backpacks for Valheim that work like real ones: **to get at your things, you take the pack off and set it down.** Strap on a bedroll, then a tent, and carry your whole camp on your back.

- **Five packs**, from deer hide to asksvin hide, each roomier and easier to carry than the last
- **Bedrolls** for sleeping anywhere there's a fire, without changing where you respawn
- **Four tents** that sleep one to four people and count as real shelter
- **One item, one slot.** Bedroll and tent strap to the pack itself, show on your back, and add no weight
- Built for multiplayer, with full keyboard and controller support

## The packs

| Pack | Slots | Contents weigh | Workbench | Materials |
|---|---|---|---|---|
| Traveller's Pack | 12 | 50% | 1 | 6 deer hide, 8 leather scraps, 4 resin |
| Forester's Pack | 18 | 45% | 2 | 5 troll hide, 3 bronze |
| Mountaineer's Pack | 24 | 40% | 3 | 6 wolf pelt, 4 silver |
| Nomad's Pack | 28 | 30% | 4 | 5 lox pelt, 12 linen thread |
| Ashwalker's Pack | 32 | 25% | 4 | 8 asksvin hide, 5 flametal |

"Contents weigh" is how much of your items' weight you feel while carrying them.

**Every pack after the first is an upgrade.** You can only make it from the one before, so carry your current pack to a workbench and craft the next. Everything inside comes along, and so do your bedroll and tent, for their materials.

**One pack each.** You can't carry a second pack, so choose what to bring.

**Not a storage trick.** A pack with things in it can't go in chests, carts, ships or other packs, and can't be dropped in a heap or set down right against another. Empty packs can be stored. If you die, a full pack goes in your grave with everything else.

Servers can turn either rule off.

The pack is worn in the trinket slot, so you can't use a trinket at the same time. The server can move it to the cape or belt slot.

## Bedrolls

Carry a Forester's Pack or better to a level 2 workbench and craft **Pack Bedroll**.

| Pack | Materials | Comfort |
|---|---|---|
| Forester's | 4 deer hide, 6 leather scraps | 1 |
| Mountaineer's | 3 wolf pelt | 1 |
| Nomad's | 2 lox pelt, 6 linen thread | 2 |
| Ashwalker's | 4 asksvin hide, 6 linen thread | 2 |

Sleeping follows the usual rules: night, a fire nearby, dry, and no enemies close. You don't need a roof unless the server says so.

## Tents

Once the pack has a bedroll, craft **Pack Tent** at a level 2 workbench.

| Pack | Tent | Sleeps | Materials | Comfort |
|---|---|---|---|---|
| Forester's | Hide wedge | 1 | 4 troll hide, 6 fine wood | 1 |
| Mountaineer's | Fur-lined, warm | 2 | 5 wolf pelt, 10 fine wood | 2 |
| Nomad's | Round, warm, lantern | 3 | 4 lox pelt, 10 linen thread, 12 fine wood | 2 |
| Ashwalker's | Pavilion, warm, lantern | 4 | 6 asksvin hide, 14 linen thread | 3 |

- **A bed for everyone.** The tent comes with bedding for as many as it sleeps, so friends don't need their own.
- **Real shelter.** Inside counts as a roof and walls. Warm tents also keep off cold and freezing without a fire.
- **Fire.** You still need one to sleep. Light it just outside the door, not inside.
- **Finding a spot.** Tents need fairly level, clear, dry ground, from about 2.5 x 2.5 m up to 5 x 4.5 m, with a little room around it. They never flatten ground or remove trees and rocks. If there's no room on any side of the pack, you're told why.

The Forester's tent is small. Use the tent itself to get into bed instead of walking in.

## Controls

Facing a pack on the ground, aim **left for the bedroll, right for the tent, and at the middle to open it.**

| | Keyboard | Controller |
|---|---|---|
| Set the pack down | H | Hold Use, facing nothing usable |
| Open the pack | E | Tap Use |
| Pick it up and wear it | Shift + E | Hold Use |
| Roll out the bedroll or pitch the tent | E | Tap Use |
| Sleep | E on a bed or the tent | Tap Use |
| Roll up the bedroll or pack the tent | Shift + E | Hold Use |

Picking up the pack packs the whole camp, unless someone is asleep in it.

## Installing

Use a mod manager such as r2modman, or put `Backpacking.dll` in `BepInEx/plugins`. It needs BepInExPack Valheim and Jotunn.

**The server and every player need the mod**, on the same version. Anyone without it can't join.

## Settings

`BepInEx/config/backpacking.cfg` appears after the first run.

- **Server decides, for everyone:** pack sizes, weights, materials and comfort for each tier; empty weight; movement penalty; which slot the pack uses; whether players can carry more than one; whether full packs can be stored; whether only the owner can open a pack; whether bedrolls need a roof.
- **Each player decides:** the set-down key, whether the pack goes back on when picked up, and where it sits on their back.

## Good to know

- **Empty your packs before removing the mod.** Removing it removes the packs and everything in them.
- Items that can't go through portals still can't, even inside a pack. A pack can't be picked up while another pack is inside it.
- If your grave holds a pack and you're already carrying another, everything else comes back to you and the pack waits. Set yours down, then collect it.
- Capes and sheathed weapons may poke through the pack. "Worn position nudge" in the settings moves it.
- Tents can't be damaged, but creatures can walk in through the door.
- If the server crashes, a pack set down since the last save can be lost, the same as items in a chest.

## Credits

Created by **spectreBugg**, who directed the design and tested it in the game.


**Made with AI:** the code, models, textures, icon and this page were made with Claude, by Anthropic.
