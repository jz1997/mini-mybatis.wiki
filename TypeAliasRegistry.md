## 功能概述

TypeAliasRegistry 主要完成类别名的注册和管理功能，便于后期通过关键字获取并使用对应类型。

例如：在 MyBatis 中的事务配置解析，根据配置文件节点 transactionManager 中的 type 属性配置对应类型的事务和根据 dataSource 节点中的 type 属性配置对应的数据源类型。



**MyBatis 配置文件样例：**

```java
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN" "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <environments default="development">
        <environment id="development">
            <transactionManager type="JDBC"/>
            <dataSource type="POOLED">
                <property name="driver" value="com.mysql.cj.jdbc.Driver"/>
                <property name="url" value="jdbc:mysql://localhost:3306/mybatis-example"/>
                <property name="username" value="root"/>
                <property name="password" value="123456"/>
            </dataSource>
        </environment>
    </environments>
</configuration>
```



**MyBatis 解析事务配置：**

```java
// 事务配置
private TransactionFactory transactionManagerElement(XNode context) throws Exception {
    if (context != null) {
        // transactionManager 节点中的 type 属性
        String type = context.getStringAttribute("type");
        Properties props = context.getChildrenAsProperties();
        // 根据 type 属性从 TypeAliasRegistry 中获取事务工厂, 并创建对应的事务
        TransactionFactory factory = (TransactionFactory) resolveClass(type).getDeclaredConstructor().newInstance();
        factory.setProperties(props);
        return factory;
    }
    throw new BuilderException("Environment declaration requires a TransactionFactory.");
}
```



## 功能类图

![img](/Users/jiangzheng/Development/Idea/Projects/mini-mybatis.wiki/assets/images/type-alias-registry-class-diagram.png)

1. **Alias**: 类的别名注解, 其中的 value 属性为自定义的别名
2. **TypeAliasRegistry**：类型别名的注册中心, 负责对类型别名的注册与获取