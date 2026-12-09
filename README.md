# Tropico in the Console

A 763-line turn-based political and economic strategy game for the terminal, written in pure Python and inspired by *Tropico*.

> **Historical Context:** This is my earliest public GitHub repository, written in **December 2020 at age 13**. The original `main.py` is preserved untouched as a time capsule of my early programming roots.

## Overview

In **Tropico in the Console**, you manage a small island nation turn by turn from the command line. Every turn you balance a growing population of individually simulated citizens, three competing political factions, taxation policies, a 12-resource supply chain, and periodic economic booms or crises — all while avoiding bankruptcy and revolution.

## Core Gameplay Mechanics

### Political Factions

Three ideological factions compete for influence, each starting with a random loyalty between `50` and `100` and passively losing `1` loyalty every turn:

| Code | Russian Name | Faction |
| --- | --- | --- |
| `MIL` | Миллитаристы | Militarists |
| `KOM` | Коммунисты | Communists |
| `XRIST` | Христиане | Christians |

Each citizen belongs to one of these three factions, and faction loyalty can be shifted through faction-aligned buildings or random political crises.

### Citizens, Social Classes, Loyalty & Taxation

The nation starts with **100 citizens** and grows by **2% per turn**. Each citizen is simulated as an individual `man` instance with:

- A randomly assigned **political faction** (`MIL`, `KOM`, or `XRIST`)
- A random **salary** between `1,000` and `6,000`
- An initial **loyalty** between `50` and `100` (capped at `100`)
- An **unrest** (`bunt`) counter

Citizens are grouped into **4 social classes** based on salary, each with a subsistence threshold:

| Class | Salary Range | Subsistence Threshold |
| --- | --- | --- |
| Class 1 | `5,000 – 6,000` | `3,500` |
| Class 2 | `4,000 – 4,999` | `3,000` |
| Class 3 | `3,000 – 3,999` | `2,500` |
| Class 4 | `1,000 – 2,999` | `2,400` |

**Taxation & Unrest Rules:**
- The base income tax (`ПД`, Подоходный налог) starts at **20%** and can be changed at any time, alongside optional tax reliefs (`льготы`) and additional levies (`дополнительные сборы`) per social class or faction.
- If a citizen's total tax burden exceeds their class threshold, their loyalty drops by `1 + int(tax / 10)` and their unrest increases by `int(tax / 10)`. Otherwise, unrest decays by `1` per turn.
- Citizens with loyalty below `50` effectively pay a reduced tax rate (`tax_rate - unrest`), modeling tax resistance.
- Every turn, citizen loyalty also drifts by `±1` relative to their faction's loyalty and decays by a flat `-3`.

### Resources & Supply Chain

The economy tracks **12 resources** with per-turn production and warehouse stock:

- Oil (`Нефть`), Gold (`Золото`), Steel (`Сталь`), Uranium (`Уран`), Chrome (`Хром`), Wood (`Дерево`), Wheat (`Пшено`), Planks (`Доски`), Tobacco (`Табак`), Corn (`Кукуруза`), Hides (`Шкура`), and Chemicals (`Химические вещества`).

Extraction buildings add resources to the warehouse each turn, while processing factories consume them for high recurring profit. If a factory consumes more of a resource than is available in stock, the state automatically covers the deficit at a penalty of **$15,000 per missing unit**.

### Building Categories

Buildings are organized into **5 construction departments**:

1. **Profit Buildings (`bilding_profid`)** — Direct recurring treasury income:
   - *Bank* (`$40,000` build, `+$10,000`/turn).
2. **Popularity / Loyalty Buildings (`bilding_from_populeter`)** — Immediate population-wide loyalty boost with recurring upkeep:
   - *Pub* (`+5`), *Circus* (`+10`), *Film Studio* (`+15`), *Theater* (`+15`), and *Stadium* (`+40`).
