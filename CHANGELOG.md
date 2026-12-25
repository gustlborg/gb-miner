# Changelog

Back to the [start page](README.md).

## 1.4.1 (current release)

- **QTC engine 0.3.3: fixed a crash at start on RTX 50 cards with NVIDIA driver 615 or newer.** With 1.4.0 the QTC engine ended at once on such a rig, before mining; drivers up to 610 were not affected. RTX 30 cards mine about 0.6 % faster. See [QTC](docs/qtc.md).
- **A failing card no longer stops the rig (NOID and TAPE).** When the engine of one card ends with a GPU error, GB Miner reports it, keeps mining on the other cards and starts that card's engine again after 30, 60 and 120 seconds. A card that still fails after the third restart is taken out of the run and named in the log; the miner only ends when no card is left. Before, one failing card ended the whole miner. This applies to Stratum pools, which is every pool GB Miner has a name for.
- **PRL engine 0.2.5: a card that cannot be opened no longer stops the rig.** The engine names the card, GB Miner takes it out after two starts and mines on with the others. If the driver refuses one of the kernel schedules on a card, the card mines with one of the others and the terminal says so. Hashrate, supported cards and pools are those of 0.2.4.
- **A card the driver has taken off no longer hides the cards behind it (NEB, MCA, PRL and QTC).** When `nvidia-smi` shows `GPU requires reset` for a card, GB Miner leaves it out before it starts the engine, names it in the log and mines on with all other cards. Before, the engines saw only the cards listed before that card.
- **Crashed engine:** the log says how it ended, for example `stopped by signal 11 (SIGSEGV, invalid memory access)`.
- **Start errors of a card** are forgotten after 30 minutes, like the other card errors; two within 30 minutes still take the card out.
- **Small corrections:** the web addresses of the pools removed in 1.4.0 are no longer recognised; the notice inside the program names the command that prints the license terms (`gb-miner licenses`); the HiveOS flight sheet text keeps to 100 characters a line.

## 1.4.0


- **New: QTC (Quantus).** GB Miner now mines Quantus on NVIDIA cards from the GTX 16 and RTX 20 series up to the RTX 50 series and on A100 and H100 (compute capability 7.5, 8.x, 9.x or 12.x), on Linux, Windows and HiveOS: start `start-qtc.sh` / `start-qtc.bat`, payout address `qz...`. Every one of these cards runs a kernel made for its architecture; a portable kernel takes over if a driver refuses it. The engine checks every result on the CPU before it sends a share, keeps one pool connection for all cards and needs almost no GPU memory. QTC has no GB Pool: the default pool is Suprnova (`suprnova`); `luckypool`, `aethelblock` and `kryptex` are pool names as well, and another QTC pool with the same protocol can be set with its address over plain Stratum (`stratum+tcp://`). See [QTC](docs/qtc.md).
- **New: PRL (Pearl).** GB Miner now mines Pearl on NVIDIA cards with tensor cores, RTX 20, 30, 40 and 50, A100 and H100, on Linux, Windows and HiveOS; start script `start-prl`, default pool HeroMiners, Europe (`herominers`; PRL has no GB Pool), developer fee 1 %. See [PRL](docs/prl.md).
- **NEB engine r62zh:** new kernels for every card family. In our measurements on the same card, with block models of the NEB chain of 21 December, NEB mines more than with 1.3.2: RTX 20 about 16 %, RTX 30 5 to 11 %, RTX 40 9 to 13 %, RTX 50 2 to 10 %, A100 and CMP 170HX 13 to 19 %. On cards with 16 GB or more the engine now takes all free graphics memory for its tables except 256 MiB. See [NEB](docs/neb.md).
- **NEB at pools that pay out in another coin:** GB Miner now reaches NEB pools over TLS as well (`stratum+ssl://` or `stratum+tls://`) and takes a login of the form `TICKER:address`, as such pools use it, for example `PEARL:prl1…` at Rellik. See [NEB](docs/neb.md).
- **MCA engine 0.4.6:** in our measurements against 1.3.2 an RTX 2060 SUPER mines twice as much and an RTX 2080 Ti about 80 % more; A100, H100 and CMP 170HX have a kernel of their own (A100 80GB about 25 %, H100 NVL about 26 % and CMP 170HX about 33 % more). RTX 30, 40 and 50 cards mine as before. See [MCA](docs/mca.md).
- **NOID and TAPE engine 3.0.9:** faster on RTX 30, 40 and 50. In our measurements against 1.3.2 on the same card, mining NOID, an RTX 3060 mines 1.3 % more and an RTX 5070 Ti 1.8 % more in the default mode, an RTX 4060 Ti 0.5 % more at 3 % less power; in the performance mode 1.6 to 2.3 % more. TAPE uses the same kernels. Other cards mine as with 1.3.2.
- **Pool names removed:** `alphapool` and `parano1d` (NOID), `pqpool` and `pqpool-ssl` (TAPE). These pools no longer answer. Any other pool can still be set with its address.

