| Case | Version | Median (µs) | p95 (µs) | p99 (µs) | Operations/s |
| :--- | :--- | ---: | ---: | ---: | ---: |
| 8 clients, 80% reads | 2.0.0 | 260 | 2049 | 4393 | 9559 |
| 8 clients, 80% reads | rc.10 | 289 | 2886 | 7103 | 9036 |
| count with group by | 2.0.0 | 797329 | 1083561 | 1472044 | 1 |
| count with group by | rc.10 | 607741 | 747629 | 883142 | 2 |
| orders, JSON: query | 2.0.0 | 137277 | 204746 | 218714 | 7 |
| orders, JSON: query | rc.10 | 166810 | 370469 | 476756 | 6 |
| orders, JSON: read | 2.0.0 | 180 | 234 | 336 | 5207 |
| orders, JSON: read | rc.10 | 192 | 235 | 317 | 4919 |
| orders, JSON: write | 2.0.0 | 214 | 324 | 658 | 4472 |
| orders, JSON: write | rc.10 | 223 | 297 | 411 | 4167 |
| orders, typed: query | 2.0.0 | 175118 | 206838 | 222217 | 5 |
| orders, typed: query | rc.10 | 180086 | 246465 | 289010 | 6 |
| orders, typed: read | 2.0.0 | 198 | 314 | 807 | 3981 |
| orders, typed: read | rc.10 | 200 | 290 | 606 | 4437 |
| orders, typed: write | 2.0.0 | 233 | 333 | 603 | 3499 |
| orders, typed: write | rc.10 | 248 | 532 | 1465 | 2896 |
| orders: 10 drawn at random, condition | 2.0.0 | 113002 | 130751 | 147251 | 9 |
| orders: 10 drawn at random, condition | rc.10 | 193966 | 287924 | 346193 | 5 |
| orders: 10 drawn at random, every order | 2.0.0 | 3836 | 4505 | 5496 | 254 |
| orders: 10 drawn at random, every order | rc.10 | 8816 | 11070 | 16998 | 117 |
| orders: 10 sorted by total, condition | 2.0.0 | 119436 | 158674 | 190884 | 8 |
| orders: 10 sorted by total, condition | rc.10 | 173911 | 219358 | 248473 | 6 |
| query an index (100 rows) | 2.0.0 | 6799 | 13748 | 17126 | 124 |
| query an index (100 rows) | rc.10 | 7084 | 12445 | 19106 | 120 |
| query without an index | 2.0.0 | 815683 | 1066502 | 1190079 | 1 |
| query without an index | rc.10 | 700400 | 1054675 | 1362817 | 1 |
| read a string | 2.0.0 | 192 | 272 | 814 | 4306 |
| read a string | rc.10 | 186 | 266 | 593 | 4736 |
| transaction of 5 writes | 2.0.0 | 1236 | 1862 | 4218 | 668 |
| transaction of 5 writes | rc.10 | 1263 | 1564 | 2712 | 717 |
| vector search, k = 10 | 2.0.0 | 1058 | 2024 | 2624 | 676 |
| vector search, k = 10 | rc.10 | 1387 | 1773 | 1913 | 718 |
| write a string | 2.0.0 | 199 | 294 | 755 | 4019 |
| write a string | rc.10 | 187 | 278 | 508 | 4382 |
| write an indexed document | 2.0.0 | 257 | 355 | 730 | 3314 |
| write an indexed document | rc.10 | 234 | 378 | 1294 | 2974 |
| write with sync_writes (fsync) | 2.0.0 | 1406 | 2099 | 5213 | 609 |
| write with sync_writes (fsync) | rc.10 | 1255 | 1988 | 3685 | 675 |

| Measure | 2.0.0 | rc.10 |
| :--- | ---: | ---: |
| compaction (ms) | 1421.9 | 2838.7 |
| data on disk (MB) | 19.5 | 19.5 |
| data on disk after compaction (MB) | 19.3 | 19.3 |
| data on disk before compaction (MB) | 22.1 | 22.1 |
| server CPU time (s) | 45.2 | 45.0 |
| server memory, at the end (MB) | 34.2 | 34.4 |
| server memory, peak (MB) | 37.2 | 37.0 |
| start after a clean stop (ms) | 1542.3 | 2539.1 |
| start after a crash (ms) | 1558.0 | 2039.2 |
