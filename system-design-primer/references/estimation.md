# Back-of-the-envelope estimation

From the primer's Appendix and the usage calculations in each solution. Ask the
interviewer or user whether they want the math before spending time on it.

## Conversion shortcuts

- 2.5 million seconds per month (about 30 days).
- 1 request/s = 2.5 M requests/month
- 40 requests/s = 100 M requests/month
- **400 requests/s = 1 B requests/month**

To get average QPS: `requests_per_month / 2.5M`. Peak is higher than average, so say so.

## Powers of two

```
Power           Exact Value         Approx Value        Bytes
---------------------------------------------------------------
7                             128
8                             256
10                           1024   1 thousand           1 KB
16                         65,536                       64 KB
20                      1,048,576   1 million            1 MB
30                  1,073,741,824   1 billion            1 GB
32                  4,294,967,296                        4 GB
40              1,099,511,627,776   1 trillion           1 TB
```

## Latency numbers every programmer should know

```
L1 cache reference                           0.5 ns
Branch mispredict                            5   ns
L2 cache reference                           7   ns                      14x L1 cache
Mutex lock/unlock                           25   ns
Main memory reference                      100   ns                      20x L2 cache, 200x L1 cache
Compress 1K bytes with Zippy            10,000   ns       10 us
Send 1 KB bytes over 1 Gbps network     10,000   ns       10 us
Read 4 KB randomly from SSD*           150,000   ns      150 us          ~1GB/sec SSD
Read 1 MB sequentially from memory     250,000   ns      250 us
Round trip within same datacenter      500,000   ns      500 us
Read 1 MB sequentially from SSD*     1,000,000   ns    1,000 us    1 ms  ~1GB/sec SSD, 4X memory
HDD seek                            10,000,000   ns   10,000 us   10 ms  20x datacenter roundtrip
Read 1 MB sequentially from 1 Gbps  10,000,000   ns   10,000 us   10 ms  40x memory, 10X SSD
Read 1 MB sequentially from HDD     30,000,000   ns   30,000 us   30 ms 120x memory, 30X SSD
Send packet CA->Netherlands->CA    150,000,000   ns  150,000 us  150 ms
```
1 ns = 10^-9 s; 1 us = 10^-6 s = 1,000 ns; 1 ms = 10^-3 s = 1,000 us.

Handy rates derived from these:
- Sequential read from HDD: 30 MB/s
- Sequential read from 1 Gbps Ethernet: 100 MB/s
- Sequential read from SSD: 1 GB/s
- Sequential read from main memory: 4 GB/s
- 6-7 worldwide round trips per second
- 2,000 round trips per second within a data center

The primer's solutions repeat one line to justify caching and indexes: reading 1 MB sequentially from memory takes about 250 us; SSD takes 4x as long and disk 80x.

## Availability

| Nines | Per year | Per month | Per week | Per day |
|---|---|---|---|---|
| 99.9% | 8h 45m 57s | 43m 49.7s | 10m 4.8s | 1m 26.4s |
| 99.99% | 52m 35.7s | 4m 23s | 1m 5s | 8.6s |

- Sequence: `A = A1 * A2` (decreases). Two 99.9% in sequence: about 99.8%.
- Parallel: `A = 1 - (1 - A1)(1 - A2)` (increases). Two 99.9% in parallel: 99.9999%.

## Recipe

1. **Fix the unit of work** (a paste, a tweet, a transaction, a page crawl).
2. **Size one unit**: add field sizes. Primer's examples: 8-byte ids, 5-byte timestamps, 4-byte ints, 32-byte user ids/sellers, 7-byte short links, 140-byte tweet text, 255-byte paths.
3. **Storage per month** = unit size x writes per month. Multiply by 36 for 3 years.
4. **Average QPS** = requests per month / 2.5M. Do reads and writes separately; use the read:write ratio.
5. **Fan-out** multiplies writes (Twitter: 10 deliveries per tweet).
6. **Decide what the numbers imply**: can one DB master take the average writes? Does the data fit in memory? Is read traffic cacheable? Is it bandwidth-bound?

## Worked numbers from the primer's solutions

| System | Key assumptions | Size per item | Storage | Average rates |
|---|---|---|---|---|
| Pastebin | 10 M users, 10 M writes/mo, 100 M reads/mo, 10:1 read:write | about 1.27 KB (1 KB content + 7 B shortlink + 4 B expiry + 5 B created_at + 255 B path) | 12.7 GB/month, about 450 GB in 3 yrs, 360 M shortlinks in 3 yrs | 4 writes/s, 40 reads/s |
| Twitter | 100 M active users, 500 M tweets/day (15 B/mo), fan-out 10, 250 B reads/mo, 10 B searches/mo | about 10 KB (8 B id + 32 B user + 140 B text + 10 KB media) | 150 TB/month, 5.4 PB in 3 yrs | 6,000 tweets/s, 60,000 fan-out deliveries/s, 100,000 reads/s, 4,000 searches/s |
| Web crawler | 1 B links, refreshed weekly (4 B crawls/mo), 500 KB/page, 100 B searches/mo | 500 KB | 2 PB/month, 72 PB in 3 yrs | 1,600 writes/s, 40,000 searches/s |
| Mint | 10 M users, 30 M accounts, 5 B transactions/mo, 500 M reads/mo | about 50 B/transaction (8 B user + 5 B time + 32 B seller + 5 B amount) | 250 GB/month, 9 TB in 3 yrs | 2,000 transactions/s, 200 reads/s |
| Social graph | 100 M users, 50 friends avg, 1 B searches/mo | n/a | 5 B friend edges | 400 searches/s |
| Query cache | 10 M users, 10 B queries/mo | 270 B (50 B query + 20 B title + 200 B snippet) | 2.7 TB/month if all unique and all stored | 4,000 requests/s |
| Sales rank | 10 M products, 1000 categories, 1 B transactions/mo, 100 B reads/mo | about 40 B/transaction | 40 GB/month, 1.44 TB in 3 yrs | 400 writes/s, 40,000 reads/s |
| Scaling on AWS | 10 M users, 1 B writes/mo, 100 B reads/mo, 1 KB/write | 1 KB | 1 TB/month, 36 TB in 3 yrs | 400 writes/s, 40,000 reads/s |

Other sizing examples from the primer:
- URL: 7 base62 characters gives 62^7 values, enough for 360 M shortlinks.
- Mint seller-to-category dictionary: 50,000 sellers x under 255 B is about 12 MB, which fits in memory.

## Interpreting results (patterns the primer repeats)

- **About 40 reads/s average** (Pastebin): a memory cache plus SQL read replicas is plenty.
- **About 4 writes/s**: a single SQL master-slave pair can handle it.
- **400 writes/s** (sales rank, AWS): hard for a single master; use federation, sharding, denormalization, SQL tuning, or NoSQL.
- **2,000 writes/s** (Mint): "might be tough" for a single master.
- **40,000 reads/s**: serve popular content from a memory cache; read replicas alone may not absorb the misses.
- **60,000 fan-out writes/s** (Twitter): too much for a traditional RDBMS; use a fast-write store (memory cache, NoSQL).
- **Terabytes to petabytes per month**: object store (S3), data warehouse (Redshift/BigQuery), sharding.
- Always call out that averages hide peaks.
