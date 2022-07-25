## 功能概述

TypeAliasRegistry 主要完成类别名的注册和管理功能，便于后期通过关键字获取并使用对应类型。

例如：在 MyBatis 中的事务配置解析，根据配置文件节点 transactionManager 中的 type 属性配置对应类型的事务和根据 dataSource 节点中的 type 属性配置对应的数据源类型。

**MyBatis 配置文件样例：**

```xml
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

![img](https://raw.githubusercontent.com/wiki/jz1997/mini-mybatis/assets/images/type-alias-registry-class-diagram.png)

1. **Alias**: 类的别名注解, 其中的 value 属性为自定义的别名
2. **TypeAliasRegistry**：类型别名的注册中心, 负责对类型别名的注册与获取



## 关键代码

### 注册类型别名(registeAlias)

```java
/**
  * 注册类型别名, 默认使用 class 的 simple name 全小写, 如果 class 使用 Alias 注解则使用 Alias 注解的 value 作为别名.
  *
  * @param clazz 被注册的类型
  */
public void registerAlias(Class<?> clazz) {
    if (clazz == null) {
     		throw new TypeException("类型不能为空");
    }

    String alias = clazz.getSimpleName();
    // 优先使用 Alias 注解中的别名
    Alias aliasAnno = clazz.getAnnotation(Alias.class);
    if (aliasAnno != null) {
    		alias = aliasAnno.value();
    }
    registerAlias(alias, clazz);
}

/**
 * 注册类型别名
 *
 * @param alias 别名
 * @param clazz 类型
 */
public void registerAlias(String alias, Class<?> clazz) {
    if (null == alias) {
      	throw new TypeException("类型别名不能为空");
    }

    if (clazz == null) {
      	throw new TypeException("类型不能为空");
    }
  
    String key = alias.toLowerCase(Locale.ENGLISH);
    if (isAlreadyRegister(clazz, key)) {
      	throw new TypeException("类型别名 '" + typeAliasMap.get(key).getName() + "' 已经注册.");
    }

    typeAliasMap.put(key, clazz);
}

// 类型别名是否已经注册
private boolean isAlreadyRegister(Class<?> clazz, String key) {
  	return typeAliasMap.containsKey(key) && typeAliasMap.get(key) != null && Objects.equals(typeAliasMap.get(key), clazz);
}
```



### 注册包路径下的类型(registerAliases)

代码中的 `ClassScanner` 使用的为 `Hutool` 工具包，项目地址为 [Hutool](https://github.com/dromara/hutool)。

```java
/**
 * 根据父类型注册类型别名
 *
 * @param packageName 包路径名称
 * @param superType   父类型
 */
public void registerAliases(String packageName, Class<?> superType) {
    if (packageName == null) {
        throw new TypeException("包路径不能为空");
    }
    // 此处的 ClassScanner 使用的是 Hutool 工具包
    Set<Class<?>> classes = ClassScanner.scanPackage(packageName);
    // 过滤掉不继承自 superType 的类型、匿名类、接口、内部类
    classes.stream()
            .filter(c -> superType.isAssignableFrom(c) && !c.isAnonymousClass() && !c.isInterface() && !c.isMemberClass())
            .forEach(this::registerAlias);
}
```



### 通过别名获取对应类型(resolveAlias)

```java
/**
 * 通过别名获取对应的类型
 *
 * @param alias 别名
 * @return /
 */
@SuppressWarnings("unchecked")
public <T> Class<T> resolveAlias(String alias) {
    if (null == alias) {
        throw new TypeException("类型别名不能为空");
    }
    String key = alias.toLowerCase(Locale.ENGLISH);
    Class<?> clazz = this.typeAliasMap.get(key);
    if (clazz == null) {
        throw new TypeException("未知的类型别名 '" + alias + "'");
    }
    return (Class<T>) clazz;
}
```