## 1.3.2

- **NEB engine r49b:** kernels for heavy Kepler blocks (on such blocks, like block 30632, about seven times as fast as 1.3.1), and the sky search takes part in every current kind of work of the NEB project, chosen with `SKY_VERSIONS` (optional, off by default). See [NEB](docs/neb.md).
- **NEB developer fee 1 %** (before: 2 %); NOID, TAPE and MCA stay at 2 %.
- **HiveOS flight sheet:** `gb-miner-1.3.2-hiveos-flight-sheet.txt` on the release page (and `FLIGHT-SHEET.txt` in the HiveOS package): every field of the flight sheet for all four coins, the GB Pool ports, other pools and a JSON to import.
- **NEB pool example:** HimPool next to Suprnova and 2Miners.

## 1.3.1

- **NEB engine r47f:** faster with the combined jobs of NEB 1.1.0 (from block 30420). In our measurements with block models of the NEB chain about 28 % more than with 1.3.0 on an RTX 5090, 9 % on an RTX 3060 and 5 % on an RTX 5070 Ti. See [NEB](docs/neb.md).
- **MCA engine 0.4.3:** pools see the miner's own hashrate; the MCA GB Pool shows it as "reported" soon after the start. See [MCA](docs/mca.md).
- **Start files:** every clock and power line now says how to give each GPU its own value, in the order of `DEVICES` (for example `LOCK_CORE_CLOCK="2600,2450,1750"`).

## 1.3.0

- **New: MCA (Mercatura).** GB Miner now mines MercaHash V2 on NVIDIA cards from the GTX 16 and RTX 20 series up to the RTX 50 series, on Linux, Windows and HiveOS; start script `start-mca`, default pool the MCA GB Pool (`stratum.mca.pool.army`). See [MCA](docs/mca.md).
- **Ready for the NEB network upgrade at block 30420** (NEB 1.1.0, around 9 December 2026, 15:00 UTC): from that block on, every NEB attempt computes both models, Kepler and TESS. The NEB engine r46 switches by itself; **GB Miner 1.2.0 and older find no NEB shares after the upgrade.** The NEB hashrate (MA/s) reads lower from then on and cannot be compared with the figures before; block reward and block time stay the same. NOID and TAPE mine as with 1.2.0.
- **`gb-miner licenses`** prints the license terms and the third-party notices (Windows `gb-miner.exe licenses`, HiveOS `gb-miner-hiveOS licenses`; `--output licenses.txt` writes them to a file). The packages are slimmer: no `LICENSE`, `RELEASE_NOTES.md` or `SHA256SUMS` inside; the notes and the archive checksums are on the release page.

## 1.2.0

