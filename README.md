# Foundry Fields

A small factory-building game that runs directly in a web browser. Build an
automated production line, turn ore into gears, and ship ten gears to complete
your first shift.

## Play in a browser

Open `index.html` in a modern browser. No installation, account, or network
connection is required. Progress is saved in the browser.

### Getting started

1. Select the extractor and place it on the iron deposit at column 2, row 5.
2. Connect its output east with three conveyors, then place a smelter.
3. Add four conveyors, an assembler, and five more conveyors to the bright
   right-hand edge to ship your gears.
4. Machines and conveyors face east by default. Use **R** or the rotate button
   to change direction. Right-click a tile to turn a placed structure.
5. Press **Space** to pause. Dismantling a structure refunds half its cost.

Keyboard shortcuts: **1** extractor, **2** conveyor, **3** smelter,
**4** assembler, **5** dismantle, **R** rotate, **Space** pause.

## Project layout

- `index.html` - standalone browser game
- `src/` - Solidity contracts
- `test/` - Solidity tests
- `script/` - deployment scripts
- `lib/` - external dependencies

## Solidity development

The Foundry scaffold is retained alongside the browser game:

```shell
forge build
forge test
forge fmt
forge script script/Counter.s.sol:CounterScript --rpc-url <RPC_URL> --broadcast
```