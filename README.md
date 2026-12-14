# Ancients Hunters Encounter NPCs

A referee compendium for Twodsix on Foundry VTT. It includes **48 Trivial Characters and one native Twodsix Animal**.

- Three members each for The Pride, Deck Nine Compact, Quiet Relay, The Chorus, The Outboarders, and Ward Seven, with primary Areas of Competence at +1, +2, and +3.
- Encounter NPCs across Affinity Station, Leystroak, Crompton, and Effinity. The Crompton Reserve folder includes the Head Warden for work permits and sale negotiations, the Reserve Scout Pilot for arrivals and departures, the Lead Warden and Reserve Warden for the ground patrol, and the Ridge Cat at Three Steps.
- A **Four Crates for Affinity** folder with Nello Barresi and his portrait, plus seven actors for the berth dispute, handoff, and cargo recovery.
- A **Claw Walk Evacuation** folder with the militia corporal, two militia thugs, Tesh “Soft Paw” Marr, and two Pride gangers.
- Equipment, encounter cues, and unlinked prototype tokens for repeated scene placement.

## Pride tokens

The Lamp Runner, Market Collector and Pit Second in **The Pride** and Tesh “Soft Paw” Marr, Pit Hand and Shutter Hand in **Claw Walk Evacuation** each have a transparent, top-down prototype token. Import an actor from the compendium and drag it onto a scene to use its token. Character sheet artwork stays separate.

Updating the module leaves existing world actors and placed tokens unchanged. For an actor you have customized, set its prototype token image to the matching WebP in `modules/twodsix-ancients-hunters/assets/tokens/` to keep your edits.

## Claw Walk Evacuation

Three militia auxiliaries stop the wounded runner’s stretcher. Tesh answers the stallholder’s amber lamp. The two other Pride members can join if you want more people at the shutter. The physical scores, ratings, gear and supporting roles below are referee choices for this scene.

| Actor | STR / DEX / END | Areas of Competence | Weapon and armour | Encounter cue |
| --- | --- | --- | --- | --- |
| **Militia Corporal** | 8 / 7 / 8 | Patrol command +2, Baton drill +1 | Baton (2d6), Light vest (Protection 3) | The runner on the stretcher threw a bottle at the corporal in the plaza. An offer to take a witnessed statement gives the corporal something to show for letting the kid go. |
| **Militia Thug — Baton** | 9 / 6 / 7 | Market brawling +2, Intimidation +1 | Baton (2d6), Light vest (Protection 3) | Slaps a baton against an empty stall and orders the bearers to put the kid down. Looks to the corporal for permission as soon as anyone challenges the order. |
| **Militia Thug — Custody** | 7 / 8 / 7 | Custody duty +1, Observation +1 | Baton (2d6) | Comes forward with open cuffs. A good look at the runner’s dressing is enough to make this auxiliary ask who will answer if the kid dies in custody. |
| **Tesh “Soft Paw” Marr** | 7 / 8 / 7 | Market mediation +2, Close scuffles +1 | Retractable claws (2d6) | The runner’s mother lights the lamp Tesh collected for this morning. Tesh steps between the corporal and the stretcher, claws tucked away. Once the last patient clears the market, Tesh can drop the shutter. |
| **Pride Ganger — Pit Hand** | 9 / 7 / 8 | Pit fighting +2, Pit etiquette +0 | Retractable claws (2d6), Subdermal armour (Protection 3) | Expects Soft Paw to fold. When Tesh steps forward, the pit hand quietly takes a place alongside. If Tesh wins the point in words, the pit hand lets the corporal leave. |
| **Pride Ganger — Shutter Hand** | 7 / 9 / 6 | Market shutters +2, Street fighting +1 | Retractable claws (2d6) | Counts the stretchers past the amber lamp. Keeps a hand on the shutter control and waits for Tesh or the last bearer to give the word. |

## Install

1. In Foundry Setup open **Add-on Modules → Install Module** and paste the [companion manifest](https://github.com/GuinivereJane/twodsix-ancients-hunters/releases/latest/download/module.json).
2. Accept the prompt to install [Trivial Characters for Twodsix](https://github.com/GuinivereJane/twodsix-trivial-characters/releases/latest/download/module.json) if needed. This module uses its compact character sheet.
3. In your Twodsix world, open **Manage Modules** and enable **Ancients Hunters Encounter NPCs** and **Trivial Characters for Twodsix**.
4. Open **Ancients Hunters Encounters** in the Compendium sidebar. For the Crompton patrol, place one Lead Warden and three copies of the Reserve Warden.

Verified on Foundry VTT 14.370 with Twodsix 7.5.2. Encounter cues are written for the referee.

## Build from source

Run `npm ci`, `npm run build`, and `npm run check:pack` with Node.js 22.13 or newer. The builder checks the compiled Actor compendium against its JSON source. Runtime files live in `twodsix-ancients-hunters/`.
