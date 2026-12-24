# Pools

Back to the [start page](../README.md).

`--pool` (`POOL` in the start files, the Pool URL field on HiveOS) takes a pool name of the coin you mine or a pool address. It detects Stratum or HTTP from the address. A pool name of another coin stops the start with a message listing the pools of the coin. The default is the GB Pool of the coin; PRL and QTC have no GB Pool, their default pools are HeroMiners and Suprnova.

## GB Pools

Each coin but PRL and QTC has a GB Pool, and it is the default pool. All its ports adjust the difficulty to your hashrate on their own:

- `gbpool` (default): recommended for everyone; for NOID and TAPE, CPU and GPU.
- `gbpool-ssl` (NOID and TAPE): the same, encrypted (TLS).
- `gbpool-farm`: farms, rentals (for NOID and TAPE: NiceHash) and proxies; high start difficulty.
- `gbpool-solo`: solo, a block you find is yours alone.

With this miner the GB Pools charge no pool fee (0 %), on every port and for every coin.

A second pool can be given with `--backup-pool` (HiveOS: `BACKUP_URL`). The miner switches over on its own if the main pool stops answering, and switches back when it returns.

## Pool names of each coin

## NOID pools

| Pool name      | Address                                     | Pool                       |
|----------------|---------------------------------------------|----------------------------|
| gbpool         | stratum+tcp://stratum.noid.pool.army:3333   | GB Pool (default)          |
| gbpool-ssl     | stratum+tls://stratum.noid.pool.army:3334   | GB Pool, TLS               |
| gbpool-farm    | stratum+tcp://stratum.noid.pool.army:3335   | GB Pool, farms and rentals |
| gbpool-solo    | stratum+tcp://stratum.noid.pool.army:3336   | GB Pool, solo              |
| innovlab       | stratum+tls://eu.innovlab.cc:19601          | InnovLab, TLS              |
| luckypool      | stratum+tcp://eu.lproute.com:3338           | LuckyPool, Europe          |
| luckypool-us   | stratum+tcp://us-east.lproute.com:3338      | LuckyPool, US East         |
| luckypool-asia | stratum+tcp://sg.lproute.com:3338           | LuckyPool, Singapore       |
| suprnova       | stratum+tcp://noid.suprnova.cc:3337         | Suprnova                   |
| rplant         | stratum+tls://stratum-eu.rplant.xyz:17185   | rPlant, Europe, TLS        |
| rplant-na      | stratum+tls://stratum-na.rplant.xyz:17185   | rPlant, North America, TLS |
| rplant-asia    | stratum+tls://stratum-asia.rplant.xyz:17185 | rPlant, Asia, TLS          |

The web page of the NOID GB Pool is https://noid.pool.army. Other regions as a plain address:
LuckyPool for example `stratum+tcp://us-west.lproute.com:3338`. Suprnova SOLO:
`stratum+tcp://noid.suprnova.cc:3345`.

## TAPE pools

| Pool name      | Address                                     | Pool                       |
|----------------|---------------------------------------------|----------------------------|
| gbpool         | stratum+tcp://stratum.tape.pool.army:3333   | GB Pool (default)          |
| gbpool-ssl     | stratum+tls://stratum.tape.pool.army:3334   | GB Pool, TLS               |
| gbpool-farm    | stratum+tcp://stratum.tape.pool.army:3335   | GB Pool, farms and rentals |
| gbpool-solo    | stratum+tcp://stratum.tape.pool.army:3336   | GB Pool, solo              |
| suprnova       | stratum+tcp://tape.suprnova.cc:3351         | Suprnova                   |
| suprnova-ssl   | stratum+tls://tape.suprnova.cc:3357         | Suprnova, TLS              |
| suprnova-solo  | stratum+tcp://tape.suprnova.cc:3358         | Suprnova SOLO              |
| rplant         | stratum+tls://stratum-eu.rplant.xyz:17066   | rPlant, Europe, TLS        |
| rplant-na      | stratum+tls://stratum-na.rplant.xyz:17066   | rPlant, North America, TLS |
| rplant-asia    | stratum+tls://stratum-asia.rplant.xyz:17066 | rPlant, Asia, TLS          |

