### Comparison before and after optimization

| backend test before tmpfs | tinkerpop-structure-test | tinkerpop-process-test |
| ------------------------- | ------------------------ | ---------------------- |
| mysql(truncate)           | \>50 min (6x)            | \>50 min               |
| hbase                     | 20:08 \| 21:13           | 15:15 \| 15:39         |
| scylladb(truncate)        | 27:07                    | \>22 min               |
| scylladb                  | 25:24 \| 26:21           | \>22 min               |


| backend test after tmpfs | tinkerpop-structure-test | tinkerpop-process-test |
| ------------------------ | ------------------------ | ---------------------- |
| mysql(truncate)          | 11:01 \| 11:08           | 10:26 \| 12:07         |
| hbase                    | 20:03                    | 14:44                  |
| scylladb(truncate)       | 09:25                    | cause server down      |
| scylladb                 | 21:15 \| 23:01           | 19:57 \| 21:44         |


### Final travis test result

| travis-ci (v0.8.0) | memory | rocksdb | cassandra | hbase | scylladb | mysql |
| ------------------ | :----: | :-----: | :-------: | :---: | :------: | :---: |
| total cost / min   |   9    |   14    |    27     |  40   |    49    |  27   |

> truncate: rocksdb, mysql

