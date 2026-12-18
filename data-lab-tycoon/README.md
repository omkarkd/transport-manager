# Data Lab Tycoon: Story Mode

A single-file browser game. You are an IT infrastructure founder who quits Helix Cloud, starts a data lab in a garage, collects data and signs contracts with companies around the world.

Open `index.html` in a browser (or https://omkarkd.github.io/transport-manager/data-lab-tycoon/ once merged).

## Story chapters
1. **Garage Days**: install 2 compute racks and a storage array, collect 50 TB, complete a first contract.
2. **The Data Lab**: run a Warehouse lab, hold 3 data types, store 500 TB, 5 contracts, reputation 25. Investor offer (take $250k for 20%, or stay independent).
3. **Across Borders**: sites in 2 regions, customers in 4 countries, $1M cash. Data residency rules (EU customers need an EU site). Helix Cloud buyout offer ($3M, ends the story).
4. **Going Global**: 3 regions, 5 PB of data, reputation 60, 25 contracts. Climate data donation choice.
5. **Hyperscaler**: 5 regions and a $50M company value.

## Core loop
- **Lab**: build compute racks, storage arrays, cooling units and GPU pods in sites with limited slots. Heat above cooling lowers uptime; one engineer per 8 slots.
- **Data**: buy collectors (web crawler, IoT sensors, market feed, satellite imagery, clinical research) that turn compute into TB of data per day.
- **Contracts**: dataset licences (pay once), AI training and hosting (pay daily, reserve compute). Missing compute gives SLA strikes; 4 strikes cancels with a penalty.
- **Economy**: rent, power, staff and feed fees every day. 30 days below zero cash is bankruptcy.
- **Events**: heatwaves, power cuts, hardware sales, break-in attempts, rival poaching engineers.

Progress auto-saves in the browser.
