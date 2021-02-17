# 1. 配置web.xml
```xml
  <filter>
    <filter-name>DruidStatViewFilter</filter-name>
    <filter-class>com.alibaba.druid.support.http.StatViewFilter</filter-class>
  </filter>
  <filter-mapping>
    <filter-name>DruidStatViewFilter</filter-name>
    <url-pattern>/druid/*</url-pattern>
  </filter-mapping>
```