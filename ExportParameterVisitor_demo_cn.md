在Druid中，可以使用ExportParameterVisitor参数化SQL，并且获得参数列表。

```java
String sql = "select * from t where id = 3 and name = 'abc'";

List<SQLStatement> stmtList = SQLUtils.parseStatements(sql, JdbcConstants.MYSQL);

StringBuilder out = new StringBuilder();
ExportParameterVisitor visitor = new MySqlExportParameterVisitor(out);
for (SQLStatement stmt : stmtList) {
    stmt.accept(visitor);
}

String paramteredSql = out.toString();
System.out.println(paramteredSql);

List<Object> paramters = visitor.getParameters(); // [3, "abc"]
for (Object param : paramters) {
    System.out.println(param);
}
```

其中输出的paramteredSql变量数值如下：
```sql
SELECT *
FROM t
WHERE id = ?
	AND name = ?
```
