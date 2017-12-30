# JdbcSqlStat

|    |     Name          |  Type | Description
-----|-------------------|-------|-------------------------|
|1   |ID                 | LONG  |递增产生，每个进程从0开始递增 |
|2   |DataSource         | STRING |
|3   |SQL                | STRING |
|4   |ExecuteCount       | LONG  |
|5   |ErrorCount         |  LONG  |
|6   |TotalTime          | LONG  |
|7   |LastTime           | DATE  |
|8   |MaxTimespan        | LONG  |
|9   |LastError          | COMPOSITE  |
|10  |EffectedRowCount   | LONG  |
|11  | FetchRowCount | LONG  |
|12  | MaxTimespanOccurTime | DATE  |
|13  | BatchSizeMax | LONG  |
|14  | BatchSizeTotal | LONG  |
|15  | ConcurrentMax | LONG  |
|16  | RunningCount | LONG  |
|17  | Name | STRING  |
|18  | File | STRING  |
|19  | LastErrorMessage | STRING  |
|20  | LastErrorClass | STRING  |
|21  | LastErrorStackTrace | STRING  |
|22  | LastErrorTime | DATE  |
|23  | DbType | STRING  |
|24  | InTransactionCount | LONG  |
|25  | URL | STRING  |
|26  | Histogram | ARRAY<LONG>  |
|27  | LastSlowParameters | STRING  |
|28  | ResultSetHoldTime | LONG  |
|29  | ExecuteAndResultSetHoldTime | LONG  |
|30  | FetchRowCountHistogram | ARRAY<LONG>  |
|31  | EffectedRowCountHistogram | ARRAY<LONG>  |
|32  | ExecuteAndResultHoldTimeHistogram | ARRAY<LONG>  |
|33  | EffectedRowCountMax | LONG  |
|34  | FetchRowCountMax | LONG  |
|35  | ClobOpenCount | LONG  |
|36  | BlobOpenCount | LONG  |
|37  | ReadStringLength | LONG  |
|38  | ReadBytesLength | LONG  |
|39  | InputStreamOpenCount | LONG  |
|40  | ReaderOpenCount | LONG  |
|41  | HASH | LONG  |


