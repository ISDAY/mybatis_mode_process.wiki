
# MyBatis

## 1、搭建数据库

```sql
CREATE DATABASE `mybatis`;

USE `mybatis`;

CREATE TABLE `user`(
	`id` INT(20) NOT NULL PRIMARY KEY,
	`name` VARCHAR(30) DEFAULT NULL,
	`pwd` VARCHAR(30) DEFAULT NULL
)ENGINE=INNODB DEFAULT charset=utf8;

INSERT INTO `user` (`id`,`name`,`pwd`) VALUES
(1,'root1','12345601'),
(2,'root2','12345602'),
(3,'root3','12345603'),
(4,'root4','12345604');
```

## 2、新建项目

- **文件目录**
- ![image-20220630093620534](https://cdn.jsdelivr.net/gh/ISDAY/FigureBed/image-20220630093620534.png)

1. **导入依赖**(在pom.xml中添加依赖)

   - ```xml
     <!--    导入依赖-->
         <dependencies>
     <!--    mysql依赖-->
             <!-- https://mvnrepository.com/artifact/mysql/mysql-connector-java -->
             <dependency>
                 <groupId>mysql</groupId>
                 <artifactId>mysql-connector-java</artifactId>
                 <version>8.0.28</version>
             </dependency>
     
     <!--        mybatis核心包-->
             <!-- https://mvnrepository.com/artifact/org.mybatis/mybatis -->
             <dependency>
                 <groupId>org.mybatis</groupId>
                 <artifactId>mybatis</artifactId>
                 <version>3.5.6</version>
             </dependency>
     
     <!--   测试     junit-->
             <!-- https://mvnrepository.com/artifact/junit/junit -->
             <dependency>
                 <groupId>junit</groupId>
                 <artifactId>junit</artifactId>
                 <version>4.13.1</version>
                 <scope>test</scope>
             </dependency>
     ```

     

2. **添加工具类【MybatisUtils.java】**

   - ```java
     private static SqlSessionFactory build;
        
     //    使用mybatis第一步
     //    获取sqlSessionFactory对象
         static {
             try {
                 String resource = "mybatis-config.xml";
                 InputStream resourceAsStream = Resources.getResourceAsStream(resource);
                 build = new SqlSessionFactoryBuilder().build(resourceAsStream);
             } catch (IOException e) {
                 throw new RuntimeException(e);
             }
         }
     //        既然有了 SqlSessionFactory，顾名思义，我们可以从中获得 SqlSession 的实例。
     //        SqlSession 提供了在数据库执行 SQL 命令所需的所有方法。
         public static SqlSession getSqlSession(){
             return build.openSession();
     
         }
     ```

3. **在静态文件夹【resuorces】文件夹中新建【mybatis-config.xml】配置文件**

   **每创建一个xxMapper.xml都要在<mappers>中添加一个mapper**

   - ```xml
     <?xml version="1.0" encoding="UTF-8" ?>
     <!DOCTYPE configuration
             PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
             "http://mybatis.org/dtd/mybatis-3-config.dtd">
     
     <configuration>
         <environments default="development">
             <environment id="development">
                 <transactionManager type="JDBC"/>
                 <dataSource type="POOLED">
                     <property name="driver" value="com.mysql.cj.jdbc.Driver"/>
                     <property name="url" value="jdbc:mysql://localhost:3306/mybatis?   	serverTimezone=GMT&amp;useUnicode=true&amp;characterEncoding=utf8"/>
                     <property name="username" value="root"/>
                     <property name="password" value="mysql0917"/>
                 </dataSource>
             </environment>
         </environments>
     
         <mappers>
             <mapper class="com.ccrt6.mapper.UserMapper"></mapper>
         </mappers>
     
     
     </configuration>
     ```

4. **构建实体类，在main->java->下建立com.ccrt6.bean->在bean文件夹中新建->Userinfo.java**

   - ```java
     package com.ccrt6.bean;
     
     /**
      * @author zh
      * @Title:Userinfo
      * @Package:com.ccrt6.bean
      * @Description:实体类
      * @date 2022/6/2818:45
      */
     public class Userinfo {
         // 属性名和数据表的字段名保持一致
         private int id;
         private String name;
         private String ped;
     	// 快捷键生成构造器、get、set方法：alt+insert
         public Userinfo() {
         }
     
         public Userinfo(int id, String name, String ped) {
             this.id = id;
             this.name = name;
             this.ped = ped;
         }
     
         public int getId() {
             return id;
         }
     
         public void setId(int id) {
             this.id = id;
         }
     
         public String getName() {
             return name;
         }
     
         public void setName(String name) {
             this.name = name;
         }
     
         public String getPed() {
             return ped;
         }
     
         public void setPed(String ped) {
             this.ped = ped;
         }
     
         @Override
         public String toString() {
             return "Userinfo{" +
                     "id=" + id +
                     ", name='" + name + '\'' +
                     ", ped='" + ped + '\'' +
                     '}';
         }
     }
     
     ```

5. **创建mapper接口，在com.ccrt6->新建mapper文件夹->在mapper文件夹中新建UserMapper接口**

   - ```java
     package com.ccrt6.mapper;
     
     import com.ccrt6.bean.Userinfo;
     
     /**
      * @author zh
      * @Title: mapper
      * @Package com.ccrt6.mapper
      * @Description:接口
      * @date 2022/6/28/20:32
      */
     public interface UserMapper {
         /**
          * 通过id查询指定的用户信息
          * @param id
          * @return
          */
         Userinfo findUserById(int id);
     }
     
     ```

6. **编写我们自己的mapper映射文件**

   **在静态文件夹【resuorces】文件夹中新建->com.ccrt6.mapper->创建UserMapper.xml**

   - ```xml
     <?xml version="1.0" encoding="UTF-8" ?>
     <!DOCTYPE mapper
             PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
             "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
     <!--
     	mapper映射文件：用于定制sql语句与指定接口中指定方法的映射
         属性namespace：编写接口的全类名，就是告诉MyBatis这个mapper映射文件和哪个接口映射 
     -->
     <mapper namespace="com.ccrt6.mapper.UserMapper">
         <!-- 在这里面编写 sql语句 与 接口方法 的映射 -->
         
         <!--<select>：表示这个操作是一个查询操作
              属性id：表示的是要匹配的接口方法的名称
              属性resultType：表示返回值的类型，对应接口方法的返回值类型。
                  查询操作完成后，mybatis会根据返回值类型，将数据封装成指定的对象。
                  这个步骤和jdbc中：根据结果集ResultSet中的数据封装成指定的对象 是一样的。
              #{属性名}：获取接口中方法传递的实参，这里的属性名和接口方法的形参名保持一致，
              否则就需要 进行其他的设置（后面会讲）。 
            -->
     
         <select id="findUserById" resultType="com.ccrt6.bean.Userinfo">
             select * from user where id = #{id}
         </select>
     </mapper>
     
     ```

     

     **静态文件中创建的com.ccrt6.mapper要与在src->main中创建的一致，在resources中创建mapper映射文件**

     **运行后会在target文件夹中自动生成**

     **【如果将映射文件放在src->main中运行后在target文件夹中则不会自动生成，会报错，因为运行的是target下的文件】**

     **为什么这里要这么做？其实这里存放mapper映射文件的方式主要有两种**

     **（1）将mapper映射文件和mapper接口放在同一个包下，但是maven不会编译java文件夹下的**

     **xml类型的静态资源文件，这样的话，一运行就会报错。解决方案：就是在pom.xml文件中，添加**

     **一个编译静态资源的插件，代码如下:**

     ```xml
     <build> 
         <resources> 
             <resource> 
                 <directory>src/main/java</directory> 
                 <includes> 
                 <include>**/*.xml</include> 
                 </includes> 
             </resource> 
         </resources> 
     </build>
     ```

     **（2）由于resources文件才是存放 静态资源的地方，所以我们可以在该文件下建立 同包名的文件**

     **夹，将xml等资源文件放置到这个目录中。maven工具默认在编译的时候，会将 该文件夹中的资**

     **源文件 和 同包名中java文件 一块编译在同一个文件夹中。**

     **比如：**

     ![image-20220630110124983](https://cdn.jsdelivr.net/gh/ISDAY/FigureBed/image-20220630110124983.png)

     **相比之下，第二种方式比第一种方式要快捷。**

7. **在test->java下新建测试类Usermapper_test.java**

   - ```java
     import com.ccrt6.bean.Userinfo;
     import com.ccrt6.mapper.UserMapper;
     import com.ccrt6.utils.MybatisUtils;
     import org.apache.ibatis.session.SqlSession;
     import org.junit.Test;
     
     /**
      * @author zh
      * @Title: Usermapper_test
      * @Package com.ccrt6.mapper
      * @Description: Usermapper_test的测试类
      * @date 2022/6/28/20:48
      */
     public class Usermapper_test {
     
         @Test
         public void testFindUserById(){
             SqlSession sqlSession = MybatisUtils.getSqlSession();
             UserMapper mapper = sqlSession.getMapper(UserMapper.class);
             Userinfo userById = mapper.findUserById(1);
             System.out.println(userById);
             sqlSession.close();
         }
     }
     ```

   ## **掌握**MyBatis**的核心配置文件**

   **在mybatis的项目中，我们发现了有一个mybatis-config.xml的配置文件，这个配置文件是mybatis**

   **的全局配置文件，用来进行相关的全局配置，在任何操作下都生效的配置。下面我们要针对其中的属性**

   **做详细的解释，方便大家在后续使用的时候更加熟练。**

   **先编写一个外部配置文件，用来存储MySQL的连接信息：**

   **在resources新建db.properties**

   ```properties
   jdbc.driver=com.mysql.cj.jdbc.Driver 
   jdbc.url=jdbc:mysql://localhost:3306/mybatis?serverTimezone=GMT&useUnicode=true&characterEncoding=utf8
   jdbc.username=root
   jdbc.password=root
   ```

​		**然后我们再来看看配置文件mybatis-config.xml的内容：**		

```xml
<?xml version="1.0" encoding="UTF-8" ?> 
<!DOCTYPE configuration 
		PUBLIC "-//mybatis.org//DTD Config 3.0//EN" 
		"http://mybatis.org/dtd/mybatis-3-config.dtd"> 
<configuration> 

	<!--
		引入外部配置文件 
	--> 
	<properties resource="db.properties"></properties> 
	
	<!--
		用来控制MyBatis在运行时的行为，是MyBatis中的重要配置 
	--> 
	<settings> 
		<!--
			当 数据表中的字段 在映射时，是否将字段名转化为采用了 驼峰原则的标识符 
			即：将 user_name转换为 userName，这样可以减少resultMap的使用 
			默认为 false，即不转换 
		--> 
		<setting name="mapUnderscoreToCamelCase" value="true"/> 
	</settings> 
	
	<!--
		typeAliases表示为我们引用的实体类起别名，默认情况下我们需要写类的完全限定名 
		如果在此处做了配置，那么可以直接写类的名称 
	-->
	<typeAliases> 
        <!--
        为某一个实体起别名： 
        （1）在type中配置上类的完全限定名，此时类名就是别名，而且别名是可以忽略大小写的。 
        （2）可以通过alias属性来表示类的别名，此时别名就是alias的属性值，不是类名 了！！！ 
            注意：若不使用alias属性起别名，则是第（1）中情况，默认使用类名作为别名。
         --> 
         <typeAlias type="com.sys.bean.UserInfo" alias="user"></typeAlias> 

         <!--
            若有多个实体类，则可以使用批量起别名的方式（最常用的起别名的方法） 
            属性name：指定包名，代表该包下面的所有类都批量起了别名 
            注意：这里使用类名作为别名 
         --> 
         <package name="com.sys"/> 
    </typeAliases> 
    
    <!--
        在实际的开发过程中，我们可能分为开发环境，生产环境，测试环境等等，每个环境的配置可以是 不一样的。
        <environments>：存放各个环境的配置，并使用 属性default 来设置当前的环境。 
    --> 
    <environments default="development"> 
    <!--
    	<environment>：用来表示不同环境的细节配置，每一个环境中都需要一个事务管理器以及数据源的配置 
    	我们在后续的项目开发中几乎都是使用spring中配置的数据源和事务管理器来配置，此处不需要研究 
    --> 
    <environment id="development"> 
    	<!--
    		<transactionManager>：配置事务管理器，默认采用“JDBC” 
    	--> 
    	<transactionManager type="JDBC"/> 
    	<!--
    		<dataSource>：配置数据源，默认采用“POOLED”(数据库连接池) 
    	--> 
    	<dataSource type="POOLED"> 
            <!--
                <property>：配置连接数据库的四个参数 
                由于四个参数的值放在外部配置文件db.properties当中， 
                所以，需要使用 ${属性名} 来引入外部变量 
            --> 
            <!-- 这一项是配置mysql驱动的类路径 --> 
            <property name="driver" value="${jdbc.driver}"/> 
            <!-- 配置mysql的url --> 
            <property name="url" value="${jdbc.url}"/> 
            <!-- 配置mysql的账号 --> 
            <property name="username" value="${jdbc.username}"/> 
            <!-- 配置mysql的密码（记得使用自己的密码） --> 
            <property name="password" value="${jdbc.password}"/> 
    	</dataSource> 
	</environment> 
</environments> 
    <!--
        在不同的数据库中，可能sql语句的写法是不一样的，为了增强移植性，可以提供不同数据库的操作实现 
        注意：在编写mapper映射文件中的sql语句时，可以指定databaseId属性来标识当前sql语句可以运行在哪个数据库中
    --> 
    <databaseIdProvider type="DB_VENDOR"> 
        <property name="MySQL" value="mysql"/> 
        <property name="SQl Server" value="sqlserver"/> 
        <property name="Oracle" value="oracle"/> 
    </databaseIdProvider> 
    
    <!--
        <mappers>：我们需要在该标签中引入每一个Mapper映射文件 
    --> 
    <mappers> 
	<!--
		使用<mapper>引入指定的mapper映射文件 
		resource属性：通过映射文件的 相对的物理路径 引入 
		class属性：通过mapper接口的类路径，间接的引入 
	--> 
<!-- 	<mapper resource="com/sys/mapper/UserMapper.xml"></mapper>--> 
<!-- 	<mapper class="com.sys.mapper.UserMapper"></mapper>--> 

	<!--
		当映射文件很多时，使用<mapper>标签一个个引入开会很麻烦，也费时间 
		此时，我们可以使用<package>标签完成批量引入 
		属性name：指定包的类路径 
	--> 
	<package name="com.sys.mapper"/>
    
	<!--
		关于属性class或者标签<package> 
		原理：
			1、在编译过后，程序开始运行； 
			2、一开始会根据class属性值或者标签<package>中name属性值，获取指定接口的类路径； 
			3、然后根据类路径利用反射，获取mapper接口的名字； 
			4、然后根据mapper接口的名字在同一个文件夹下查找同名的Mapper映射文件，并引入。 
			说明：
				通过上述原理，可知要使用 class属性 和 <package> 标签需要保证，
                mapper接口和mapper映射文件在编译过后，两者位于同一个文件夹下！！！ 
            注意： 
            （1）编译过后，当Mapper映射文件和mapper接口同名，并且在同一文件夹下时，可以使用 
            	<mapper>标签的class、resource属性，还可以使用<package>标签进行批量引入。 
            （2）其他情况，只能使用 <mapper>标签的resource属性 
     --> 
	</mappers>
</configuration>
```



# **备注：快捷键生成相应的代码**

**（1）Alt+Insert 快捷键生成 构造器：**

![image-20220630112704224](https://cdn.jsdelivr.net/gh/ISDAY/FigureBed/image-20220630112704224.png)

**（2）Alt+Insert 快捷键生成 get和set方法：**

![image-20220630112816424](https://cdn.jsdelivr.net/gh/ISDAY/FigureBed/image-20220630112816424.png)

**（3）Alt+Insert 快捷键生成 toStringt方法：**

![image-20220630112851257](https://cdn.jsdelivr.net/gh/ISDAY/FigureBed/image-20220630112851257.png)