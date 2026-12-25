# HiveOS flight sheets

One flight-sheet file per coin. Copy the content of the file of your coin into HiveOS under Flight Sheets, Import from Clipboard, then select your own wallet for the coin (the files carry no wallet).

| Coin | File | Default pool in the file | Extra config arguments |
|---|---|---|---|
| NOID | [noid.json](noid.json) | `stratum+tcp://stratum.noid.pool.army:3333` | `COIN=noid` |
| TAPE | [tape.json](tape.json) | `stratum+tcp://stratum.tape.pool.army:3333` | `COIN=tape` |
| NEB | [neb.json](neb.json) | `stratum+tcp://stratum.neb.pool.army:3333` | `COIN=neb` |
| MCA | [mca.json](mca.json) | `stratum+tcp://stratum.mca.pool.army:3333` | `COIN=mca` |
| PRL | [prl.json](prl.json) | `stratum+tcp://de.pearl.herominers.com:1200` | `COIN=prl` |
| QTC | [qtc.json](qtc.json) | `stratum+tcp://quantus.suprnova.cc:7071` | `COIN=qtc` |

Before you start:

1. In HiveOS open Wallets, add a wallet, type the coin (NEB, NOID, TAPE, MCA, PRL or QTC) and paste your address.
2. Import the file of your coin, or create the flight sheet by hand: every field is described on the [HiveOS page](../docs/hiveos.md).
3. Apply the changes and run the flight sheet on your rig. Your rig's name becomes the worker name.

The installation URL in the files must be exactly the release URL, because HiveOS takes the miner name from the file name:

```
https://github.com/gustlborg/gb-miner/releases/download/v1.4.1/gb-miner-1.4.1.tar.gz
```

Back to the [start page](../README.md).
