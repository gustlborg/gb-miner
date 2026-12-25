# Tuning, hardware and dashboard

Back to the [start page](../README.md).

Mining modes, autotune and the power and clock settings below are for NOID and TAPE. NEB, MCA, PRL and QTC take the power limit, clock locks and offsets as well; modes and autotune do not apply to them.

## Contents

- [Mining modes](#mining-modes)
- [Autotune](#autotune)
- [Power limit](#power-limit)
- [Core clock lock](#core-clock-lock)
- [Same hashrate, less power](#same-hashrate-less-power)
- [Multi-GPU](#multi-gpu)
- [Hardware](#hardware)
- [Dashboard](#dashboard)

## Mining modes

`--mode performance|balanced|efficiency` (in the start scripts: `MODE="balanced"`) sets how the
miner trades hashrate against power. Without the option the miner runs **balanced**:

- **performance** — the highest hashrate.
- **balanced** (default) — a little less hashrate for fewer watts per hash.
- **efficiency** — the fewest watts per hash, at a lower hashrate.

At start the miner prints the active mode, and each card's line ends with
`kernel ready, balanced mode` (or `performance mode`, `efficiency mode`).

Balanced and efficiency save power whenever the card is not held back by its power limit: with a
locked core clock (`--lock-core-clock` or an OC profile), with or without a core-clock offset, or
when it already reaches its top clock below the limit, like the RTX 5070 Ti at stock settings. A
card that runs into its power limit, like the RTX 3060 and RTX 4060 Ti at stock settings, turns
the saved power into clock instead, so there balanced saves no power and is 0.2–0.9 % slower than
performance (`--mode performance` gives that back), and efficiency gives up 3–4 %.

With a locked core clock, balanced gives up about 1–2 % hashrate for 2–6 % less power (on an
RTX 3060 about 4 % hashrate for about 11 % less power), and efficiency 5.5–6.5 % hashrate for
14–16 % less power.

At a lowered power limit (no clock lock, no offset, standard memory clock) all three modes draw the
same power, because the card sits at the limit. There balanced is as fast as performance
(RTX 4060 Ti +0.4 %, RTX 5070 Ti +0.5 %, RTX 3060 −0.1 %) and efficiency only costs hashrate
(−1 to −2.5 %), so efficiency is not the mode for a card held at its power limit. A locked core
clock plus a core-clock offset (see "Same hashrate, less power") gives the biggest saving, in any
mode.

Modes exist for RTX 30, RTX 40 and RTX 50 cards. Other GPUs (H100, the GA100 cards A100, A30 and
CMP 170HX, and cards on the JIT fallback) run their one kernel, and the card's line says so
(`kernel ready, single kernel (no modes for this GPU)`).

## Autotune

When a card has no saved result yet, the miner offers to measure the lowest memory clock that still
delivers the full hashrate and to lock it while mining. The proof of work of NOID and TAPE needs no
memory bandwidth, so a low memory clock costs nothing and saves board power (RTX 5070 Ti: about
13 W at the same hashrate); a card that runs into its power limit turns the saving into hashrate
instead (RTX 3060: about 2 % more). The measurement takes about 2½ minutes per card, once; the
result is saved next to the binary as `gb-miner-memclock-<GPU-UUID>.json` (plain JSON — delete it
to measure again).

- Answer `yes` (or `y`, or just press Enter), then confirm once more: until autotune finishes, no
  other program should use the GPU — games, videos or other miners would falsify the result.
- Answer `no` (or `n`), or give no answer for 30 seconds, and the miner uses the standard memory
  clock for the card's generation; the next start asks again.
- Once a result is saved the miner just uses it and asks nothing.
- Without a terminal (service, script) it does not ask and uses the standard value.
- `--autotune on` measures without asking (for scripts and rigs), `--autotune off` leaves the
  memory clock alone.

The lock is removed again when the miner exits. Power limit and core clock are never changed
automatically; `--powerlimit` (see the next section) and `--lock-core-clock` are manual only.

Changing clocks — applying a saved result included — needs elevated privileges: root on Linux,
Administrator rights on Windows (PowerShell or Command Prompt opened as Administrator). HiveOS runs
the miner as root. Without them the miner says what is missing and asks whether to mine anyway at
the card's normal clocks: `yes`, Enter or no answer within 30 seconds mines on, `no` stops the miner
so you can start it again with rights (without a terminal it just says so and mines). On Linux you
can also allow passwordless `sudo` for `nvidia-smi`:

```
echo 'yourusername ALL=(ALL) NOPASSWD: /usr/bin/nvidia-smi' \
  | sudo tee /etc/sudoers.d/nvidia-smi-gb-miner
sudo chmod 0440 /etc/sudoers.d/nvidia-smi-gb-miner
```

### On HiveOS

The rig's HiveOS OC profile stays in charge of the clocks by default: autotune is off on HiveOS unless you add `AUTOTUNE=on`, and the miner never touches a core-clock lock it did not set itself.

For NOID and TAPE a lower memory clock in the OC profile saves board power, because their proof of work needs almost no memory bandwidth, but not without limit. Measured on an RTX 5070 Ti, 810 MHz kept the full hashrate at about 4 % (about 13 W) less board power, and an RTX 3060 running into its power limit turned the saving into about 2 % more hashrate; the lowest setting, 405 MHz, made the core clock collapse and cut hashrate by about 70-77 %. 810 MHz is also what autotune picked on both cards. Without an OC profile, `AUTOTUNE=on` finds that point per card by itself.

## Power limit

`--powerlimit 270` sets the board power limit of every selected GPU to 270 W before mining starts,
and puts the previous limit back when the miner exits normally (Ctrl+C included). `270w` is
accepted as well, and `--power-limit` still works as an alias. On a multi-GPU rig one value
applies to all selected cards; to give each card its own limit, list one value per `--devices`
entry, in the same order:

```
./gb-miner cuda-mine --pool gbpool --coinbase <your-address> --worker <name> \
  --devices 0,1 --powerlimit 270,150
```

(On Windows, in PowerShell, use `./gb-miner.exe` and a backtick instead of the backslash.)

Before changing anything the miner reads the card's own allowed range (for example 100–170 W on an
RTX 3060, 250–350 W on an RTX 5070 Ti) and refuses to start if the requested value lies outside
it, so a typo can never leave a card at some limit other than the one you asked for. Autotune's
memory-clock calibration runs after the limit is applied, so it measures the card the way it will
actually mine. The setting needs the same privileges as autotune (see above); without them the
miner says so and mines on at the current limit.

What to expect with NOID and TAPE: the hashrate follows the GPU core clock, and below the card's
natural power draw the clock gives way slowly. Roughly: every 10 % less board power costs about
2–3 % of hashrate, and a limit above what the card draws anyway changes nothing. `--powerlimit` is
therefore an efficiency setting — fewer watts per share, cooler and quieter cards — not a way to
push the hashrate up.

Every model has its own limit range, and it differs again between reference boards and partner
cards (OC editions usually allow more). The miner prints the range of each card at startup;
`nvidia-smi -q -d POWER` shows it too (`Min Power Limit` / `Max Power Limit`). As orientation,
NVIDIA's reference board power per supported model, and a starting point for efficient mining at
about 80 % of it:

| Model                      | Board power (reference) | Efficient starting point |
|----------------------------|-------------------------|--------------------------|
| RTX 3060 (8/12 GB)         | 170 W                   | 135 W                    |
| RTX 3060 Ti                | 200 W                   | 160 W                    |
| RTX 3070                   | 220 W                   | 175 W                    |
| RTX 3070 Ti                | 290 W                   | 230 W                    |
| RTX 3080 (10 GB / 12 GB)   | 320 W / 350 W           | 255 W / 280 W            |
| RTX 3080 Ti                | 350 W                   | 280 W                    |
| RTX 3090                   | 350 W                   | 280 W                    |
| RTX 3090 Ti                | 450 W                   | 360 W                    |
| RTX 4060                   | 115 W                   | 90 W                     |
| RTX 4060 Ti (8 GB / 16 GB) | 160 W / 165 W           | 130 W                    |
| RTX 4070                   | 200 W                   | 160 W                    |
| RTX 4070 Super             | 220 W                   | 175 W                    |
| RTX 4070 Ti                | 285 W                   | 230 W                    |
| RTX 4070 Ti Super          | 285 W                   | 230 W                    |
| RTX 4080                   | 320 W                   | 255 W                    |
| RTX 4080 Super             | 320 W                   | 255 W                    |
| RTX 4090                   | 450 W                   | 360 W                    |
| RTX 5060                   | 145 W                   | 115 W                    |
| RTX 5060 Ti                | 180 W                   | 145 W                    |
| RTX 5070                   | 250 W                   | 200 W                    |
| RTX 5070 Ti                | 300 W                   | 250 W                    |
| RTX 5080                   | 360 W                   | 290 W                    |
| RTX 5090                   | 575 W                   | 460 W                    |

The starting point is only that: if it lies below the card's own minimum (RTX 50-series boards
often allow no less than about 80–85 % of their board power — an RTX 5070 Ti with a 320 W default,
for example, reports 250–350 W), the miner tells you the real range and you pick the lowest
allowed value instead. Partner cards with a raised default limit draw correspondingly more at
their default.

## Core clock lock

`--lock-core-clock <MHz>` pins the core clock for the whole run — a manual efficiency/stability
setting, never applied automatically. The lock lives in the driver and outlives the process, so
the miner keeps track of the locks it sets itself: it releases its own lock at a clean exit, and
if an earlier run of this miner ended without that (a hard kill or a closed terminal or window), the next
start of the same installation **without** the flag releases that leftover lock so the card boosts
freely again. A reboot clears any lock anyway.

A core-clock lock set by anything else — an OC profile, MSI Afterburner on Windows or a manual `nvidia-smi -lgc` — is left
untouched. To clear such a lock by hand (or one left by an older build), either reboot or run:

```
sudo nvidia-smi -rgc -i <index>
```

(On Windows run `nvidia-smi -rgc -i <index>` in an Administrator PowerShell or cmd.)

`-rgc` releases the core-clock lock; the card then returns to its normal boost behaviour. This
needs the same privileges as autotune (see above).

## Same hashrate, less power

This section is about NOID and TAPE. The hashrate follows the core clock alone. At its default
settings a card reaches that clock with more voltage than it needs, and lowering the voltage at
the same clock saves a lot of power at no cost in hashrate.

The usual way is a core-clock lock plus a positive core-clock offset: the card then reaches the
locked clock further down its voltage curve. There is no voltage option: NVIDIA's documented
driver interface has none, and a lock plus an offset is how you undervolt an NVIDIA card.

Measured with this miner at memory clock 810 MHz: with the clock locked, the +200 MHz offset alone
saved about 25 % power on an RTX 3060 at 1750 MHz and about 12 % on an RTX 5070 Ti at 2600 MHz, at
the same hashrate. Against stock settings (higher clocks, standard memory clock) that is about
45 % less power for about 3 % less hashrate on the RTX 3060 and about 40 % less power for about
9 % less hashrate on the RTX 5070 Ti.

Both are miner options: `--lock-core-clock 1750 --core-clock-offset 200`, or in the start script (Windows start file: `set "LOCK_CORE_CLOCK=1750"` and so on):

```
LOCK_CORE_CLOCK="1750"
LOCK_MEM_CLOCK="810"
CORE_OFFSET="200"
```

A comma list sets one value per GPU, for the locks too (`LOCK_CORE_CLOCK="2450,1750"` and
`CORE_OFFSET="250,200"` with `--devices 0,1`; a lock of 0 leaves that card unlocked). Setting an
offset needs root: start with `sudo sh start-noid.sh` (or `start-tape.sh`) (HiveOS runs the miner
as root; there the OC profile is the usual place for the offset). On Windows start the start file with a right-click, Run as administrator. The miner checks the value
against the card's allowed range, puts the previous offset back when it exits, and, like the lock,
puts back an offset of its own that a killed run left behind at the next start without the
option. An offset set by anything else is left alone.

Every card tolerates a different offset. Start at about +100 MHz and raise it step by step while
watching the miner: a line "a share the GPU found failed the CPU check", rejected shares or a
crashed engine mean the offset is too high — go back a step. Such a share is never submitted, so a
too-high offset costs shares, not correctness. When it happens on a card whose offset the miner
set, the miner lowers that offset by 25 MHz for the rest of the run (at most once a minute, at most
100 MHz in all) and says so in the log.

The miner prints a short reminder of all this at startup unless you pass `--lock-core-clock`.

## Multi-GPU

By default the miner uses **every supported GPU**: a multi-GPU rig mines all of its cards straight
from the quick-start command, no extra flag needed (an unsupported card is skipped with a note).
Each card searches its own nonce range; for NOID and TAPE all of them share one pool connection, so
the pool is not hit with one query per card.

Pass `--devices 0,1,2` only to restrict mining to specific cards (a listed card that is missing or
unsupported stops the start with a message naming it) — and note that on a multi-GPU rig
clock/power tuning stays off unless you name the cards this way, so autotune never touches a card
you did not select. (If the environment already limits visibility through `CUDA_VISIBLE_DEVICES`,
that restriction is respected.)

If the engine of one card ends with a GPU error while mining, the miner reports it, keeps mining on
the other cards and starts that card's engine again after 30, 60 and 120 seconds. A card that still
fails after the third restart is taken out of the run and named in the log; the miner ends only
when no card is left. This is how NOID and TAPE behave at Stratum pools. NEB, MCA, PRL and QTC run
one engine for all cards: after a card error the miner starts it again by itself, and a card that
keeps failing is taken out while the others mine on.

A card the NVIDIA driver has taken off (`nvidia-smi` shows `GPU requires reset` for it, mostly
after GPU errors) cannot mine until the rig is restarted. For NEB, MCA, PRL and QTC the miner
leaves such a card out before it starts the engine, at the start and at every restart of the
engine, names the card and the state in the log and mines on with the other cards.

## Hardware

Supported cards (NOID and TAPE; NEB, MCA, PRL and QTC: see their pages):

- **Native kernels:** GTX 900/10/16 and RTX 20/30/40/50-series (with the Tesla M40/M60, Tesla P100/P40/P4 and P102/P104/P106-100), Volta, Hopper (H100; validated on the H100 NVL) and GA100 (validated on the CMP 170HX and the A100 SXM4).
- **Same chips:** Workstation and data-center cards with the same chips (for example the RTX A-series, A10/A40, L4/L40 and RTX PRO Blackwell) get the same native kernels. Their speed is not measured.
- **Fallback kernel:** Any other NVIDIA GPU with compute capability 8.0 or newer runs a JIT-compiled fallback kernel. It needs a driver with CUDA 13.3 support or newer.
- **Not supported:** The first Maxwell generation (GTX 750, GTX 750 Ti) and older cards. In a mixed rig the miner skips such a card with a note and mines on the others.
- **NVIDIA driver:** see [Linux and Windows](linux-windows.md#nvidia-driver) and the coin pages. One driver serves all cards of a rig; if it is too old for some of them, the miner mines the others and names the cards it skipped.

One binary covers all of these generations, so a mixed rig needs no separate download.

## Dashboard

In a terminal window the miner shows a live dashboard:

- **Title:** "GB Miner · NOID" (green), "GB Miner · TAPE" (orange), "GB Miner · NEB" (violet), "GB Miner · MCA" (gold), "GB Miner · PRL" (pearl white) or "GB Miner · QTC" (lime).
- **Top:** pool, wallet, worker, pool latency and block height (NEB: the connection).
- **Middle:** hashrate with rolling averages, shares, power and efficiency.
- **Per GPU:** one row with hashrate, shares, temperatures, fan, power and clocks.
- **Bottom:** the scrolling log.

Keys: `q` quits cleanly, `p` pauses and resumes (not for NEB, MCA, PRL and QTC), `r` resets the averages, and `PgUp`/`PgDn` page through the log. Redirected output (HiveOS, a log file, a pipe) stays a plain log; `PARANO1D_PLAIN_OUTPUT=1` forces it. A copy of the log: `--log-file`. On a terminal without UTF-8, `PARANO1D_ASCII=1` draws the dashboard in plain ASCII.
