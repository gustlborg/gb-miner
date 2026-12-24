# NOID and TAPE

Back to the [start page](../README.md).

NOID (Parano1d) and TAPE (Retro Boomer) share the same proof of work (Poseidon2b) and are mined by the same engine. They run on NVIDIA GTX 900/10/16 and RTX 20/30/40/50-series cards, Tesla M40, P100 and P40, Volta (V100, Titan V, Quadro GV100), Hopper (H100) and GA100 (CMP 170HX, A100, A30), on Linux, Windows and HiveOS, with one download per platform.

GB Miner is the successor of [GB Parano1d Miner](https://github.com/gustlborg/gb-parano1d-miner) 3.0.6. Since 1.0.1 it also runs GTX 900 and GTX 10 cards and is faster on GTX 16, RTX 20 and Volta cards; since 1.1.1 it is faster on GTX 10, and since 1.4.0 on RTX 30, 40 and 50. Every other card runs the kernels of 3.0.6 unchanged. All of this applies to NOID and TAPE alike.

## Start

| | NOID | TAPE |
|---|---|---|
| Start file | `start-noid.sh` / `start-noid.bat` | `start-tape.sh` / `start-tape.bat` |
| `COIN=` | `noid` | `tape` |
| Payout address | `o1...` | `tape1...` |
| Default pool | GB Pool, `stratum+tcp://stratum.noid.pool.army:3333` (`gbpool`) | GB Pool, `stratum+tcp://stratum.tape.pool.army:3333` (`gbpool`) |

Fill in the start file once and start it: see [Linux and Windows](linux-windows.md). On HiveOS set `COIN=noid` or `COIN=tape` in "Extra config arguments", or just use your address (see [HiveOS](hiveos.md)).

## Pools

The GB Pools of NOID and TAPE have four ports (`gbpool`, `gbpool-ssl`, `gbpool-farm`, `gbpool-solo`); the web pages are https://noid.pool.army and https://tape.pool.army. All pool names and addresses are on the [Pools](pools.md) page. Examples: `stratum+tcp://noid.suprnova.cc:3345` (NOID on Suprnova SOLO); `stratum+tcp://tape.suprnova.cc:3352` (Suprnova's TAPE port for multi-GPU rigs).

## Modes, clocks and power

Mining modes (`balanced`, `performance`, `efficiency`), memory-clock autotune, power limit and clock locks are for NOID and TAPE: see [Tuning](tuning.md). They apply to RTX 30, 40 and 50 cards; other GPUs run their one kernel.

## NVIDIA driver

| GPUs | Linux and HiveOS | Windows |
|---|---|---|
| Maxwell, Pascal and Volta (compute capability 5.2, 6.0, 6.1, 7.0): GTX 900, GTX 10, TITAN X / Xp / V, Tesla M4/M6/M40/M60, P-series and V100, Quadro M2000–M6000, P-series and GV100, P10x-100, CMP 100-210 | 525 up to the 580 series | 580 series |
| Turing (compute capability 7.5): GTX 16, RTX 20 (not the RTX 2050), TITAN RTX, Quadro RTX, T400–T1000, Tesla T4, CMP 30/40/50HX | 525 or newer | 580 or newer |
| Native kernel for compute capability 8.0, 8.6, 8.9, 9.0 and 12.0: RTX 30, 40 and 50 and the RTX 2050, RTX A-series, RTX Ada and RTX PRO Blackwell, A10, A40, L4, L40, A100, A30, CMP 70HX, 90HX and 170HX, H100, H200 | 580 or newer | 580 or newer |
| Other GPUs with compute capability 8.0 or newer, for example data-center Blackwell such as the B200 (fallback kernel) | a driver with CUDA 13.3 support or newer | the same |

NVIDIA's driver support for Maxwell, Pascal and Volta ends with the 580 series: newer drivers no longer run these cards. A driver from the 580 series runs every card of the first three rows, also in a rig that mixes old and new cards. If a rig's driver is too old for some of its cards, the miner mines the others and names the cards it skipped; with `--devices` (HiveOS: `DEVICES=`), a listed card the driver cannot run stops the start with a message naming it, and the HiveOS config leaves such cards out by itself.
