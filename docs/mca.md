# MCA (Mercatura)

Back to the [start page](../README.md).

- Start `start-mca.sh` / `start-mca.bat`, payout address `mca1...`.
- Default pool: the MCA GB Pool, `stratum+tcp://stratum.mca.pool.army:3333` (`gbpool`; `gbpool-farm` on 3335, `gbpool-solo` on 3336). Any other MCA pool works with its address over plain Stratum (`stratum+tcp://`, no TLS), for example `stratum+tcp://mca.ariabrain.com:3374` (AriaPool). See [Pools](pools.md).
- HiveOS: `COIN=mca` in "Extra config arguments", or just your `mca1...` address (see [HiveOS](hiveos.md)). Wallet, worker, `--devices`, power limit, clock locks and offsets work as for the other coins.
- Mining modes and autotune are for NOID and TAPE only; the `p` pause key is not available.
- The dashboard shows MCA in hashes per second (`kH/s`, efficiency in `H/W`).
- At the start the miner tunes each card for MCA (about 25 s per card) before the hashrate shows.

## Cards and driver

- Cards: GTX 16 and RTX 20/30/40/50 and other GPUs with compute capability 7.5, 8.x, 9.x (H100) or 12.x (not Volta, Pascal, Maxwell or data-center Blackwell such as the B200). A100, H100 and CMP 170HX have a kernel of their own, which the miner picks by itself.
- Driver: 525 or newer (Windows 527), RTX 50 cards 570 or newer (Windows 572); with an RTX 50 card and a driver before 580 the engine takes a second kernel, built for those drivers, by itself.
- The engine keeps one connection to the pool for all cards. It takes the free memory of each GPU for its hash contexts except about 5 % (at least 512 MiB), so nothing else should run on a card while it mines MCA.
- Once a minute the engine tells the pool the hashrate of your work over the last 10 minutes, so a pool that shows a "reported" hashrate, like the MCA GB Pool, shows it soon after the start.

| Coin | GPUs | Linux and HiveOS | Windows |
|---|---|---|---|
| MCA | GTX 16, RTX 20/30/40, A100, A30, CMP 170HX, H100 and other cards with compute capability 7.5, 8.x or 9.x | 525 or newer (measured with 580 to 610) | 527 or newer (tested with 621.24) |
| MCA | RTX 50 and other cards with compute capability 12.x (with a driver before 580 the engine takes a second kernel built for those drivers) | 570 or newer (measured with 570 to 595) | 572 or newer |
