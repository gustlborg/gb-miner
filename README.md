# GB Miner

<p>
  <img src="images/dashboard-noid.png" alt="GB Miner dashboard mining NOID" width="49%">
  <img src="images/dashboard-neb.png" alt="GB Miner dashboard mining NEB" width="49%">
</p>

**GB Miner** is a GPU miner for NVIDIA cards that mines six coins on Linux, Windows and HiveOS. It speaks Stratum and HTTP pools natively.

| Coin | `COIN=` | Address starts with | Default pool |
|---|---|---|---|
| Parano1d (NOID) | `noid` | `o1` | GB Pool (`gbpool`) |
| Retro Boomer (TAPE) | `tape` | `tape1` | GB Pool (`gbpool`) |
| Neural Engine Byte (NEB) | `neb` | `neb1` | GB Pool (`gbpool`) |
| Mercatura (MCA) | `mca` | `mca1` | GB Pool (`gbpool`) |
| Pearl (PRL) | `prl` | `prl1` | HeroMiners, Europe (`herominers`) |
| Quantus (QTC) | `qtc` | `qz` | Suprnova (`suprnova`) |

## Get it

Current release: **v1.4.1**. Get the archive for your platform from [Releases](../../releases/tag/v1.4.1), unpack it, and run it from inside the folder.

- **Linux:** `gb-miner-1.4.1-linux.tar.gz`
- **Windows:** `gb-miner-1.4.1-windows.zip`
- **HiveOS:** copy this one link into the "Installation URL" of your flight sheet:

```
https://github.com/gustlborg/gb-miner/releases/download/v1.4.1/gb-miner-1.4.1.tar.gz
```

HiveOS derives the miner name from the archive's file name, so use exactly this URL and the miner name `gb-miner`.

You do not need the CUDA Toolkit, only an NVIDIA driver. The `SHA256SUMS` on the release page lists the SHA-256 of all three archives.

## Quick start

### Linux

1. Unpack the archive. It holds one start script per coin: `start-noid.sh`, `start-tape.sh`, `start-neb.sh`, `start-mca.sh`, `start-prl.sh` and `start-qtc.sh`.
2. Open the one for your coin in a text editor and fill in `WALLET` (and, if you like, `WORKER`).
3. Start it, for example `sh start-tape.sh`.

More: [Linux and Windows](docs/linux-windows.md).

### Windows

1. Unpack the archive. It holds one start file per coin: `start-noid.bat`, `start-tape.bat`, `start-neb.bat`, `start-mca.bat`, `start-prl.bat` and `start-qtc.bat`.
2. Open the one for your coin in a text editor (right-click, Edit) and fill in `set "WALLET=..."`.
3. Save it and double-click it.

More: [Linux and Windows](docs/linux-windows.md).

### HiveOS

1. Flight Sheet, Custom miner. Miner name: `gb-miner`. Installation URL: the link above.
2. Wallet and worker template: `%WAL%.%WORKER_NAME%` (or your address).
3. Extra config arguments: `COIN=noid`, `tape`, `neb`, `mca`, `prl` or `qtc`. Leave the Pool URL empty for the default pool of the coin.

More: [HiveOS](docs/hiveos.md). One flight-sheet JSON per coin is in the [hiveos](hiveos/README.md) folder.

## More pages

- [HiveOS](docs/hiveos.md): every flight-sheet field, per coin
- [Linux and Windows](docs/linux-windows.md): start files, fields, command line
- [Pools](docs/pools.md): pool names and addresses of all six coins
- [NOID and TAPE](docs/noid-tape.md)
- [NEB](docs/neb.md), including the OC profiles
- [MCA](docs/mca.md)
- [PRL](docs/prl.md)
- [QTC](docs/qtc.md)
- [Tuning](docs/tuning.md): modes, autotune, power and clocks, hardware, dashboard
- [Changelog](CHANGELOG.md)

## Developer fee

This miner mines a disclosed developer fee for every coin, **2 %** for NOID, TAPE, MCA and QTC and **1 %** for NEB and PRL, into a wallet of the coin being mined: a NOID wallet when you mine NOID, a TAPE wallet when you mine TAPE, and so on. On Stratum pools the fee runs as a second session to the same pool under your worker name, interleaved continuously rather than taken as one long block. The fee has no log lines of its own. Its shares are not counted in the miner's share totals, so the hashrate shown is the card's full rate. The fee wallets are never displayed; this README is the disclosure.

## License

GB Miner is proprietary software, distributed as a binary release; see `LICENSE` in this repository, or run `gb-miner licenses` (Windows `gb-miner.exe licenses`, HiveOS `gb-miner-hiveOS licenses`). That license prohibits reverse engineering, decompilation, disassembly and analysis by any automated system (including large language models), except where such a prohibition is void under applicable mandatory law. Third-party components and their licenses are listed at the end of the same text.
