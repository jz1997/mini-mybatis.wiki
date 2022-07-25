# 概述

## 概述

本项目主要是从零实现一个简易的 MyBatis，为了更好地理解与学习 MyBatis。



## Mybatis 执行流程概览

### MyBatis 使用流程图

<img src="./assets/images/image-20220725142147718.png" alt="image-20220725142147718" style="zoom: 50%;" />



### MyBatis 建议使用代码示例

[MyBatis 简易实例](https://github.com/jz1997/mybatis-example)

```java
public class BlogMapperTests {
    @Test
    public void test_selectByPrimaryKey() throws IOException {
        // 读取配置文件
        InputStream inputStream = Resources.getResourceAsStream("mybatis-config.xml");
        Assert.assertNotNull(inputStream);
        Reader reader = new InputStreamReader(inputStream);
       
        // 构建 SqlSessionFactory
        SqlSessionFactory factory = new SqlSessionFactoryBuilder().build(reader);
        
        // 构建 SqlSession
        SqlSession sqlSession = factory.openSession();
        
        // 获取 BlogMapper
        BlogMapper blogMapper = sqlSession.getMapper(BlogMapper.class);
        
        // 执行方法
        blogMapper.selectByPrimaryKey(1);
        
        // 关闭 sqlSession
        sqlSession.close();
    }
}
```





## mini-mybatis 实现流程

![image-20220725142501149](./assets/images/image-20220725142501149.png)

