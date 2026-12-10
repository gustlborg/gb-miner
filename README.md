# GB Miner

<p>
  <img src="images/dashboard-noid.png" alt="GB Miner dashboard mining NOID" width="49%">
  <img src="images/dashboard-neb.png" alt="GB Miner dashboard mining NEB" width="49%">
</p>

**GB Miner** is a GPU miner for four coins: **Parano1d (NOID)** and **Retro Boomer (TAPE)**, which share the same proof of work (Poseidon2b), **Neural Engine Byte (NEB)** and **Mercatura (MCA)**, each mined by an engine of its own (see [NEB](#neb) and [MCA](#mca)). For NOID and TAPE it runs on NVIDIA GTX 900/10/16 and RTX 20/30/40/50-series cards, Tesla M40, P100 and P40, Volta (V100, Titan V, Quadro GV100), Hopper (H100) and GA100 (CMP 170HX, A100, A30), on Linux, Windows and HiveOS, with one download per platform. It speaks Stratum and HTTP pools natively.

You pick the coin with one setting, `COIN=noid`, `tape`, `neb` or `mca` (`--coin`). Without it the miner goes by your wallet address: `o1…` is NOID, `tape1…` is TAPE, `neb1…` is NEB, `mca1…` is MCA. The dashboard shows which coin you are mining: **GB Miner · NOID** in green, **GB Miner · TAPE** in orange, **GB Miner · NEB** in violet, **GB Miner · MCA** in gold.

GB Miner is the successor of [GB Parano1d Miner](https://github.com/gustlborg/gb-parano1d-miner) 3.0.6. Since 1.0.1 it also runs GTX 900 and GTX 10 cards and is faster on GTX 16, RTX 20 and Volta cards; since 1.1.1 it is faster on GTX 10. Every other card runs the kernels of 3.0.6 unchanged. All of this applies to NOID and TAPE alike.

**Current release: v1.3.2**

- **NEB engine r49b:** kernels for heavy Kepler blocks (on such blocks, like block 30632, about seven times as fast as 1.3.1), and the sky search takes part in every current kind of work of the NEB project, chosen with `SKY_VERSIONS` (optional, off by default). See [NEB](#neb).
- **NEB developer fee 1 %** (before: 2 %); NOID, TAPE and MCA stay at 2 %.
- **HiveOS flight sheet:** `gb-miner-1.3.2-hiveos-flight-sheet.txt` on the release page (and `FLIGHT-SHEET.txt` in the HiveOS package): every field of the flight sheet for all four coins, the GB Pool ports, other pools and a JSON to import.
- **NEB pool example:** HimPool next to Suprnova and 2Miners.

In 1.3.1:

- **NEB engine r47f:** faster with the combined jobs of NEB 1.1.0 (from block 30420). In our measurements with block models of the NEB chain about 28 % more than with 1.3.0 on an RTX 5090, 9 % on an RTX 3060 and 5 % on an RTX 5070 Ti. See [NEB](#neb).
- **MCA engine 0.4.3:** pools see the miner's own hashrate; the MCA GB Pool shows it as "reported" soon after the start. See [MCA](#mca).
- **Start files:** every clock and power line now says how to give each GPU its own value, in the order of `DEVICES` (for example `LOCK_CORE_CLOCK="2600,2450,1750"`).

In 1.3.0:

- **New: MCA (Mercatura).** GB Miner now mines MercaHash V2 on NVIDIA cards from the GTX 16 and RTX 20 series up to the RTX 50 series, on Linux, Windows and HiveOS; start script `start-mca`, default pool the MCA GB Pool (`stratum.mca.pool.army`). See [MCA](#mca).
- **Ready for the NEB network upgrade at block 30420** (NEB 1.1.0, around 9 December 2026, 15:00 UTC): from that block on, every NEB attempt computes both models, Kepler and TESS. The NEB engine r46 switches by itself; **GB Miner 1.2.0 and older find no NEB shares after the upgrade.** The NEB hashrate (MA/s) reads lower from then on and cannot be compared with the figures before; block reward and block time stay the same. NOID and TAPE mine as with 1.2.0.
- **`gb-miner licenses`** prints the license terms and the third-party notices (Windows `gb-miner.exe licenses`, HiveOS `gb-miner-hiveOS licenses`; `--output licenses.txt` writes them to a file). The packages are slimmer: no `LICENSE`, `RELEASE_NOTES.md` or `SHA256SUMS` inside; the notes and the archive checksums are on the release page.

In 1.2.0:

- **NEB engine r45:** new kernels for RTX 30 and RTX 40 cards (in our measurements about 2.7 % more on an RTX 3060 and up to 1.4 % on Kepler blocks on an RTX 4060 Ti; RTX 3080 and 3090 unchanged). On cards with 32 GB or more, such as the H100 and the RTX 5090, Kepler blocks right after the start mine faster. NOID and TAPE mine as with 1.1.2.
- **Clock locks per GPU (optional):** `LOCK_CORE_CLOCK` and `LOCK_MEM_CLOCK` take one value for every card or one per `DEVICES` entry (`0` = no lock on that card). For NEB, the miner now lowers a core-clock offset it set on a card that computes wrong results. See [NEB OC profiles](#neb-oc-profiles).
- **NEB sky search (optional, off by default):** the NEB engine can take part in the NEB project's search in star light curves, next to mining; it earns nothing. See [NEB](#neb).

In 1.1.0 to 1.1.2:

- **New: NEB (Neural Engine Byte).** It runs on an engine of its own that GB Miner starts and watches; start script `start-neb`. NEB mines on the NEB GB Pool by default (`stratum.neb.pool.army`). See [NEB](#neb).
- **GTX 10-series cards are 16 to 21 % faster** for NOID and TAPE (measured on rented cards: GTX 1060 +20.7 %, GTX 1080 Ti and GTX 1070 +18.2 %, GTX 1050 +17.1 %, P104-100 +16.5 %). Every other card runs the same kernels as in 1.0.2.
- **General start file:** `start.sh` / `start.bat` mines every coin with all settings by hand, next to the one per coin. `gb-miner coins` lists the coins with their pools, cards and drivers.

Since 1.0.2:

- **New address for the NOID GB Pool:** web page https://noid.pool.army, Stratum `stratum+tcp://stratum.noid.pool.army:3333` (ports 3333–3336 as before). `gbpool` and the other GB Pool names use it now. Older versions still reach the pool through the old address for now, but that address will be retired, so please update. If you entered the pool address yourself (HiveOS Pool URL field, `POOL` in a start script, `--pool`), change the host to `stratum.noid.pool.army` and keep your port, or use `gbpool`. TAPE is not affected.

Since 1.0.1:

- **New: GTX 900 (Maxwell) and GTX 10-series (Pascal) cards are supported**, together with the Tesla M40/M60, Tesla P100/P40/P4 and the P102/P104/P106-100 mining cards.
- **GTX 16 / RTX 20-series (Turing) and Volta cards are faster: +0.6 to +4.6 %** (measured live on rented cards: RTX 2080 Ti +4.6 %, CMP 40HX +4.2 %, CMP 50HX +4.2 %, RTX 2060 +4.0 %, RTX 2060 SUPER +3.0 %, RTX 2080 SUPER +1.2 %, GTX 1660 Ti +0.9 %, Tesla V100 +0.6 %).
- **Older NVIDIA drivers on Linux and HiveOS:** GTX 900/10/16, RTX 20 and Volta cards run on driver 525 or newer. A rig whose driver is too old for some of its cards mines the others.
- **HiveOS on a rig with an integrated GPU:** the panel showed one card's hashrate on the integrated GPU (for example an Intel HD Graphics) and left the last card empty, because the HiveOS script reported shifted bus numbers. It now reports each card's own bus number; mining itself and the total hashrate were never affected.
- RTX 30/40/50, GA100 and Hopper cards run the same kernels as before.

The complete lists of the new and the faster GPUs and the NVIDIA driver per GPU family are in the [release notes](../../releases/tag/v1.3.2).

Since 1.0.0:

- **One miner for NOID and TAPE.** Each package has one start script per coin with the coin already set (`start-noid.sh` / `start-tape.sh`, on Windows `start-noid.bat` / `start-tape.bat`): fill in both once and switch by starting the other one. On the command line it is `--coin`, on HiveOS `COIN=` in "Extra config arguments"; otherwise the wallet address decides.
- **Pools by name:**
  - NOID: the GB Pool and the pool names from 3.0.6, without `ariabrain` (AriaPool paused NOID mining on 18 October 2026).
  - TAPE: the GB Pool (`stratum.tape.pool.army`), suprnova, rplant and pqpool.
- **No pool fee on the GB Pools with this miner (0 %),** on every port.
- **HiveOS:** The miner is called `gb-miner`. The Pool URL field also takes `host:port`, a pool name, and for NOID and TAPE a bare host name.

---

## Download

Get the archive for your platform from [Releases](../../releases/tag/v1.3.2), unpack it, and run it from inside the folder.

| Platform | Archive |
|---|---|
| Linux | `gb-miner-1.3.2-linux.tar.gz` |
| Windows | `gb-miner-1.3.2-windows.zip` |
| HiveOS | `gb-miner-1.3.2.tar.gz` (custom-miner package) |
| HiveOS flight sheet | `gb-miner-1.3.2-hiveos-flight-sheet.txt` (every field for all four coins, JSON to import) |

The `SHA256SUMS` on the release page lists the SHA-256 of all three archives. Inside the package, the program checks every engine against the signed list in `modules/` before it starts it.

You do not need the CUDA Toolkit, only an NVIDIA driver. For NOID and TAPE: on Linux and HiveOS 525 or newer for GTX 900/10/16, RTX 20 and Volta cards (GTX 900, GTX 10 and Volta up to the 580 series, NVIDIA's last one for them) and 580 or newer for every other card; on Windows 580 or newer for every card. For NEB and MCA see [NEB](#neb) and [MCA](#mca). The Linux and HiveOS binaries run on any 64-bit Linux with glibc 2.31 or newer (Ubuntu 20.04 and later, current HiveOS images).

## Quick start

**Linux and Windows:** Each package holds one start script per coin, with the coin already set: `start-noid.sh`, `start-tape.sh`, `start-neb.sh` and `start-mca.sh` (Linux), `start-noid.bat`, `start-tape.bat`, `start-neb.bat` and `start-mca.bat` (Windows). Open the one for your coin in a text editor (on Windows right-click → Edit), fill in the block at the top, save, and start it. Fill them in once, and you switch coins by starting another one:

| Field | What to put in |
|---|---|
| `WALLET` | your payout address, `o1…` in `start-noid.*`, `tape1…` in `start-tape.*`, `neb1…` in `start-neb.*`, `mca1…` in `start-mca.*` (required) |
| `WORKER` | the name shown on the pool (optional; blank = the computer's name) |
| `POOL` | `gbpool` (default, the GB Pool of the coin), another pool name of the coin (see [Pools](#pools)), or a pool address such as `stratum+tcp://tape.suprnova.cc:3352` (Suprnova's TAPE port for multi-GPU rigs) |
| `MODE` | optional, NOID and TAPE: `balanced` (default), `performance` (highest hashrate) or `efficiency` (fewest watts per hash) |
| `LOCK_CORE_CLOCK`, `LOCK_MEM_CLOCK`, `CORE_OFFSET`, `POWER_LIMIT` | optional clock and power settings, e.g. `2705`, `810`, `300` on an RTX 5070 Ti for NOID and TAPE (not this memory clock for NEB); leave them blank to leave the card alone. They are applied at start and put back when the miner exits |

In the `.bat` files each line reads `set "FIELD=value"`, for example `set "WALLET=tape1…"`. Start it with `sh start-tape.sh` (or `sh start-noid.sh`) on Linux (with clock or power settings as root: `sudo sh start-tape.sh`). On Windows, double-click `start-tape.bat` or `start-noid.bat` (with clock or power settings: right-click → Run as administrator).

**Linux:** Or pass the full command line:
```
./gb-miner cuda-mine --coin tape --pool gbpool --coinbase <your-tape1-address> --worker rig0
./gb-miner cuda-mine --coin noid --pool gbpool --coinbase <your-o1-address> --worker rig0
```

**Windows:** Or, in PowerShell:
```
./gb-miner.exe cuda-mine --coin tape --pool gbpool --coinbase <your-tape1-address> --worker rig0
```

**HiveOS:** Flight Sheet → Custom miner (step by step for every coin: `gb-miner-1.3.2-hiveos-flight-sheet.txt` on the release page):
- Miner name: `gb-miner`
- Installation URL: `https://github.com/gustlborg/gb-miner/releases/download/v1.3.2/gb-miner-1.3.2.tar.gz`
- Wallet and worker template: `%WAL%.%WORKER_NAME%` (or your address)
- Pool URL: a pool address, `host:port` (taken as plain Stratum; for a TLS port write `stratum+tls://host:port`), or a pool name such as `gbpool`. Empty means the GB Pool of the coin.
- Extra config arguments: `COIN=noid`, `tape`, `neb` or `mca` (without it the wallet decides). Everything else is optional, for example `MODE=performance` or `LOCK_CORE_CLOCK=`, `LOCK_MEM_CLOCK=`, `CORE_OFFSET=` (see the README inside the package). Different cards in one rig take one value each, in the order of `DEVICES`: `DEVICES=0,1` with `LOCK_CORE_CLOCK=2600,2450` and `POWER_LIMIT=270,140`.

HiveOS derives the miner name from the archive's file name, so use exactly this URL and `gb-miner`. A flight sheet with the old miner name `parano1d` keeps running GB Parano1d Miner. To switch, create a flight sheet with `gb-miner`. On HiveOS the rig's OC profile owns the clocks: memory-clock autotune stays off there unless you add `AUTOTUNE=on`.

## Pools

`--pool` (`POOL` in the start scripts) takes a pool name of the coin you mine or a pool address. It detects Stratum or HTTP from the address. The default is the GB Pool of the coin. The GB Pools of NOID and TAPE have four ports, and all of them adjust the difficulty to your hashrate on their own (NEB: see [NEB](#neb)):

| `--pool` | NOID (`stratum.noid.pool.army`) | TAPE (`stratum.tape.pool.army`) | For |
|---|---|---|---|
| `gbpool` (default) | `:3333` | `:3333` | Recommended for everyone, CPU and GPU. |
| `gbpool-ssl` | `:3334` (TLS) | `:3334` (TLS) | The same, encrypted. |
| `gbpool-farm` | `:3335` | `:3335` | Farms, rentals and proxies; high start difficulty. |
| `gbpool-solo` | `:3336` | `:3336` | Solo: a block you find is yours alone. |

With this miner the GB Pools charge no pool fee (0 %), on every port and for every coin.

The other pools:

| Coin | Names |
|---|---|
| NOID | `innovlab`, `luckypool` / `luckypool-us` / `luckypool-asia`, `suprnova`, `alphapool`, `rplant` / `rplant-na` / `rplant-asia` (TLS), `parano1d` (HTTP) |
| TAPE | `suprnova` (`tape.suprnova.cc:3351`), `suprnova-ssl` (`:3357`), `suprnova-solo` (`:3358`), `rplant` / `rplant-na` / `rplant-asia` (TLS, port 17066), `pqpool` (`tape.pqpool.com:5555`), `pqpool-ssl` (`:5556`; for solo on PQPool write the wallet as `solo:tape1…`) |

For TAPE you can also paste a pool's web address (`https://tape.pool.army`, `https://tape.suprnova.cc`, `https://pool.rplant.xyz`, `https://pqpool.com`); the miner uses that pool's main Stratum port. A second pool can be given with `--backup-pool`. The miner switches over on its own if the main pool stops answering, and switches back when it returns.

## NEB

- Start `start-neb.sh` / `start-neb.bat`, payout address `neb1…`. Default pool: the NEB GB Pool, `stratum+tcp://stratum.neb.pool.army:3333` (`gbpool`; `gbpool-farm` on 3335, `gbpool-solo` on 3336); any other NEB pool works with its address over plain Stratum, for example `stratum+tcp://neb.suprnova.cc:7804` (Suprnova), `stratum+tcp://neb.2miners.com:9494` (2Miners) or `stratum+tcp://eu.himpool.com:1525` (HimPool; rigs: port `1526`). Cards: GTX 16 and RTX 20/30/40/50 and other GPUs with compute capability 7.5, 8.x, 9.x (H100) or 12.x. Driver 535 or newer (on Windows tested with 621); RTX 50 cards run fastest with 580 or newer. The engine uses the GPU's memory for its tables, so nothing else should run on a card while it mines NEB. Leave the memory clock alone for NEB unless you have measured your card: the low memory clock of NOID and TAPE (810 MHz) halves the TESS rate on the RTX 4060 Ti and RTX 5070 Ti we measured (the RTX 3060 lost nothing, see "NEB OC profiles").
- Wallet, worker, `--devices`, power limit, clock locks and offsets, the backup pool and the HiveOS statistics work as for NOID and TAPE. Mining modes and autotune are for NOID and TAPE only.
- **NEB network upgrade at block 30420** (NEB 1.1.0, 9 December 2026): since then one attempt covers both NEB models, so the hashrate shown (MA/s) is lower than before and cannot be compared with it. GB Miner 1.2.0 and older find no NEB shares since the upgrade; your pool has to support NEB 1.1.0 as well (the NEB GB Pool does).
- **Sky search (optional, off by default):** next to mining, the NEB engine can take part in the NEB project's search for repeating dips in the light curves of faint stars. `SKY_CPU_THREADS` (CPU threads at the lowest priority), `SKY_CPU_PERCENT` (share of their time) and `SKY_GPU_PERCENT` (share of each GPU's time, one value or one per GPU in the order of `DEVICES`: `0,10` = only the second GPU) in `start-neb.sh` / `start-neb.bat` and on HiveOS. `SKY_VERSIONS` (default `1,2`) chooses the kinds of work: `1` light curves the server prepared, `2` light curve files read from NASA's public archive (about 10 MB a batch), `3` strips of the TESS full-frame images (0.5–1.5 GB per batch), `4` the search for faint objects that move across the images (CPU threads only); `SKY_MAX_GB_DAY` limits what is read from NASA's archive per day. Nothing is stored on disk. It earns nothing; the GPU share is taken from mining while the sky server has work. The miner tells the sky server its payout address and card models.

## MCA

- Start `start-mca.sh` / `start-mca.bat`, payout address `mca1…`. Default pool: the MCA GB Pool, `stratum+tcp://stratum.mca.pool.army:3333` (`gbpool`; `gbpool-farm` on 3335, `gbpool-solo` on 3336); any other MCA pool works with its address over plain Stratum (`stratum+tcp://`). Cards: GTX 16 and RTX 20/30/40/50 and other GPUs with compute capability 7.5, 8.x, 9.x or 12.x (not Volta, Pascal, Maxwell or data-center Blackwell such as the B200). Driver: 525 or newer, RTX 50 cards 570 or newer; with an RTX 50 card and a driver before 580 the engine takes a second kernel, built for those drivers, by itself.
- HiveOS: `COIN=mca` in "Extra config arguments", or just your `mca1…` address. Wallet, worker, `--devices`, power limit, clock locks and offsets work as for the other coins.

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

- **Where:** `LOCK_CORE_CLOCK` (Lock), `CORE_OFFSET` (Offset) and `LOCK_MEM_CLOCK` (Mem) in `start-neb.sh` / `start-neb.bat`. They need root on Linux (`sudo sh start-neb.sh`) and Administrator rights on Windows (right-click → Run as administrator). With more than one GPU, also set `DEVICES`, otherwise the miner leaves the clocks alone. At exit the miner puts the card back. On HiveOS, use the OC settings of the rig.
- **Lock and offset together:** the lock fixes the clock, the offset lets the card reach it at a lower voltage. An offset without a lock saves no power: the card just boosts higher, which can make it unstable. There is no voltage option: NVIDIA's documented driver interface has none, and a lock plus an offset is how you undervolt an NVIDIA card.
- **Start low:** begin with a smaller offset and raise it step by step. A result a card computes wrongly is never sent; the miner then lowers an offset it set on that card by 25 MHz (at most 100 MHz in all) and says so in the log. A card that drops out or an engine restart also means: go back a step.
- **Mixed rigs:** every setting takes one value for all cards or one per card, in the order of `DEVICES`: e.g. `DEVICES="0,1"`, `LOCK_CORE_CLOCK="2450,1750"`, `CORE_OFFSET="250,200"`, `LOCK_MEM_CLOCK="0,810"` (0 = no lock on that card).

## Hardware

Supported cards (NOID and TAPE; NEB and MCA: see above):
- **Native kernels:** GTX 900/10/16 and RTX 20/30/40/50-series (with the Tesla M40/M60, Tesla P100/P40/P4 and P102/P104/P106-100), Volta, Hopper (H100; validated on the H100 NVL) and GA100 (validated on the CMP 170HX and the A100 SXM4).
- **Same chips:** Workstation and data-center cards with the same chips (for example the RTX A-series, A10/A40, L4/L40 and RTX PRO Blackwell) get the same native kernels. Their speed is not measured.
- **Fallback kernel:** Any other NVIDIA GPU with compute capability 8.0 or newer runs a JIT-compiled fallback kernel. It needs a driver with CUDA 13.3 support or newer.
- **Not supported:** The first Maxwell generation (GTX 750, GTX 750 Ti) and older cards. In a mixed rig the miner skips such a card with a note and mines on the others.
- **NVIDIA driver:** see "Download" above. One driver serves all cards of a rig; if it is too old for some of them, the miner mines the others and names the cards it skipped.

One binary covers all of these generations, so a mixed rig needs no separate download.

## Mining modes, autotune, power and clocks

- **Mining modes:** `--mode performance|balanced|efficiency` (`MODE=` in the start scripts and on HiveOS), default `balanced`. They apply to RTX 30, 40 and 50 cards; other GPUs run their one kernel.
- **Autotune:** It measures the lowest memory clock that still gives the full hashrate, once per card, and locks it while mining. The proof of work of NOID and TAPE needs no memory bandwidth, so that saves power at the same hashrate; NEB has no autotune. It is off on HiveOS unless you add `AUTOTUNE=on`.
- **Power and clocks:**
  - `--powerlimit`, `--lock-core-clock`, `--core-clock-offset` and `--lock-mem-clock` set the card for the run, each with one value for all cards or one per `--devices` entry. At exit the miner puts the power limit and the offset back and releases the clock locks it set.
  - The power limit and the offset are checked against the card's allowed range first.
  - A locked core clock with a positive offset gives the same hashrate at that clock for much less power.
- **Multi-GPU:** By default the miner uses every supported GPU. `--devices 0,1,2` restricts it to the cards you list.

The README inside each package covers all of this in detail.

## Developer fee

This miner mines a disclosed developer fee for every coin, **2 %** for NOID, TAPE and MCA and **1 %** for NEB, into a wallet of the coin being mined: a NOID wallet when you mine NOID, a TAPE wallet when you mine TAPE, and so on. On Stratum pools the fee runs as a second session to the same pool under your worker name, interleaved continuously rather than taken as one long block. The fee has no log lines of its own. Its shares are not counted in the miner's share totals, so the hashrate shown is the card's full rate. The fee wallets are never displayed; this README is the disclosure.

## Dashboard

In a terminal window the miner shows a live dashboard:
- **Title:** "GB Miner · NOID", "GB Miner · TAPE", "GB Miner · NEB" or "GB Miner · MCA".
- **Top:** pool, wallet, worker, pool latency and block height (NEB: the connection).
- **Middle:** hashrate with rolling averages, shares, power and efficiency.
- **Per GPU:** one row with hashrate, shares, temperatures, fan, power and clocks.
- **Bottom:** the scrolling log.

Keys: `q` quits cleanly, `p` pauses and resumes (not for NEB and MCA), `r` resets the averages, and `PgUp`/`PgDn` page through the log. Redirected output (HiveOS, a log file, a pipe) stays a plain log; `PARANO1D_PLAIN_OUTPUT=1` forces it.

## License

GB Miner is proprietary software, distributed as a binary release; see `LICENSE` in this repository, or run `gb-miner licenses` (Windows `gb-miner.exe licenses`, HiveOS `gb-miner-hiveOS licenses`). That license prohibits reverse engineering, decompilation, disassembly and analysis by any automated system (including large language models), except where such a prohibition is void under applicable mandatory law. Third-party components and their licenses are listed at the end of the same text.
