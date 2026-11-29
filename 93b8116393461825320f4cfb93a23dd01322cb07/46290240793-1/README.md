# Parquet benchmark results

Times are mean milliseconds per file ± JMH’s 99.9% confidence margin.
**Factor** is parquet4s time divided by ZIO time from the same suite.

| parquet4s suite | Operation | Rows | ZIO ms/file | parquet4s ms/file | Factor |
| --- | --- | ---: | ---: | ---: | ---: |
| Core | Batch read | 10,000 | 3.595 ± 0.546 | 6.324 ± 2.637 | 1.76× |
| Core | Batch read | 524,288 | 146.216 ± 3.845 | 218.620 ± 18.291 | 1.50× |
| Core | Batch write | 10,000 | 14.013 ± 1.298 | 15.171 ± 0.702 | 1.08× |
| Core | Batch write | 524,288 | 268.765 ± 4.388 | 370.377 ± 10.624 | 1.38× |
| FS2 | Stream read | 10,000 | 3.389 ± 0.456 | 29.211 ± 4.587 | 8.62× |
| FS2 | Stream read | 524,288 | 139.785 ± 2.039 | 1083.959 ± 60.707 | 7.75× |
| FS2 | Stream write | 10,000 | 14.050 ± 1.021 | 19.854 ± 1.206 | 1.41× |
| FS2 | Stream write | 524,288 | 267.071 ± 2.829 | 647.331 ± 48.286 | 2.42× |
| Akka | Stream read | 10,000 | 3.372 ± 0.398 | 21.689 ± 1.638 | 6.43× |
| Akka | Stream read | 524,288 | 140.103 ± 2.005 | 896.126 ± 17.109 | 6.40× |
| Akka | Stream write | 10,000 | 13.861 ± 0.684 | 16.991 ± 1.071 | 1.23× |
| Akka | Stream write | 524,288 | 268.685 ± 3.753 | 418.102 ± 9.720 | 1.56× |
| Pekko | Stream read | 10,000 | 3.510 ± 0.513 | 21.720 ± 1.410 | 6.19× |
| Pekko | Stream read | 524,288 | 140.525 ± 2.872 | 881.005 ± 11.428 | 6.27× |
| Pekko | Stream write | 10,000 | 14.006 ± 0.992 | 16.849 ± 0.738 | 1.20× |
| Pekko | Stream write | 524,288 | 267.673 ± 4.697 | 406.640 ± 5.828 | 1.52× |
