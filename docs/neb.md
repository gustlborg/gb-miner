# NEB (Neural Engine Byte)

Back to the [start page](../README.md).

## Contents

- [Start](#start)
- [Cards and driver](#cards-and-driver)
- [Memory](#memory)
- [NEB network upgrade at block 30420](#neb-network-upgrade-at-block-30420)
- [Sky search (optional)](#sky-search-optional)
- [NEB OC profiles](#neb-oc-profiles)

## Start

- Start `start-neb.sh` / `start-neb.bat`, payout address `neb1...`.
- Default pool: the NEB GB Pool, `stratum+tcp://stratum.neb.pool.army:3333` (`gbpool`; `gbpool-farm` on 3335, `gbpool-solo` on 3336). Any other NEB pool works with its address, for example `stratum+tcp://neb.suprnova.cc:7804` (Suprnova), `stratum+tcp://neb.2miners.com:9494` (2Miners) or `stratum+tcp://eu.himpool.com:1525` (HimPool; rigs: port `1526`). See [Pools](pools.md).
- Wallet, worker, `--devices`, power limit, clock locks and offsets, the backup pool and the HiveOS statistics work as for NOID and TAPE. Mining modes and autotune are for NOID and TAPE only.
- **Payout in another coin:** a pool that pays NEB mining in another coin takes a login of the form `TICKER:address`, for example `PEARL:prl1…` at Rellik (`stratum+ssl://neb.rellik.dev:3443`). Put that login in `WALLET` and the pool's address in `POOL` of `start-neb.sh` / `start-neb.bat` (HiveOS: the login in the wallet field, the pool's address with `stratum+ssl://` in the Pool URL and `COIN=neb` in "Extra config arguments"); the coin must be named (`COIN`, as the start file does). The sky search is off with such a login, because it needs a NEB address, and the NEB GB Pool pays out in NEB only.
- HiveOS: `COIN=neb` in "Extra config arguments", or just your `neb1...` address (see [HiveOS](hiveos.md)).
- The dashboard shows NEB in attempts per second (`MA/s`, efficiency in `kA/W`). The `p` pause key is not available.

## Cards and driver

Cards: GTX 16 and RTX 20/30/40/50 and other GPUs with compute capability 7.5, 8.x, 9.x (H100) or 12.x; not on Volta, Pascal, Maxwell or data-center Blackwell (B200). Driver 535 or newer (on Windows tested with 621; drivers from 525 on Linux and 527.41 on Windows are accepted, but were not measured); RTX 50 cards run fastest with 580 or newer. On Windows, NEB was tested on an RTX 4060 Ti; small Turing cards (GTX 1630, GTX 1650, T400 to T600, MX) are untested there.

| Coin | GPUs | Linux and HiveOS | Windows |
|---|---|---|---|
| NEB | GTX 16, RTX 20/30/40/50, A100, CMP 170HX, H100 and other cards with compute capability 7.5, 8.x, 9.x or 12.x (RTX 50 fastest with 580 or newer) | 535 or newer | 535 or newer (tested with 621) |

## Memory

On cards with 16 GB or more the engine uses all free memory of the GPU for its tables except 256 MiB, so nothing else should run on such a card while it mines NEB. Cards with 8 to 12 GB need about 2 to 3 GB.

Leave the memory clock alone for NEB unless you have measured your card: the low memory clock of NOID and TAPE (810 MHz) halves the TESS rate on the RTX 4060 Ti and RTX 5070 Ti we measured (the RTX 3060 lost nothing, see "NEB OC profiles" below). The engine reads its tables from the GPU's memory. A NOID/TAPE OC profile with that memory clock is not for NEB. On HiveOS, set the clocks in the rig's OC profile and leave the memory clock at its standard.

## NEB network upgrade at block 30420

NEB 1.1.0, 9 December 2026: since then one attempt covers both NEB models, Kepler and TESS, so the hashrate shown (MA/s) is lower than before and cannot be compared with it. GB Miner 1.2.0 and older find no NEB shares since the upgrade; your pool has to support NEB 1.1.0 as well (the NEB GB Pool does).

## Sky search (optional)

Off by default. Next to mining, the NEB engine can take part in the NEB project's search for repeating dips in the light curves of faint stars. A server of the NEB project hands out the work and checks it. It earns nothing and changes nothing at the pool; the GPU share is taken from mining while the sky server has work (5 % costs up to 5 % of the hashrate), and the dashboard shows the sky search in its header. Nothing is stored on disk. The miner tells the sky server its payout address and card models.

Set these in `start-neb.sh` / `start-neb.bat` or, on HiveOS, in "Extra config arguments" (one `KEY=VALUE` per line, without quotes):

| Key (option) | What it does |
|---|---|
| `SKY_CPU_THREADS` (`--sky-cpu`) | CPU threads at the lowest priority. Default `0` (off). |
| `SKY_CPU_PERCENT` (`--sky-cpu-percent`) | share of its time each of those CPU threads works, 1 to 100. Default `100`. |
| `SKY_GPU_PERCENT` (`--sky-gpu`) | share of each GPU's time, 1 to 99; one value or one per GPU in the order of `DEVICES` (`0,10` = only the second GPU). Default `0` (off). |
| `SKY_VERSIONS` (`--sky-versions`) | the kinds of work, default `1,2`: `1` light curves the server prepared; `2` light curve files read from NASA's public archive (about 10 MB a batch); `3` strips of the TESS full-frame images (0.5-1.5 GB per batch); `4` the search for faint objects that move across the images (CPU threads only, needs `SKY_CPU_THREADS`). Example: `SKY_VERSIONS="1,2,4"` takes everything but the large image strips (HiveOS: `SKY_VERSIONS=1,2,4`). |
| `SKY_MAX_GB_DAY` (`--sky-max-gb-day`) | at most this many GB read from NASA's archive per day (blank = no limit; the day is counted from the miner's start, and a batch under way may go beyond it). A batch that would not fit beside 512 MB of free memory is left out. |

Kind `4` is asked for first: while the server has such work, the cards get no sky work, so take it only with several CPU threads to spare and stay with `1,2` for sky work on the cards. With the default kinds the miner can read a few GB an hour from NASA's archive.

## NEB OC profiles

Less power at about the same or a higher hashrate (Fast, Eco), or much less power for a lower one (Cool). Measured before the NEB upgrade at block 30420 on our own cards with the NEB engine of GB Miner v1.1.2 (NEB Kepler model of block 9266 and TESS model of block 9317, Linux, about 3 minutes per setting, hashrate and power weighted 82 % Kepler / 18 % TESS as on the chain, against the same card at stock; no invalid share in any setting):

```
┌─────────┬─────────┬──────┬────────┬─────┬──────────┬───────┐
│ RTX     │ Profile │ Lock │ Offset │ Mem │ Hashrate │ Power │
├─────────┼─────────┼──────┼────────┼─────┼──────────┼───────┤
│ 5070 Ti │ Stock   │      │        │     │          │ 300 W │
│         │ Fast    │ 2800 │   +300 │     │     +4 % │ 250 W │
│         │ Eco     │ 2600 │   +300 │     │     -4 % │ 201 W │
│         │ Cool    │ 2300 │   +300 │     │    -15 % │ 163 W │
├─────────┼─────────┼──────┼────────┼─────┼──────────┼───────┤
│ 4060 Ti │ Stock   │      │        │     │          │ 165 W │
│         │ Fast    │ 2600 │   +250 │     │   +4.5 % │ 157 W │
│         │ Eco     │ 2450 │   +250 │     │     -1 % │ 127 W │
│         │ Cool    │ 2200 │   +250 │     │    -11 % │ 104 W │
├─────────┼─────────┼──────┼────────┼─────┼──────────┼───────┤
│ 3060    │ Stock   │      │        │     │          │ 170 W │
│         │ Fast    │ 1900 │   +200 │ 810 │   +7.6 % │ 141 W │
│         │ Eco     │ 1750 │   +200 │ 810 │     -1 % │ 107 W │
│         │ Cool    │ 1550 │   +200 │ 810 │    -15 % │  77 W │
└─────────┴─────────┴──────┴────────┴─────┴──────────┴───────┘
```

Depending on which GPU you have, your values will probably differ.

- **Where:** `LOCK_CORE_CLOCK` (Lock), `CORE_OFFSET` (Offset) and `LOCK_MEM_CLOCK` (Mem) in `start-neb.sh` / `start-neb.bat`. They need root on Linux (`sudo sh start-neb.sh`) and Administrator rights on Windows (right-click, Run as administrator). With more than one GPU, also set `DEVICES`, otherwise the miner leaves the clocks alone. At exit the miner puts the card back. On HiveOS, use the OC settings of the rig.
- **Lock and offset together:** the lock fixes the clock, the offset lets the card reach it at a lower voltage. An offset without a lock saves no power: the card just boosts higher, which can make it unstable. There is no voltage option: NVIDIA's documented driver interface has none, and a lock plus an offset is how you undervolt an NVIDIA card.
- **Start low:** begin with a smaller offset and raise it step by step. A result a card computes wrongly is never sent; the miner then lowers an offset it set on that card by 25 MHz (at most 100 MHz in all) and says so in the log. A card that drops out or an engine restart also means: go back a step.
- **Mixed rigs:** every setting takes one value for all cards or one per card, in the order of `DEVICES`: e.g. `DEVICES="0,1"`, `LOCK_CORE_CLOCK="2450,1750"`, `CORE_OFFSET="250,200"`, `LOCK_MEM_CLOCK="0,810"` (0 = no lock on that card).
