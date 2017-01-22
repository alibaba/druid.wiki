在Druid-1.0.27之前的版本，DruidDataSource建议使用TestWhileIdle来保证连接的有效性，但仍有很多场景需要对连接进行保活处理。在1.0.28版本之后，新加入keepAlive配置，缺省关闭。

# 通过JVM启动参数配置
```sh
-Ddruid.keepAlive=true
```

# 通过Spring配置
```
<bean id="dataSource" class="com.alibaba.druid.pool.DruidDataSource">
    <property name="keepAlive" value="true" />
</bean>
```

# 通过Spring配置connectionProperties
```
<bean id="dataSource" class="com.alibaba.druid.pool.DruidDataSource">
    <property name="connectionProperties" value="keepAlive=true" />
</bean>
```