- **NEB engine r45:** new kernels for RTX 30 and RTX 40 cards (in our measurements about 2.7 % more on an RTX 3060 and up to 1.4 % on Kepler blocks on an RTX 4060 Ti; RTX 3080 and 3090 unchanged). On cards with 32 GB or more, such as the H100 and the RTX 5090, Kepler blocks right after the start mine faster. NOID and TAPE mine as with 1.1.2.
- **Clock locks per GPU (optional):** `LOCK_CORE_CLOCK` and `LOCK_MEM_CLOCK` take one value for every card or one per `DEVICES` entry (`0` = no lock on that card). For NEB, the miner now lowers a core-clock offset it set on a card that computes wrong results. See [NEB OC profiles](docs/neb.md#neb-oc-profiles).
- **NEB sky search (optional, off by default):** the NEB engine can take part in the NEB project's search in star light curves, next to mining; it earns nothing. See [NEB](docs/neb.md).

## 1.1.0 to 1.1.2

- **New: NEB (Neural Engine Byte).** It runs on an engine of its own that GB Miner starts and watches; start script `start-neb`. NEB mines on the NEB GB Pool by default (`stratum.neb.pool.army`). See [NEB](docs/neb.md).
- **GTX 10-series cards are 16 to 21 % faster** for NOID and TAPE (measured on rented cards: GTX 1060 +20.7 %, GTX 1080 Ti and GTX 1070 +18.2 %, GTX 1050 +17.1 %, P104-100 +16.5 %). Every other card runs the same kernels as in 1.0.2.
- **General start file:** `start.sh` / `start.bat` mines every coin with all settings by hand, next to the one per coin. `gb-miner coins` lists the coins with their pools, cards and drivers.

## 1.0.2

- **New address for the NOID GB Pool:** web page https://noid.pool.army, Stratum `stratum+tcp://stratum.noid.pool.army:3333` (ports 3333–3336 as before). `gbpool` and the other GB Pool names use it now. Older versions still reach the pool through the old address for now, but that address will be retired, so please update. If you entered the pool address yourself (HiveOS Pool URL field, `POOL` in a start script, `--pool`), change the host to `stratum.noid.pool.army` and keep your port, or use `gbpool`. TAPE is not affected.

## 1.0.1

- **New: GTX 900 (Maxwell) and GTX 10-series (Pascal) cards are supported**, together with the Tesla M40/M60, Tesla P100/P40/P4 and the P102/P104/P106-100 mining cards.
- **GTX 16 / RTX 20-series (Turing) and Volta cards are faster: +0.6 to +4.6 %** (measured live on rented cards: RTX 2080 Ti +4.6 %, CMP 40HX +4.2 %, CMP 50HX +4.2 %, RTX 2060 +4.0 %, RTX 2060 SUPER +3.0 %, RTX 2080 SUPER +1.2 %, GTX 1660 Ti +0.9 %, Tesla V100 +0.6 %).
- **Older NVIDIA drivers on Linux and HiveOS:** GTX 900/10/16, RTX 20 and Volta cards run on driver 525 or newer. A rig whose driver is too old for some of its cards mines the others.
- **HiveOS on a rig with an integrated GPU:** the panel showed one card's hashrate on the integrated GPU (for example an Intel HD Graphics) and left the last card empty, because the HiveOS script reported shifted bus numbers. It now reports each card's own bus number; mining itself and the total hashrate were never affected.
- RTX 30/40/50, GA100 and Hopper cards run the same kernels as before.

The complete lists of the new and the faster GPUs and the NVIDIA driver per GPU family are in the [release notes](../../releases/tag/v1.4.1).

## 1.0.0

- **One miner for NOID and TAPE.** Each package has one start script per coin with the coin already set (`start-noid.sh` / `start-tape.sh`, on Windows `start-noid.bat` / `start-tape.bat`): fill in both once and switch by starting the other one. On the command line it is `--coin`, on HiveOS `COIN=` in "Extra config arguments"; otherwise the wallet address decides.
- **Pools by name:**
  - NOID: the GB Pool and the pool names from 3.0.6, without `ariabrain` (AriaPool paused NOID mining on 18 October 2026).
  - TAPE: the GB Pool (`stratum.tape.pool.army`), suprnova, rplant and pqpool.
- **No pool fee on the GB Pools with this miner (0 %),** on every port.
- **HiveOS:** The miner is called `gb-miner`. The Pool URL field also takes `host:port`, a pool name, and for NOID and TAPE a bare host name.
