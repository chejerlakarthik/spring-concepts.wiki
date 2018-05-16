1. **org.springframework.jdbc.core**

In the Spring Framework, this package contains the foundation of the JDBC classes, which 
includes the core JDBC class and JdbcTemplate. It simplifies the database operation 
using JDBC.

2. **org.springframework.jdbc.datasource**

This package contains DataSource implementations and helper classes, which can be used 
to run the JDBC code outside the JEE container.

3. **org.springframework.jdbc.object**

In the Spring Framework, this package contains the classes that help in converting the 
data returned from the database into plain Java objects.

4. **org.springframework.jdbc.support**

SQLExceptionTranslator is the most important class in this package of the Spring 
Framework. The Spring Framework recognizes the error code used by the database. This is 
done by using this class and mapping the error code to a higher level of exception.

5. **org.springframework.jdbc.config**

This package contains the classes that support JDBC configuration within 
ApplicationContext of the Spring Framework.