The web page of the TAPE GB Pool is https://tape.pool.army.

## NEB pools

| Pool name      | Address                                     | Pool                       |
|----------------|---------------------------------------------|----------------------------|
| gbpool         | stratum+tcp://stratum.neb.pool.army:3333    | GB Pool (default)          |
| gbpool-farm    | stratum+tcp://stratum.neb.pool.army:3335    | GB Pool, farms and rentals |
| gbpool-solo    | stratum+tcp://stratum.neb.pool.army:3336    | GB Pool, solo              |

Any other NEB pool works with its address, e.g.:

- `stratum+tcp://neb.2miners.com:9494` (2Miners)
- `stratum+tcp://neb.suprnova.cc:7804` (Suprnova)
- `stratum+tcp://eu.himpool.com:1525` (HimPool; rigs: port `1526`, India `in.himpool.com`,
  Canada `ca.himpool.com`)

## MCA pools

| Pool name      | Address                                     | Pool                       |
|----------------|---------------------------------------------|----------------------------|
| gbpool         | stratum+tcp://stratum.mca.pool.army:3333    | GB Pool (default)          |
| gbpool-farm    | stratum+tcp://stratum.mca.pool.army:3335    | GB Pool, farms and rentals |
| gbpool-solo    | stratum+tcp://stratum.mca.pool.army:3336    | GB Pool, solo              |

Any other MCA pool works with its address, e.g.
`stratum+tcp://mca.ariabrain.com:3374` (AriaPool). MCA pools are reached over plain Stratum
(`stratum+tcp://`), not TLS.

## PRL pools

| Pool name      | Address                                     | Pool                              |
|----------------|---------------------------------------------|-----------------------------------|
| herominers     | stratum+tcp://de.pearl.herominers.com:1200  | HeroMiners, Europe (default)      |
| herominers-us  | stratum+tcp://us.pearl.herominers.com:1200  | HeroMiners, North America         |
| herominers-br  | stratum+tcp://br.pearl.herominers.com:1200  | HeroMiners, South America         |
| suprnova       | stratum+tcp://prl.suprnova.cc:3373          | Suprnova                          |
| suprnova-us    | stratum+tcp://stratum-us.suprnova.cc:3373   | Suprnova, North America           |
| kryptex        | stratum+ssl://prl.kryptex.network:8048      | Kryptex                           |
| luckypool      | stratum+tcp://pearl-eu1.luckypool.io:3360   | LuckyPool, Europe                 |

There is no GB Pool for PRL; the default pool is HeroMiners in Europe. Another Pearl pool
can be set with its address, over plain Stratum (`stratum+tcp://`) or TLS (`stratum+tls://`, with a
valid certificate at the pool); the pools in the table are the tested ones. LuckyPool's TLS port
works too (`stratum+tls://pearl-eu1.luckypool.io:3361`).

Suprnova pays when the pool finds a block; while the pool is small for Pearl that can take weeks. It
also offers merged mining of Nockchain; GB Miner mines only Pearl there.

## QTC pools

| Pool name      | Address                                         | Pool                       |
|----------------|-------------------------------------------------|----------------------------|
| suprnova       | stratum+tcp://quantus.suprnova.cc:7071          | Suprnova (default)         |
| luckypool      | stratum+tcp://eu.lproute.com:5660               | LuckyPool, Europe          |
| aethelblock    | stratum+tcp://quantus-pool.aethelblock.com:3068 | Aethelblock                |
| kryptex        | stratum+tcp://qtc.kryptex.network:7049          | Kryptex, fixed difficulty  |

There is no GB Pool for QTC; the default pool is Suprnova. Kryptex hands out a high fixed
difficulty, which suits rigs with several cards. Another QTC pool with the same protocol (JSON
`login`, `job`, `submit`) can be set with its address; the pools in the table are the tested ones.
QTC pools are reached over plain Stratum (`stratum+tcp://`), not TLS, and not over QUIC.
