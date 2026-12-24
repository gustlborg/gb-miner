# PRL (Pearl)

Back to the [start page](../README.md).

- Start `start-prl.sh` / `start-prl.bat`, payout address `prl1...`.
- There is no GB Pool for PRL: the default pool is HeroMiners in Europe, `stratum+tcp://de.pearl.herominers.com:1200` (`herominers`); `herominers-us`, `herominers-br`, `suprnova`, `suprnova-us`, `kryptex` and `luckypool` are pool names as well (see [Pools](pools.md)), and another Pearl pool can be set with its address, over plain Stratum (`stratum+tcp://`) or TLS (`stratum+tls://`, with a valid certificate at the pool).
- HiveOS: `COIN=prl` in "Extra config arguments", or just your `prl1...` address; an empty Pool URL mines at HeroMiners in Europe (see [HiveOS](hiveos.md)). Wallet, worker, `--devices`, power limit, clock locks and offsets and the backup pool work as for NOID and TAPE. Mining modes and autotune are for NOID and TAPE only; the `p` pause key is not available.
- The dashboard shows PRL in `TH/s` (efficiency in `GH/W`).

## Cards and driver

- Cards: RTX 20/30/40/50, the A100 and the H100 (compute capability 7.5, 8.x, 9.0 or 12.0). Pearl's proof of work is a matrix multiplication on the tensor cores; GTX 16 cards have none and mine PRL only at a small fraction of an RTX card, and Volta, Pascal and Maxwell do not run it.
- Driver: 525 or newer on Linux and HiveOS, 527 or newer on Windows; RTX 50 cards 580 or newer.

## How the engine works

- The engine checks every result on the CPU with Pearl's reference code before it sends a share and keeps one connection to the pool for all cards.
- On RTX 20, 30 and 40 cards, the A100 and the H100 it tries its kernel variants for about half a minute after the start and keeps the one with the highest rate; the rate shows once that is done. RTX 50 cards have one variant and start right away.

## Suprnova

Suprnova pays when the pool finds a block; while the pool is small for Pearl that can take weeks. It also offers merged mining of Nockchain; GB Miner mines only Pearl there.

| Coin | GPUs | Linux and HiveOS | Windows |
|---|---|---|---|
| PRL | RTX 20/30/40, A100, H100 and other cards with compute capability 7.5, 8.x or 9.0 | 525 or newer (measured with 580 to 610) | 527 or newer (tested with 621.24) |
| PRL | RTX 50 (compute capability 12.0) | 580 or newer (measured with 595) | 580 or newer |
