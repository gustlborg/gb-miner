# GB Miner on HiveOS

Back to the [start page](../README.md).

## Contents

- [Install](#install)
- [Flight sheet fields](#flight-sheet-fields)
- [Per coin](#per-coin)
- [Extra config arguments](#extra-config-arguments)
- [Clocks and your OC profile](#clocks-and-your-oc-profile)
- [Statistics](#statistics)

## Install

In HiveOS: **Flight Sheet, Custom miner**. Copy this one link into the installation URL:

```
https://github.com/gustlborg/gb-miner/releases/download/v1.4.1/gb-miner-1.4.1.tar.gz
```

HiveOS derives the miner name from the archive's file name (everything before the last `-`), and it must come out as `gb-miner`; so use exactly this URL and `gb-miner`. A flight sheet with the old miner name `parano1d` keeps running GB Parano1d Miner. To switch, create a flight sheet with `gb-miner`. Coming from an older version: change the installation URL in the flight sheet to the new file name, since HiveOS keeps an installed package of the same name.

Faster: import the flight sheet of your coin from the [hiveos](../hiveos/README.md) folder (Flight Sheets, Import from Clipboard) and select your own wallet. `FLIGHT-SHEET.txt` in the HiveOS package has the same flight sheets with the fields.

If the start stops with a driver message, update the driver in the Hive shell with `nvidia-driver-update`.

## Flight sheet fields

Steps for every coin: add a wallet (Wallets, type the coin, paste your address); create a flight sheet with the coin, your wallet, pool "Configure in miner" and miner "Custom"; click "Setup Miner Config", fill in the fields below, apply the changes, create the flight sheet and run it on your rig. Your rig's name becomes the worker name.

| Field | Value |
|---|---|
| Miner name | `gb-miner` |
| Installation URL | the link above |
| Hash algorithm | leave empty |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` (or your address; the usual HiveOS placeholders work, and the `<wallet>.<worker>` form too) |
| Pool URL | see "Per coin" below |
| Pass | `x` |
| Extra config arguments | `COIN=...` and optional keys, one `KEY=VALUE` per line, without quotes and without command-line flags |

**Pool URL:** a pool address with scheme, Stratum (`stratum+tcp://`, `stratum+tls://`) or HTTP (`http://`); both kinds are recognised automatically. `host:port` without a scheme is taken as plain Stratum (`stratum+tcp://host:port`; for a TLS port write `stratum+tls://host:port`). A pool name of the coin (`gbpool`, `suprnova`, ...) works too, and for NOID and TAPE a bare host. Left empty, the GB Pool of the coin is used (PRL: HeroMiners, QTC: Suprnova). The pool names and addresses of every coin are on the [Pools](pools.md) page.

**Wallet:** your `o1...` (NOID), `tape1...` (TAPE), `neb1...` (NEB), `mca1...` (MCA), `prl1...` (PRL) or `qz...` (QTC) address goes in the "Wallet and worker template" field. These coins are not built-in HiveOS coins, so this is the generic slot every custom miner uses for it. The coin follows the address unless you set `COIN`. The worker name is taken from the rig's own HiveOS worker name.

## Per coin

Each coin has a flight-sheet file in the [hiveos](../hiveos/README.md) folder.

| Coin | Address | Pool URL | Extra config arguments | File |
|---|---|---|---|---|
| NOID | `o1...` | `stratum+tcp://stratum.noid.pool.army:3333` | `COIN=noid` | [noid.json](../hiveos/noid.json) |
| TAPE | `tape1...` | `stratum+tcp://stratum.tape.pool.army:3333` | `COIN=tape` | [tape.json](../hiveos/tape.json) |
| NEB | `neb1...` | `stratum+tcp://stratum.neb.pool.army:3333` | `COIN=neb` | [neb.json](../hiveos/neb.json) |
| MCA | `mca1...` | `stratum+tcp://stratum.mca.pool.army:3333` | `COIN=mca` | [mca.json](../hiveos/mca.json) |
| PRL | `prl1...` | `stratum+tcp://de.pearl.herominers.com:1200` | `COIN=prl` | [prl.json](../hiveos/prl.json) |
| QTC | `qz...` | `stratum+tcp://quantus.suprnova.cc:7071` | `COIN=qtc` | [qtc.json](../hiveos/qtc.json) |

Notes per coin, and other pools (only the Pool URL changes):

- **NOID:** GB Pool: TLS `stratum+tls://stratum.noid.pool.army:3334`, farms and rentals `:3335`, solo `:3336`. Other pools, for example `stratum+tcp://eu.lproute.com:3338` (LuckyPool), `stratum+tls://eu.innovlab.cc:19601` (innovlab), `stratum+tls://stratum-eu.rplant.xyz:17185` (rplant). `MODE=performance`, `MODE=balanced` (default) or `MODE=efficiency` in Extra config arguments sets how the miner trades hashrate against power.
- **TAPE:** GB Pool: TLS `stratum+tls://stratum.tape.pool.army:3334`, farms and rentals `:3335`, solo `:3336`. Other pools, for example `stratum+tcp://tape.suprnova.cc:3351` (Suprnova), `stratum+tls://stratum-eu.rplant.xyz:17066` (rplant). `MODE` as for NOID.
- **NEB:** GB Pool: farms and rentals `stratum+tcp://stratum.neb.pool.army:3335`, solo `:3336`. Other pools, for example `stratum+tcp://neb.suprnova.cc:7804` (Suprnova), `stratum+tcp://neb.2miners.com:9494` (2Miners), `stratum+tcp://eu.himpool.com:1525` (HimPool; rigs: port 1526). Set clocks in the rig's OC profile in HiveOS and leave the memory clock at its standard: NEB needs it. The optional sky search keys are on the [NEB](neb.md) page.
- **MCA:** GB Pool: farms and rentals `stratum+tcp://stratum.mca.pool.army:3335`, solo `:3336`. GB Miner mines MCA without TLS. Other pools, for example `stratum+tcp://mca.ariabrain.com:3374` (AriaPool). At the start the miner tunes each card for MCA (about 25 s per card) before the hashrate shows.
- **PRL:** there is no GB Pool for PRL; HeroMiners in Europe is the default. Other pools: `stratum+tcp://us.pearl.herominers.com:1200` (HeroMiners, North America), `stratum+tcp://br.pearl.herominers.com:1200` (HeroMiners, South America), `stratum+tcp://prl.suprnova.cc:3373` (Suprnova), `stratum+tcp://stratum-us.suprnova.cc:3373` (Suprnova, North America), `stratum+ssl://prl.kryptex.network:8048` (Kryptex), `stratum+tcp://pearl-eu1.luckypool.io:3360` (LuckyPool, Europe). PRL pools are reached over plain Stratum (`stratum+tcp://`) or TLS (`stratum+tls://`). Suprnova pays when the pool finds a block; while the pool is small for Pearl that can take weeks. It also offers merged mining of Nockchain; GB Miner mines only Pearl there.
- **QTC:** there is no GB Pool for QTC; Suprnova is the default. Other pools: `stratum+tcp://eu.lproute.com:5660` (LuckyPool), `stratum+tcp://quantus-pool.aethelblock.com:3068` (Aethelblock), `stratum+tcp://qtc.kryptex.network:7049` (Kryptex, high fixed difficulty). QTC pools are reached over plain Stratum (`stratum+tcp://`), not TLS.

## Extra config arguments

Everything else is optional, one `KEY=VALUE` per line in the flight sheet's "Extra config arguments" field. Write the values without quotes (`SKY_VERSIONS=1,2,4`, not `"1,2,4"`): a quote becomes part of the value.

| Key | What it does |
|---|---|
| `COIN` | the coin to mine: `noid`, `tape`, `neb`, `mca`, `prl` or `qtc`. A `COIN` that contradicts the wallet stops the start with a message. Default: decided by the wallet (`o1...` = NOID, `tape1...` = TAPE, `neb1...` = NEB, `mca1...` = MCA, `prl1...` = PRL, `qz...` = QTC). |
| `DEVICES` | GPU indices as HiveOS/nvidia-smi number them, e.g. `0,1`. A card listed here that the coin's engine does not support or that the rig's driver cannot run stops the start with a message naming it. Default: all GPUs the rig reports that the coin's engine and the rig's driver can run. |
| `STATS` | `0` disables the JSON status file (the dashboard then shows no hashrate). Default `1`. |
| `AUTOTUNE` | `on` enables the automatic memory-clock lock (see [Tuning](tuning.md)). Off by default on HiveOS so your OC profile keeps control of the memory clock. |
| `POWER_LIMIT` | board power limit in watts, one value for all cards or one per `DEVICES` entry (`270,150`); the previous limit is restored when the miner stops. Default: card default. |
| `LOCK_MEM_CLOCK` | manual memory clock in MHz, one value for all cards or one per `DEVICES` entry (`0,810`; 0 = no lock on that card). Default: card / OC-profile setting. |
| `LOCK_CORE_CLOCK` | fixed core clock in MHz, one value for all cards or one per `DEVICES` entry (`2100,1750`); never set automatically. A core-clock lock from your OC profile is left alone. |
| `CORE_OFFSET` | core-clock offset in MHz for every card, or one value per `DEVICES` entry (`200,150`); put back when the miner stops. Usually set in the OC profile instead: use one or the other. |
| `MEM_OFFSET` | memory-clock offset in MHz, same form as `CORE_OFFSET` (for NOID and TAPE rarely useful). |
| `MODE` | NOID and TAPE only: `performance`, `balanced` (default) or `efficiency`. |
| `BACKUP_URL` | second pool to use while the main one is unreachable; the same forms as the Pool URL field; same coin and kind (HTTP or Stratum) as the main pool. |
| `POOL_OFFLINE_MINUTES` | minutes the main pool must be down before switching. Default `10`. |
| `POOL_RECHECK_MINUTES` | how often to retry the main pool while on backup. Default `3`. |
| `SKY_CPU_THREADS`, `SKY_GPU_PERCENT`, `SKY_CPU_PERCENT`, `SKY_VERSIONS`, `SKY_MAX_GB_DAY` | NEB only: the optional sky search, see [NEB](neb.md). |

On a rig with more than one GPU, clock and power settings (`POWER_LIMIT`, `LOCK_*`, `*_OFFSET`) apply only to cards named in `DEVICES`. Different cards in one rig take one value each, in the order of `DEVICES`:

```
DEVICES=0,1
LOCK_CORE_CLOCK=2600,2450
POWER_LIMIT=270,140
```

## Clocks and your OC profile

The rig's HiveOS OC profile stays in charge of the clocks by default: memory-clock autotune is off on HiveOS unless you add `AUTOTUNE=on`, and the miner never touches a core-clock lock it did not set itself.

For NOID and TAPE a lower memory clock in the OC profile saves board power: see [Tuning](tuning.md). In the OC profile: a core-clock lock plus a core-clock offset, memory clock 810 MHz. Or in "Extra config arguments": `LOCK_CORE_CLOCK=1750`, `LOCK_MEM_CLOCK=810` and `CORE_OFFSET=200`. HiveOS's own power-limit setting in the rig's OC profile works too; if both are set, the miner's value wins while it runs.

## Statistics

The miner writes plain text, so `miner log` in the rig shell shows its output readably; a copy is also kept in `/var/log/miner/custom/gb-miner.log`, which HiveOS rotates. The package reports the per-GPU hashrate, temperature, fan speed and bus number, the accepted and rejected share totals, uptime and version to the HiveOS dashboard. HiveOS shows NEB's rate (attempts per second) and the rate of MCA, PRL and QTC (hashes per second) in its hashrate column.

`./gb-miner-hiveOS coins` (in `/hive/miners/custom/gb-miner`) lists the coins of the package, `./gb-miner-hiveOS coins neb` the pools, cards and driver of one of them.