3. **Faction Buildings (`bilding_par`)** — Boost one faction by `+10` loyalty while upsetting a rival faction by `-10`, plus upkeep:
   - *Police Station* (`+10` Militarists / `-10` Christians)
   - *Church* (`+10` Christians / `-10` Communists)
   - *Union House* (`+10` Communists / `-10` Militarists)
4. **Resource-Producing Buildings (`Fabric`)** — 12 extraction and farming facilities (one per resource), from *Sawmill* (`$10,000`) and *Wheat Fields* (`$100,000`) up to *Uranium Mine* (`$800,000`).
5. **Processing Factories (`Fabric_proizwot`)** — 12 industrial facilities (one per resource) that convert raw resources into recurring profit, including *Bakery Plant*, *Shipyard*, *Cigar Factory*, *Jewelry Factory*, and *Nuclear Power Plant* (`$7,000,000` build, `+$2,000,000`/turn, consumes 40 Uranium).

### Turn-Based Loop, Random Events & Game Over

Each turn opens an interactive console menu showing the current treasury (`$`) and six actions:

1. **Factions (`партии`)** — View member counts and loyalty for all three factions.
2. **Taxes (`налоги`)** — Adjust base income tax, tax reliefs, or extra levies.
3. **Population (`население`)** — Inspect average loyalty and population counts across Classes 1–4.
4. **Construction (`строительство`)** — Browse the 5 building departments, inspect descriptions, and construct buildings.
5. **Next Turn (`следующий ход`)** — Advance the simulation.
6. **Warehouse Resources (`ресурсы на складе`)** — View per-turn production and stockpiles for all 12 resources.

At the end of each turn, the simulation grows the population, collects taxes, settles building income/upkeep and resource consumption, updates loyalty, and checks for scheduled events:

- **Every 4 turns** — Positive economic event: foreign aid (`$10,000 – $100,000` one-time grant) or a permanent profit boost (`+$1,000 – $10,000`/turn from gold/oil discoveries or a new CEE branch).
- **Every 6 turns** — Negative crisis event: an epidemic (kills 10% of the population at `$5,000` per casualty), a natural disaster (flood, fire, or earthquake destroying a constructed building), or a faction crisis (`-5` to `-20` faction loyalty).

**Loss Conditions:**
- **Bankruptcy:** Treasury drops below `-$1,000`.
- **Revolution:** Average citizen loyalty drops below `0`.

## Code Structure

Everything lives in a single file, [`main.py`](main.py) (763 lines), organized around object-oriented simulation classes:

| Class / Function | Responsibility |
| --- | --- |
| `Fabric` | Resource-extracting buildings (build cost, upkeep, output amount, linked resource). |
| `Fabric_proizwot` | Resource-consuming processing factories (build cost, profit, resource demand). |
| `bilding_par` | Faction-aligned buildings with `+`/`-` loyalty effects on rival parties. |
| `bilding_from_populeter` | Entertainment/civic buildings that boost every citizen's loyalty. |
| `bilding_profid` | Direct profit-generating buildings (e.g., Bank). |
| `man` | Individual citizen model: faction, salary, social class, loyalty, unrest, and tax calculation. |
| `pati` | Political faction container tracking its member list and faction loyalty. |
| `country` | Core simulation state, nested `resurs`, `taxt_par`, and `taxt_man` classes, menus, and random event handlers. |
| `menu()` & main loop | Interactive terminal loop, turn progression, periodic event scheduler, and bankruptcy/revolution checks. |

## How to Run

Requires **Python 3** with no external dependencies (standard library only: `random`, `time`).

```bash
python main.py
```

> **Note:** All in-game console menus, building names, and event messages are in **Russian**. Enter menu numbers (`1`–`6`) to navigate, or `exit` to quit.

## Reflection

Built at age 13 as my first public repository, this project captures the moment I started modeling real systems with Python classes — simulating individual citizens, economic supply chains, and political trade-offs from scratch before learning about software architecture, linters, or tests. Looking back at `main.py` (with its charming transliterated identifiers and monolithic single-file structure) is a great reminder of how far the craft has come since December 2020.
