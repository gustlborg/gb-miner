# GB Miner on Linux and Windows

Back to the [start page](../README.md).

## Contents

- [Start files](#start-files)
- [Fields in the start files](#fields-in-the-start-files)
- [Command line](#command-line)
- [Choosing the coin](#choosing-the-coin)
- [NVIDIA driver](#nvidia-driver)
- [Files in the package](#files-in-the-package)
- [If something does not start](#if-something-does-not-start)

## Start files

Each package holds one start file per coin, with the coin already set:

| System | Start files |
|---|---|
| Linux | `start-noid.sh`, `start-tape.sh`, `start-neb.sh`, `start-mca.sh`, `start-prl.sh`, `start-qtc.sh` |
| Windows | `start-noid.bat`, `start-tape.bat`, `start-neb.bat`, `start-mca.bat`, `start-prl.bat`, `start-qtc.bat` |

Open the one for your coin in a text editor (on Windows right-click, Edit), fill in the block at the top, save, and start it. Fill them in once, and you switch coins by starting another one.

- Linux: start it with `sh start-tape.sh` (or `sh start-noid.sh`). With clock or power settings, start it as root: `sudo sh start-tape.sh`.
- Windows: double-click `start-tape.bat` or `start-noid.bat`. With clock or power settings: right-click, Run as administrator. Without a wallet it says what to fill in; if the miner stops with an error, the window stays open so you can read it.
- Each file carries its coin in the line `COIN="noid"` (Windows: `set "COIN=noid"`, or the coin it is for); leave that line as it is.
- The default pool is the GB Pool of the coin (`gbpool`); PRL and QTC have no GB Pool, their defaults are HeroMiners (`herominers`) and Suprnova (`suprnova`).
- `start.sh` / `start.bat` is the general one: it mines every coin, and you set the coin, the pool and everything else in it yourself.
- `gb-miner coins` (Windows: `.\gb-miner.exe coins`) lists the coins, and `gb-miner coins neb` the pools, cards and driver of one of them.

## Fields in the start files

In the `.bat` files each line reads `set "FIELD=value"`, for example `set "WALLET=tape1..."`.

| Field | What to put in |
|---|---|
| `WALLET` | your payout address, `o1...` in `start-noid.*`, `tape1...` in `start-tape.*`, `neb1...` in `start-neb.*`, `mca1...` in `start-mca.*`, `prl1...` in `start-prl.*`, `qz...` in `start-qtc.*` (required) |
| `WORKER` | the name shown on the pool (optional; blank = the computer's name) |
| `POOL` | `gbpool` (default, the GB Pool of the coin; PRL: `herominers`; QTC: `suprnova`), another pool name of the coin (see [Pools](pools.md)), or a pool address such as `stratum+tcp://tape.suprnova.cc:3352` (Suprnova's TAPE port for multi-GPU rigs) |
| `MODE` | optional, NOID and TAPE: `balanced` (default), `performance` (highest hashrate) or `efficiency` (fewest watts per hash) |
| `LOCK_CORE_CLOCK`, `LOCK_MEM_CLOCK`, `CORE_OFFSET`, `POWER_LIMIT` | optional clock and power settings, e.g. `2705`, `810`, `300` on an RTX 5070 Ti for NOID and TAPE (not this memory clock for NEB); leave them blank to leave the card alone. They are applied at start and put back when the miner exits |

Every clock and power line takes one value for every card, or one value per card in the order of `DEVICES`, for example `LOCK_CORE_CLOCK="2600,2450,1750"` and `POWER_LIMIT="270,140,170"`. More on clocks and power: [Tuning](tuning.md).

To mine elsewhere, set `POOL` to a pool name of the coin or to a pool address (with a prefix such as `stratum+tcp://`, `stratum+tls://` or `http://`; for NOID and TAPE also a bare host), for example `POOL="stratum+tcp://noid.suprnova.cc:3345"` for NOID on Suprnova SOLO (Windows: `set "POOL=stratum+tcp://noid.suprnova.cc:3345"`). A second pool can be given with `--backup-pool`. The miner switches over on its own if the main pool stops answering, and switches back when it returns.

## Command line

Instead of a start file you can pass the full command line.

Linux:

```
./gb-miner cuda-mine --coin tape --pool gbpool --coinbase <your-tape1-address> --worker rig0
./gb-miner cuda-mine --coin noid --pool gbpool --coinbase <your-o1-address> --worker rig0
```

Windows, in PowerShell inside the folder:

```
./gb-miner.exe cuda-mine --coin tape --pool gbpool --coinbase <your-tape1-address> --worker rig0
```

The Windows start files also take these options directly (PowerShell or cmd):

```
.\start-tape.bat --coin tape --pool gbpool --coinbase <your-tape1-address> --worker <name>
```

Options (`gb-miner cuda-mine ...`):

| Option | What it does |
|---|---|
| `--coin <noid\|tape\|neb\|mca\|prl\|qtc>` | the coin to mine; without it the payout address decides |
| `--pool <pool>` | a pool name of the coin or a pool address; stratum or HTTP is detected from the address |
| `--coinbase <address>` | your payout address (required) |
| `--worker <name>` | worker label shown on the pool dashboard |
| `--devices <list>` | comma-separated GPU indices, e.g. `0,1,2`; by default every supported GPU |
| `--duration-seconds <n>` | stop after N seconds; `0` (default) runs until Ctrl+C |
| `--stats-file <path>` | write a JSON status file for external monitoring |
| `--log-file <path>` | also write the log to this file |
| `--backup-pool <pool>` | optional second pool of the same coin; takes over if the main pool goes offline |
| `--pool-offline-minutes <n>` | how long the main pool must be unreachable before switching (default `10`) |
| `--pool-recheck-minutes <n>` | how often to check if the main pool is back while on backup (default `3`) |
| `--disable-backup` | ignore the backup pool even if set |
| `--mode`, `--autotune`, `--powerlimit`, `--lock-core-clock`, `--lock-mem-clock`, `--core-clock-offset`, `--mem-clock-offset` | see [Tuning](tuning.md) |

`--pool` takes a pool name of the coin being mined, or any pool address. A pool name of another coin stops the start with a message listing the pools of the coin. A pool's web page address works too for TAPE: `https://tape.pool.army`, `https://tape.suprnova.cc` and `https://pool.rplant.xyz` map to that pool's main Stratum port.

## Choosing the coin

`--coin noid`, `tape`, `neb`, `mca`, `prl` or `qtc` (each start file has its coin preset) sets the coin. Without it the payout address decides: `o1...` is NOID, `tape1...` is TAPE, `neb1...` is NEB, `mca1...` is MCA, `prl1...` is PRL, `qz...` is QTC; with none of them, the miner mines NOID. A `--coin` that contradicts the wallet stops the start with a message.

## NVIDIA driver

You do not need the CUDA Toolkit, only an NVIDIA driver. For NOID and TAPE: on Linux and HiveOS 525 or newer for GTX 900/10/16, RTX 20 and Volta cards (GTX 900, GTX 10 and Volta up to the 580 series, NVIDIA's last one for them) and 580 or newer for every other card; on Windows 580 or newer for every card. For NEB, MCA, PRL and QTC see their pages: [NEB](neb.md), [MCA](mca.md), [PRL](prl.md) and [QTC](qtc.md). The Linux and HiveOS binaries run on any 64-bit Linux with glibc 2.31 or newer (Ubuntu 20.04 and later, current HiveOS images).

One driver serves all cards of a rig: if it is too old for some of them, the miner mines the cards it can run and names the others. With `--devices`, a listed card that the driver cannot run stops the start with a message naming it.

## Files in the package

- `gb-miner` (Windows: `gb-miner.exe`): run this one. It connects to the pool and manages mining.
- `start-<coin>.sh` / `start-<coin>.bat`: the easy start, one per coin; `start.sh` / `start.bat` is the same for every coin, with all settings by hand.
- `modules/`: one folder per engine, with its data files. The miner starts the right one by itself; never run them by hand, and leave the folder as it is. The program checks every engine against the signed list in `modules/` before it starts it. A damaged folder stops only its own coins.

Unpacking over an older version is fine, but it replaces the start files with your settings: keep a copy of them.

## If something does not start

- Linux, "Permission denied": the execute bit was lost in transit (copying files one by one over a network share, some file managers, `scp` without `-p`). Unpacking the archive itself preserves it. Fix it with `chmod +x gb-miner modules/*/gb-miner-engine*`, or start through the start script, which repairs the bits itself: `sh start-noid.sh`.
- Windows, a file is missing or cannot be read: an antivirus program may have blocked it. Compare the download with the checksums on the release page first. In Windows Security the entry is under Virus & threat protection, Protection history, where you can restore and allow the file.
- "startup environment check failed": start the miner from a normal terminal, a service or HiveOS.
- Licenses and third-party notices: `gb-miner licenses` (Windows `gb-miner.exe licenses`, HiveOS `gb-miner-hiveOS licenses`; `--output licenses.txt` writes them to a file).
