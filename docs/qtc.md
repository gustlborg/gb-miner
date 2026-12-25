# QTC (Quantus)

Back to the [start page](../README.md).

- Start `start-qtc.sh` / `start-qtc.bat`, payout address `qz...`.
- There is no GB Pool for QTC: the default pool is Suprnova, `stratum+tcp://quantus.suprnova.cc:7071` (`suprnova`); `luckypool`, `aethelblock` and `kryptex` are pool names as well (see [Pools](pools.md)). Another QTC pool with the same protocol can be set with its address over plain Stratum (`stratum+tcp://`, not TLS).
- HiveOS: `COIN=qtc` in "Extra config arguments", or just your `qz...` address; an empty Pool URL mines at Suprnova (see [HiveOS](hiveos.md)). Wallet, worker, `--devices`, power limit, clock locks and offsets and the backup pool work as for NOID and TAPE. Mining modes and autotune are for NOID and TAPE only; the `p` pause key is not available.
- The dashboard shows QTC in million hashes per second (efficiency in thousand hashes per second per watt); its title is `GB Miner · QTC` in lime.
- Kryptex hands out a high fixed difficulty, which suits rigs with several cards.

## Cards and driver

- Cards: GTX 16 and RTX 20/30/40/50 and other GPUs with compute capability 7.5, 8.x, 9.x (H100) or 12.x; not on Volta, Pascal, Maxwell or data-center Blackwell (B200). Every one of these cards runs a kernel made for its architecture; a portable kernel takes over if a driver refuses that kernel. A100 and H100 are included.
- Driver: 525 or newer, RTX 50 cards 570 or newer (Windows: 527 and 572).
- The engine checks every result on the CPU before it sends a share, keeps one connection to the pool for all cards and needs almost no GPU memory.

| Coin | GPUs | Linux and HiveOS | Windows |
|---|---|---|---|
| QTC | GTX 16, RTX 20/30/40, A100, A30, CMP 170HX, H100 and other cards with compute capability 7.5, 8.x or 9.x | 525 or newer (measured with 550 to 620) | 527 or newer (tested with 621.24) |
| QTC | RTX 50 and other cards with compute capability 12.x | 570 or newer (measured with 575 to 620) | 572 or newer (RTX 50 not tested on Windows) |
