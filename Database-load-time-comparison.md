The following table compares the database load time of Go Redis [1] with C Redis [2]. Go Redis stores its data on a persistent memory device. For C Redis, the database load time when it stores its data as an RDB dump both on SSD and on a persistent memory device (used like a storage disk) is measured.
 
Data was inserted in to the databases using memtier benchmark [3]. Key value pairs of size between 32 and 1000 bytes are inserted into the database and the database load time measured.
 
It is seen that the database load time for Go Redis is more than 2 times faster than C Redis. The database load of Redis with SSD and pmemdisk were similar with database load with SSD slightly faster than from pmemdisk in some cases.

| Database entries (millions) | Database size (GB) | Go Redis (s) | C Redis - SSD (s)  | C Redis pmemdisk (s) | Speedup Go Redis vs C Redis SSD |
|-----------------------------|--------------------|----------|----------------|-----------------|---------------------------------|
| 0.49                        | 0.245              | 0.414    | 1.207          | 1.231           | 2.915                           |
| 0.97                        | 0.479              | 0.84     | 2.356          | 2.447           | 2.805                           |
| 1.85                        | 0.912              | 2.285    | 4.565          | 4.697           | 1.997                           |
| 2.63                        | 1.303              | 3.188    | 6.557          | 6.774           | 2.056                           |
| 3.99                        | 1.975              | 4.591    | 9.761          | 10.308          | 2.126                           |
| 5.34                        | 2.643              | 5.211    | 13.632         | 13.494          | 2.615                           |
| 6.39                        | 3.161              | 7.54     | 16.599         | 16.616          | 2.201                           |

<img src="images/p1.jpg" alt="Database load time comparison">

### Notes
Go Redis was run with swizzling explicitly disabled  
Redis version: 5.0.3  

### References
[1] Todo  
[2] https://github.com/antirez/redis  
[3] https://github.com/RedisLabs/memtier_benchmark  