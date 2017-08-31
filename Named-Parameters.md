# Overview
The database technology behind the WAYF cloud is MySQL. As MySQL is a relational database, it requires that data be accessed via SQL statements. These are stored and executed as Prepared Statements to avoid SQL inject attacks. A Prepared Statement may look something like:

```sql
INSERT INTO wayf.user (first_name, last_name, email) VALUES (?, ?, ?);
```

This pattern may prevent SQL inject but it is somewhat brittle in that it relies on the input parameters being in a specific order. In order to make the system more flexible, Named Parameters may be used:

```sql
INSERT INTO wayf.user (first_name, last_name, email) VALUES (:firstName, :lastName, :email);
```

This statement does require the input fields to be in any order as the names can be matched to determine the proper placement of values.

# Implementation
The WAYF cloud's implementation of Named Parameter Prepared Statements is largely based on [Spring JDBC](https://docs.spring.io/spring/docs/current/spring-framework-reference/html/jdbc.html) named parameters. The implementation may be found ```com.atypon.wayf.database.QueryMapper```. The important difference between the WAYFs QueryMapper and the vanilla Spring implementation is that the QueryMapper will reflect on a Java object to automatically map it's properties into the SQL statement. 

For example, if we have a User class that looks like:
```java
public class User {
    public String getFirstName(){ ... };
    public String getLastName(){ ... };
    public String getEmail(){ ... };
}
```

We only need to pass in a User object into ```QueryMapper.buildQueryArguments``` for the SQL query values to be automatically populated.

Additionally, the custom WAYF QueryMapper syntax also supports nesting. If we have the following two classes instead:
```java
public class User {
    public String getFirstName(){ ... };
    public String getLastName(){ ... };
    public Contact getConact(){ ... };
}

public class Contact {
    public String getEmail(){ ... };
}
```

We can map the Contact's email in the query by addressing it as a child of User by dot notation. The query would look like:

```sql
INSERT INTO wayf.user (first_name, last_name, email) VALUES (:firstName, :lastName, :contact.email);
```

The call to ```QueryMapper.buildQueryArguments``` would be the same in that the SQL string and the User object were the only two arguments but the mapper would find the nested email value and plug it into the Query.
